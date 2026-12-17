# dsh-dev-preset

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="dsh-dev-preset：给 DeepSeek Harness 的编程开发预设。基于 minimal，追加 str_replace_editor 编辑器、10 个随包技能和 skill 工具；持久 shell 负责探索，编辑器负责改文件，技能按需加载。">
</p>

DeepSeek Harness（DSH）的 Agent 预设 bundle **「编程开发模式」**（preset id `dev`）：保留 `minimal` 的精简工具面，用持久 shell 探索和验证，用 `str_replace_editor` 改文件；10 个开发技能随包提供、按需加载。预设只组合 DSH 自带插件，没有额外的 npm 依赖。

## 安装

**前置：** 一份能加载第三方 bundle 的 DeepSeek Harness。安装后重启 DSH，在**新建会话**的预设选择器中选择 **编程开发模式**。

### 在 DSH 内添加（推荐）

- **从 npm：** 打开 **插件（Plugins） → 添加插件（Add plugin）**，输入 `dsh-dev-preset`。
- **从本地目录：** 把本仓库复制到任意位置，在同一个 **添加插件** 入口选择该目录。插件管理器会完成包装，不需要手工改 profile。

### 在 profile 中手动安装

**从 npm：** 运行下面的命令，再在 profile 的 `package.json` 中启用 bundle（若还没有）：

```powershell
npm install dsh-dev-preset --prefix <profile 目录>
```

```json
{
  "dsh": {
    "profile": {
      "bundles": ["dsh-dev-preset"]
    }
  }
}
```

**从 Git：** 在同一个 `package.json` 的 `dependencies` 中写入下面一行，并保留上面的 `dsh.profile.bundles` 配置：

```json
  "dsh-dev-preset": "github:fuqiang-lab/dsh-dev-preset"
```

改完后在 profile 中重装依赖并重启 DSH，再新建会话。依赖键必须保持为 `dsh-dev-preset`，否则预设里的随包技能路径会解析失败；1.1.0 起已从旧名 `@local/dsh-dev-preset` 改名，旧 profile 需要同步修改。

## 用它开发

装好后直接描述任务：探索和验证由持久 shell 完成，文件修改交给 `str_replace_editor`，需要时再加载随包技能。例如：**「用 `dsh-code-review` 审一下当前分支相对 `main` 的改动。」**

它面向「shell + 编辑器」的工作流；如果你想要常规的文件读写工具，直接用内置的 `standard` 或 `minimal`。

### 随包技能

- **`deepseek-harness` 工程流** — `dsh-code-review`（审查 PR）· `dsh-find-simplifications`（找有证据的简化点）· `dsh-pre-push-checks`（选覆盖本次改动的最小检查集）· `dsh-prose-standard`（按仓库规范写文档与注释）。先对齐仓库的 AGENTS.md、ADR 与质量门禁。
- **npm 发布** — `npm-publish`：按 `files` 白名单整理包，处理 token / 2FA，发布后到 registry 核对版本。
- **代码审查** — `open-code-review`（OCR 原生流水线，需独立模型 provider）· `open-code-review-delegate`（复用宿主会话的模型）。两者都需要本机 `ocr` CLI（`npm install -g @alibaba-group/open-code-review`，或安装上游 release 二进制），都能逐行审查改动、PR、提交与分支对比。
- **架构与改动图示** — `archify`（把架构、流程、时序、数据流、ERD 等画成可交互的独立 HTML，也能分析仓库耦合）· `archify-pr`（用图讲清分支、diff、GitHub PR / GitLab MR）。两者需 Node.js ≥ 18，不需要执行 `npm install`；必须保持同级目录且不能改名，`archify-pr` 会查找同级的 `archify/bin/archify.mjs`。
- **README 与视觉** — `beautify-github-readme`：重写 GitHub README，或只制作主视觉、分区标题、示意图等素材。审计脚本只用 Python 3 标准库；可选的 GIF 动效脚本另需 Pillow、`ffmpeg` 和 `rsvg-convert`（macOS 可用 `sips`）。

