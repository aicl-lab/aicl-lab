# 2026-11-29 tiny-llm FP16 small-M FFI 边界

- 同步 tiny-llm vocab=32768 合成 FFI batch graph A/B：FP16 small-M median 约 1.012×–1.019×，但单轮重叠且个别配对反转。
- 证据结论收窄为弱正向、未观察到稳定退化；不外推 kernel-only 3.317×–8.679× 或端到端 TPOT。
