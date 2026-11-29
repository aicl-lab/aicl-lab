# 2026-11-29 trifuse Gated MLP 默认 tile 优化

- 在 RTX 4090 上修正测量路径后发现，`fused_gated_mlp` 的旧默认 tile 过小；fp16/bf16 默认改为 `128×128×64 / 8 warps`。
- 配对 A/B 四个 LLM shape 从 20.3–30.8 TFLOPS 提升到 87.3–132.2 TFLOPS；完整 pytest 133/133 通过。
- fp32 大 tile 触发 sm_89 shared memory 上限，因此 fp32 默认保留保守 tile；证据归档在 trifuse `docs/performance/results/2026-11-29-rtx4090-gated-mlp-tiles/`。
- portfolio 项目卡片与 evidence index 已同步，不把该结果外推为跨 GPU 最优。
