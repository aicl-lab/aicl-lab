# 2026-11-29 cuflash compute_D warp-row 优化

- backward 的 `compute_D` 从一线程一行改为一个 warp 沿 contiguous head_dim 合并读取一行并 shuffle reduce。
- RTX 4090 隔离 microbenchmark 加速 2.34×–3.11×；端到端 backward 未声称显著加速，因为该阶段占比很小。
- sm_89 clean build ctest 71/71 passed；证据归档在 `cuflash/docs/performance/results/2026-11-29-rtx4090-compute-d-warp/`。
