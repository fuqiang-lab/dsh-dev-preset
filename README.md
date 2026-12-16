# dsh-dev-preset

DeepSeek Harness (DSH) 的 Agent 预设 bundle：**「编程开发模式」**（preset id `dev`）。

在内置 `minimal` 精简组合的基础上追加 `str_replace_editor` 编辑工具与随包提供的 `skills/` 技能目录，并把 persona 换成一组「先给结论、再列步骤」的输出规范。

## 预设概览

| 项目 | 值 |
| --- | --- |
| preset id | `dev` |
| 显示名 | 编程开发模式 |
| 说明 | 精简组合 + 编辑器：探索走持久 shell，改文件走 str_replace_editor |
| roster order | 3 |
| 包名 | `dsh-dev-preset`（npm） |
| 外部依赖 | 无，只组合 dsh 自带插件 |

## 插件组合

| 条目 | 插件 | 作用 |
| --- | --- | --- |
| `persona` | `@deepseek-ai/dsh-persona` | 角色前缀；`complete: true`，`includeRuntimeContext: false` |
| `tool-fs` | `@deepseek-ai/dsh-tool-fs` | 只开 `readImage`，不开 `read` / `write` / `edit` |
| `compaction` | group | `isolate: { compaction: true }`，内含 `compaction-basic` 与 `/compact` 命令 |
| `persistent-shell` | group | `isolate: { terminals: true }`，持久 shell，跨命令保留状态 |
| `tool-str-replace-editor` | `@deepseek-ai/dsh-tool-str-replace-editor` | 追加项：Claude Code 风格编辑器，落盘走 Host `ctx.fs` |
| `skills` | `@deepseek-ai/dsh-skill-filesystem` | 追加项：扫描本包 `skills/` 目录，注册到本预设的 skill 层 |
| `tool-skill` | `@deepseek-ai/dsh-tool-skill` | 追加项：技能目录与 `skill` 加载工具 |

### 平台分流

`persistent-shell` 组内四条按 `process.platform` 用 `!!js` 表达式互斥启用，因此同一时刻只有一个 shell 工具在线：

| 条目 | 生效平台 | 说明 |
| --- | --- | --- |
| `terminal-bash` / `persistent-bash` | 非 Windows | bash 方言，超时 300000 ms |
| `terminal-pwsh` / `persistent-pwsh` | Windows | `shellDialect: pwsh`，超时 300000 ms |

`!!js` 表达式由 `agent-preset` 的 group 标记原样保留，在各插件自身加载时才求值，不在本文件里执行。

## 与内置 `minimal` 的差异

内置声明位于 `@deepseek-ai/dsh-web-app` 的 `presets/minimal.patch.yml`，本 bundle **不修改**它，而是用 `insert` 插入一条独立声明，与 `minimal` 并列供会话选择。相对 `minimal` 有三处改动：

1. `persona.prefix` 换成「先给结论、再列步骤、结尾给一个两分钟内可执行的动作」的规范。
2. 追加 `tool-str-replace-editor`。
3. 追加 `skills` 与 `tool-skill`，让使用本预设的会话拿到 `skills/` 里的技能。

其余条目（`tool-fs`、`compaction`、`persistent-shell` 及其全部参数）与 `minimal` 逐字一致。

## 工具面

- 可用：持久 shell（bash 或 pwsh）、`str_replace_editor`、`read_image`、`skill`。
- 不可用：`read`、`write`、`edit`、`glob`、`grep`。

探索和验证走 shell，改文件走 `str_replace_editor`，技能按需用 `skill` 加载。如果你想要常规的读写工具，直接用内置 `standard` 或 `minimal` 更合适。

## 随包技能

`skills/` 是随本包发布的技能目录，通过预设内的 `skills` 行（`@deepseek-ai/dsh-skill-filesystem`）注册到**本预设自己的 skill 层**，因此只有选择「编程开发模式」的会话能看到它们；同一份 dsh 里的其他预设不受影响。

| 技能 | 用途 |
| --- | --- |
| `dsh-code-review` | 审查 deepseek-harness 仓库的 PR：先对齐 AGENTS.md、ADR 与质量门禁，再按正确性、生命周期、安全读 diff |
| `dsh-find-simplifications` | 找有证据支撑的简化点（死代码、重复、过度维护的基础设施），给出提案或小范围清理 |
| `dsh-pre-push-checks` | 推送前选择覆盖本次改动的最小测试与检查集，而不是反射式跑全量 |
| `dsh-prose-standard` | 按 deepseek-harness 的文档与注释规范写作、审查、删减散文 |
| `npm-publish` | 把 JS/TS 包可靠发布到 npm：白名单 `files`、token/2FA、发布后按 registry 核对版本 |
| `open-code-review` | 用 OCR 原生流水线审查改动、PR、提交与分支对比：逐行结论，默认解释已提交改动的影响 |
| `open-code-review-delegate` | 同样的 OCR 取文件与规则能力，但交给宿主 agent 的模型审查，不需要单独的 OCR provider |
| `archify` | 把架构、流程、时序、数据流、状态、ERD、类图等画成可交互的独立 HTML（明暗主题、动效、导出图片/SVG/WebM），也能做仓库耦合与重构范围分析 |
| `archify-pr` | 用架构/流程/时序图讲清分支改动、`git diff`、GitHub PR 与 GitLab MR，可把 Camo 安全的双主题图附到 PR 上 |
| `beautify-github-readme` | 把 GitHub README 改造成完整且贴合项目主题的视觉故事，或只制作 SVG 主视觉、分区标题、徽章、示意图与可选的 GIF 动效素材 |

