# SGLang 生产级操作手册：KV 分层卸载（HiCache）、PD 分离与 1M 长上下文调优

本手册面向生产部署工程师，覆盖 SGLang 在 **HBM → CPU DRAM → L3 分布式/本地存储** 分层 KV 缓存（HiCache）、**Prefill-Decode（PD）分离集群**，以及 **1M 级超长上下文分块流水线并行（Chunked Pipeline Parallelism, CPP）** 的完整落地流程、验证方式与排障清单。

所有命令中的 `<MODEL_PATH>`、`<PREFILL_IP>`、`<DECODE_IP>`、`<LOCAL_NVME_DIR>` 均为需按实际环境替换的占位符。

## 1. 环境与硬件前置检查

在启动集群前，确认节点满足以下基线要求：

| 检查项 | 推荐基线 / 要求 | 检查命令 |
| :--- | :--- | :--- |
| SGLang 版本 | HiCache 与 PD 分离建议最新稳定版；**CPP（Chunked Pipeline Parallelism）要求 `>= v0.5.7`** | `python3 -c "import sglang; print(sglang.__version__)"` |
| 宿主机内存（L2） | 单卡建议预留 `30 GB` 以上可用 CPU DRAM 作为 HiCache L2（如 8 卡节点总计 `240 GB`） | `free -h` |
| RDMA / 网卡（多机 PD） | InfiniBand 或 RoCE v2，确认网卡处于 `ACTIVE` 状态且节点间互通 | `ibstat` 或 `rdma link show` |
| 本地 NVMe / 分布式存储（L3） | 挂载本地高速 NVMe 阵列，或已部署 Mooncake Store / DeepSeek 3FS（hf3fs）客户端 | `df -h <LOCAL_NVME_DIR>` |
| Router 依赖 | 安装 `sglang-router` 以支持 PD 分离路由与前缀亲和调度 | `python3 -m sglang_router.launch_router --help` |

## 2. 架构选型与分层实施路径

| 实施阶段 | 核心能力组合 | 适用场景 | 预期收益（官方实测参考） |
| :--- | :--- | :--- | :--- |
| 阶段一：单机三级分层卸载 | RadixAttention + HiCache（L1 HBM + L2 CPU DRAM + L3 存储后端） | 多轮对话、长 System Prompt、Agent 重复上下文复用 | 吞吐最高提升 **6×**，TTFT 最高降低 **80%** |
| 阶段二：多机 PD 分离集群 | `--disaggregation-mode prefill\|decode` + Mooncake / NIXL + `sglang_router` | 长输入 Prefill 阻塞在线 Decode、需独立扩缩容 P/D 算力 | Prefill 与 Decode 互不干扰，稳定控制 TBT / ITL |
| 阶段三：1M 超长上下文加速 | CPP（`--pp-size` + `--chunked-prefill-size` + `--enable-dynamic-chunking`） | 128K–1M 长文档/代码库推理，降低单次长 Prefill 尾延迟 | DeepSeek-V3.1 1M（H20）：TTFT 从约 **48.5s** 降至约 **15.5s**（**-67.9%**） |

## 3. 阶段一：单机 HiCache（HBM → CPU DRAM → L3）部署

SGLang HiCache 在底层采用 **GPU 辅助 I/O 内核**（相比 `cudaMemcpyAsync` 最高提速 **3×**），并在 L2/L3 侧解耦为 `page-first` 内存布局（对比 GPU 侧 `layer-first`，零拷贝吞吐最高提升 **2×**），同时支持 L2 → L1 的逐层流水线重叠加载。

### 3.1 启用 L1 HBM + L2 CPU DRAM 分层缓存

适用于先盘活单机 TB 级宿主机内存的场景：

```bash
python3 -m sglang.launch_server \
  --model-path <MODEL_PATH> \
  --tp 8 \
  --host 0.0.0.0 \
  --port 30000 \
  --enable-hierarchical-cache \
  --hicache-ratio 2.0 \
  --hicache-host-memory-fraction 0.8 \
  --hicache-write-policy write_through_selective
```

关键参数说明：

| 参数 | 说明与官方默认值 | 调优建议 |
| :--- | :--- | :--- |
| `--enable-hierarchical-cache` | 开启 HiCache 分层 KV 缓存 | 必选 |
| `--hicache-ratio` | L2 CPU 缓存与 L1 HBM 的容量比（cache 模式默认 `2.0`，buffer_only 模式默认 `1.2`，Decode 端回退备份默认 `0.2`） | 受 `--hicache-host-memory-fraction`（默认 `0.8`）上限约束 |
| `--hicache-size` | 每个 Rank 分配的固定 L2 内存（单位 GB），**设置后覆盖 `--hicache-ratio`** | 生产环境建议显式指定，例如 `--hicache-size 30`（8 卡 = `240 GB`）避免 OOM |
| `--hicache-write-policy` | L1 → L2/L3 写回策略：`write_through`、`write_through_selective`、`write_back` | 高复用负载选 `write_through`；混合冷热负载优先 `write_through_selective` 减少无效写放大；追求最低写开销选 `write_back` |

