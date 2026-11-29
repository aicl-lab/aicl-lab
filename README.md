# Holtwood Systems · AI Infra 系统作品集

> 从可验证的 CUDA/Triton kernel 到真实权重推理与 serving 控制面。
> 每个性能结论都应绑定代码、环境、原始结果和适用边界。本仓是组织的
> landing 页、状态注册表、学习路径、跨仓契约和历史档案。

本仓是**组织视图**：只覆盖 `holtwood-systems` 及其证据链。跨账号的仓库归属、
晋升与归档判据以 [holtwood/repo-registry](https://github.com/holtwood/repo-registry) 的
`ARCHITECTURE.md` 为准；两者冲突时以 repo-registry 为准。

## 技术叙事

我的成长线是 **GPU kernel → LLM 推理优化 → 分布式系统**：先用 Triton/CUDA 手写
FlashAttention、softmax 和 Transformer 组件，全部与参考实现对到 1e-6 量级；再用
C++/CUDA 把 GGUF 权重一路写到 token 生成的推理引擎，配上 Rust serving 控制面。
另外在私有 interview lab 中做过 2×RTX 4090 的 DDP/KV/投机解码练习；这些结果尚未
形成公开可复现 artifact，因此本页不引用其数字。公开作品集只列能点进原始结果的证据，
包括故意保留的失败用例——先诚实，再优化。

## 项目卡片

| 项目 | 一句话定位 | 核心数字 |
|------|------------|----------|
| [tiny-llm](../tiny-llm) | CUDA 原生 C++ 推理引擎：GGUF → W8A16 → decode，显式/分页 KV | CUDA Graphs TPOT **-37.2%**、RTX 4090 基线 2.267 ms/token（441 tok/s）、RTX 4090 门禁 280/280、compute-sanitizer 关键路径全绿 |
| [paged-serving](../paged-serving) | Rust serving 控制面：Paged KV + continuous batching + HTTP/SSE | 3 并发 e2e 与 llama.cpp greedy 对齐、cargo 301 passed / 1 ignored（11-08）、4090 closed-loop c1–c8 收敛 ~300 tok/s |
| [cuflash](../cuflash) | CUDA C++ FlashAttention 前后向（WMMA、FlashDecoding） | FP32/FP16/BF16、causal 边界块跳过、RTX 4090 串行/并行 ctest 71/71（1 skip）、compute_D kernel-only 2.34×–3.11× |
| [trifuse](../trifuse) | Triton 融合算子 + `torch.library` 集成 | RTX 4090 复测：rmsnorm_rope 914.8 GB/s（逻辑带宽）、gated_mlp 132.2 TFLOPS、pytest 133/133（bf16 oracle 已修正） |
| [cuda-foundations](../cuda-foundations) | CUDA 工程学习阶梯：SGEMM → 推理组件 | 261/261 测试 |
| [cpp-high-performance-guide](../cpp-high-performance-guide) | C++20 性能工程教学：内存/SIMD/并发/NUMA/GEMM | CI 119/119 |
| [kvtier](../kvtier) | SGLang HiCache KV tiering 上游研究 | 单卡 L2 回载：配对 R/P TTFT 比中位 0.215（3060）/ 0.375（4090） |

> 表中测试数/性能数字来自各仓最近一次归档快照，硬件、套件和日期不同；
> 以链接报告为准，不把不同硬件的数字相加或横向排名。

## 私有实验线（不作为公开证据）

2026-11 的 2×RTX 4090 实验（DDP/NCCL、KV 显存、投机解码等）在私有
interview lab 中进行，原始记录保留在私有执行仓；尚未形成公开、可复现的
artifact 链接。按本仓证据规则，本页不列这些数字，也不把它们写成分布式
经验；待有稳定硬件、公开结果包和限制说明后再入册。

同一条边界适用于 2026-11 迁入本组织的 Ascend 910B2 实验线（私有仓，名称不在公开文档列举）：
KV 账本、goodput/SLO、调度消融等 50+ 实验记录留在私有仓，本页不引用其数字；
公开可复现的 Ascend 材料另行整理后再入册。

仓库职责与私人求职材料的边界见
[`docs/repository-boundaries.md`](docs/repository-boundaries.md)。

## 90 秒入口

| 面试主题 | 从哪里开始 | 重点 |
|----------|--------------|------|
| 端到端 LLM Serving | [tiny-llm](https://github.com/holtwood-systems/tiny-llm) + [paged-serving](https://github.com/holtwood-systems/paged-serving) | 真实权重、W8A16、Paged KV、continuous batching、C ABI、HTTP/SSE |
| CUDA kernel 深挖 | [cuflash](https://github.com/holtwood-systems/cuflash) | online softmax、Tensor Core、FlashDecoding、数值与性能边界 |
| CUDA/Triton 基础与对照 | [cuda-foundations](https://github.com/holtwood-systems/cuda-foundations) + [trifuse](https://github.com/holtwood-systems/trifuse) | 优化阶梯、参考实现、差分测试、`torch.library` |
| C++ 高性能工程 | [cpp-high-performance-guide](https://github.com/holtwood-systems/cpp-high-performance-guide) | C++20 教学阶梯：内存/SIMD/并发/NUMA/GEMM 与可复跑基准 |
| KV tiering 上游研究 | [kvtier](https://github.com/holtwood-systems/kvtier) | SGLang HiCache 数据流、W/E/R/P 实验脚手架与结果审计 |
| 可追溯证据 | [`docs/evidence-index.md`](docs/evidence-index.md) | 结果包、复现入口、已知限制和尚待补齐的证据 |
| 证据 artifact 生命周期 | [`docs/evidence-artifact-lifecycle.md`](docs/evidence-artifact-lifecycle.md) | Manifest schema、发布/过期状态、hash、claim 与 Agent 审计协议 |
| 作品集审计与开发路线 | [`docs/portfolio-audit-and-development-roadmap.md`](docs/portfolio-audit-and-development-roadmap.md) | 项目分层、能力缺口、P0/P1/P2 改造与验收标准 |
| 毕业与面试证据标准 | [`docs/portfolio-graduation-and-interview-proof.md`](docs/portfolio-graduation-and-interview-proof.md) | 简历声明、现场演示、追问边界和逐仓毕业门槛 |
| 系统集成地图（六技术仓 + 治理仓） | [`docs/system-integration-and-interview-map.md`](docs/system-integration-and-interview-map.md) | 构建依赖、请求链路、阶段成果、demo 与面试追问 |

## 作品集架构

```text
旗舰系统：HTTP/SSE → paged-serving（调度、Paged KV）
                              ⇅ 受测试的同进程 C ABI
                         tiny-llm（真实权重、CUDA decode）

Kernel 深挖：cuflash（独立作品，不接入 tiny-llm generate）
基础对照：cuda-foundations · trifuse
CPU 侧教学：cpp-high-performance-guide（独立于 GPU 线，不进入旗舰链路）
上游研究：kvtier（不接入旗舰 runtime）
```

`tiny-llm` 和 `paged-serving` 是同一旗舰系统的数据面与控制面；
`cuflash` 证明 CUDA kernel 深度，但不是旗舰请求路径的依赖。
可交互地查看请求、C ABI 与批量执行边界，见
[`docs/serving-control-data-plane-p2-batch-postprocess.html`](docs/serving-control-data-plane-p2-batch-postprocess.html)
（[当前源规格](docs/serving-control-data-plane-p2-batch-postprocess.architecture.json)；
[已冻结的 device-greedy 快照](docs/serving-control-data-plane-p2-greedy.html)）。

## 状态注册表

| 角色 | 仓库 | 唯一主责 | 状态 |
|------|------|----------|------|
| 基础 | [cuda-foundations](https://github.com/holtwood-systems/cuda-foundations) | 从 SGEMM 到可复用推理组件的 CUDA 工程学习路径 | stable |
| 基础（CPU 侧） | [cpp-high-performance-guide](https://github.com/holtwood-systems/cpp-high-performance-guide) | C++20 高性能工程教学：内存、SIMD、并发、NUMA 与 GEMM 案例 | stable |
| 对照 | [trifuse](https://github.com/holtwood-systems/trifuse) | Triton 算子与 `torch.library` 集成 | stable |
| 深挖 | [cuflash](https://github.com/holtwood-systems/cuflash) | CUDA C++ FlashAttention 前后向与 FlashDecoding | stable |
| 旗舰数据面 | [tiny-llm](https://github.com/holtwood-systems/tiny-llm) | 真实权重加载、量化、decode、KV 与 C ABI | active |
| 旗舰控制面 | [paged-serving](https://github.com/holtwood-systems/paged-serving) | Paged KV、continuous batching、HTTP/SSE 与 serving 评测 | active |
| 上游研究 | [kvtier](https://github.com/holtwood-systems/kvtier) | SGLang HiCache/KV tiering 上游研究与可审计复现实验 | active |

`kvtier` 于 2026-10-25 经所有者裁定提前公开并入册（`active`）：2026-10-26
已有一份经审计的单卡 L2 回载结果包，但尚无已合入的上游 PR；单卡、单模型结果
不代表通用性能，仍不作为简历主项目（见其 README「公开门槛与现状」）。
`ai-infra-radar` 为公开生态工作台（daily-scan 暂停中），按定位不列入本注册表。

**状态语义**：`active` = 学习/演进中；`stable` = 作品完成，只修正确性 bug 与文档；
`archived` = 不再维护。状态以本表为唯一权威注册表，与各仓 README 状态行、
GitHub topics 三处同步。

## 按目标阅读

1. **准备系统/Serving 面试**：`paged-serving → C ABI → tiny-llm`，按一条请求生命周期阅读。
2. **准备 CUDA kernel 面试**：先看 `cuflash`，再用 `trifuse` 解释 Triton/CUDA 取舍。
3. **从基础完整学习**：按 `cuda-foundations → trifuse → cuflash → tiny-llm → paged-serving`；
   `kvtier` 作为 KV offloading 上游研究选修；CPU 侧 C++ 性能工程另有并行基础线
   `cpp-high-performance-guide`。

完整方法论（优化循环、不变量测试、阶段完成标准）见本仓
[`LEARNING_PATH.md`](LEARNING_PATH.md)——组织级导航的唯一权威入口。

## 跨仓契约

- **ABI 契约（代码双源）**：[`tiny-llm/include/tiny_llm/ffi.h`](https://github.com/holtwood-systems/tiny-llm/blob/master/include/tiny_llm/ffi.h)
  ⇄ [`paged-serving/src/tiny_llm_ffi.rs`](https://github.com/holtwood-systems/paged-serving/blob/master/src/tiny_llm_ffi.rs)
  （repr(C) 布局守卫测试即一致性检查）。
- **语义契约（12 条）**：维度命名 / 布局 / GQA / RoPE / KV 事务语义 / 采样顺序等，
  live 版见 [`docs/cross-repo-contracts.md`](docs/cross-repo-contracts.md)。

## 完成证据摘要

跨仓复现入口、证据层级与当前缺口见
[`docs/evidence-index.md`](docs/evidence-index.md)。

- **tiny-llm**：W8A16 推理端到端可用；clean commit `565da79` 的 schema v2
  五组配对 CUDA Graph A/B 中，TPOT 8.322→**5.225 ms/token**（-37.2%），decode
  吞吐 120.168→**191.384 tok/s**（+59.3%）；10 个进程原始 JSONL、模型哈希和
  [完整限制](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-08-23-cuda-graphs-ab.md)
  已归档，TTFT 不作改善声明。2026-10-26 RTX 3060 Laptop 本地门禁以两种真实
  GGUF 模型达到 **252/252 通过、0 skip**，并归档
  [ncu decode 归因与汇总 CSV](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-10-26-ncu-decode-profile.md)；
  前者不是远端持续 GPU CI，后者不代替完整 timeline。direct paged decode /
  split-KV 已实现并有 [RTX 5070 Ti kernel 原始结果](https://github.com/holtwood-systems/tiny-llm/blob/master/docs/performance/results/2026-09-15-rtx5070ti-splitkv.md)
  与 raw 重算工具；这些是默认翻转前的历史 kernel 证据，kernel 数字不外推 TPOT/Serving 收益。
  2026-11-05 修复 CUDA arch 守护失效（compute_52 PTX 被驱动 550 拒 JIT、
  kernel 全静默不跑）后，sm_89 原生门禁 252/252、0 skip，并入库 RTX 4090
  decode 基线（graphs TPOT 2.267ms/441 tok/s；ncu 因宿主权限不可用，
  cudaEvent 基准替代，失败证据保留）；该数字与 3060/5070 Ti 仅并列，不作前后对比。
  2026-11-29 又入库四项 decode 小 kernel 边界融合证据：add+RMSNorm、Q/K/V bias、
  paged K/V scatter/gather；各项均有 fused/separate 等价测试与 CUDA Graph 孤立链
  microbenchmark，但均不外推端到端 TPOT。paged decode 默认已翻正为 direct+split-KV=8；连续布局 batch split-KV attention 批化在合成大几何 FFI batch graph 口径为 1.326×，
  依据 RTX 4090 kernel sweep；split>1 不承诺与旧单遍逐位相同。small-M W8A16
  preload/vec4/split-warp 审计已审慎否决：热 cache 单形状收益不能迁移到冷权重组合链或合成 FFI；
  但共享输入 Q/K/V 与 gate/up small-M 融合在冷权重组合链 1.213×、合成 FFI batch graph 1.143×，且 fused/separate bitwise 一致；FP16 LM head small-M 行融合在大 vocab kernel 口径最高 8.679×。
  2026-11-06 compute-sanitizer 首次全绿：racecheck 曾定位 block-reduce
  缺收尾屏障的真实竞态（SASS 证实，修复后 0 hazards、门禁 252/252、
  TPOT +0.1%），并加固了旧 build 缓存静默退回 sm_52 的 CMake 陷阱。
- **paged-serving**：**3 并发分页请求 e2e 与 llama.cpp greedy 对齐**（请求 1 全序列
  严格一致；请求 2 的 `equals`/`is` 为 W8A16 vs Q4_K_M 量化 argmax 边界翻转，
  已诚实记录为"前缀一致 + EOS 终止 + 分歧注释"，不伪造全序列一致）。真实 CUDA
  closed-loop/Poisson 已有 [P1 历史基线](https://github.com/holtwood-systems/paged-serving/tree/master/benchmarks/serving/results/2026-09-04-RTX3060Laptop-paged-serving)
  与 [P2 当前流式矩阵](https://github.com/holtwood-systems/paged-serving/tree/master/benchmarks/serving/results/2026-09-04-RTX3060Laptop-paged-serving-p2-streaming)：
  后者绑定双仓 commit、模型 SHA-256、1344 条原始请求与固定 Poisson seed。批量末端
  后处理后又有 [当前 21-run 正式矩阵](https://github.com/holtwood-systems/paged-serving/tree/master/benchmarks/serving/results/2026-09-07-RTX3060Laptop-paged-serving-p2-batch-postprocess-streaming)：
  closed-loop 全部成功，Poisson 0.64 / 1.28 req/s 仍有 429，c2/c8 与三档 Poisson 的
  TTFT p95 未通过 10% 收敛门槛。两包没有配对基线，不能写成速度提升、稳定 SLO、通用容量
  或生产成熟度。本地（2026-11-08，commit `b6af619`）：`cargo test --locked` **301 passed /
  1 ignored**；此前 615 为 CI 多 job 汇总口径，无法从单次命令复现，不再引用。2026-10-26 真实
  tiny-llm 后端本地测试 **8/8 通过、0 ignored**，不替代持续 GPU CI 或网络故障验证。
  2026-11-05 真实后端 RTX 4090 closed-loop 双包入库：首包如实记录外部
  显存干扰下 c1/c4/c8 未收敛，独占复测 c1–c8 全收敛、~300 tok/s 饱和。
- **cuflash**：FlashAttention 前后向 FP32/FP16/BF16，FP16/BF16 前向接 WMMA；
  修复 grid.y 65535 越界（B*H>65535 回归测试）并加入 causal 边界块跳过优化；
  RTX 4090 串行/并行 ctest **71/71**（可选 PyTorch 集成 1 项跳过）；`compute_D`
  改 warp-row 合并访存后隔离 kernel microbenchmark **2.34×–3.11×**，但不外推端到端
  backward；head_dim=128 WMMA large-tile 因小序列与部分 causal shape 退化被审慎否决。
- **trifuse**：Triton SGEMM + `torch.library`（`torch.ops.trifuse.*`）
  注册三个自定义算子；CI（CPU，2026-10-19，hypothesis ci 档）
  **65 passed / 66 skipped**；RTX 3060 Laptop **123/123 passed**
  （2026-08-23 GPU 快照）；Gated MLP 是 gate/up 两投影，无 down
  projection。缺少逐次原始样本的旧性能表不作为证据。
- **cuda-foundations**：SGEMM 与推理组件教学阶梯；RTX 3060 Laptop 当前
  **2026-08-23 快照 261/261 项测试通过**（CI 仅 CPU 构建冒烟，无 GPU 测试，
  故保持 GPU 快照口径）。旧名审计快照见 `docs/organization-audit/`。
- **cpp-high-performance-guide**：C++20 教学阶梯（9 个模块）；GTest/RapidCheck
  由 CI 门禁（格式、GCC debug/release 与 asan/tsan/ubsan 预设；2026-10-25 CI
  **119/119 测试通过**），Google Benchmark 随 release 构建编译，基准运行仍由
  本地命令执行；性能结论以可复跑基准为准，不维护归档结果表。
- **kvtier**：SGLang HiCache 上游研究与 W/E/R/P 可审计实验；2026-10-26 在
  WSL2/RTX 3060 Laptop、Qwen2.5-0.5B 上完成 6 轮单卡 L2 回载基线，逐请求
  host 命中与 counter 交叉验证通过，配对 R/P TTFT 比中位数 **0.215**。
  [结果包](https://github.com/holtwood-systems/kvtier/blob/main/bench/repro-31600/evidence/2026-10-26-wsl2-l2-baseline/README.md)
  固定上游 commit、模型与补丁 hash，并保留失败结果和 WSL2 指针根因；该结果
  不代表 #31600 复现、自研 tiering engine、多卡/L3 或跨模型/GPU 性能。
  2026-11-05 原生 Linux/RTX 4090 完成 8 轮基线：host 命中 4223/4224，
  配对 R/P 中位 0.375，**kernel IO 后端无需 #43375 补丁**——证实指针
  问题为 WSL2 特有；驱动 550 下 torch 2.11+cu128 与源码 sgl-kernel 的
  偏离逐项记录，跨硬件数字仅并列。

> 测试数是注明日期的历史快照；Serving 与 DPA/split-KV 另按其结果日期引用。
> 性能以技术仓 raw、硬件、commit 与命令为准；源码、测试和实验不自动证明本人
> 面试能力，个人诊断与模拟记录由执行仓维护。

## 面试展示优先级

1. **旗舰系统：tiny-llm + paged-serving** —— 沿“请求 → 调度 → block table →
   C ABI → CUDA decode → SSE token”讲清数据面/控制面分工，并区分正确性证据与
   已归档但带收敛限制的真实 GPU Serving 证据。
2. **专项深挖：cuflash** —— 用来证明 CUDA kernel、online softmax、
   Tensor Core、数值正确性和 profiling 深度。
3. **基础与对照：cuda-foundations + trifuse** —— 证明优化方法、参考实现和
   CUDA/Triton 工程取舍，不与旗舰系统争夺叙事中心。
4. **实验纵深：2026-11 双卡实验线** —— 手写 softmax/FlashAttention、组件精度验证、
   KV 显存账、DDP 通信公式-实测闭环与投机解码，把原理变成可复现的数字与公式手算。

## 求职与面试执行

求职执行材料（准备计划、简历草稿、岗位清单、投递模板与上游贡献练习）维护在
本组织的个人私有执行仓（private，名称不在公开文档列举，也不对外公开链接）。
本组织只承载可复现的公开技术作品和跨仓契约。

## 背景

组织建立之前的系统性能工程经验来自基因组测序数据处理：FASTQ → BAM 比对流水线，
涉及多阶段流水线编排、三阶段外部排序与去重、线程预算、临时文件 I/O 与峰值内存控制。
优化对象不同——CPU 上的序列处理，与这里 GPU 上的推理——但方法一致：定位瓶颈、
改数据布局与并行结构、用测量证明收益。`cpp-high-performance-guide` 是这段 CPU 侧
方法论的公开可验证版本。

## 档案区

以下内容是历史记录，**只读存档，不再更新**；文中旧组织名（AICL-Lab / aicl-lab）
与旧工作区路径是当时事实的忠实记录，不改写。

- [`archive/plans/`](archive/plans/) —— Phase 1–3 与面试执行期的历史执行计划
  （`MASTER_PLAN.md` / `PHASE2_*.md` / `PHASE3_PLAN.md` / `PLAN_v3.md` / `PLAN_I.md`）。
- [`docs/organization-audit/2026-08-13/`](docs/organization-audit/2026-08-13/) ——
  组织审计只读快照（当时教学仓还叫 `cuda-kernel-academy`，不是当前事实）。
- [`changelog/`](changelog/) —— 工作区治理变更记录。

## License

MIT（各子仓库 LICENSE 为准）。
