# 2026-11-29 tiny-llm FFI graph 修复与真实模型 matrix

- tiny-llm 修复 scalar FFI decode CUDA Graph 块表增长后漏读 KV：decode 的 `visible_blocks` 固定为 pool capacity，实际可见长度仍由 device `decode_len` 界定。
- 修复 scalar/batch decode graph 绕过运行中 attention dispatch env：capture 记录 `TLLM_PAGED_ATTENTION` / `TLLM_ATTN_SPLITKV` 原始字符串，变化时销毁重录；非法值保持逐序列显式失败。
- RTX 4090 验证：`FfiPagedDispatchTest` 13/13、全量 ctest 282/282、真实 Qwen 门控 11/11；targeted memcheck 0 errors，racecheck 0 hazards。
- 建立真实 Qwen2.5-0.5B-Instruct Q4_K_M FFI B=8 matrix：默认 batch graph 3.459825 ms/step，row graph 13.110602 ms/step，batch/row step 时间比 3.789×；该口径不是 serving 吞吐承诺。
- 证据：`tiny-llm/docs/performance/results/2026-11-29-rtx4090-realmodel-ffi-batch.md`。
