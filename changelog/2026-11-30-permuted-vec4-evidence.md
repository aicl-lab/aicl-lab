# 2026-11-30：permuted vec4 GEMM 全证据链入册

- `docs/evidence-index.md` 新增 tiny-llm permuted vec4 GEMM 全证据链条目：
  微基准归因（含负证据）→ bitwise kernel/ctest/FFI 交替 A/B → paged-serving
  serving 闭环复测（graph-batch 吞吐 c1 +18.3%、c4 +16.1%、c8 +4.9%，
  TPOT p50 c1 −20.9%、c4 −26.7%、c8 −10.6%），并记录 elementwise 融合与
  GQA-packed attention 的否决负证据位置。