### 3.2 挂载 L3 存储后端（本地文件系统 / Mooncake / 3FS / NIXL）

通过 `--hicache-storage-backend` 接入第三层持久化或全局池化存储。支持后端包括：`mooncake`、`hf3fs`（DeepSeek 3FS）、`nixl`、`aibrix` 以及本地文件后端。

使用 Mooncake 作为全局 L3 存储池示例：

```bash
python3 -m sglang.launch_server \
  --model-path <MODEL_PATH> \
  --tp 8 \
  --host 0.0.0.0 \
  --port 30000 \
  --enable-hierarchical-cache \
  --hicache-size 30 \
  --hicache-write-policy write_through_selective \
  --hicache-storage-backend mooncake
```

使用 DeepSeek 3FS（`hf3fs`）或 `nixl` 作为 L3 后端时，只需将 `--hicache-storage-backend` 替换为 `hf3fs` 或 `nixl`，并按对应存储客户端要求配置好挂载目录与环境变量即可。

## 4. 阶段二：多机 PD 分离集群（Prefill / Decode + Router）

在 PD 分离架构中，Prefill 节点专注计算密集型的首字预填充，通过 RDMA（Mooncake Transfer Engine 或 NIXL）将 KV Cache 零拷贝直传给 Decode 节点；Decode 节点专注高 Batch 访存密集型生成。

### 4.1 重要前置约束

1. **TP 一致性约束**：使用 `--disaggregation-transfer-backend mooncake` 时，**Prefill 节点与 Decode 节点的 `--tp` 并行度必须保持一致**。
2. **功能互斥约束**：`--enable-response-store` 与 `--disaggregation-mode=prefill` 或 `decode` **不能同时启用**，否则服务会在启动阶段直接报错退出。
3. **传输后端回退策略**：若在持续高并发压测下遇到 Mooncake 传输异常，可直接将 `--disaggregation-transfer-backend` 切换为 `nixl` 作为生产回退方案。

### 4.2 启动 Prefill 节点

```bash
python3 -m sglang.launch_server \
  --model-path <MODEL_PATH> \
  --tp 8 \
  --host 0.0.0.0 \
  --port 30000 \
  --disaggregation-mode prefill \
  --disaggregation-transfer-backend mooncake \
  --enable-hierarchical-cache \
  --hicache-size 30 \
  --hicache-write-policy write_through_selective
```

如需切换为 NIXL 传输后端，将 `--disaggregation-transfer-backend mooncake` 替换为 `--disaggregation-transfer-backend nixl`。

### 4.3 启动 Decode 节点

Decode 节点可同时保留小比例的 HiCache（如默认 `0.2` 的回退备份比例）应对抢占换出，并与 Prefill 节点保持相同传输后端：

```bash
python3 -m sglang.launch_server \
  --model-path <MODEL_PATH> \
  --tp 8 \
  --host 0.0.0.0 \
  --port 30001 \
  --disaggregation-mode decode \
  --disaggregation-transfer-backend mooncake
```

### 4.4 启动 SGLang Router（PD 分离调度入口）

Router 负责接收客户端 OpenAI 兼容请求，协调 Prefill 与 Decode 节点配对并执行前缀亲和路由：

```bash
python3 -m sglang_router.launch_router \
  --host 0.0.0.0 \
  --port 8000 \
  --pd-disaggregation \
  --prefill http://<PREFILL_IP>:30000 \
  --decode http://<DECODE_IP>:30001
```

