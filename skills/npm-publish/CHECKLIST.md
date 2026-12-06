# npm 发布检查单

执行 `npm publish` 前逐项打勾。每一项对应一次真实故障。

## 打勾（发布前）

- [ ] `private` 已移除
- [ ] `name` 是真实可发布的名称（无 `@local/*` 占用前缀）
- [ ] `name` 未被占用，或占用者是用户本人
      → 占用者不是本人则停止并询问
- [ ] `license` 已声明
- [ ] 第三方内容有 `NOTICE` / `LICENSE` 且已进入 `files`
- [ ] `files` 是白名单，不是黑名单
- [ ] `npm pack --dry-run` 文件数、最大文件、顶层目录均符合预期
- [ ] `publishConfig.registry` 指向真实 registry（不是只读镜像）
- [ ] `publishConfig.access` 为 `public`（scoped 包必需）
- [ ] `repository` / `bugs` / `homepage` 已设置
- [ ] `npm whoami --registry=https://registry.npmjs.org/` 返回预期账号
- [ ] 账号开了 2FA 时，token 是勾选 "Bypass two-factor authentication" 的 granular token
- [ ] 改名过 → 全仓库检索旧名自引用（`require.resolve`、文档安装片段、示例配置）

## 打勾（发布后）

- [ ] `npm view <name> versions` 列出目标版本
- [ ] `npm view <name> dist-tags` 的 `latest` 指向目标版本
- [ ] `dist.fileCount` 与 dry-run 一致
- [ ] 干净目录 `npm install <name>@latest` 成功
- [ ] 消费方真实会用的入口/路径表达式解析成功
- [ ] `git diff origin/main --name-only` 等于预期文件集
- [ ] `.git/config` 内无 token 残留

## 时间预期

| 阶段 | 正常耗时 |
|---|---|
| `PUT` 返回 202 | 立即 |
| 元数据可查询 | 数十秒到数分钟 |
| 超过 5 分钟仍查不到 | 视为异常，查 npm 状态与发布日志 |

多次独立查询时换用新缓存目录（`--cache <新路径>`），否则会读到自己的旧答案。

## 常见错误对照

| 报错 | 真实原因 | 处理 |
|---|---|---|
| `ENEEDAUTH` | 无 token | 配 `//registry.npmjs.org/:_authToken` |
| `E403 ... bypass 2fa` | token 未豁免 2FA | 换勾选 bypass 的 granular token |
| `EPERM ... _cacache` | 缓存目录不可写 | 加 `--cache %TEMP%\npmcache` |
| 404 但配置显示镜像 | `replace-registry-host` 重写 | 显式传 `--registry=` |
| `cannot publish over previously published versions` | 该版本已存在 | 升版本号，不要反复重试 |
| publish 输出 `+ pkg@x.y.z` 但查不到 | 元数据未落地或未真正入库 | 按"时间预期"轮询，别直接报成功 |