技能目录采用 `<name>/SKILL.md`，`references/` 由 `skill` 工具按需读取。它们由本预设自己的技能层注册，**只有选择「编程开发模式」的会话能看到**，同一 profile 的其他预设不受影响。`archify` 的 `finalize` 做浏览器检查时可使用本机 Chrome 或 Chromium；缺少浏览器时，`--browser-check` 会降级为诊断，不导致出图失败。

## 它改了什么

本包不修改内置 `minimal`，而是在 `cordis.patch.yml` 中用 `- insert:` 并列加入声明行 `preset-dev`：预设 id 为 `dev`，显示名「编程开发模式」，order `3`。相对 `minimal` 的改动如下：

- **改写 `persona`** — 回复规范：先给结论、编号步骤，最后给一个两分钟内可执行的动作。
- **追加 `tool-str-replace-editor`** — Claude Code 风格编辑器，写入走 Host 的 `ctx.fs`。
- **追加 `skills`、`tool-skill`** — 扫描本包的 `skills/` 目录并注册到本预设的技能层，提供 `skill` 加载工具。
- **保留 `tool-fs`、`compaction`、`persistent-shell`** — `read_image`、上下文压缩与 `/compact`、持久 shell。

**工具面**

- **可用：** 持久 shell（非 Windows 用 `bash`，Windows 用 `pwsh`，跨命令保留状态）、`str_replace_editor`、`read_image`、`skill`。
- **不启用：** `read`、`write`、`edit`、`glob`、`grep`。

### 平台与生效范围

- **终端：** `persistent-shell` 按 `process.platform` 在 `bash`（非 Windows）和 `pwsh`（Windows）两套之间互斥启用，同一时间只有一套在线；单次调用超时为 300000 ms（5 分钟）。上下文压缩与终端各自使用独立的隔离组。
- **生效：** 装在 profile 里的 bundle 重启后仍然可用，作用于该 profile。已有会话及其子 Agent 保持启动时的插件组合；安装、更新或重装后要**新建会话**才能选到新预设。
- **诊断：** 预设声明激活失败时仍会留在列表中并附诊断信息；修复声明后重新安装即可。

## 维护

```text
.
├── package.json        # npm 包清单
├── cordis.patch.yml    # 预设声明
├── skills/             # 随包技能（SKILL.md）
├── assets/readme/      # 主视觉（随 npm 包发布）
├── README.md
└── LICENSE             # MIT
```

- **改行为：** 改 `persona.prefix` 不会动工具集合，是风险最低的调整。
- **加工具：** 往 `plugins` 列表追加条目；插件名必须能在当前 DSH 安装或 profile 中解析，否则激活失败。
- **加技能：** 在 `skills/<name>/SKILL.md` 写好 YAML frontmatter（`name`、`description`）即可，不用改 `cordis.patch.yml`。重新安装 bundle 并新建会话后可见。
- **覆盖内置预设：** 需要按行 id 覆盖（例如 `preset-minimal`），并重述完整的 `config`——覆盖会整段替换，不会合并。
- **发布范围：** `package.json` 的 `files` 列了 `cordis.patch.yml`、`skills/`、`assets/readme/`、`LICENSE` 和 `README.md`，让主视觉随 npm 包一起发布。

## 许可与来源

本仓库原创内容以 [MIT](LICENSE) 许可发布。随包第三方技能按上游原样收录，保留各自已有的许可与声明：

- `open-code-review`、`open-code-review-delegate` 来自 [alibaba/open-code-review](https://github.com/alibaba/open-code-review)，Apache-2.0。
- `archify`、`archify-pr` 来自 [tt-a1i/archify](https://github.com/tt-a1i/archify) v3.3.5，Apache-2.0；`archify` 保留上游的 `LICENSE`、`NOTICE` 和 `THIRD_PARTY_NOTICES.md` 等声明，上游仅供维护者使用的内部技能未收录。
- `beautify-github-readme` 来自 [oil-oil/beautify-github-readme](https://github.com/oil-oil/beautify-github-readme) 的 `ef7d9daf` 提交，MIT。

[包元数据](package.json) · [预设声明](cordis.patch.yml) · [问题反馈](https://github.com/fuqiang-lab/dsh-dev-preset/issues) · [随包技能](skills/)
