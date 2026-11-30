# 作品集证据索引

本页只负责跨仓导航。原始数据、复现命令和限制由产生证据的技术仓维护，
不在 meta 仓复制第二份结果。

新正式结果包的最小 provenance、artifact hash、状态晋级和失效规则见
[`evidence-artifact-lifecycle.md`](evidence-artifact-lifecycle.md)；
机器可读约束见 [`evidence-manifest.schema.json`](evidence-manifest.schema.json)。

作品集的跨仓审计、项目分层与后续 P0/P1/P2 开发验收见
[`portfolio-audit-and-development-roadmap.md`](portfolio-audit-and-development-roadmap.md)。
将证据安全地转化为简历声明、现场演示和逐仓面试答辩的门槛见
[`portfolio-graduation-and-interview-proof.md`](portfolio-graduation-and-interview-proof.md)。

## 证据层级

1. **真实实验结果**：绑定 commit、模型/输入、硬件与软件环境，保留原始输出和汇总。
2. **真实硬件正确性**：在记录的 GPU 环境上通过差分、属性或端到端测试，
   但不自动构成性能结论。
3. **CPU/CI 回归**：证明接口、调度、参考模型或文档未回退，不替代 CUDA 运行时验证。
4. **脚手架或报告模板**：只表示实验已可准备；在产生绑定环境的结果前，不得称为已完成实验。

## 已失效 / 不可引用证据

