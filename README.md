# zz-mandatory-code-comments

一个用于强制补齐第一方代码注释的 Agent Skill。它要求新增或修改代码时同步覆盖模块、类型、函数、函数参数作用、JavaScript 参数类型、关键分支、错误处理、并发逻辑、性能权衡和测试场景，并禁止复述型注释、注释掉的旧代码与过期说明。

## 适用场景

- 用户要求“写代码必须写注释”或“所有新增代码都要有注释”。
- 团队需要在 Codex、Claude Code 等 Agent 中统一注释规范。
- 需要在代码评审前检查注释覆盖是否完整。

## CC Switch 安装

在 CC Switch 的 Skill 仓库管理中添加：

| 字段 | 值 |
| --- | --- |
| Owner | `NanLiShuSheng` |
| Repository | `zz-mandatory-code-comments` |
| Branch | `main` |
| Subdirectory | `skills` |

添加仓库后，在仓库技能列表中选择 `zz-mandatory-code-comments` 安装，并启用需要同步的客户端。

## Skills CLI 安装

```bash
npx skills add NanLiShuSheng/zz-mandatory-code-comments
```

安装前可以先查看仓库中的技能：

```bash
npx skills add NanLiShuSheng/zz-mandatory-code-comments --list
```

## 仓库结构

```text
zz-mandatory-code-comments/
├── README.md
└── skills/
    └── zz-mandatory-code-comments/
        └── SKILL.md
```

`skills` 目录允许仓库后续继续增加其他技能，同时保持每个技能独立、可单独安装。

## 搜索收录

CC Switch 的在线 Skill 搜索使用 `skills.sh` 索引。新 GitHub 仓库不会仅凭创建仓库就自动进入公开搜索；发布后需要被 skills.sh 抓取或产生有效的安装记录。若暂时搜索不到，可以直接通过上面的仓库参数安装，或使用 `npx skills add` 完成首次安装。

技能页面：

```text
https://skills.sh/nanlishusheng/zz-mandatory-code-comments
```
