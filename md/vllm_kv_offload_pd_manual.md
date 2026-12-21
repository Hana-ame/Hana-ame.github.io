# vLLM 生产级操作手册：KV 分层卸载、MultiConnector（NIXL + LMCache）与 PD 分离

本手册面向生产部署工程师，覆盖 vLLM 的 **原生单层/多层 KV Offloading（`OffloadingConnector` / `TieringOffloadingSpec`）**、**生产级 PD 分离 + 跨请求复用组合架构（`MultiConnector` = `NixlConnector` + `LMCacheMPConnector`）**，以及 Router 接入、指标验收与常见故障排查。

所有命令中的 `<MODEL_PATH>`、`<PREFILL_IP>`、`<DECODE_IP>`、`<LOCAL_NVME_MOUNT>` 均为需按实际环境替换的占位符。

## 1. 环境与版本前置检查

在部署多级卸载或 PD 分离前，确认环境满足以下硬性要求：

| 检查项 | 要求 / 建议版本 | 说明 |
| :--- | :--- | :--- |
| 哈希一致性（多实例必设） | `export PYTHONHASHSEED=0` | **所有 Prefill、Decode 与 LMCache 节点必须统一设置**，否则跨节点 KV 块哈希不一致会导致缓存 0% 命中 |
| NIXL 与 LMCache 版本 | `pip install "lmcache[nixl]"` 且 `nixl >= 1.3.0` | PD 分离与跨请求复用（MultiConnector）必需 |
| MultiConnector 修复补丁 | vLLM 需包含 **`vllm-project/vllm#46865`** 修复 | 若缺少该修复，vLLM 在 `MultiConnector` 下会**静默跳过 LMCache 卸载**且不报错 |
| 宿主机内存与挂载目录 | 预留充足 Pinned Host RAM；NVMe 挂载目录具备读写权限 | `TieringOffloadingSpec` 的 `fs` 后端会在 `root_dir` 下为每个 Rank 创建 `_r<rank>` 子目录 |
| 废弃组件提示 | **禁止**在新集群使用 LMCache Kubernetes Operator | LMCache K8s Operator 已宣布废弃（计划于 2027 Q1 移除），请使用原生 Deployment/StatefulSet 或 llm-d 编排 |

## 2. 架构选型与分层实施路径

| 实施阶段 | 核心 Connector 组合 | 适用场景 | 核心特点 |
| :--- | :--- | :--- | :--- |
| 阶段一：单机 CPU 卸载 | `OffloadingConnector`（默认 `CPUOffloadingSpec`） | 单机高并发前缀复用，缓解 GPU HBM 压力 | 原生零外部依赖；vLLM 0.12+ 连续全层布局带来 **4–5×** 传输提速；支持 CUDA / ROCm / XPU |
| 阶段二：单机/多机三级分层卸载 | `OffloadingConnector` + `TieringOffloadingSpec`（`fs` 或 `p2p`） | 超长上下文冷数据落本地 NVMe SSD 或跨节点 RDMA P2P 池 | 自动管理 L1 HBM → L2 CPU DRAM → L3 FS/P2P 淘汰（LRU） |
| 阶段三：生产级 PD 分离 + 跨请求复用 | `MultiConnector`（`NixlConnector` + `LMCacheMPConnector`）+ `vllm-router` | 长输入 Prefill 与 Decode 物理隔离，同时保留跨请求 L1/L2 复用 | NIXL 负责 P→D 实时零拷贝直传；LMCache 负责跨请求持久化/共享复用 |

## 3. 阶段一：单机原生 CPU KV Offloading

vLLM 原生 `OffloadingConnector` 使用 GPU DMA（`cudaMemcpyAsync`）与 Pinned Host Memory 实现异步换入换出，无需额外启动外部存储进程。

```bash
export PYTHONHASHSEED=0

vllm serve <MODEL_PATH> \
  --tensor-parallel-size 8 \
  --host 0.0.0.0 \
  --port 8000 \
  --kv-transfer-config '{
    "kv_connector": "OffloadingConnector",
    "kv_role": "kv_both",
    "kv_connector_extra_config": {
      "block_size": 64,
      "cpu_bytes_to_use": 107374182400
    }
  }'
```

关键约束与参数说明：

| 参数 | 说明 | 注意事项 |
| :--- | :--- | :--- |
| `block_size` | 卸载块大小（Token 数） | **必须是 GPU KV block size（通常为 16）的整数倍**，增大至 `64` 可降低传输元数据开销 |
| `cpu_bytes_to_use` | 分配给 CPU Offload 的字节数 | 上例 `107374182400` 约为 `100 GiB`；请确保小于宿主机可用物理内存 |
| `kv_role` | 单机读写角色 | 单机自用必须设为 `"kv_both"` |

## 4. 阶段二：原生多层分级卸载（CPU DRAM → 本地 SSD / P2P RDMA）

当 CPU 内存不足以容纳海量冷上下文时，使用 `TieringOffloadingSpec` 挂载二级存储层（`secondary_tiers`）。

