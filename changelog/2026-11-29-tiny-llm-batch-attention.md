# 2026-11-29 tiny-llm batch split-KV attention 批化

- tiny-llm 在连续 block table/decode_len、`visible_blocks` 一致且 batch≤8 的 direct+split decode 路径中，把逐行 split-KV partial/combine 合并为 batched kernel；其他布局保留逐行 fallback。
- RTX 4090：kernel 级逐位等价、memcheck/racecheck 为 0、ctest 277/277；合成大几何 FFI batch graph step 4.107294→3.097828 ms（1.326×）。
- portfolio README 门禁刷新为 277/277，并在 evidence index 标明这不是真实 GGUF 端到端 TPOT/TTFT。
- 证据：`tiny-llm/docs/performance/results/2026-11-29-rtx4090-batch-attention.md`。
