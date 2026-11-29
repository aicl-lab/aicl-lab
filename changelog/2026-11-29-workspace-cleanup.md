# 2026-11-29 工作区缓存清理与双治理仓收口

- **干净源码验证**：在 RTX 4090 干净容器中传输各仓 `git archive HEAD` 源码副本后验证：
  `cuda-foundations` sm_89 ctest **269/269**；`cuflash` sm_89 ctest **72/72**；
  `tiny-llm` sm_89 ctest **270/270**（11 个真实模型门控用例按预期跳过）；
  `paged-serving` `cargo test --locked --offline` **303 passed / 1 ignored**；
  `trifuse` 为 **132/133**，唯一失败仍是 2026-11-06 RTX 4090 报告已记录的
  `test_sgemm_bf16` shape/seed 相关容差失败，不是本次清理引入的回归。
- **缓存清理**：只删除 `git clean -ndX` 预先列出的 gitignore 可再生成产物：
  `paged-serving/target/`、`cuda-foundations/build/`、`cuflash/build/`、
  `tiny-llm/build/` 与 Python `__pycache__`、`.mypy_cache`、`.pytest_cache`、
  `.ruff_cache`、`.hypothesis` 缓存。已被 git 跟踪的 `results/`、`bench/`、
  `benchmarks/` 与证据文件均未删除。工作区（排除各仓 `.git`）约从 **4.5GB**
  降至 **192MB**。
- **双治理仓收口**：经所有者确认并核验无本地独有提交后，删除本地
  `open-infra-ai` 克隆；远端 archived private 快照保留。原合并提案转为
  implemented，工作区架构笔记同步为「`portfolio` 唯一活跃治理仓、根目录只放
  仓库克隆」。

## 验证边界

- `cpp-high-performance-guide` 没有本地 ignored 构建产物需要清理；远端额外尝试的
  依赖拉取受 GitHub 子模块网络中断影响，未作为本次清理依据。
- 本次没有重写历史证据中的旧绝对路径，也没有删除任何已被 git 跟踪的结果包或 benchmark 证据。
- `portfolio` 内 `npm run verify-notes` 通过：17 篇笔记树/格式校验通过，归档测试 40/40 通过。