### 4.1 接入本地 NVMe SSD（`type: "fs"`）

```bash
export PYTHONHASHSEED=0
mkdir -p <LOCAL_NVME_MOUNT>/kv_cache

vllm serve <MODEL_PATH> \
  --tensor-parallel-size 8 \
  --host 0.0.0.0 \
  --port 8000 \
  --kv-transfer-config '{
    "kv_connector": "OffloadingConnector",
    "kv_role": "kv_both",
    "kv_connector_extra_config": {
      "spec_name": "TieringOffloadingSpec",
      "cpu_bytes_to_use": 10737418240,
      "block_size": 16,
      "eviction_policy": "lru",
      "secondary_tiers": [
        {
          "type": "fs",
          "root_dir": "<LOCAL_NVME_MOUNT>/kv_cache"
        }
      ]
    }
  }'
```

运行时，每个并行 Rank 会在 `root_dir` 下独立写入 `_r<rank>` 子目录，避免锁竞争。

### 4.2 接入跨节点 RDMA 内存池（`type: "p2p"`）

若集群具备 RDMA 网卡并已安装 NIXL，可将 `secondary_tiers` 中的 `"type"` 配置为 `"p2p"`，利用 NIXL 在多台机器的闲置 CPU DRAM 间通过 RDMA 直接读写冷 KV 块。

## 5. 阶段三：生产级 PD 分离 + 跨请求复用（MultiConnector）

在生产集群中，单独使用 `NixlConnector` 只能完成单次请求的 Prefill → Decode 传输，无法跨请求复用；单独使用 LMCache 则缺少极低延迟的 P→D 直传通道。通过 `MultiConnector` 将两者串联，可同时获得 **PD 物理隔离** 与 **跨请求 L1/L2 缓存复用**。

### 5.1 核心拓扑与端口规划

**严禁多个 vLLM 实例共享同一个 `lmcache server` 进程**，必须为每个 Prefill / Decode 实例部署独立配对的 `lmcache server`：

| 组件 | 节点角色 | 服务端口 | LMCache ZMQ / HTTP 端口 | NIXL Side Channel 端口 |
| :--- | :--- | :--- | :--- | :--- |
| Prefill vLLM + LMCache | `kv_producer` | `8100` | `6555` / `8090` | `5600` |
| Decode vLLM + LMCache | `kv_consumer` | `8200` | `6556` / `8091` | `5558` |
| `vllm-router` | 统一路由入口 | `8000` | 无 | 无 |

### 5.2 第一步：分别启动 Prefill 端与 Decode 端 LMCache Server

在 **Prefill 节点** 启动独立 LMCache Server：

```bash
lmcache server \
  --port 6555 \
  --http-port 8090 \
  --l1-size-gb 100 \
  --eviction-policy LRU \
  --chunk-size 256 \
  --instance-id producer
```

在 **Decode 节点** 启动独立 LMCache Server：

```bash
lmcache server \
  --port 6556 \
  --http-port 8091 \
  --l1-size-gb 100 \
  --eviction-policy LRU \
  --chunk-size 256 \
  --instance-id decoder
```

### 5.3 第二步：启动 Prefill 节点（vLLM + MultiConnector）

配置 `NixlConnector` 为 `kv_producer`，同时挂载 `LMCacheMPConnector`（`kv_role: "kv_both"`）。将 `kv_load_failure_policy` 显式设为 `"fail"`，避免底层传输失败时被静默吞掉并触发昂贵的重复计算：

```bash
export PYTHONHASHSEED=0
export VLLM_NIXL_SIDE_CHANNEL_PORT=5600

vllm serve <MODEL_PATH> \
  --tensor-parallel-size 8 \
  --host 0.0.0.0 \
  --port 8100 \
  --kv-transfer-config '{
    "kv_connector": "MultiConnector",
    "kv_role": "kv_both",
    "kv_connector_extra_config": {
      "connectors": [
        {
          "kv_connector": "NixlConnector",
          "kv_role": "kv_producer",
          "kv_connector_extra_config": {
            "kv_load_failure_policy": "fail"
          }
        },
        {
          "kv_connector": "LMCacheMPConnector",
          "kv_role": "kv_both",
          "kv_connector_extra_config": {
            "lmcache.mp.port": 6555
          }
        }
      ]
    }
  }'
```

### 5.4 第三步：启动 Decode 节点（vLLM + MultiConnector）

Decode 节点需确保 GPU KV Cache 空间足够容纳并发工作集（vLLM 的 NIXL P/D 路径对大量并发冷全量 Prompt 传输较为敏感）：

```bash
export PYTHONHASHSEED=0
export VLLM_NIXL_SIDE_CHANNEL_PORT=5558

vllm serve <MODEL_PATH> \
  --tensor-parallel-size 8 \
  --host 0.0.0.0 \
  --port 8200 \
  --gpu-memory-utilization 0.92 \
  --kv-transfer-config '{
    "kv_connector": "MultiConnector",
    "kv_role": "kv_both",
    "kv_connector_extra_config": {
      "connectors": [
        {
          "kv_connector": "NixlConnector",
          "kv_role": "kv_consumer",
          "kv_connector_extra_config": {
            "kv_load_failure_policy": "fail"
          }
        },
        {
          "kv_connector": "LMCacheMPConnector",
          "kv_role": "kv_both",
          "kv_connector_extra_config": {
            "lmcache.mp.port": 6556
          }
        }
      ]
    }
  }'
```

