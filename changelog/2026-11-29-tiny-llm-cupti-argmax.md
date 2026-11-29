# 2026-11-29 tiny-llm CUPTI kernel 归因 + greedy argmax 两趟归约

- CUPTI Activity API 在 ERR_NVGPUCTRPERM 机器上可用（与性能计数器不同权限路径），
  建立真实 Qwen FFI decode 的逐 kernel 归因：oproj/down 未融合 small-M GEMM 占
  B=8 kernel 时间 34% 且随 B 近线性增长（非带宽受限信号）、LM head 869GB/s 接近
  带宽地板、elementwise 380us 固定成本、argmax 固定 135us 并行度饥饿。
- greedy argmax 改两趟并行归约（partial 32 block/行 + reduce 单 warp），
  is_better 全序保持 NaN/平局语义：kernel 135.9→8.0us/step（17×），
  交替 A/B 墙钟 B=8 graph −3.5%、B=1 graph −7.9%；ctest 281/282 零失败。
- 测量教训：非交替跨 session 对比曾显示"wall 未变"（时钟漂移假象），
  交替 A/B 是分离真实收益的必要手段。
- 证据：`tiny-llm/docs/performance/results/2026-11-29-rtx4090-cupti-kernel-attribution.md`；
  evidence-index 已同步。
