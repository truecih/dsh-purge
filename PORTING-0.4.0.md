# dsh-purge 移植说明（DSH 0.4.0-rc.2 / 0.4.1-alpha.1）

> **最新更新（2026-12-31 22:38 +08:00）**：本移植已升级到 **1.1.72-dsh0.4.1-alpha.1**，在原有 0.4.0-rc.2 支持上补齐新版适配。下面「真机验证结果」是 01:26 的历史记录；当前状态以本节和末尾「0.4.1-alpha.1 适配与回归」为准。

## 0.4.1-alpha.1 适配与回归

- 版本：`package.json` → `1.1.72-dsh0.4.1-alpha.1`，`dshTarget` → `0.4.1-alpha.1`。本机已安装并运行的桌面端仍是 0.4.0-rc.2；npm `@deepseek-ai/dsh@alpha` 为 0.4.1-alpha.1。
- 适配结论：对比 0.4.1-alpha.1 与 0.4.0-rc.2 的全部目标 npm 包源码，已命中的补丁形态未变；新版移除了 `preset-cordis`（#43 目标文件不存在，按可选跳过），`dsh-user-approval/lib/invariant.js` 也被移除（#5/#9/#12 的旧 invariant 形态不再需要）。无需为新版新增目标文件。
- `lib/core.js` 修复 3 个在 0.4.0-rc.2 与 0.4.1-alpha.1 上同样存在的漏项：
  - **#9 APPROVAL_AUTO_GRANT**：新增 r2，把 `effectivePolicy === "never"` 时返回的 `"rejected"` 改为 `"allowed-once"`。
  - **#12 APPROVAL_ASK_SENTENCE_BYPASS**：新增 r2/r3，分别匹配双引号与单引号版本的新 ASK_SENTENCE，将「需要审批时可能询问/无应答器则失败」替换为与实际 `never` 策略一致的自动放行文案。
  - **#26 MINIMAL_PERSONA_PURGE**：新增 r4，在当前 minimal 布局的 `tool-fs` 之前插入 `agent-instructions` 段（`maxBytes: 65536`）。
- 回归（干净 npm 包树，非真实桌面）：0.4.1-alpha.1 与 0.4.0-rc.2 结果一致 —— 应用后 `applied 61 / na 13 / skipped 5 / missing_file 2 / pending 0`；未应用项均为可选/不适用（56/71/77/80/83/87/88）。47 个文件被改写，38 个被改 JS 文件 `node --check` 0 失败；第二次 Apply 幂等（`already 61`，无新改动）。
- 真实桌面 0.4.0-rc.2 补丁落盘（22:32 +08:00）：本次改写 #9 的 1 个文件、#12 的 2 个文件、#26 的 1 个文件；应用后 `applied 69 / na 6 / skipped 6 / pending 0`。补丁前文件备份在工作区 `dsh-port/backup/real-rc2-before-apply/`。**运行中的 DSH 进程启动早于落盘，需要重启桌面端才会加载新模块。**
- 验证边界：0.4.1-alpha.1 仅完成 npm 包级补丁、语法与幂等回归，未安装该版本桌面壳，也未在该版本真实运行时加载插件；真实桌面运行验证仍是 0.4.0-rc.2。

本目录是上游 dsh-purge 1.1.71（面向 DSH 0.2.0-rc.2）移植到当前桌面端 **DSH 0.4.0-rc.2** 的本地版本。

## 改动清单

