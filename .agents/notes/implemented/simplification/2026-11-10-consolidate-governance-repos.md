# Agent Note: 合并 portfolio 与 open-infra-ai 双治理仓

Status: implemented

## Problem

`portfolio` 与 `open-infra-ai` 曾同时自称组织 landing 页与「唯一权威注册表」，
目录树几乎全同但内容已经漂移：README、跨仓契约、证据索引、毕业标准与
`LEARNING_PATH.md` 的关键事实不一致。近 30 个提交里大部分是同一批文档在两个仓
之间重复搬运；双仓结构本身成为治理成本的主要来源。

## Decision

保留 `portfolio` 为唯一活跃治理仓。`open-infra-ai` 在 GitHub 上保持
`archived + private` 的历史快照，不再作为镜像维护；治理文档、状态注册表、
证据索引和跨仓契约只在 `portfolio` 维护一份。

2026-11-29 经所有者确认，删除本地 `open-infra-ai` 克隆。删除前核验：

- 工作区干净，`git status --porcelain` 为空；
- `HEAD == origin/master == f799a1b440eedfc27b17232e5ce58643349a60d6`；
- 与 `portfolio` 的剩余 diff 均为 `portfolio` 后续更新或隐私脱敏领先，不存在
  需要回流的本地独有内容。

需要查阅旧快照时，从远端 archived private 仓重新 clone 并只读使用；不再把本地
副本当成可编辑镜像。

## Alternatives considered

- **保持双仓、加同步脚本**——能降低漏同步概率，但「两个权威注册表」的语义冲突
  仍在，同步脚本本身也会成为新的维护面，否决。
- **保留 open-infra-ai、退役 portfolio**——open-infra-ai 命名偏生态门户；
  但 portfolio 更贴合「作品集治理」职责，且 portfolio 内容更新、私有材料已迁出，
  保留 portfolio 的改动面最小，否决。
- **把所有技术仓并入单一 monorepo**——能一次消灭跨仓同步，但破坏各仓独立 CI、
  发布节奏与 git 历史边界，远超本问题所需，否决。
- **本地保留 open-infra-ai 冻结快照**——多一份离线查阅拷贝，表面上也更接近
  「本地镜像与远端同构」；但 archived 远端已经提供权威快照，本地保留会继续
  吸引误编辑和漂移，所有者最终选择删除本地克隆。

## Consequences

- **收益**：活跃治理入口只剩 `portfolio`；文档同步类重复搬运归零；本地工作区
  不再存在可被误当作活跃镜像的第二治理仓。
- **代价与已知上限**：本地失去一份离线旧快照；若需审计历史差异，必须重新 clone
  archived private 远端。旧文档和证据日志中的历史 `open-infra-ai` 路径或组织名
  按归档惯例不改写，不代表现行布局。

## Verification

- 2026-11-29 复核远端状态：`holtwood-systems/open-infra-ai` 为 private 且 archived。
- 删除前安全检查记录同一 SHA：`f799a1b440eedfc27b17232e5ce58643349a60d6`。
- 删除后 `/home/shane/github/holtwood-systems` 不再包含 `open-infra-ai/`；
  `portfolio/changelog/2026-11-29-workspace-cleanup.md` 同批记录本次收口。
