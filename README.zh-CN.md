# gf-do

<p align="center">
  <strong>面向 Claude Code 的产品研发工作流 skills。</strong><br />
  把 gstack 的产品判断和 Superpowers 的 Build 纪律，合成一个六阶段交付闭环。
</p>

<p align="center">
  <a href="README.md">English</a>
</p>

<p align="center">
  <img alt="Claude Code Plugin" src="https://img.shields.io/badge/Claude%20Code-plugin-6E56CF?style=flat-square" />
  <img alt="License MIT" src="https://img.shields.io/badge/license-MIT-green?style=flat-square" />
</p>

---

## 为什么做 gf-do

gf-do 不是“又一个 skill 包”。它是对两个生产级框架的刻意融合，出发点是一个很现实的观察：

> gstack 的 `Think → Plan → Review → Ship` 流程没有 Build skill —— 到了最容易出错的构建阶段，agent 会退回默认模式。Superpowers 的 `Brainstorm → Plan → TDD → Subagent execution → Review` 在 Build 阶段非常严谨，但在产品判断、设计质量和运维闭环上偏薄。
>
> **Do 把 Superpowers 的 Build 放进 gstack 的生命周期里。** 一个框架，六个阶段，没有重叠。

## 工作闭环

```mermaid
flowchart LR
  SPEC["SPEC<br/>定义问题"] --> PLAN["PLAN<br/>安全拆解"]
  PLAN --> BUILD["BUILD<br/>TDD + subagents"]
  BUILD --> REVIEW["REVIEW<br/>质量门禁"]
  REVIEW --> SHIP["SHIP<br/>验证 + 发布"]
  SHIP --> RETRO["RETRO<br/>沉淀经验"]
  RETRO -. memory loop .-> SPEC
```

每个阶段都有一个主 skill 来编排子 skill。skill 可以自动触发；当你想强制进入某个阶段时，再手动输入 slash command。

## 安装

### 推荐：Claude Code plugin

在 Claude Code 里运行：

```text
/plugin marketplace add GaoFei2025-0314/gf-do
/plugin install gf-do@gf-do-marketplace
/reload-plugins
```

Plugin 命令会带命名空间：

```text
/gf-do:do-spec
/gf-do:do-plan
/gf-do:do-build
```

### 可选：standalone user skills

如果你更想用 `/do-spec`、`/do-build` 这种短命令：

```bash
git clone --depth 1 https://github.com/GaoFei2025-0314/gf-do.git ~/.claude/skills/gf-do
cd ~/.claude/skills/gf-do && ./setup
```

然后把 gf-do section 添加到你项目的 `CLAUDE.md` 中（见 `CLAUDE.md.snippet`）。

## Skill 目录

| 阶段 | 命令 | 来源 | 做什么 |
|---|---|---|---|
| SPEC | `/do-spec` | gstack `/office-hours` × Superpowers `brainstorming` | 6 个强制问题，一次一个。输出：`docs/do/specs/YYYY-MM-DD-<feature>.md` |
| PLAN | `/do-plan` | gstack `/autoplan` × Superpowers `writing-plans` | CEO + 工程 + 设计评审，然后拆成符合 TDD 的任务 |
| BUILD | `/do-build` | Superpowers `subagent-driven-development` + `test-driven-development` + `using-git-worktrees` | 每个 feature 一个 worktree，每个任务一个 subagent，强制 TDD，两阶段 review |
| REVIEW | `/do-review` | gstack `/review` `/cso` `/codex` `/design-review` × Superpowers `requesting-code-review` | 按严重级别输出问题，修 obvious 问题，升级品味判断，可选二次审查 |
| SHIP | `/do-ship` | gstack `/ship` `/qa` `/land-and-deploy` × Superpowers `verification-before-completion` | 真浏览器 QA、覆盖率审计、PR、部署、canary watch |
| RETRO | `/do-retro` | gstack `/learn` `/retro` × Superpowers `writing-skills` | 沉淀项目模式，把重复出现的模式升级成新 skill |

### 跨阶段辅助命令

这些命令独立于六阶段主流程，遇到对应场景时随时可以用。Plugin 安装使用带命名空间的命令，例如 `/gf-do:do-investigate`；standalone 安装使用 `/do-investigate`。

| 命令 | 来源 | 用途 |
|---|---|---|
| `/do-investigate` | gstack `/investigate` | 根因调试：追踪数据流、验证假设、连续 3 次修复失败后停止 |
| `/do-debug-systematic` | Superpowers `systematic-debugging` | 当明显假设耗尽时，进入 4 阶段根因分析 |
| `/do-careful` `/do-freeze` `/do-guard` | gstack | 破坏性命令和编辑范围的安全护栏 |
| `/do-codex` | gstack | 使用另一个模型做独立 review |
| `/do-design-shotgun` `/do-design-html` | gstack | UI 探索到生产 HTML 的流水线 |

### 启动和内部 skills

| Skill | 用途 |
|---|---|
| `using-do` | 会话开始时加载 Do 路由、Iron Laws 和 skill 选择规则 |
| `/do-build-tdd` | `/do-build` 内部使用的 RED/GREEN/REFACTOR 纪律 |

## Iron Laws

三条不能被合理化绕过的规则：

1. **没有失败测试，就不能写代码。** 如果生产代码是在看到对应测试失败之前写出来的，这段代码必须删除。没有例外。适用于每个 BUILD 任务。
2. **没有调查，就不能修 bug。** 如果有人报 bug，必须先跑 `/do-investigate`，再做代码改动。连续 3 次假设修复失败后停止，并询问人类。
3. **没有验证，就不能 ship。** 只有所有 plan checkbox 都验证为绿色，并且 `/do-ship` 内置的 QA 验证步骤通过后，`/do-ship` 才能继续。

如果某个 skill 说“这次可以先跳过 Iron Law”——这就是在合理化。重来。

## 命名约定

- **gf-do** —— 项目名、仓库名、安装目录。`gf-` 前缀是作者命名空间标识。
- **Do** —— 方法论名称，在正文和 Iron Law 说明中作为简称使用。
- **`/do-*`** —— standalone slash command。仓库名保留作者标识；命令面板保持简短。
- **`do-*`** —— YAML frontmatter 里的 skill `name:` 字段，和 slash command 完全一致。
- **`docs/do/`、`.do/`** —— 内部文件路径。短，不加 `gf-` 前缀。

这是刻意拆开的：**仓库名**（`gf-do`）长期承载你的作者标识，但**命令面板**（`/do-*`）保持短，因为你会经常输入。

## 这不是什么

- 不是 gstack 或 Superpowers 的 fork —— 它是一套借鉴两者 skill 结构的方法论。原始仓库是 upstream。
- 不是绕过任一框架纪律的方式。Do 更严格，因为它叠加了两边的 Iron Law。
- 不适合很小的 patch。修 typo 就直接改文件。Do 从“构建一个 feature”这种复杂度开始体现价值。

## 致谢

- **Superpowers** by Jesse Vincent / Prime Radiant — MIT — https://github.com/obra/superpowers
- **gstack** by Garry Tan — MIT — https://github.com/garrytan/gstack

gf-do 和两个 upstream 一样，使用 MIT 协议发布。