### 5.5 第四步：启动 vLLM Router（PD 分离入口）

```bash
vllm-router \
  --host 0.0.0.0 \
  --port 8000 \
  --vllm-pd-disaggregation \
  --prefill-urls http://<PREFILL_IP>:8100 \
  --decode-urls http://<DECODE_IP>:8200
```

在大规模 Kubernetes 集群中，也可将路由层升级为 **llm-d Inference Scheduler**，结合 vLLM 的 KV-Events 实时感知各节点缓存分布，实现更精准的 Prefix-Aware 路由。此外，若集群已统一使用 Mooncake Store，也可将 `NixlConnector` / `LMCacheMPConnector` 替换为 `MooncakeConnector`。

## 6. 上线验证与可观测性检查

上线后按以下 4 步逐一核对，确认卸载、PD 传输与跨请求复用全部生效：

### 6.1 检查 LMCache 存储对象计数

发送测试请求后，查询 Prefill / Decode 对应的 LMCache HTTP 状态接口：

```bash
curl -s http://<PREFILL_IP>:8090/status | jq '.storage_manager.l1_manager.total_object_count'
curl -s http://<DECODE_IP>:8091/status | jq '.storage_manager.l1_manager.total_object_count'
```

预期结果：请求执行后 `total_object_count` 应大于 `0` 并随新前缀写入持续增长。

### 6.2 核对日志与 Prometheus 指标清单

| 检查项 | 查看位置 / 指标名 | 正常预期 |
| :--- | :--- | :--- |
| NIXL P→D 传输成功数 | Decode 节点日志：`NixlConnector={'Num successful transfers': N, ...}` | `Num successful transfers` 随每次请求递增，无 failed 计数 |
| 外部前缀缓存命中率 | vLLM 日志：`"External prefix cache hit rate"` | 重复前缀请求出现明显命中率提升 |
| GPU 内前缀缓存命中 | Prometheus：`vllm:prefix_cache_hits_total` | 随热前缀命中持续递增 |
| 外部（CPU/LMCache/SSD）命中 | Prometheus：`vllm:external_prefix_cache_hits_total` | 从 Offload/LMCache 换回 KV 时该指标必须递增；若长期为 0 需排查哈希或补丁 |

## 7. 生产常见坑与排障速查表

| 故障现象 | 常见根因 | 排查与解决方案 |
| :--- | :--- | :--- |
| `MultiConnector` 下 LMCache 始终无写入且无报错 | vLLM 版本缺少 **`vllm-project/vllm#46865`** 修复 | 升级包含 `#46865` 修复的 vLLM 版本，并验证 `/status` 中的 `total_object_count` |
| 相同前缀跨节点命中率为 0% | 各节点未统一设置 `PYTHONHASHSEED=0`，导致 Python 进程间块哈希不一致 | 在所有 Prefill、Decode 及相关服务启动脚本中强制导出 `export PYTHONHASHSEED=0` |
| P→D 传输失败但请求耗时暴涨却无报错 | 未配置 `kv_load_failure_policy: "fail"`，Decode 节点静默回退到重新 Prefill | 在 `NixlConnector` 的 `kv_connector_extra_config` 中显式设置 `"kv_load_failure_policy": "fail"` |
| `OffloadingConnector` 启动报错（block size 不合法） | `block_size` 不是 GPU KV block size 的整数倍 | 将 `block_size` 设为 `16`、`32` 或 `64` 等 GPU block size 的整数倍 |
| 多实例共用一个 `lmcache server` 出现数据错乱或崩溃 | 违反单实例独占约束 | 为每个 vLLM 实例单独拉起独立端口与独立 `--instance-id` 的 `lmcache server` |
| 突发大量冷长上下文请求时 Decode 节点拥塞或超时 | NIXL P/D 路径对高并发冷全量 Prompt 传输敏感，且 Decode 显存工作集余量不足 | 提高 Decode 端 `--gpu-memory-utilization`（预留足够 KV 池），并在 Router 层做好并发限流与前缀亲和路由 |

## 8. 官方参考资料

- [vLLM KV Offloading 官方使用指南（CPU & TieringOffloadingSpec）](https://docs.vllm.ai/en/v0.25.1/features/kv_offloading_usage/)
- [vLLM Disaggregated Prefill 官方文档](https://docs.vllm.ai/en/latest/features/disagg_prefill/)
- [LMCache Disaggregated Prefill + MultiConnector 官方手册](https://docs.lmcache.ai/mp/disaggregated_prefill.html)
- [llm-d KV Offloader 架构文档](https://llm-d.ai/docs/0.8/architecture/advanced/kv-management/kv-offloader)
