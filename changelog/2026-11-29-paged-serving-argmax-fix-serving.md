# paged-serving：RTX 4090 argmax 修复后 serving 复测证据

- 日期：2026-11-29
- 仓库：paged-serving `907d4ca`、tiny-llm `79aad62`

## 变更

- 新增证据包 `benchmarks/serving/results/2026-11-29-RTX4090-argmax-fix-dev13`（graph 两臂 × c1/2/4/8 × 3 重复）与报告。
- `dev13_summary.py` 结果根汇总工具入仓。

## 证据要点

- FFI 交替 A/B 的 argmax 收益在 serving 闭环成立：c8 graph-batch TPOT p50 −3.5%（与 FFI B=8 一致），c1 −6.5%（FFI B=1 为 −7.9%）。
- batch/scalar 吞吐比保持：c2 1.44×、c4 1.64×、c8 1.93×。
- 边界同前包；跨包对照未交错，由 FFI 交替 A/B 独立证实缓解。