多组 P/D 节点扩展时，可重复传入多个 `--prefill` 与 `--decode` 地址。在 Kubernetes 生产环境中，可参考官方 RoleBasedGroup（RBG）+ Mooncake 编排清单（[RBG Mooncake PD Disaggregation YAML](https://github.com/sgl-project/rbg/blob/main/examples/mooncake/pd-disaggregated-with-mooncake.yaml)）实现声明式扩缩容与故障自愈。

## 5. 阶段三：1M 超长上下文调优（Chunked Pipeline Parallelism, CPP）

当单条请求上下文达到 256K–1M Token 时，单纯靠单机 TP 会遭遇漫长的 Prefill 尾延迟与显存瓶颈。SGLang `>= v0.5.7` 引入了 **Chunked Pipeline Parallelism（CPP）**，结合动态分块（Dynamic Chunking）将超长 Prefill 均匀切分到多级流水线中，大幅削减流水线气泡与 TTFT。

### 5.1 启动 CPP（PP4 × TP8 示例）

在跨 4 台 8 卡节点部署 DeepSeek-V3.1 1M 上下文时，需在各节点设置 `SGLANG_DYNAMIC_CHUNKING_SMOOTH_FACTOR` 并开启 `--pp-size`、`--chunked-prefill-size` 与 `--enable-dynamic-chunking`：

```bash
# 推荐平滑系数范围：0.6 ~ 0.85
export SGLANG_DYNAMIC_CHUNKING_SMOOTH_FACTOR=0.75

# Node 0（主节点）
python3 -m sglang.launch_server \
  --model-path <MODEL_PATH> \
  --tp 8 \
  --pp-size 4 \
  --nnodes 4 \
  --node-rank 0 \
  --dist-init-addr <MASTER_IP>:20000 \
  --chunked-prefill-size 8192 \
  --enable-dynamic-chunking \
  --host 0.0.0.0 \
  --port 30000
```

其余节点（`--node-rank 1`、`2`、`3`）使用完全相同的模型、并行度与环境变量参数启动即可。

### 5.2 CPP 关键调优参数

| 参数 / 环境变量 | 作用说明 | 建议取值 |
| :--- | :--- | :--- |
| `--pp-size` | 流水线并行级数 | 1M 上下文推荐 `2` 或 `4`（官方 H20 实测 PP4 TP8 相比 PP1 TP8 将 TTFT 从 ~48.5s 降至 ~15.5s） |
| `--chunked-prefill-size` | 单次 Prefill 分块 Token 上限 | 常用 `4096`–`16384`，显存紧张时下调以防止激活值 OOM |
| `--enable-dynamic-chunking` | 开启针对 Attention 二次复杂度的动态非均匀分块 | 128K+ 长上下文强烈建议开启 |
| `SGLANG_DYNAMIC_CHUNKING_SMOOTH_FACTOR` | 控制动态分块大小随上下文增长的平滑程度 | 官方推荐 **`0.6` – `0.85`** |

## 6. 上线验证与可观测性检查

### 6.1 端到端功能与缓存复用验证

连续发送两条共享长前缀（如相同 16K System Prompt）的请求，对比第二次请求的 TTFT 是否显著下降：

```bash
curl -s http://<ROUTER_IP>:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<MODEL_NAME>",
    "messages": [
      {"role": "system", "content": "<长系统提示词>"},
      {"role": "user", "content": "请总结上述文档的核心结论。"}
    ],
    "max_tokens": 128
  }'
```

### 6.2 关键日志与指标核对清单

| 检查维度 | 验证方式 | 正常预期 |
| :--- | :--- | :--- |
| 服务健康度 | `curl -f http://<ROUTER_IP>:8000/health` | 返回 `200 OK` |
| HiCache L2 内存分配 | 查看启动日志中的 HiCache 初始化行 | 显示已按 `--hicache-size` 或 `--hicache-ratio` 分配 Pinned Host Memory，无宿主机 OOM |
| 前缀缓存命中率 | 观察 SGLang Server 日志与 Prometheus `/metrics` | 重复前缀请求出现明显的 cache hit，二次请求 TTFT 断崖式下降 |
| PD 传输状态 | 观察 Prefill / Decode 节点日志 | 无 transfer timeout 或连接重置报错，Decode 正常接收 KV 并输出 Token |

## 7. 生产常见坑与排障速查表

| 故障现象 | 常见根因 | 排查与解决方案 |
| :--- | :--- | :--- |
| 启动直接报错退出（涉及 response store） | 同时启用了 `--enable-response-store` 与 `--disaggregation-mode=prefill\|decode` | 移除 `--enable-response-store` 参数 |
| PD 分离下 Mooncake 报传输错误或握手失败 | Prefill 与 Decode 节点 `--tp` 不一致，或高并发持续负载下 Mooncake 传输层异常 | 首先确认两端 `--tp` 完全一致且 RDMA 链路健康；若持续高负载复现，将 `--disaggregation-transfer-backend` 切换为 `nixl` |
| 宿主机触发 Linux OOM Killer | `--hicache-ratio` 过高且未限制绝对容量，叠加模型加载峰值内存打爆 Host RAM | 改用 `--hicache-size <GB>` 显式锁死单 Rank 上限，并保持 `--hicache-host-memory-fraction <= 0.8` |
| 1M 长上下文 Prefill 仍出现明显气泡或 TTFT 偏高 | 未开启 `--enable-dynamic-chunking` 或 SGLang 版本低于 `v0.5.7` | 升级至 `>= v0.5.7`，启用 `--enable-dynamic-chunking` 并调整 `SGLANG_DYNAMIC_CHUNKING_SMOOTH_FACTOR` 至 `0.6`–`0.85` |
| HiCache 开启后吞吐不升反降 | 负载几乎无重复前缀，且使用了 `write_through` 导致 PCIe 写带宽被无效占满 | 切换为 `--hicache-write-policy write_through_selective` 或 `write_back` |

## 8. 官方参考资料

- [SGLang HiCache 官方发布博客](https://www.lmsys.org/blog/2025-09-10-sglang-hicache/)
- [SGLang HiCache 架构设计与最佳实践文档](https://github.com/sgl-project/sglang/blob/main/docs/docs/advanced_features/hicache_best_practices.mdx)
- [SGLang Server 启动参数全量参考](https://sgl-project.github.io/advanced_features/server_arguments.html)
- [SGLang Chunked Pipeline Parallelism（CPP）1M 长上下文技术博客](https://www.lmsys.org/blog/2026-01-15-chunked-pipeline/)
- [SGLang + RBG + Mooncake 云原生 PD 分离部署指南](https://www.alibabacloud.com/blog/building-a-production-grade-cloud-native-large-model-inference-platform-with-sglang-rbg-%2B-mooncake_602933)
