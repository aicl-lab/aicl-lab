# 2026-11-29 tiny-llm KV OOM 泄漏测试口径修复

- tiny-llm 将 `CreateFailsOnHugeAllocationWithoutLeak` 从 device-wide `cudaMemGetInfo` 改为 KV pool 进程内 live-bytes 记账，消除并行 ctest 下其他进程分配造成的假阳性。
- RTX 4090：定向用例通过，串行与并行 `ctest -j8` 均 277/277。
- portfolio evidence index 已同步，并明确该计数不覆盖 append_pos 或其他 DeviceBuffer。
- 证据：`tiny-llm/docs/performance/results/2026-11-29-rtx4090-kv-oom-accounting.md`。
