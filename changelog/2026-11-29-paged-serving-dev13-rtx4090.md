# 2026-11-29 paged-serving DEV-13/14 RTX 4090 当前 HEAD serving A/B 证据

- paged-serving 测量契约修正（`72f6c40`）：DEV-13/14 四臂显式固定
  `TLLM_BATCH_DECODE`/`TLLM_FFI_CUDA_GRAPHS`、CUDA arch 自动检测、
  `env -i` 受控启动、仓库外 staging 防 dirty 污染、逐臂自动 provenance；
  `run_sweep.sh` 新增 `--server-env` 落盘，`validate_results.py` 纳入
  重复兼容性签名。
- RTX 4090 上以 tiny-llm `cb92453` 精确重建并执行四臂 closed-loop 矩阵
  （c1/2/4/8 × work × 3 重复，48/48 run 100% 成功零 429，逐臂 provenance
  audit valid）：graph-batch/graph-scalar 吞吐 c2 +40.2%、c4 +63.5%、
  c8 +88.3%，c1 持平（0.996×）；eager 域对照显示 c8 批量收益已覆盖
  CUDA graph launch 收益（graph-batch ≈ eager-batch）。
- 结论限于该模型/数据集/硬件/并发矩阵；与 FFI 3.789× 及 RTX 5070 Ti
  旧结果仅机制对照，不外推生产 SLO 或跨 GPU 排名。
- 证据：`paged-serving/benchmarks/serving/results/2026-11-29-RTX4090-current-dev13/report.md`；
  evidence-index 已同步。
