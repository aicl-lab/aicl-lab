# 2026-11-29 tiny-llm add+RMSNorm 融合

- 新增 `kernels::add_rmsnorm_inplace`，融合每个 Transformer layer 中 attention residual add 与 FFN input RMSNorm，保持旧路径 FP32-add + half-round 后再求 RMS 的语义。
- RTX 4090：分开执行 pair 0.0056–0.0058 ms， fused 0.0029–0.0033 ms（batch rows 1–128，1.695×–2.009×）；24 层 CUDA Graph replay 孤立 kernel 链 0.07164→0.05353 ms（1.338×）。
- patch 前 ctest 270/270，patch 后 271/271；远程环境无 GGUF，未声称端到端 TPOT 收益。
- 证据：`tiny-llm/docs/performance/results/2026-11-29-rtx4090-add-rmsnorm.md`。
