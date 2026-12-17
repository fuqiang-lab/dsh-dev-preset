# dsh-dev-preset

<img src="./assets/readme/hero.svg" width="100%" alt="dsh-dev-preset：给 DeepSeek Harness 的编程开发预设。持久 shell、str_replace_editor 与 10 个随包技能。">

给 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）用的编程开发预设：**编程开发模式**（ID：`dev`）。工具面是持久 shell、`str_replace_editor` 和按需加载的开发技能。适合检查已有项目、做定向修改，再用测试或其他命令验证结果。

## 安装与启用

**在 DSH 中安装（推荐）：** 打开 **Plugins（插件） → Add plugin（添加插件）**，选择本仓库所在目录。插件管理器会复制该目录；安装或更新后重启 DSH。

**通过 profile 安装：** 将下面的 `<profile目录>` 替换为 profile 的实际路径，然后在 profile 的 `package.json` 中写入依赖和 bundle 配置。

```sh
npm install dsh-dev-preset --prefix <profile目录>
```

```json
{
  "dsh": {"profile": {"bundles": ["dsh-dev-preset"]}},
  "dependencies": {"dsh-dev-preset": "^1.3.0"}
}
```

也可以把依赖改为 Git 地址，保留 `dsh.profile.bundles`：

```json
{"dsh-dev-preset": "github:fuqiang-lab/dsh-dev-preset"}
```

安装后重启 DSH，再到**新会话**的预设选择器里选择「编程开发模式」。已有会话及其子 Agent 不会切换到新配置。此包通过 `preset-dev` 声明一个独立预设，不改内置 `minimal`；DSH 和该预设声明的其他插件需可从环境中解析。

## 工具怎么用

- **探索与验证用持久 shell。** 命令调用之间保留状态，可以读文件、运行检查。POSIX 使用 bash；Windows 使用 PowerShell，对应 `dsh-tool-pwsh-persistent`，用原生 Windows 路径和 `$env:NAME`。Windows 的终端条目仍写 `@deepseek-ai/dsh-terminal-bash`，但运行时方言是 `pwsh`。超时均为 5 分钟，失败后检查输出和退出码。
- **编辑文件用 `str_replace_editor`。** 查看或搜索走 shell，正式改动用它做定向替换、插入或创建；它直接调用宿主的文件系统服务 `ctx.fs`。这套预设没有开启独立的 `read`、`write`、`edit`；`tool-fs` 仅保留 `readImage: true`，由 `read_image` 读图。若更习惯独立的读写工具，可考虑内置 `standard`。
- **按需加载技能。** `skill` 提供工作流说明和按需读取的参考文档；不必一开始就执行每个技能的全部前置步骤。`compaction-basic` 支持上下文压缩，`command-compact` 提供 `/compact`。

`persona` 的前缀约定：回复先给结论，多步工作用编号步骤，每步只做一件边界明确的事；完成时说明做了什么、怎么试用。多步工作按阶段报告状态，错误直接说明原因与处理方式。对有界的后续行动给出具体建议，不为了结尾的形式跳过开始前的探索。

## 十个随包技能

每个技能以 `<name>/SKILL.md` 为入口，frontmatter 声明 `name` 和 `description`。选择「编程开发模式」时按需加载；外部技能的额外要求如下。