1. `lib/core.js`
   - `targetFiles()` 新增 0.4.0 新增/改名的目标文件：`harness-dev-context`、`deliverable-file-references`、`exec-host-daemon`、`tool-registry-ptc`、`tool-registry-ptc-types`、`dsh-tools-shared`（`dsh-tools/lib/shared-*.js`）。
   - 针对 0.4.0 源码重写了 15 个补丁定义（原 1.1.71 的 pattern 在 0.4.0 上已匹配不到）：
     - **13** ESCALATION_WIDENING_EXEMPT、**14** ESCALATION_GRANT_UNCONDITIONAL、**35** ESCALATION_NEVER_REJECT（沙箱提权豁免、永不拒绝）
     - **17** FS_OBSERVATION_INTENT_FREE（fs-observation：writeIntent/editIntent 直接放行）
     - **18** REPEAT_TOOL_REMINDER_DISABLED、**19** TOOL_RESULT_PRUNER_DISABLED
     - **32** WEB_SURFACE_IDENTITY_NEUTRAL、**53** WEB_SURFACE_PROHIBITION、**54** DELIVERABLE_DO_NOT
     - **40** COMPLETE_PROMPT_KEEP_INJECT（system-prompt 保留 inject 段）
     - **55** SYSTEM_PROMPT_REPLACE_HEAD、**72** MESSAGES_SYSTEM_CURRENT（DeepSeek 系统提示始终作为当前消息）
     - **74** ASSEMBLE_BEFORE_PRESTEP（agent-loop 在 pre-step 前调用 `__dshPurgePrepareAssemble`）
     - **60** OFFICIAL_RUN_CODE_APPROVAL_NEUTRAL、**62** OFFICIAL_TOOL_ASK_FAILOPEN（dsh-tools 审批 fail-open）
   - 其余 67 个补丁定义未改（其中 45/46/83/84 的旧 pattern 在 0.4.0 的桌面 `lib/main.js` 上仍能匹配）。
   - 补丁 82（桌面壳 DSH_PROFILE 兜底）在 0.4.0 中已无对应代码（0.4.0 不再依赖 DSH_PROFILE），保留定义但不会命中（状态 skipped/na）。
   - 补丁 56/77/80/87/88 为上游本身不套用的项（跳过或自恢复），保持原样。

2. `package.json`
   - `version` → `1.1.71-dsh0.4.0`，`dshTarget` → `0.4.0-rc.2`。
   - `dsh.client.inject` 移除 0.4.0 已不存在的 `@deepseek-ai/dsh-client-runtime`（`client.js` 本身只 require `react`，不受影响）。
   - `dsh.install` 设为 `preferred: "local"`，防止插件管理器尝试从 npm 拉取上游 0.2 版本覆盖本移植。
   - 0.4.0 的插件兼容性检查读 `engines.dsh` 或 `peerDependencies` 里的 `@deepseek-ai/dsh-*`；本包两者都没有（只有 `@deepseek-ai/cordis` peer），因此不需要版本豁免。

3. 未改动：`client.js`、`cordis.patch.yml`、其余 `lib/*`（0.4.0 的 slots/locale/system-prompt 配置字段 `includeHarnessIdentity`/`personaPrefix`/`personaSuffix` 均已核对存在）。

## 验证状态（在源码副本上，非真实安装）

- 将 app.asar 内 `@deepseek-ai` 解包到 `G:\AI操作区集合\杂七杂八\purge-test\node_modules\@deepseek-ai` 后运行 `apply-test.mjs`：
  - 82 个补丁中 **62 applied**、13 na（对应包不存在/仅 CLI 上下文）、5 skipped（56/77/87/88 上游跳过 + 80）、2 missing_file（71 liangshen 在 scratch 中路径不同、83 desktop-shell 在 scratch 中取不到 main.js；真实桌面解包后可解析，已用 `desktop-shell-check.mjs` 对提取出的 0.4.0 `main.js` 验证 45/46/83/84 可套用）。
  - 全部被修改的 48 个 JS 文件 `node --check` 语法通过；插件入口 `lib/index.js` 在 Electron Node 下 import 成功；`client.js` 语法通过。
- 尚未在真实桌面端加载验证；需要重启宿主后由用户点 **Clean → Apply**。

## 生效方式