| 包 | 状态 | 原因 | 审计 |
|---|---|---|---|
| paged-serving `2026-11-06-7b-serving` | **invalid / unverified** | c1 TPOT 2.62 ms/token 与 tiny-llm 同模型 7B bench 11.26 ms/token 矛盾，且与 0.5B 正式包 2.63 ms/token 几乎重合；缺 provenance/server log/模型与 tokenizer hash；8 请求、0 预热、单轮 | [AUDIT.md](https://github.com/holtwood-systems/paged-serving/blob/master/tests/evidence/2026-11-06-7b-serving/AUDIT.md) |
| 2026-11 私有 2×4090 实验线 | **未公开** | 无公开可复现 artifact；不作为公开作品集或“分布式经验”声明 | — |

这两项都不进入简历、README 亮点、跨引擎比较或“已完成实验”列表。
私有实验线保留在个人执行仓；只有稳定硬件、公开结果包和限制说明齐全后才重新入册。

## 当前可导航证据

| 仓库 | 可审计入口 | 能证明什么 | 不能证明什么 |
|------|--------------|--------------|----------------|
| [tiny-llm](https://github.com/holtwood-systems/tiny-llm) | [CUDA Graphs A/B 报告](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-08-23-cuda-graphs-ab.md) · [summary JSON](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/data/2026-08-23-cuda-graphs-ab.summary.json) · [raw JSONL](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/data/2026-08-23-cuda-graphs-ab.raw.jsonl) | 报告所述硬件、模型、shape 和 decode 设置下的配对 A/B | 其他 GPU、模型、长上下文或生产 Serving 性能 |
| tiny-llm paged attention | [9/14 三路 DPA](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-09-14-rtx5070ti-dpa.md) · [9/15 split-KV](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-09-15-rtx5070ti-splitkv.md) · [raw 重算工具](https://github.com/holtwood-systems/tiny-llm/blob/b9cbdf922dcfaf0dfc8c704bd285b4b04e757f51/scripts/summarize_dpa.py) | RTX 5070 Ti、固定 GQA 与 shape 的 kernel 取址/分片比较；含正确性、原始计时、回退和未收敛记录 | TPOT/TTFT/Serving 收益、通用最优 split |
| tiny-llm GPU correctness | [252/252 非 skip 门禁报告](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-10-26-gpu-gate.md) · [脱敏原始日志](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/data/2026-10-26-gpu-gate.log) | RTX 3060 Laptop 上两种真实 GGUF 模型与不同 GQA 几何的本地正确性回归；commit、模型 hash 和零 skip 可审计 | 远端持续 GPU CI、Sanitizer、跨架构兼容性或性能结论 |
| tiny-llm KV OOM test | [RTX 4090 口径修复](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-11-29-rtx4090-kv-oom-accounting.md) | KV pool OOM/析构泄漏断言改用进程内 live-bytes；串行与并行 ctest 均 277/277 | 通用 CUDA 显存 profiler、append_pos 或其他 DeviceBuffer 泄漏覆盖 |
| tiny-llm batch attention | [RTX 4090 batch split-KV 报告](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-11-29-rtx4090-batch-attention.md) | 连续布局 B=8 batch decode 中 batched direct split-KV attention 的逐位等价、sanitizer 0 报告、孤立 graph 链与合成大几何 FFI batch graph A/B（4.107294→3.097828 ms/step，1.326×） | 非连续布局收益、真实 GGUF 端到端 TPOT/TTFT、生产 Serving 收益 |
| tiny-llm real-model FFI batch | [RTX 4090 真实 Qwen FFI matrix](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-11-29-rtx4090-realmodel-ffi-batch.md) · [graph 固化修复笔记](https://github.com/holtwood-systems/tiny-llm/blob/master/.agents/notes/implemented/bug-fix/2026-11-29-ffi-graph-stale-dispatch.md) | 官方 Qwen2.5-0.5B-Instruct Q4_K_M（SHA256 校验）下 B=8 FFI decode matrix：默认 batch graph 3.459825 ms/step、row graph 13.110602 ms/step、batch/row 3.789×；修复后 row graph/eager checksum 一致；FfiPagedDispatchTest 13/13、ctest 282/282、真实门控 11/11、memcheck/racecheck 为 0 | serving 吞吐/SLO、调度器收益、完整 logits 跨数值路径 bitwise 一致、其他 batch/shape/模型/GPU |
| tiny-llm CUPTI kernel 归因与 argmax 修复 | [RTX 4090 CUPTI 归因报告](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-11-29-rtx4090-cupti-kernel-attribution.md) · [argmax 笔记](https://github.com/holtwood-systems/tiny-llm/blob/master/.agents/notes/implemented/feature/2026-11-29-greedy-argmax-parallel-reduction.md) | CUPTI Activity 绕过 ERR_NVGPUCTRPERM 的 kernel 级归因方法（graph 内时间戳为零的边界已记录）；oproj/down 未融合 small-M 占 B=8 kernel 时间 34% 且近线性扩展、LM head 869GB/s 近带宽地板、elementwise 380us 固定成本；argmax 两趟归约 135.9→8.0us/step（17×），交替 A/B 墙钟 B=8 −3.5%、B=1 −7.9%，ctest 281/282 | graph 内 kernel 实际时长的精确分布（eager 口径为上界）；serving 端 argmax 收益未重测；oproj/down 融合与 elementwise 合并尚未实现 |
| tiny-llm decode profiler | [ncu 归因报告](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-10-26-ncu-decode-profile.md) · [汇总 CSV](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/data/2026-10-26-ncu-decode-kernels.csv) | 固定模型无 Graph decode 窗口的逐 kernel 耗时与 SpeedOfLight 归因；区分量化 matmul、带宽受限 LM head 和其他 kernel | 未采样的完整 timeline、launch gap、精确 TPOT 分解或其他模型/GPU；CSV 汇总不是可打开的 `.ncu-rep` |
| [paged-serving](https://github.com/holtwood-systems/paged-serving) | [P1 历史基线](https://github.com/holtwood-systems/paged-serving/tree/master/benchmarks/serving/results/2026-09-04-RTX3060Laptop-paged-serving) · [P2 流式矩阵](https://github.com/holtwood-systems/paged-serving/tree/master/benchmarks/serving/results/2026-09-04-RTX3060Laptop-paged-serving-p2-streaming) · [批量末端后处理 canary](https://github.com/holtwood-systems/paged-serving/tree/master/benchmarks/serving/results/2026-09-05-RTX3060Laptop-paged-serving-p2-batch-postprocess-canary) · [当前正式矩阵](https://github.com/holtwood-systems/paged-serving/tree/master/benchmarks/serving/results/2026-09-07-RTX3060Laptop-paged-serving-p2-batch-postprocess-streaming) · [评测入口](https://github.com/holtwood-systems/paged-serving/tree/master/benchmarks/serving) | 绑定 RTX 3060 Laptop、模型 SHA-256、双仓 commit、原始请求与报告的真实 CUDA closed-loop/Poisson 观察；当前 21-run 矩阵验证当前提交上的首文本 TTFT、Poisson seed、成功率与 429 边界 | 跨 GPU/模型/引擎的通用容量或生产 SLO；当前 c2/c8 与三档 Poisson 仍有未收敛 TTFT p95，且没有配对基线，不能形成批量末端后处理的速度比值；canary 为 `n=1`、无预热，不能作性能结论 |
| paged-serving real backend | [2026-10-26 真实 tiny-llm 后端日志](https://github.com/holtwood-systems/paged-serving/blob/master/tests/evidence/2026-10-26-real-backend.log) | 当前双仓提交与固定模型下，strategy 1 KV 的真实后端测试 8/8 通过、0 ignored | 持续 GPU CI、真实网络故障注入、稳定 SLO 或性能收益 |
| paged-serving 故障注入 | [2026-11-06 证据包](https://github.com/holtwood-systems/paged-serving/blob/master/tests/evidence/2026-11-06-fault-injection/README.md) | 真实后端客户端侧故障 4/4：mid-SSE RST、慢消费者溢出（RSS 有界）、64 并发洪峰 200×8+429×56、两时点断连；首跑抓出准入契约缺陷并修复（batch 超限 500 → 准入 429） | 真实网络抖动/丢包；慢消费者背压梯度；Retry-After 语义 |
| [cuflash](https://github.com/holtwood-systems/cuflash) | [RTX 4090 快照（含 GBench JSON）](https://github.com/holtwood-systems/cuflash/blob/master/docs/performance/results/2026-11-06-rtx4090/report.md) · [泄漏测试口径修复](https://github.com/holtwood-systems/cuflash/blob/master/docs/performance/results/2026-11-29-rtx4090-mempool-leak-test/report.md) · [compute_D warp-row](https://github.com/holtwood-systems/cuflash/blob/master/docs/performance/results/2026-11-29-rtx4090-compute-d-warp/report.md) · [WMMA hd128 tile 负证据](https://github.com/holtwood-systems/cuflash/blob/master/docs/performance/results/2026-11-29-rtx4090-wmma-hd128-tile-audit/report.md) · [benchmark 口径](https://github.com/holtwood-systems/cuflash/blob/master/docs/performance/benchmarks.md) | sm_89-only cubin、52 项 GBench 原始数据、RTX 4090 串行/并行 ctest 71/71；compute_D 隔离 kernel 2.34×–3.11×；hd128 large tile 因 shape/causal 收益不一致被否决 | 通用加速比或生产库等价性；无 profiler 产物；compute_D 收益不能外推端到端 backward |
| [trifuse](https://github.com/holtwood-systems/trifuse) | [RTX 4090 复测快照（含原始 JSON）](https://github.com/holtwood-systems/trifuse/blob/master/docs/performance/results/2026-11-29-rtx4090/report.md) | rmsnorm_rope 18/18、gated_mlp 8/8 正确与逐 shape 原始报告；pytest 133/133；`torch.mm` bf16 后端 oracle 不稳定的逐元素诊断；gated_mlp 默认 tile A/B 132.2 TFLOPS；rmsnorm_rope pair 展平 A/B 914.8 GB/s 逻辑带宽；SGEMM fp16 默认 BLOCK_K 审计 143.5 TFLOPS；FlashAttention tile 调优负证据与 SDPA 边界 | 跨 GPU 最优 tile；autotuner 未启用；benchmark 为单次/少轮运行，不构成跨硬件性能声明 |
| [cuda-foundations](https://github.com/holtwood-systems/cuda-foundations) | [RTX 3060 实测页](https://github.com/holtwood-systems/cuda-foundations/blob/master/docs/en/benchmarks/rtx3060-laptop-2026-08-17.md) · [RTX 4090 实测页（含原始 JSON）](https://github.com/holtwood-systems/cuda-foundations/blob/master/docs/en/benchmarks/rtx4090-2026-11-06.md) | 教学 kernel 的本机优化阶梯（GEMM 5371→6983 GFLOPS）与 cuBLAS 差距；Softmax/RoPE/Conv 原始数据 | 生产算子库或推理系统性能；Python bindings 默认构建在本机不可用 |
| [kvtier](https://github.com/holtwood-systems/kvtier)（active） | [单卡 L2 回载基线](https://github.com/holtwood-systems/kvtier/blob/main/bench/repro-31600/evidence/2026-10-26-wsl2-l2-baseline/README.md) · [结果 JSON](https://github.com/holtwood-systems/kvtier/blob/main/bench/repro-31600/evidence/2026-10-26-wsl2-l2-baseline/results.json) · [本地补丁](https://github.com/holtwood-systems/kvtier/blob/main/bench/repro-31600/evidence/2026-10-26-wsl2-l2-baseline/sglang-43375-local.patch) · [指针诊断](https://github.com/holtwood-systems/kvtier/blob/main/bench/repro-31600/evidence/2026-10-26-wsl2-l2-baseline/wsl2-host-pointer-diagnostic.out) | WSL2/RTX 3060 Laptop、Qwen2.5-0.5B 上 6 轮 host 命中与回载的逐请求证据及配对 TTFT；保留失败包、固定上游 commit 和补丁 hash | #31600 完整复现、自研 HiCache engine、跨模型/GPU 性能、多卡/L3/EAGLE、decode 吞吐或默认 CUDA Graph 配置 |
| kvtier 原生 Linux | [L2 回载基线 README](https://github.com/holtwood-systems/kvtier/blob/main/bench/repro-31600/evidence/2026-11-05-linux-rtx4090-l2-baseline/README.md) · [结果 JSON](https://github.com/holtwood-systems/kvtier/blob/main/bench/repro-31600/evidence/2026-11-05-linux-rtx4090-l2-baseline/results-20261105T144330Z.json) · [server 日志](https://github.com/holtwood-systems/kvtier/blob/main/bench/repro-31600/evidence/2026-11-05-linux-rtx4090-l2-baseline/server-startup.log) | 原生 Linux/RTX 4090 上 8 轮 host 命中 4223/4224、配对 R/P 中位 0.375；**kernel IO 后端无需 PR #43375 补丁**，证实 WSL2 指针问题为平台特有；toolchain 偏离（torch 2.11+cu128、源码 sgl-kernel sm_89 裁剪）逐条记录 | 同上，另加：不代表官方 wheel/pinned torch 下可复现，不代表其他 IO 后端或多卡 |
| tiny-llm RTX 4090 | [sm_89 结果报告](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-11-05-rtx4090.md) · [组合小 kernel 链](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-11-29-rtx4090-composite-small-kernels.md) · [DPA sweep](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-11-29-rtx4090-dpa.md) · [small-M preload 负证据](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-11-29-rtx4090-smallm-preload-audit.md) · [共享输入 small-M 融合](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-11-29-rtx4090-fused-shared-input-smallm.md) · [arch 修复笔记](https://github.com/holtwood-systems/tiny-llm/blob/master/.agents/notes/implemented/bug-fix/2026-11-05-cuda-arch-default-never-applies.md) | sm_89 门禁 282/282；add+RMSNorm、Q/K/V bias、paged K/V scatter/gather 融合的 fused/separate 等价与 CUDA Graph 孤立链证据；组合链 1.829×；direct+splitkv8 默认翻转相对 legacy kernel-only 全 shape 更快；targeted sanitizer racecheck 0 hazards、memcheck 0 errors；batch scatter B=8 孤立链 7.357×；small-M preload 的热 cache 孤立 kernel 收益在冷权重组合链/合成 FFI 中消失，因此被否决；共享输入 Q/K/V 与 gate/up small-M 融合则通过 bitwise 测试，并在冷权重组合链/合成 FFI 分别达 1.213×/1.143×；FP16 LM head small-M 行融合 kernel-only 最高 8.679×且 memcheck/racecheck 为 0；vocab=32768 合成 FFI batch graph median 约 1.012×–1.019×但单轮重叠，仅作为弱正向边界证据；targeted sanitizer memcheck 0 errors、racecheck 0 hazards | 与 3060/5070 Ti 数字不构成优化前后对比；ncu 完整 profile 缺位；非持续 GPU CI；小 kernel、DPA 与 small-M 审计均不是端到端 TPOT/TTFT |
| tiny-llm sanitizer/竞态 | [sanitizer 证据（含修复前后日志）](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/data/2026-11-06-sanitizer/README.md) · [竞态修复笔记](https://github.com/holtwood-systems/tiny-llm/blob/master/.agents/notes/implemented/bug-fix/2026-11-06-racecheck-splitkv-hazards.md) | racecheck 定位 block-reduce 缺收尾屏障的真实竞态（SASS 证据），修复后 0 hazards / 0 errors、门禁 252/252、TPOT +0.1%；附 arch 缓存二次陷阱加固 | 仅 7 个 kernel 密集套件；未覆盖全部 252 用例的 sanitizer；竞态在修复前对生产流量的实际影响未量化 |
| paged-serving RTX 4090 | [干扰包](https://github.com/holtwood-systems/paged-serving/tree/master/benchmarks/serving/results/2026-11-05-NVIDIA-GeForce-RTX-4090) · [独占复测包](https://github.com/holtwood-systems/paged-serving/tree/master/benchmarks/serving/results/2026-11-05-RTX4090-exclusive-gpu) | 真实 tiny-llm 后端 closed-loop：首包记录外部干扰下 c1/c4/c8 未收敛；独占包四档全收敛、~300 tok/s 饱和 | 跨 GPU/引擎容量结论；干扰包与独占包不可合并为单一数值 |
| paged-serving batch decode serving A/B | [RTX 4090 当前 HEAD 四臂报告](https://github.com/holtwood-systems/paged-serving/blob/master/benchmarks/serving/results/2026-11-29-RTX4090-current-dev13/report.md) | tiny-llm `cb92453` + 修正后测量契约（四臂显式 env、env -i 受控启动、逐臂 valid provenance）的 closed-loop c1/2/4/8 × work × 3 重复：graph-batch/graph-scalar 吞吐 c2 +40.2%、c4 +63.5%、c8 +88.3%，c1 持平（0.996×）；eager 域对照显示 c8 批量收益已覆盖 CUDA graph launch 收益；48/48 run 100% 成功零 429 | 生产 SLO、Poisson 到达、其他模型/GPU/数据集、max_seqs>8、更长上下文；与 RTX 5070 Ti 旧结果仅机制对照（非跨 GPU 排名）；FFI 3.789× 不能直接换算 serving 收益 |
| tiny-llm argmax 修复 serving 端到端验证 | [RTX 4090 argmax 修复后复测报告](https://github.com/holtwood-systems/paged-serving/blob/master/benchmarks/serving/results/2026-11-29-RTX4090-argmax-fix-dev13/report.md) | tiny-llm `79aad62`（两趟并行归约）closed-loop graph 两臂复测：c8 graph-batch TPOT p50 −3.5%、c1 −6.5%，与 FFI 交替 A/B 预测（−3.5%/−7.9%）吻合；batch/scalar 吞吐比 c8 1.93×；24/24 run 100% 成功 | 同前包边界；跨包对照相隔 2 小时未交错，混淆风险由 FFI 交替 A/B 独立证实缓解 |
| tiny-llm permuted vec4 GEMM 全证据链 | [oproj/down 轮报告](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-11-30-rtx4090-smallm-permuted-vec4.md) · [全量推广轮报告](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-11-30-rtx4090-w8a16-permuted-rollup.md) · [微基准归因数据](https://github.com/holtwood-systems/tiny-llm/tree/master/docs/performance/results/data/2026-11-30-smallm-oproj-down-decomp) · [serving 闭环复测报告](https://github.com/holtwood-systems/paged-serving/blob/master/benchmarks/serving/results/2026-11-30-RTX4090-permuted-dev13/report.md) | 微基准瓶颈归因（内存并行度受限非带宽受限；v4 手工展开/v7 列阻塞负证据归档）→ 列内置换布局+向量化解码 bitwise 保持（ctest 285/285、kernel 级 memcmp 逐位、微基准 bad_bits=0）→ FFI 交替 A/B 两轮叠加 step time B1 约 −22.5%、B4 −24%、B8 −8.3% → serving 闭环确认：graph-batch 吞吐 c1 +18.3%、c4 +16.1%、c8 +4.9%，TPOT p50 c1 −20.9%、c4 −26.7%、c8 −10.6%，幅度与 FFI 预测一致；scalar 臂全并发 +14~17%；48/48 run 100% 成功零错误 | serving 闭环外的其他模型/GPU/数据集/并发矩阵；生产 SLO 与 Poisson 到达；c8 缩窄收益的瓶颈转移（attention/ALU 残部）尚未进一步压缩；elementwise 融合与 GQA-packed attention 经取证否决（负证据归档于 tiny-llm rejected 笔记） |

### 整改分支的控制面回归

[第二批 `paged-serving@59d90c8`](https://github.com/holtwood-systems/paged-serving/commit/59d90c84aa0ea849322c18d3c741f8f9eef34dc9)
复用 PR #23 的取消实现，加入有界文本 mailbox、独立终态和无转发任务的多候选合并。
Rust 1.88 本地通过 255 个默认测试与 17 个 doc tests；24 个服务内联测试和 45 个
HTTP/SSE 测试重复 10 轮通过。[实现与测试边界](https://github.com/holtwood-systems/paged-serving/blob/59d90c84aa0ea849322c18d3c741f8f9eef34dc9/.agents/notes/implemented/feature/2026-10-04-bounded-events-and-cancellation.md)
覆盖无文本取消、慢消费者、成功排空、末步投递失败和资源回基线。这是 CPU 控制面证据，
不是新的 CUDA/Serving 性能包；该批已随 PR #24 合入默认分支，真实网络压力仍待补。

[第三批 `paged-serving@3039093`](https://github.com/holtwood-systems/paged-serving/commit/3039093ddc2fb6ddcab9508e4024bc84a61816c7)
实现类型化取消和按候选的独立计数，JSON/准入/后端/SSE 错误按 HTTP 请求去重，
包括未读取 body 的后端失败；慢消费者溢出属于失败，末步溢出不改引擎已成功的事实。
Rust 1.88 本地通过 260 个默认测试与 17 个 doc tests，25 个服务内联与 48 个
HTTP/SSE 测试重复 10 轮通过。[指标单位与兼容性](https://github.com/holtwood-systems/paged-serving/blob/3039093ddc2fb6ddcab9508e4024bc84a61816c7/.agents/notes/implemented/bug-fix/2026-10-04-typed-cancellation-and-metrics.md)
明确 Rust source-breaking change，以及取消保持 500 信封但不计 HTTP errors。
该提交的 [CI](https://github.com/holtwood-systems/paged-serving/actions/runs/37170403585)
在 2026-10-04 完成，Rust 1.88 MSRV 与 stable 检查均通过。
新增用例验证 CPU 控制面，不新增 TCP 故障注入、CUDA 回收或性能数据；完整测试中的
既有 loadgen TCP/SSE 回归仍通过，不能据此称新取消/背压实现已完成真实网络压力验收。

[第四批 `paged-serving@69dafbe`](https://github.com/holtwood-systems/paged-serving/commit/69dafbe9e4f726fa8f5b472666e4679945b516b3)
补齐真实 loadgen 二进制到 JSONL/summary 落盘的 CLI 回归，修复预热推进测量 RNG 和
测量输入顺序的问题。Poisson 使用绝对 deadline；原始请求分别记录计划时间与客户端
dispatch，目标到达率不等于服务端实际到达率。
[执行口径与验证](https://github.com/holtwood-systems/paged-serving/blob/69dafbe9e4f726fa8f5b472666e4679945b516b3/.agents/notes/implemented/testing/2026-10-04-loadgen-cli-reproducibility.md)
包含 264 个默认测试与 17 个 doc tests 本地通过，4 个 CLI 用例重复 10 轮，60 个子进程
通过。50% token coverage 的 tok/s 保持 null；100% coverage 按 measurement wall
计算。历史结果没有补写新字段，21-run 正式包结构校验仍通过；不作为新的 GPU 性能结论。
该提交的 [CI](https://github.com/holtwood-systems/paged-serving/actions/runs/37172586197)
在 2026-10-04 完成，Rust 1.88 MSRV 与 stable 检查均通过，head 对应 `69dafbe`。

[第五批 `paged-serving@a7fef1e`](https://github.com/holtwood-systems/paged-serving/commit/a7fef1e523132fe5e52bf22141afdc97db53b682)
联合重算原始请求、summary 与 metadata；绘图拒绝不兼容系列，也不只平均有可信
token 吞吐的部分重复。36 个标准库测试通过，5 个存量包的 66 个 run 只读重验通过；
三个正式包满足正式门槛，两个 canary 保持基础校验。
[校验规则与限制](https://github.com/holtwood-systems/paged-serving/blob/a7fef1e523132fe5e52bf22141afdc97db53b682/.agents/notes/implemented/testing/2026-10-04-serving-result-semantics.md)
区分数据矛盾和 `non_converged`；9/7 的 c2/c8、三档 Poisson 未收敛与 83 个 429
完整保留，核心 CSV 均值与历史记录一致。新增图表只写临时目录，历史 raw/报告/图未改。
这是数据内部一致性与引用门禁，不是新的性能实验，不证明真实 CUDA 取消回收或生产 SLO。
该提交的 [CI](https://github.com/holtwood-systems/paged-serving/actions/runs/37187094976)
在 2026-10-04 完成，`serving-evidence`、Rust 1.88 MSRV 和 stable 检查均通过。

## 旗舰系统当前缺口

`tiny-llm + paged-serving` 已有跨语言正确性链路及多份真实 CUDA serving 结果包；
但下列缺口关闭前，仍不宣称通用容量、跨引擎排名或生产成熟度：

- 当前 2026-09-07 矩阵中，closed c1/c4 通过 TTFT p95 与吞吐的 10% 重复波动检查，
  c2/c8 与三档 Poisson 的 TTFT p95 仍未通过；Poisson 0.64 / 1.28 req/s 还分别出现
  9 / 74 个 HTTP 429；
- 发压机与服务同机，未采集 GPU 时钟/功耗，且没有独立网络发压机；
- 尚无 llama-server/vLLM 的同模型、同上下文、同工作负载对照；
- direct/split-KV 的已有结果是 kernel 级；默认 legacy、split 关闭，不能据此宣称
  Serving 或整个模型加速；
- 取消/有界队列/指标与结果门禁通过独立代理审阅后，已由
  [PR #24](https://github.com/holtwood-systems/paged-serving/pull/24) 合入默认分支
  （2026-10-05 北京时间，merge `e60a315`）。真实 CPU TCP 回归与文本 EOF/终态竞态
  修复已有证据；原生 GPU 登记/显存回收和网络负载调优仍需验证。较早的
  [PR #23](https://github.com/holtwood-systems/paged-serving/pull/23) 已于 2026-10-25
  以 superseded 关闭，master 实现为准；
- 当前 tiny-llm FFI 的 Transformer layer forward 仍逐序列执行；正常 greedy 的末端已改为
  GPU batch final RMSNorm / LM head / argmax 与一次 batch token 回传，但 logprobs 仍走主机
  logits 路径，不能把调度 batch 当作 fused compute batch；当前矩阵没有配对基线，不能将
  任何差异归因于这项末端后处理；
- KV 利用率采样、prefix cache、抢占、chunked prefill 与 token 级 ITL 仍未实现。

## 引用规则

- 履历和面试只引用技术仓中已归档的结果，并保留硬件和 workload 限定。
- 正确性测试数不替代性能证据；单 kernel benchmark 不替代端到端 Serving 结果。
- 无法回溯到原始结果的历史数字不进入履历、首页或新的性能声明。
