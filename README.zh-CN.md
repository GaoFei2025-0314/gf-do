# gf-do

[English](README.md) | 简体中文

> 一个面向 Claude Code 的产品研发工作流框架，把 **gstack** 的角色化判断和 **Superpowers** 的 TDD 纪律、子代理执行融合在一起。
>
> 作者：高飞。仓库使用 `gf-` 作为作者标识；日常命令保持简短，只使用 `/do-*`。

gf-do 不是“又一个 skill 包”。它是对两个生产级框架的刻意融合，出发点是一个很现实的观察：

> gstack 的 `Think → Plan → Review → Ship` 流程没有 Build skill —— 到了最容易出错的构建阶段，agent 会退回默认模式。Superpowers 的 `Brainstorm → Plan → TDD → Subagent execution → Review` 在 Build 阶段非常严谨，但在产品判断、设计质量和运维闭环上偏薄。
>
> **Do 把 Superpowers 的 Build 放进 gstack 的生命周期里。** 一个框架，六个阶段，没有重叠。

## 一次 sprint

```text
SPEC ──→ PLAN ──→ BUILD ──→ REVIEW ──→ SHIP ──→ RETRO
   │                                                │
   └────────────── memory loop ◀────────────────────┘
```

每个阶段都有一个主 skill 来编排子 skill。skill 会自动触发；只有当你想强制进入某个阶段时，才需要手动输入 slash command。

## Skill 目录

| 阶段 | 命令 | 来源 | 做什么 |
|---|---|---|---|
| SPEC | `/do-spec` | gstack `/office-hours` × Superpowers `brainstorming` | 6 个强制问题，一次一个，尽量用选择题。输出：`docs/do/specs/YYYY-MM-DD-<feature>.md` |
| PLAN | `/do-plan` | gstack `/autoplan` × Superpowers `writing-plans` | 对 spec 做 CEO + 工程 + 设计评审，然后拆成 2–5 分钟粒度、符合 TDD 的任务，并标记 RED/GREEN/REFACTOR |
| BUILD | `/do-build` | Superpowers `subagent-driven-development` + `test-driven-development` + `using-git-worktrees` | **Iron Law 在这里生效。** 每个 feature 一个 worktree，每个任务一个 subagent，强制 TDD，每个任务两阶段 review |
| REVIEW | `/do-review` | gstack `/review` `/cso` `/codex` `/design-review` × Superpowers `requesting-code-review` | 按严重级别输出问题，自动修 obvious 问题，把品味判断升级给人类，可选跨模型二次审查 |
| SHIP | `/do-ship` | gstack `/ship` `/qa` `/land-and-deploy` × Superpowers `verification-before-completion` | 真浏览器 QA、覆盖率审计、PR、部署、部署后 canary watch |
| RETRO | `/do-retro` | gstack `/learn` `/retro` × Superpowers `writing-skills` | 沉淀每个项目的模式；把重复出现的模式升级成新 skill |

### 横切命令

| 命令 | 来源 | 用途 |
|---|---|---|
| `/do-investigate` | gstack `/investigate` | 根因调试：追踪数据流、验证假设、连续 3 次修复失败后停止，并自动冻结模块 |
| `/do-debug-systematic` | Superpowers `systematic-debugging` | 当 `/do-investigate` 没有明显假设时，进入 4 阶段根因分析 |
| `/do-careful` `/do-freeze` `/do-guard` | gstack | 安全护栏：破坏性命令前提醒，把编辑范围锁在一个目录内 |
| `/do-codex` | gstack | 使用另一个模型（Codex CLI）做独立 review |
| `/do-design-shotgun` `/do-design-html` | gstack | UI 探索 → 生产级 HTML 的流水线 |

## Iron Laws

三条不能被合理化绕过的规则：

1. **没有失败测试，就不能写代码。**（Superpowers）如果生产代码是在看到对应测试失败之前写出来的，这段代码必须删除。没有例外。适用于每个 BUILD 任务。
2. **没有调查，就不能修 bug。**（gstack）如果有人报 bug，必须先跑 `/do-investigate`，再做代码改动。连续 3 次假设修复失败后停止，并询问人类。
3. **没有验证，就不能 ship。**（Superpowers `verification-before-completion`）只有所有 plan checkbox 都验证为绿色，并且 `/do-qa` 通过后，`/do-ship` 才能继续。

如果某个 skill 说“这次可以先跳过 Iron Law”——这就是在合理化。重来。

## 安装

把 gf-do 作为 Claude Code plugin 安装：

```text
/plugin marketplace add GaoFei2025-0314/gf-do
/plugin install gf-do@gf-do-marketplace
/reload-plugins
```

Plugin 命令会带命名空间，例如 `/gf-do:do-spec` 和 `/gf-do:do-build`。

如果你更想用 `/do-spec` 这种短命令，可以改用 standalone user skills 安装：

```bash
git clone --depth 1 https://github.com/GaoFei2025-0314/gf-do.git ~/.claude/skills/gf-do
cd ~/.claude/skills/gf-do && ./setup
```

然后把 gf-do section 添加到你项目的 `CLAUDE.md` 中（见 `CLAUDE.md.snippet`）。

## 命名约定

- **gf-do** —— 项目名、仓库名、安装目录。用于正式场景（GitHub URL、安装说明）。`gf-` 前缀是作者命名空间标识。
- **Do** —— 方法论名称，在正文和 Iron Law 说明中作为简称使用。
- **`/do-*`** —— 所有 slash command。仓库名保留作者标识；命令面板保持简短。`/do-spec`、`/do-plan`、`/do-build`、`/do-review`、`/do-ship`、`/do-retro` —— 前缀只占 6 个字符，不再更长。
- **`do-*`** —— YAML frontmatter 里的 skill `name:` 字段，和 slash command 完全一致。
- **`docs/do/`、`.do/`** —— 内部文件路径。短，不加 `gf-` 前缀。这些路径经常手打，命名空间噪音会不断累积。

这是刻意拆开的：**仓库名**（`gf-do`）长期承载你的作者标识，但**命令面板**（`/do-*`）保持短，因为你每天会输入很多次。

## 这不是什么

- 不是 gstack 或 Superpowers 的 fork —— 它是一套借鉴两者 skill 结构的方法论。原始仓库是 upstream。
- 不是绕过任一框架纪律的方式。恰恰相反，Do 更严格，因为它叠加了两边的 Iron Law。
- 不适合很小的 patch。修 typo 就直接改文件。Do 从“构建一个 feature”这种复杂度开始体现价值。

## 致谢

- **Superpowers** by Jesse Vincent / Prime Radiant — MIT — https://github.com/obra/superpowers
- **gstack** by Garry Tan — MIT — https://github.com/garrytan/gstack

gf-do 和两个 upstream 一样，使用 MIT 协议发布。