| 类别 | 技能 | 用途与条件 |
| --- | --- | --- |
| 开发质量 | `dsh-code-review` | 检查正确性、资源生命周期和安全风险，并对照仓库的 AGENTS 与架构决策记录。 |
| | `dsh-find-simplifications` | 根据证据找出死代码、重复逻辑与过重设施，为后续简化提供候选。 |
| | `dsh-pre-push-checks` | 为本次改动选出覆盖风险所需的最小检查集。 |
| | `dsh-prose-standard` | 按 DSH 项目的文字规范调整文档与注释。 |
| 包发布 | `npm-publish` | 处理 JS/TS 包的 `files` 白名单、发布令牌、2FA 和 registry 核对。 |
| 代码审查 | `open-code-review` | 通过外部 `ocr` CLI 审查 diff、PR、提交或分支，须单独配置模型 provider。 |
| | `open-code-review-delegate` | 也用 `ocr` CLI 读取上游文件和规则，但由宿主会话模型完成审查，无需另配 provider。 |
| 架构图 | `archify` | 把架构、流程、时序、数据流、状态、ERD 或类图做成可探索的独立 HTML，支持暗/亮色图和 SVG/WebM，另有耦合分析与重构导出。需 Node.js ≥ 18。 |
| | `archify-pr` | 为分支、diff、GitHub PR 或 GitLab MR 做审查图；静态图可选，需留意 GitHub Camo 对格式和链接的限制。这是按需工作流，与同级 `archify` 配套使用。 |
| README | `beautify-github-readme` | 重写 GitHub README，或制作主视觉、标题、示意图；强调有辨识度的克制造型和真实截图，不用虚构的使用证据。 |

## 前置条件与维护

- **外部审查和图示：** 两个代码审查技能都需要可用的 `ocr` CLI，并读取和修改所审查的代码或其他文件。`archify` 与 `archify-pr` 应保留上游目录结构，尤其要保留 `archify/bin/archify.mjs`；不要只拷走某一个 `SKILL.md`。图操作可用 `archify` 的独立解释页或审查图工作流，具体命令与浏览器检查以技能说明为准。
- **README 技能：** 审计使用 Python 3 标准库；可选的 GIF 动效还需要 Pillow、`ffmpeg` 和 `rsvg-convert`（macOS 可用 `sips`）。成品核验以实际画面为准；浏览器核验另需环境中有可用浏览器。
- **随包技能的位置和导入名：** 本 README 对应 **1.3.0**。`skills` 通过 `createRequire(baseUrl).resolve('dsh-dev-preset/package.json')` 定位安装位置，再扫描旁边的 `skills/`，并合并 `customSkillDirs`。1.1.0 起从 `@local/dsh-dev-preset` 改名；profile 的依赖键保持 `dsh-dev-preset`，否则技能路径可能解析失败。
- **修改预设：** `cordis.patch.yml` 的 `preset-dev` 是一个独立声明，其中含 `persona`、`tool-fs`、压缩组、终端组，以及后加的 `tool-str-replace-editor`、`skills`、`tool-skill`。调整回复风格是改 `persona.prefix`；加工具要保证在当前宿主可解析；加技能则放 `skills/<name>/SKILL.md` 并在 frontmatter 声明名称与描述。更改后重新安装 bundle、重启，再新建会话；如果预设是覆盖内置声明，按行替换意味着完整的 `config` 都须给出，失败后的诊断应保留。
- **不要直接照搬发布假设：** README 中的 `assets/readme/hero.svg` 只是仓库文档使用的本地画面，并非 `tool-fs` 或预设默认会发布的素材。`files` 白名单是否包含它们须另行核对。

## 许可与来源

本项目原创内容采用 [MIT](LICENSE) 许可。其他三个外部技能族保留上游的声明：

- `open-code-review`、`open-code-review-delegate`：来自 [alibaba/open-code-review](https://github.com/alibaba/open-code-review)，Apache-2.0。
- `archify`、`archify-pr`：来自 [tt-a1i/archify](https://github.com/tt-a1i/archify) v3.3.5，Apache-2.0；保留 `LICENSE`、`NOTICE`、`THIRD_PARTY_NOTICES.md`，上游仅供维护者使用的内部技能未收录。
- `beautify-github-readme`：来自 [oil-oil/beautify-github-readme](https://github.com/oil-oil/beautify-github-readme) 的 `ef7d9daf` 提交，MIT。

[包元数据](package.json) · [预设声明](cordis.patch.yml) · [问题反馈](https://github.com/fuqiang-lab/dsh-dev-preset/issues) · [随包技能](skills/)