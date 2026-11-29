# Agent Note: 并排检出工作区，portfolio 单源承载治理

Status: implemented

## Problem

本地工作区同时检出多个仓库，早期工作区根与 meta 仓各存一份计划，两份漂移；
根目录混入 `.git` / 工具配置残留时，Agent 分不清权威来源。组织改名与
`portfolio` / `open-infra-ai` 双仓收口后，旧笔记中的根路径、meta 仓名和根级
changelog 约定也已经落后于现实。

## Decision

工作区根 `/home/shane/github/holtwood-systems` 是**非 git 并排检出工作区**：
不建仓级 `.git`，也不在根目录放非仓库治理材料。根目录只放各仓库的独立克隆。

- 计划、landing、学习路径、跨仓契约、Agent 决策笔记和治理 changelog 以
  `portfolio/` 为唯一活跃源；根目录不再维护 `AGENTS.md` 或 `changelog/`。
- 各技术仓在根下并排检出，独立 git 历史、独立远端。
- `open-infra-ai` 只是 archived private 历史快照，不再作为活跃 meta 仓；
  2026-11-29 本地克隆删除的决策见
  [合并 portfolio 与 open-infra-ai 双治理仓](../simplification/2026-11-10-consolidate-governance-repos.md)。
- 历史证据与日志中的旧绝对路径（例如 `/home/shane/github/open-infra-ai/...`
  或 `/data/open-infra-ai/...`）是当时事实的忠实记录，不改写；复现时按当前
  工作区路径做显式替换。

## Alternatives considered

- **根目录做成 git 仓 / workspace manifest 仓** — 一次 clone 拿走全部最有诱惑；
  但各仓要独立发布到 GitHub 组织，嵌套 `.git` 会把历史搅在一起，公开仓与本地
  工作区拓扑耦合。
- **根上保留指向 meta 的计划 stub 或 changelog** — 曾作为过渡方案存在；stub 和
  根级 changelog 仍是指针级重复，会随 `portfolio` 内容漂移，而且违反账号目录只放
  git 仓库的现行工作区规则。
- **把 archived 仓继续作为本地冻结镜像** — 查阅方便，但它不再是活跃治理源；
  保留在根目录会让人误以为仍应同步维护，已由 2026-11-29 的双仓收口决策否掉。

## Consequences

- **收益**：治理入口、笔记和 changelog 都只有一个活副本；根目录形态与
  `holtwood/repo-registry` 的「账号目录下只允许放 git 仓库」规则一致；技术仓独立演进、
  独立发布。
- **代价**：根目录没有自己的版本历史，工作区级治理事实必须写进 `portfolio`；
  历史证据里的绝对路径不能直接复制执行，需要先替换成当前路径。

## Verification

根目录无 `.git`；当前一级子目录均为独立仓库克隆。`portfolio/LEARNING_PATH.md`、
`portfolio/docs/`、`portfolio/changelog/` 与 `portfolio/.agents/notes/` 是现行
治理入口；`portfolio/changelog/2026-11-29-workspace-cleanup.md` 记录本轮
缓存清理与双仓收口。
