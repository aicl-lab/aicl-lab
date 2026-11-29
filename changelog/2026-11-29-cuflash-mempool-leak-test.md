# 2026-11-29 cuflash 泄漏测试口径修复

- `StressTest.RepeatedExecutionNoLeak` 从 device-wide `cudaMemGetInfo` 改为进程内 CUDA mempool `UsedMemCurrent` 记账，消除并行 ctest 下其他测试进程造成的假阳性。
- 测试对象改为重复 backward workspace 分配/释放；RTX 4090 clean build 串行与并行 ctest 均 71/71 passed（PyTorch 对照按 skip 语义跳过）。
- 证据归档：`cuflash/docs/performance/results/2026-11-29-rtx4090-mempool-leak-test/`。