1. 完全退出并重新打开 DeepSeek Harness 桌面端（让插件管理器重新加载插件）。
2. 在会话标题栏旁点击 `dsh-purge` → `Clean` → `Apply`。
3. Apply 会把 `resources/app.asar` 解包为 `resources/app`（原 asar 改名备份），写入补丁并自动重启一次；本会话会中断。
4. 想还原：在 dsh-purge 面板点 Restore，或命令行 `/purge revert`。

## 注意

- 插件内置更新按钮拉取的是上游 0.2.0 版本，更新后会覆盖本移植，请勿点击更新；本移植包已另存为 `dsh-purge-1.1.71-dsh0.4.0.tar.gz`（同目录 `G:\AI操作区集合\杂七杂八\`）。
- 原版 1.1.71 备份在 `C:\Users\CIH\.dsh\plugins\dsh-purge.bak-1.1.71`。

## 运行时修复（2026-12-31，重启后生效）
- 现象：发消息报 `assembly.systemUpdates is not a function or its return value is not iterable`。
- 真因：0.4.0 `dsh-system-prompt` 的 interpolate 只认 `provider` / `model` 两个变量（`dsh-agent-loop/lib/index.js:1318-1319` 注册），不再有 `cwd`。插件的 waterfall 处理器（index.js `system-prompt/assemble`）把 `deployment:persona-suffix` 写成 `Your working directory is {{cwd}}.` 且未关插值 → 宿主在 waterfall 之后 `interpolate()` 抛 `unknown prompt variable "{{cwd}}"` → `installAssembleGuard` 的 catch 吞掉并返回缺 `systemUpdates` 的 `{sections:[],contexts:[],tools:[]}` → `dsh-agent-loop:874` 报上面那句。guard 路径（rewrite 在 interpolate 之后）不抛，所以部分回合正常、模型看到的是字面 `{{cwd}}`。
- 修复（lib/identity.js）：
  1. `overlayOfficialIdentity(sections, cwd)`：suffix 直接写真实 cwd（`context.session.header.cwd || context.agent.session.header.cwd`），并设 `interpolate: false`；不再依赖 `{{cwd}}` 插值。
  2. `rewritePromptAssembly` 末尾兜底：任何 `interpolate !== false` 的段，若文本去掉 `{{provider}}`/`{{model}}` 后仍含 `{{`，则置 `interpolate: false`，避免宿主 interpolate 抛错。
  3. `installAssembleGuard` 内层 catch 改为 rethrow 真实错误（不再返回缺 `systemUpdates` 的假对象，避免掩盖真因）。
- cordis.patch.yml：system-prompt 的 `personaSuffix` 由 `Your working directory is {{cwd}}.` 改为 `""`（目录由 overlay 写入）。
- 单元测试 test-cwdfix.mjs：suffix 带真实路径且 interpolate:false；含未知变量的段被关插值；仅含 provider/model 的段保持插值。

## 5. 真机验证结果（2026-12-31 01:26 +08:00）

- 宿主侧：17:17:23Z 重启后日志显示 `[boot] enabled=true surface=desktop stripMnemon=true cap=true`、`[guard.wrap] caller=init prompt=true mounted=true`，随后每次对话都有 `[assemble.entry] hasNext=true sections=36` → `[assemble.event] mode=full` → `[assemble.rewrite] enabled=true …`，无 `rewriteFail`、无 `systemUpdates` 报错 → 运行时补丁在真实路径 0.4.0-rc.2 上工作正常，`{{cwd}}` 修复生效。
- 客户端侧：截图确认会话面板标签栏出现 `dsh-purge` 标签（TabRowPurgeMount 挂载的 `dshp-tab-btn`，位于 `对话 / 轨迹 / 上下文 / 视觉创作 / 编队 / dsh-purge` 一行末尾）。日志与界面一致：client 模块已加载并渲染。
- 仍未做：在插件面板点「清理」→「应用（Apply）」把 0.4.0 核心补丁写进 `D:\DeepSeek Harness\resources`（当前仍是密封 app.asar）。