技能目录按 `<name>/SKILL.md` 组织，`references/` 里的资料由 `skill` 工具按需加载。技能根目录由预设里的 `!!js` 表达式从 profile 的 `node_modules` 里按包名 `dsh-dev-preset` 解析出本包位置（与内置 `standard` 预设同一写法），所以换机器、换安装方式都不需要改路径——但 profile 里的依赖键必须与包名一致。

其中 `open-code-review` 与 `open-code-review-delegate` 来自上游 [alibaba/open-code-review](https://github.com/alibaba/open-code-review)，按 Apache-2.0 原样收录；本包其余内容为 MIT。这两个技能要求本机装了 `ocr` CLI（`npm install -g @alibaba-group/open-code-review` 或装 GitHub release 二进制），`open-code-review` 还需要配置独立的模型 provider，`open-code-review-delegate` 不需要。

`archify` 与 `archify-pr` 来自 [tt-a1i/archify](https://github.com/tt-a1i/archify) v3.3.5，按 Apache-2.0 原样收录（各自目录内的 `LICENSE`、`NOTICE`、`THIRD_PARTY_NOTICES.md` 保留上游原文）。两个技能整目录自带实现，运行时只需要 Node.js ≥ 18，不执行 `npm install`；`archify-pr` 的包装 CLI 会自动在同级目录找到 `archify/bin/archify.mjs`，因此两个技能必须一起安装、目录名不能改。上游仓库里 `.agents/skills/` 下的 4 个技能是它自己的维护者工具（frontmatter 标了 `internal: true`，且引用了上游仓库相对路径），未收录。

`beautify-github-readme` 来自 [oil-oil/beautify-github-readme](https://github.com/oil-oil/beautify-github-readme) 的 `ef7d9daf` 提交，上游以 MIT 许可发布，技能目录保留原文件与上游 `LICENSE`。改写 README 的审计脚本只用 Python 3 标准库；可选的 GIF 动效脚本另需 Pillow、`ffmpeg` 与 `rsvg-convert`（macOS 可用 `sips`），混合 SVG 构图所需的图像生成能力取决于当前会话可用的技能。

`finalize` 的 browser-check 需要本机 Chrome 或 Chromium；缺浏览器时 `--browser-check` 会降级为诊断而非出图失败。

## 安装

### 方式一：从 npm 安装（推荐）

```powershell
npm install dsh-dev-preset --prefix <profile 目录>
```

或在 profile 的 `package.json` 里把本包加为依赖，并在 `dsh.profile.bundles` 中启用：

```json
{
  "dsh": {
    "profile": {
      "bundles": ["dsh-dev-preset"]
    }
  },
  "dependencies": {
    "dsh-dev-preset": "^1.2.0"
  }
}
```

也可以在 DSH 的 **插件（Plugins）** 里选 **添加插件（Add plugin）**，直接输入包名 `dsh-dev-preset`。

### 方式二：作为 profile 的 git 依赖

依赖键必须与包名 `dsh-dev-preset` 一致，否则预设里的技能路径解析会失败：

```json
{
  "dsh": {
    "profile": {
      "bundles": ["dsh-dev-preset"]
    }
  },
  "dependencies": {
    "dsh-dev-preset": "github:fuqiang-lab/dsh-dev-preset"
  }
}
```

1.1.0 起包名从 `@local/dsh-dev-preset` 改为 `dsh-dev-preset`（npm 发布名），旧 profile 里的依赖键需要一并改名。

### 方式三：直接装本地目录

把本目录复制到任意位置，在 DSH 的 **插件（Plugins）** 里选 **添加插件（Add plugin）**，选择该目录。包装过程由插件管理器完成，不需要手工改 profile。

用前两种方式安装后，在 profile 目录重新安装依赖并重启 DSH，新会话即可选择本预设。

## 生效范围

- 装在 profile 里，**影响该 profile 的所有会话**，重启后仍然存在。
- 已经创建的会话及其子 Agent 保持启动时的插件组合；改动只在**新建会话**的预设选择器里体现。
- 预设声明激活失败时仍会留在列表中并附带诊断信息，修好文件后重装即可。

## 目录结构

```
.
├── package.json        # 包清单；dsh.bundle.patch 指向下方文件
├── cordis.patch.yml    # 预设声明：minimal 组合 + 编辑器 + 随包技能
├── skills/             # 随包技能：<name>/SKILL.md（可选 references/、bin/）
├── README.md           # 本文件
└── .gitattributes      # 固定 LF，避免 YAML 被转成 CRLF
```

`.gitignore` 有意不提交，本机忽略规则放在 `.git/info/exclude`。

## 修改建议

- 改 `persona.prefix` 是调整行为最低风险的方式，不会动工具集合。
- 想加工具就往 `plugins` 列表里追加条目；插件名必须能在 dsh 安装或 profile 里解析到，否则激活失败。
- 加/改技能只需在 `skills/<name>/SKILL.md` 里写 YAML frontmatter（`name`、`description`），不需要改 `cordis.patch.yml`；新增目录后新建会话即可看到。
- 想整体替换内置预设（而不是并列新增），把 `- insert:` 换成按行 id 覆盖，例如 `- id: preset-minimal`，并且必须重述完整的 `config`——覆盖会整段替换，不会合并。
- 改完要重装 bundle 并新建会话才能看到效果。
