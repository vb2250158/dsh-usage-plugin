# 更新日志 / Changelog

## 2.0.0-fork.6 (2026-12-26)

- Web 客户端的用量轮询使用 Cordis 标准定时器，面向 DSH 0.4.0-alpha.2。
- Web client usage polling uses the Cordis standard timer service for DSH 0.4.0-alpha.2.

## 2.0.0-fork.5 (2026-12-23)

- 插件安装清单新增 Cordis 4.2.2-alpha.3，保留原版本范围。
- The plugin manifest now accepts Cordis 4.2.2-alpha.3. Previous version ranges remain in the manifest.

## 2.0.0-fork.4 (2026-12-23)

- 插件安装清单新增 DSH 0.4.0-alpha.1、Cordis 4.2.2-alpha.1，保留原版本范围。
- The plugin manifest now accepts DSH 0.4.0-alpha.1, Cordis 4.2.2-alpha.1. Previous version ranges remain in the manifest.

## 2.0.0-fork.3

- Write each observed usage snapshot once after admitting legacy records, and await the saved ledger before completing the observation.

## 2.0.0-fork.2

Unload closes API and SSE admission, removes routes and waits for admitted initialization, request, event and persistence work before closing the HTTP dispatcher. Running model streams remain owned by their callers; usage from a stream still running at unload is not recorded by the unloaded plugin.

卸载时关闭 API 和 SSE 入口、注销路由，并等待已接收的初始化、请求、事件和持久化工作完成后关闭 HTTP 代理。仍在运行的模型流继续由调用方控制；卸载时尚未完成的流不会再由本插件记录用量。

## 2.0.0-fork.1

Unload now settles admitted price synchronization through its final history write before releasing the HTTP dispatcher, and rejects new writes after disposal starts.

Merged upstream v2 calendar, multi-currency balance and in-process HTTP fixes. Added revision-based polling, projection/overview reuse and bounded price history. Retained the universal OpenRouter USD catalog, captured cache-write prices, customized statistics dashboard, skill slot and public session navigation. The upstream fixed CNY tariffs and replacement dashboard do not override these fork features.


## 1.24.0 (2026-11-01)

- Adopt upstream v2.0.0 trend-chart date ticks (`trendDateTicks`, 8px spacing, endpoints first) and its `test/trend-ticks.test.js`; drop the fork's own tick layout.
- Port upstream's `isDeepseekProvider` prefix match so `deepseek-account` (and any `deepseek-*`) is recognized; DeepSeek-provider records now resolve to the `deepseek/<model>` OpenRouter entry before generic name matching.
- 采用 upstream v2.0.0 的趋势图日期刻度实现及其测试，移除 fork 自己的刻度逻辑；移植 upstream 的 provider 前缀识别，`deepseek-account` 等官方通道记录优先按 `deepseek/<模型>` 计价。

## 1.23.5 (2026-10-20)

- Keep price snapshots in the host observer scope. Stream completion and search-event recording no longer raise a ReferenceError or mask the original provider error.
- 修复价格快照函数误嵌套：模型流结束和搜索调用统计不再抛出 ReferenceError，也不会掩盖原始服务商错误。

## 1.23.4 (2026-10-20)

- Merge upstream atomic persistence, stable record identity, captured prices and search-backend call estimates. Keep the universal USD catalog and themed dashboard. Prices are captured for new calls; historical records without a compatible currency snapshot retain the existing pricing behavior. Explicit repricing clears snapshots. Estimated records are labeled in tables and PNG exports in both languages.
- 合入原子持久化、稳定记录标识、调用时价格快照和搜索后端估算记录；保留通用美元目录及当前面板。新记录冻结当时价格，旧记录维持原有计价；显式重计价会清除快照，估算记录在中英文表格与图片导出中显示标记。

## 1.23.3 (2026-10-07)

- 趋势图按 Canvas 实测日期文字宽度选择横轴刻度，优先保留首尾日期，避免末尾相邻日期重叠或越出绘图区。
- Select trend-axis date ticks by measured text width, reserve endpoint labels and keep dates inside the plot.

## 1.23.2 (2026-10-07)

- 图表文字与网格读取宿主主题 token，提升浅色主题可读性；次级导航使用当前页语义，避免与主题的切换按钮样式冲突。修正会话排行重复的 Token 单位。保留已发布的紧凑插件图标。
- Read chart label and grid colors from host theme tokens, separate page navigation from toggle styling, and remove the duplicate Token unit in conversation rankings. Retain the compact plugin icon.

## 1.23.1 (2026-10-07)

- 保留新版统计面板，并缩小插件图标约三分之一。
- Preserve the new statistics dashboard and reduce plugin icon artwork by one third.

## 1.23.0 (2026-10-07)

- 重排统计页面：所选范围、核心指标、趋势与模型占比优先，本月摘要和明细分开呈现。使用宿主主题色、标准筛选组件与响应式布局。
- 简化重复 Token 卡片，将明细、导出和数据管理折叠展示；清空记录增加确认与取消。
- Reorganize statistics around the selected range, key metrics and charts, with separately labeled monthly context. Use host theme tokens and standard controls, reduce duplicate Token cards, and confirm before clearing records.

## 1.22.2 (2026-10-07)

- 为插件列表提供中英文名称与说明，并发布独立的 SVG 图标。
- Publish English and Chinese plugin display metadata and a dedicated SVG icon.

## 1.22.1 (2026-10-06)

- 会话链接使用 DSH 0.2 的官方 `uiWorkspace.openSession` 导航，并声明所需客户端服务；从统计页面跳转后关闭设置。
- Session links use DSH 0.2's public Workspace navigation service and close Settings after opening the conversation. Declare the required client service in the package and plugin metadata.
- 显式等待浏览器 Timer 服务激活，保证页面自动刷新不依赖插件加载顺序。
- Require the browser Timer service before mounting usage pages so automatic refresh does not depend on plugin load order.

## 1.22.0 (2026-10-06)

- 设置入口改为“使用情况统计”，在“用量与消耗”和“Skill 使用”标签中组合两个插件的页面；用量图表、日期筛选、导出和会话跳转保持可用。
- Settings now opens Usage statistics with Usage & Cost and Skill usage tabs. Existing charts, date filters, exports and session navigation remain available.
- 公开 `settings.usage-statistics.tab` 子槽；已访问标签保留本地界面状态，隐藏页暂停轮询。独立安装时仍可查看用量。
- Publish the feature-owned tab slot; retain visited pages and pause hidden-page polling. Usage remains available without the Skill statistics plugin.

## 1.21.5

- Align maintenance lockfiles and peer versions with the DSH 0.2 runtime.

## 1.21.4

- Update DSH compatibility requirements and interfaces for 0.2.1-alpha.1.

`dsh-usage-plugin` — DeepSeek Harness 用量与消耗插件（本机 fork，原 `@feiyang666/dsh-usage-plugin`）

本文件按版本记录每一次更新的详细内容（新功能 / 优化 / 修复 / 界面 / 性能）。每次发布到 GitHub 时，请据此填写「版本发布」（GitHub Releases）的更新说明。

> 版本规范：本插件按「语义化版本」递增，`主.次.补丁`。功能新增/界面变化 → 升次版本（x.y.x → x.y+1.0）；仅 bug 修复 → 升补丁。

---

## v1.21.3 (2026-09-20)

- 移除消息底部重复的 token 用量入口，保留宿主的本轮用量明细和插件的「用量与消耗」统计页。
- Remove the duplicate message-footer token action; retain the host turn-usage details and the plugin Usage & Cost pages.

## v1.21.2 (2026-09-16) — 修掉弹窗一展开就崩，并把渲染逻辑提成可测的纯函数

### 修复 / Fixes

- **展开消息尾巴上的胶囊会让整个弹窗渲染失败。** `turnStats()` 里引用了 `msgTime` 和
  `stepStart` —— 这两个名字只存在于 `turnWindowFrom(msgTime, stepStart, turnStart)` 的
  **形参表**里，并不在组件作用域。JS 到运行时才炸，且只在「本轮有数据 + 展开弹窗」这条
  路上炸：用户看到的是点了没反应、面板空白，控制台一条
  `ReferenceError: msgTime is not defined`，堆栈落在
  `slot entry crashed in 'conversation.chat.assistant-actions'`。

  这个引用从 v1.14.0（首次引入消息底部 token 弹窗的那版）就在，一直没被发现——因为静态检查
  看不见（合法的标识符写法），而它需要真实数据才会走到。

  修法：本轮耗时改为「本轮窗口终点 − 该步起点」，两个值都在作用域内，语义等价（本轮耗时
  本来就是该轮完成时间减去本轮起点）。

### 变更 / Changes

- **弹窗内容提成模块级纯函数 `renderTokenPanel(view)`。** 这段原先是组件内的闭包族
  （`stat` / `cacheBar` / `models` / `turnStats` / `summary` / `body`），依赖全靠词法作用域
  兜着，写错一个名字编译器与 lint 都拦不住——上面那个 bug 就是这么来的。现在依赖全部显式
  列在 `view` 上，可以脱离 React 直接渲染到底。

### 测试 / Tests

- 新增 `test/client-render-smoke.test.js`：5 条用例，直接喂 `view` 把弹窗渲染一遍。
  除了钉住这次的 `ReferenceError`，还覆盖四种非就绪状态（loading / error / nowindow /
  无数据）与零消耗、缺时间窗两条边界。
- 其中一条同时断言压缩值与 `title` 上的精确值（`213K` 与 `213,363`）：光看压缩值，
  「重复计入 reasoning」的 `213,468` 会被压成同一个 `213K`，撞上去看不出问题。
- 全量 69 例通过。

---

## v1.21.1 (2026-09-16) — 胶囊与官方数字对齐：修掉 token 口径的两处偏差

### 修复 / Fixes

- **胶囊数字与官方 `用量` 不再对不上。** 同一行里插件报 903K、官方报 897K，差别不在
  「本轮还是累计」这个语义上（位置本来就定了语义：composer 下方是整场会话，消息尾巴是
  那一轮），而是同一批记录被算成了两个数。两处口径修正后两边相等：

  1. **显示总量重复计入了 reasoning。** 数据源已把 reasoning 含在 `outputTokens` 内
     （本机 9533 条记录中 reasoning 恒小于等于 output，是子集而非并列项），旧实现又单加了
     一次 `reasoningTokens`。现在 `displayTotal = 计费输入 + outputTokens`，
     reasoning 只作为明细展示，不进合计。

  2. **缓存命中率的分母漏了 cacheWrite。** 分母原本是 `cacheRead + input`，而官方
     `TokenUsageProjection` 的三个输入桶是互斥的：`uncachedInputTokens` + `cacheReadTokens`
     + `cacheWriteTokens`。DeepSeek 系 provider 下 `cacheWriteTokens` 恰好等于 `inputTokens`，
     量级是分母的三分之一。按本机全量记录对照，错误口径 97.92% vs 正确口径 95.92% ——
     **差整整两个百分点**，且系统性地把命中率往高里报。

### 变更 / Changes

- **弹窗里「本轮」在前、「本会话」在后。** 胶囊挂在消息尾巴上，展开第一眼该是本轮明细；
  会话累计移到末尾并明确标注为「本会话累计」，英文 `Session total`。原先叫「对话累计」，
  措辞上把「会话」说得像「这一轮对话」，正是混淆的来源。

- **口径只在服务端定义一次。** `computeAgg` 由 `apply()` 内的闭包提升为模块级具名导出，
  客户端两处求和改为直接读后端算好的 `displayTotal` / `hitRate`，不再在前端重算 ——
  两份实现迟早会漂移，这次就是。

### 测试 / Tests

- 新增 `test/token-accounting.test.js`：6 条用例，用真实量级的合成数据钉住上面两个口径
  （reasoning 不进合计、分母含 cacheWrite、全命中读 100、无计费输入读 0 而非 NaN、
  空窗口归零、reasoning 不超过 output）。测试直接 import `computeAgg`，测的就是界面跑的那份。
- `test/client-i18n.test.js` 增加一条：分段标题 `本轮明细` / `本会话累计` 在英文环境下必须
  各自有词条 —— `t()` 缺词条是静默回落中文、不会报错，只能靠用例钉。

---

## v1.21.0 (2026-09-16) — 包名改回自有命名，脱离上游身份

### 变更 / Changes

- **npm 包名由 `@feiyang666/dsh-usage-plugin` 改为 `dsh-usage-plugin`**。那个 scope 是原作者的
  个人账号，而这份 fork 早已由我们独立维护（仓库 `vb2250158/dsh-usage-plugin`、自有价格表、
  自有本地化与界面改动）。继续挂着别人的 scope，只会让「改的是谁的插件」说不清；本机其它
  插件（`dsh-opencode-go-usage`、`dsh-chat-enhancement`）都是无 scope 命名，现在这里也一致了。

- **仓库同时脱离 GitHub fork 网络**（Settings → Danger Zone → Leave fork network），提交历史保留。
  `package.json` 的 `dsh.upstreamRepository` 与 `upstream` remote 照旧指向
  `feiyang-dev/dsh-usage-plugin` —— 上游归属与后续合并能力都还在，只是不再算「分叉」。

### 升级 / Upgrade

包身份变了，profile 的依赖键随之改变（`@feiyang666/dsh-usage-plugin` → `dsh-usage-plugin`）。
本机按共享清单重新 Import 即可：同步器会移除旧键、写入新键，无需手工改文件。

- **用量数据不受影响**：记录与导出目录用的是 `dsh-usage` / `dsh-usage-data`，名称里没有包名。
- `cordis.patch.yml` 的行 id 仍是 `usage-plugin`，`/usage/api` 路由、设置页「用量与消耗」入口、
  各类 slot 注册 id 全部不变。

### 备注 / Notes

- 客户端模块 id（`lib/client.js` 的 `window.__ModuleLoader__.load({ id })`）同步改名，浏览器会按
  新 id 重新加载，不会命中旧的模块缓存。
- 命名对账：私库 `config/plugins.json` 的 `name` 与 `dsh-environment-sync` 的 `catalog.json`
  `packageName` 必须等于 package.json 的 `name`，两处一并同步。

---

## v1.20.1 (2026-09-16) — 消息胶囊改报本轮，不再冒充会话累计

### 修复 / Fixes

- **胶囊上的数字现在是本轮，而不是整场对话累计。** 消息底部那枚
  `886M tok · 缓存命中 99%` 读的是「本轮」时间窗，可这个窗口一直是空的：客户端从
  `snap.chat.nodes` 取消息完成时间与步骤起点，而 `SessionSnapshot` 上根本没有 `chat`
  字段（对话快照由 ui-conversation 的 view 层装配）。`from`/`to` 双双为 0 时宿主不做时间
  过滤，返回的正是整场累计 —— 同一行里插件胶囊报 886M、官方 `用量 4.4M tok` 报 4.4M，
  两个数差了两百倍。

- **改用官方标准 hook `useChat`，窗口取整轮。** 快照入口换成 ui-chat 经 `uiSession.provide`
  提供的 `useChat`（值为 `ChatSnapshot`：`nodes` 是带 `values()` 的 keyed store，
  `timeline.turns` 给出每个 Turn 的起止）。窗口优先取整轮（`turn/start` → 该消息完成时间），
  退一步用所在步骤起点，再退一步用消息完成前 5 分钟。

- **取不到窗口时不再回退成累计。** 三者全无时胶囊显示 `—`，弹窗写明「本轮时间窗不可用」。
  旧版会退回 `conversation` 累计，把会话总量当成「本轮」——那比空着更糟。

### 备注 / Notes

- 读数只返回数字：hook selector 每次返回新对象会让 `useSyncExternalStore` 反复重渲染，
  所以三个字段各查一次快照，而不是返回一个对象。
- 遍历与窗口合成抽成纯函数 `turnWindowField` / `turnWindowFrom`，挂在 `exports.__turnWindow`
  测试面上。新增 `test/token-window.test.js` 7 个用例覆盖字段来源、缺 timeline、messageId
  不匹配、SessionSnapshot 形状（旧 bug 的前提）与窗口退化规则。测试 50 → **57 全通过**。
- 影响面：只改客户端胶囊与其弹窗的取数，Host 侧 `tokenForMessage` 未动；弹窗里的
  「对话累计」照旧显示整场数据。

---

## v1.20.0 (2026-09-16) — 关闭「剩余余额查询」面板

### 界面 / UI

- **「剩余余额查询」的两个入口默认关闭**：设置页左栏的分区与对话页的同名标签都不再注册。
  该面板逐个服务商去请求官方余额接口，而本机 `settings.yaml` 里没有 DeepSeek 供应商 ——
  插件固定拿 `DEEPSEEK_API_KEY` 那条早已失效的凭据去问，一打开就固定 `HTTP 401`
  （`Your api key: ****yZTt is invalid`），整个面板只剩报错，是纯噪音。

- **用开关控制，不是删除**：`lib/client.js` 顶部的 `ENABLE_BALANCE_PANEL` 常量。
  改回 `true` 两个入口一起回来，`BalancePanel` 及其全部代码路径保持原样，
  将来合并上游更新时不会产生结构性冲突。

### 备注

- 面板里除 DeepSeek 外还有 SiliconFlow / DigitalOcean / AMD GPU Cloud / 百炼 Token Plan
  四个标签，关闭后它们也一并不可见。需要时把开关打回 `true`。
- 新增 `test/slot-registration.test.js`：用一个只记账的假 `slots` 真跑一遍 `apply()`，
  断言注册的条目恰好是三个用量入口、且不含任何 `balance` 条目。
  「开关常量是 false」和「注册点真的被跳过」是两件事，前者证明不了后者。
  测试总数 48 → **50 全通过**。

---

## v1.19.0 (2026-09-16) — 会话排行显示会话名，点击可跳转

### 界面 / UI

- **会话消耗排行的每一行改用会话名**：此前直接显示 `sessionId`（如 `session-22d1c6d…`），
  只能靠前缀去猜是哪一个。现在从宿主会话列表取 `displayTitle` —— 有标题用标题，没有则
  退回项目目录名，最后才退回会话 id —— 与侧栏里显示的名字一致。截断长度仍是 26 字符，
  完整名字与原始 id 都放在悬停提示里，方便核对名字和查日志。

- **点击会话名可直接跳转到该会话**：调用客户端会话服务的 `open(id)`，并把设置面板一并
  收起 —— 否则跳转结果被面板挡着，看不见。鼠标移上去才浮出链接外观（与 token 胶囊同一
  种克制的做法），平时与普通文本无异。

- **不在宿主列表里的会话保持纯文本、不可点**：用量记录里有相当一部分会话在宿主列表里
  找不到（实测当前 56 个里有 16 个，是带不带 `session-` 前缀两种 id 形态的差别），而
  `open()` 对未知 id 会直接抛错。这些行照旧显示 id —— 留一个点了没反应的假链接比不可点更糟。

### 备注

- 会话名与跳转动词分别取自宿主全局标准 prop `useSessions` 与 `sessions` 服务，
  不新增任何跨包依赖；`settings.section` 与 `conversation.view` 两个挂载点共用同一实现。
- 「显示哪个名字、能不能点」抽成了纯函数 `sessionRowView`，由 `test/session-row.test.js`
  覆盖（6 个用例）。测试总数 42 → **48 全通过**。
- 顺带删掉了一处重复的 `exports.__i18n` 赋值（同一对象被赋了两次，第二次是冗余）。

---

## v1.18.0 (2026-09-15) — token 显示口径统一为官方格式

### 界面 / UI

- **所有 token 数字改用官方紧凑单位**：全插件 54 处 token 显示从千分位原值
  （`2,355,681`）改为官方 `ui-chat` 的紧凑写法（`2.4M`），并统一带 ` tok` 后缀，
  与官方输入框下方的胶囊 `46.5M tok · 缓存命中 97%` 完全同款。
  转换算法逐字复刻 `packages/client/ui-chat/src/client/chat/token-format.ts`
  的 `formatTokens()`：`517 / 12.2K / 517K / 1.2M`，即千位以下原样、
  `K`/`M` 分段、刻度值小于 100 保留一位小数、达到 100 则取整。
  已按官方 locale 逐值对拍（`scripts/verify-token-format.mjs`，18 个用例全通过）。

- **消息胶囊改写为官方格式**：助手消息操作栏上的胶囊从 `本轮 token 2,355,681`
  改为 `2.4M tok · 缓存命中 98%`——数字用紧凑单位，缓存命中率以整数百分比跟在
  后面，与官方胶囊同构。悬停 `title` 仍给出精确值（`2,355,681 tok · 98.2%`），
  信息不因压缩而丢失。

- **胶囊平时呈静态文本，悬停/聚焦才浮出按钮外观**：未指上去时没有边框和底色，
  指针移入（或键盘 `focus-visible`）才浮现按钮的边框与浅底色，`active` 时再加深
  一档。避免这段文字在不需要交互时也占一圈边框。

- **缓存命中率文案对齐官方**：概览大卡、弹窗进度条、弹窗「本轮明细」与「对话累计」
  四处从 `缓存命中率 98.2%` 改为官方的 `缓存命中 98%`（整数、去掉「率」字），
  与 `ui-chat` 的 `'stats.cacheHit': '缓存命中 {percent}%'` 一致。

### 未改动的部分 / Unchanged

- **PNG 导出报告仍用千分位原值**（`ctx.fillText` 路径）。该报告用于与官方后台对账，
  紧凑单位会丢失对账所需的精确数字，故这一条出口有意保留。
- **调用次数、记录条数、模型个数等计数仍用 `fmtInt`**（`1,234 次` 而非 `1.2K 次`），
  这些是次数而非 token 数量。

## v1.17.2 (2026-09-15) — 修复价格同步被 64 KB 输出上限截断

### 修复 / Fixed

- **价格同步拿不到任何模型**（`lib/index.js` 的 `fetchOpenRouterPrices`）：子进程把整个
  OpenRouter 目录（约 735 KB）写进 stdout，而 `runCollect` 给子进程 stdout 的上限是
  `maxBytes: 65536`，超出部分被静默截断，`JSON.parse` 于是报
  `Unexpected non-whitespace character after JSON at position 2`——看着像格式错误，
  实际是长度上限。症状是价格表始终为空、`priceMeta.error` 留下上面那条报错，
  所有调用费用按 0 计。
  改为子进程把响应体写入临时文件、只回传 `{status, path, bytes}`（88 字节），
  宿主再读文件解析，读完删除。

### 说明 / Notes

- 这是 fork 引入的新代码路径，上游不存在：上游的价格表写死在源码里，不经过子进程。
  用 `node -e` 单独跑同一段脚本时输出完全正常（合法 JSON、819 KB），
  只有经 `runCollect` 才会被截断——所以定位时不能只验证脚本本身，要验证整条采集链路。

### 变更 / Changed

- `dsh` 块新增 `upstreamRepository: "feiyang-dev/dsh-usage-plugin"`（v1.17.1）：插件管理器
  在从 GitHub 添加插件时会读取该字段并写入清单，用于区分 fork 与原始项目。

---

## v1.17.0 (2026-09-15) — fork: OpenRouter 驱动的通用计价

本版是 [`feiyang-dev/dsh-usage-plugin`](https://github.com/feiyang-dev/dsh-usage-plugin) 的下游
fork 起点。基线不是上游 GitHub 的 `main`（停在 1.14.1），而是**已发布到 npm 的 1.16.5**——
否则会在落后两个功能版本的代码上开工。

### 新增 / New

- **通用模型价格表（`lib/pricing.js`）**：价格由 OpenRouter 公开目录
  （`https://openrouter.ai/api/v1/models`）填充，键是任意模型 id，值为每 100 万 token 的
  单价。实测一次抓取得到 445 个模型，其中 418 个可用。
- **`syncPrices` API**：拉取目录并落盘到 `pricing.json`。价格表为空时 `list` 会同步等一次，
  让首次安装打开面板就有价格；仅是过期则在后台刷新，不拖慢响应。
- **模型名解析**：精确 id → 型号名 → 别名表，三级回退。因此实录里的 `gpt-6-astra` 能命中
  目录里的 `openai/gpt-6-astra`。解析不到即费用为 0，**不做相似型号的近似匹配**。
- **`setAliases` / `setCurrency` API**：route 名与供应商型号名不一致时可显式映射；
  货币仅影响展示符号，不做汇率换算（价格本来就是美元）。
- **价格表页改为可搜索的平价表**，并带「同步价格」按钮与上次同步时间；新增 12 个计价单元测试
  （`npm test` 共 42 个用例全过）。

### 变更 / Changed

- **计价不再看 provider**：原实现按 provider 白名单判定，非 DeepSeek 通道一律计 0，即使该模型
  有公开价格。现在只看模型是否在表内。
- **金额符号不再写死 `¥`**：跟随后端下发的 `currency`，默认 USD。原实现把美元金额按人民币
  符号显示，数量级看着合理但币种是错的。
- **移除 DeepSeek 专属价格表与折算**：`SILICONFLOW_PRICING`、`DIGITALOCEAN_PRICING`、
  `EFFECTIVE_AT` 价格切换、以及为 USD→CNY 折算而存在的汇率步骤不再参与计价。
- **`cacheHit` 语义修正**：取 `input_cache_read`；该字段缺失或为 `0` 时退回未命中价。
  OpenRouter 对不支持缓存的模型返回 `0`，直接采信会把缓存输入算成免费并低估总花费。
- **价格表持久化格式**扩展为 `{ base, peakValley, currency, meta, aliases }`，向后兼容旧文件。
- 新增 `.gitattributes`（`* text=auto eol=lf`）：上游没有该文件，而本机 `core.autocrlf=true`
  会让检出为 CRLF、库内为 LF，跨机同步时把整文件报成改动。

### 说明 / Notes

- `base` 与 `peakValley` 两档保留以兼容既有 UI/API/持久化文件，但**写入同一个平价**，
  因此「高峰 / 空闲」退化为按北京时间对花费做时间分档，不再表示峰谷定价差异。
- 余额查询页签（DeepSeek / SiliconFlow / DigitalOcean / 百炼）与峰谷拆分显示暂未移除，
  它们已无意义但不会算错数。

---

## v1.16.5 (2026-08-29)

### 新增 / New

- **概览页 Hero 主指标卡**：顶部新增「本月已消耗」渐变大数字卡 + 当前计费时段徽章；设置月度预算后同卡显示预算使用进度条（≥80% 黄色提醒，≥100% 红色超支告警并显示超支金额）。
- **核心指标卡片分层**：原 7 张等大统计卡改为「3 大主卡（总消耗 / 调用次数 / 缓存命中率）+ 4 小辅助卡（输入·未命中 / 输出 / 高峰消耗 / 空闲消耗）」，关键指标视觉权重突出。
- **近 30 天消耗趋势图**（canvas 堆叠柱状）：概览页新增按日消耗趋势，高峰（橙）/ 空闲（蓝）堆叠着色，悬停显示当日高峰/空闲/总消耗与调用数。
- **模型消耗占比环形图**：概览页新增各模型消耗占比环形图 + 图例（模型名 + 百分比）。
- **会话消耗排行 Top 10**：概览页新增按会话（sessionId）聚合的消耗排行，显示调用次数与消耗、相对进度条，便于定位「最烧钱」的对话。
- **缓存命中列表关键字搜索**：新增搜索框，按 模型 / 服务商 / 会话ID / 用途 实时过滤，与日期筛选叠加生效。
- **月度预算设置与超支预警**（`lib/index.js` + `lib/client.js`）：价格表页新增「月度预算」区块（输入金额保存 / 清除），持久化到数据目录 `budget.json`；概览页 Hero 显示当月已用/预算进度。新增 `setBudget` API，`list` 附带 `budget` 字段（向后兼容）。
- **说明信息收进可折叠抽屉**：原本首屏固定展示的「本地统计与官方后台的差异 / 高峰·空闲时段说明 / 计价说明」三段说明收进「▸ 帮助与说明」按钮（默认收起），有中断记录时按钮带数量角标；首屏直接展示数据。
- **底部工具条重组**：导出 CSV / JSON / PNG / 打开目录 / 选择文件导入 / 帮助与说明 合并为一行，导出目标目录输入独立一行。

### 修复 / Fixed

- 概览页 Hero 高峰时段徽章颜色修正（高峰 = 橙色）。

### 说明 / Notes

- 所有新 UI 文案均已补充英文词典（`__T_EN`），英文界面即时可用。
- 未引入新 npm 依赖；现有测试 30/30 全部通过。

---

## v1.15.0 (2026-08-29)

### 新增 / New

- **用量日历新增日期范围筛选**（`lib/client.js` CalendarView）：日历视图此前只有月份导航、无法只看指定区间；现在顶部新增与概览一致的筛选栏（今天 / 近7天 / 近30天 / 全部 + 自定义起止日期）。筛选激活时：
  - **每日消耗统计表跨月显示**范围内所有有记录的天（不再局限于当前月），标题显示所选范围；
  - 顶部「本月调用 / 本月消耗」卡片自动切换为「范围内调用 / 范围内消耗」并按范围汇总（含高峰/空闲拆分）；
  - 热力图仅对范围内日期着色，范围外显示为空（`—`）；
  - 空态文案随范围显示「该范围内暂无记录。」；
  - 预设按钮切换时自动清空自定义起止日期，避免残留范围误判。

---

## v1.14.1 (2026-08-29)

### 修复 / Fixed

- **中断调用兜底记录，使「调用次数」与 DeepSeek 官方后台对齐**（`lib/index.js`）：harness 在流被中断（aborted / error / timeout / 用户停止生成）时不会产出 `usage` chunk（usage 只在收到 `[DONE]` 哨兵后才由 adapter yield），导致这类调用此前完全不被插件记录——而官方后台仍会把该次请求计入「API 请求次数」并按实际 token 计费，于是插件统计的调用次数长期低于官方（如 8 月 27 日 985 vs 1033）。现在无 usage 但确为真实模型调用（通过 `isRealCall`，排除内部 `dsh2shell-*`/`fake`）的流，会在 `observe()` 的 `finally` 里补记一条 **0-token 的「中断调用」**（新增 `interrupted: true` 字段，`finishReason` 如实标记 `aborted`/`error`/`timeout`）。token 与费用均为 0，不会虚增消耗；调用次数与官方口径一致。
- **面板透明展示中断调用**（`lib/client.js`）：
  - 概览「调用次数」卡片新增 `· 中断 N（未计费）` 提示；
  - 缓存命中列表与用量日历当日明细中，中断调用行在模型名旁显示红色「中断」徽标、结束原因红色标注、消耗列显示 `—`；
  - PNG 导出报告同样在模型名旁标注「中断」、消耗列显示 `—`；
  - 结束原因新增 `aborted → 已中断 / Interrupted`、`timeout → 超时 / Timeout` 映射（中英双语）。
  - **用量面板顶部新增「本地统计与官方后台的差异」提示横幅**：说明本面板统计的是插件本地捕获的调用（官方价格 + 峰谷时段），与官方后台（platform.deepseek.com 用量页）相比金额可能更低——① 中断/出错/超时的调用官方仍按实际 token 计费而插件按 0 记录；② 账号下其他 API Key（其它应用/脚本）的调用不经过 DeepSeek Harness，官方包含而插件不包含；③ 精确对账可导出官方月度账单 CSV 对比。检测到中断调用时额外显示「当前记录中有 N 次中断调用（未计费）」红字提示。
- **持久化与 API 透传 `interrupted`**（`lib/index.js`）：`normalizeRecord` / `projectRecord` 均保留该字段，重启恢复、`/usage/api` list 输出、JSON 导出一致。

### 测试 / Tests

- 新增 `test/interrupt.test.js`：验证中断兜底仅记录真实模型调用（DeepSeek 官方 / 第三方真实 provider），内部 `fake`/`dsh*` 占位调用永不兜底记录。
- 全部 30/30 通过。

---

## v1.14.0 (2026-08-27)

### 新增 / New

- **消息底部「本轮 token」弹窗（两层统计）**：多轮完成后，助手消息底部操作行（复制 / 点赞 / 点踩 / 回复 那一排）新增「本轮 token」按钮，点击弹出 `Token 明细`：
  - **对话累计**：整场对话（当前会话）的 总 token / 总消耗 / 耗时 / 缓存命中率；
  - **本轮明细**：本次输出 / 本轮 token / 本轮消耗 / 本轮耗时 / 本轮缓存命中率 / **缓存命中长条图**（命中部分单独绿色渲染 + 百分比）/ **按模型卡片**（每模型：模型名 + 总成本，一行 输入·未命中 / 缓存命中 / 输出（+推理），有费用再一行 峰 / 谷）；
  - 时长统一按「X分Y秒」（英文 `Xm Ys`）显示；本轮窗口取该消息实际产出所在 step 的起止，本轮命中率与对话累计各自独立统计。
- **宿主记录带会话标识**：`llm/stream` 捕获每条记录时新增 `sessionId`（优先 `options.sessionId`，缺失回退当前 agent 会话）；新增 `tokenForMessage` API——按「会话 + 时间窗」返回本轮明细与对话累计两层聚合。
- **内部/工具调用单独分组**：`list` 同时返回 `toolCalls`（`model` 为 fake/unknown/空 或 `dsh*` 内部路由，如 `dsh2shell-*`/`fake`），概览「消耗明细」下方新增可折叠的「工具调用（内部）」分组（默认收起，显示 服务商·模型 / 调用数 / 总消耗），与真实模型调用分开。
- **语言跟随系统设置**：移除「用量与消耗」头部的中英文切换按钮，语言完全跟随宿主「通用设置 → 语言」，切换即时生效（`locale` 服务 `subscribe` + `locale/change`）；不再写 `localStorage`（`dsh-usage-lang`），旧残留值不再覆盖系统语言；「会话 / 设置」标签页名改为按渲染时读取的 thunk，随语言切换实时更新。
- **移动端适配**：表格在 ≤900px 贴合屏宽（`min-width:0 !important`）、不再出现横向滑条；宽表折叠中间列；弹窗统计卡与按模型卡片随宽度自适应；弹窗滚动条外观隐藏（仍可滚轮滚动）。
- **英文适配补全**：「高峰 / 空闲时段说明」整块与 19 个遗漏键（当前 · 工作日/周末时段、工作日高峰卡片提示、用量日历悬停提示、价格表两段长说明等）补上英译。

### 修复 / Fixes

- **弹窗不可见**：对话树祖先的 transform 会破坏 `position: fixed`，改用 `react-dom` 平台种子的 `createPortal` 把弹窗挂到 `document.body`。
- **整场会话聚合**：按 `messageId` 查找消息完成时间改为读取 `data.finalNode.messageId` / `data.closing.finalNode.messageId`，时间窗正确生效（不再把整场对话圈进来）。
- **语言切换失效**：不再持久化语言选择，宿主设置切回中文即时恢复、无需刷新。
- **表格显示**：宽表 `width:max-content`，列按内容撑开、外层容器横向滚动，数字不再被压到换行/重叠。

### 测试 / Tests

- 周末计费规则回归测试（issue #9）：宿主 `isPeakAt`（新增 `test/period.test.js`）+ 客户端 `isPeakNow` / `periodNow`（`test/client-i18n.test.js`），覆盖 issue 的 5 个时刻向量、生效时间边界、峰段窗口左右端点。
- i18n 测试改为覆盖「跟随宿主语言服务实时切换」「旧 localStorage 值不再覆盖宿主语言」。
- 全部 27/27 通过。

---

## v1.13.0 (2026-08-23)

### 新增 / New

- **英文界面（i18n 层）**（社区贡献，[@ayleen](https://github.com/ayleen)，[PR #7](https://github.com/feiyang-dev/dsh-usage-plugin/pull/7)）：Web 面板全部 UI 文案接入轻量 i18n——以原中文文案为键、内置英译词典；按浏览器语言自动选择（中文浏览器保持中文，其余默认英文），「用量与消耗」头部新增切换按钮，即时生效并保存于 localStorage。余额查询改为语义化字段（host 不再返回中文展示文案），缺失凭据错误不再泄漏内部键；日期 / 星期本地化（中文 `2026年8月22日`，英文 `Aug 22, 2026` 与 Mo–Su 表头）；瞬态提示与客户端校验错误渲染时翻译。
- **百炼（Qwen）Token Plan 配额查询**（社区贡献，[@wuhuqif176](https://github.com/wuhuqif176)，[PR #8](https://github.com/feiyang-dev/dsh-usage-plugin/pull/8)）：「剩余余额查询」新增「百炼 Token Plan」子页签——复用百炼 CLI（`bl`）的控制台 OAuth token（`~/.bailian/config.json`），无需阿里云 AccessKey；展示本周配额已用百分比（进度条 + `已用 xx.x%`）与本周开始 / 结束日期（连续线段，今天节点随日期动态移动）。新增依赖 `undici`。
- **本地改进**：消耗明细表顶部与底部各渲染一份分页条（长列表翻页更顺手）；DeepSeek 系 provider 未单独上报 `cacheWriteTokens` 时，「缓存写入」列改用未命中 token 数（`inputTokens`）兜底显示，避免长期为空。

### 文档 / Docs

- **补全贡献者名单**（`package.json` contributors）：新增 [@ayleen](https://github.com/ayleen)（PR #7 英文界面）与 [@wuhuqif176](https://github.com/wuhuqif176)（PR #8 百炼配额）。
- **新增 `.mailmap`**：把 PR #7 提交作者 `Ruslan R. Musakalimov <gitlab@letsweb.me>` 映射到 GitHub 账号 @ayleen，使仓库 Contributors 图与 git blame 正确归属历史提交。

### 致谢 / Acknowledgements

- **[@ayleen](https://github.com/ayleen)**：实现英文界面与响应式语言切换（PR #7）。
- **[@wuhuqif176](https://github.com/wuhuqif176)**：实现百炼 Token Plan 配额查询（PR #8）。

---

## v1.12.2 (2026-08-23)

### 修复 / Fixed

- **移动端宽表仍会逐字竖排（兜底加固）**（`lib/client.js`）：v1.12.1 的修复依赖运行时向 `document.head` **注入全局样式表**（`.dsh-usage-table{min-width:720px}` + `@media (max-width:540px)` 折叠中间列）。在部分移动端运行环境（如经 mobile-remote 进出的手机页面）下该样式表因加载时序 / CSP 未生效，导致 9–11 列宽表每列被压到约 1 字符宽、标题与单元格逐字竖排、数据无法阅读。本版把 `min-width:720px` **直接写进表格的内联样式**（内联样式必然生效），窄屏时表格保持 720px、外层 `overflow-x` 容器横向滑动，彻底不再依赖样式表注入；原有注入样式表与 ≤540px 折叠逻辑保留，作为进一步优化的增强项。

---

## v1.12.1 (2026-08-23)

### 修复 / Fixed

- **修复移动端「消耗表」「消耗明细」等宽表列标题逐字竖排的问题**（`lib/client.js`）：窄屏下 9–11 列宽表每列被压到极限宽度，`word-break` 把「调用」「API 服务商」「输入·未命中」等表头拆成单字竖排。现为所有用量表格注入响应式 CSS：表格强制 `min-width: 720px`，外层 `overflow-x` 容器正常横向滚动、不再逐字换行；极窄屏（≤ 540px）下对宽表自动隐藏第 4 列至倒数第 2 列，只保留「模型 / 服务商 / 调用 / 总消耗」等主标识列与合计列，价格表等窄表不折叠、保留横向滚动。

---

## v1.12.0 (2026-08-23)

### 新增 / New

- **SSE 实时推送端点**（`lib/index.js`）：新增 `GET /usage/api/events` 事件流端点，数据变化（新调用记录写入 / 导入 / 清除等，即 `persistNow` 落盘成功）时向订阅者推送 `data: {"type":"changed","at":<时间戳>}`。桌面端数据中心等客户端订阅该流即可**即时**感知用量更新（毫秒级），不再依赖轮询。无订阅者时零开销，插件独立使用完全不受影响。

---

## 开源贡献基础：合并 PR #6（@Martin-soaring-dev，2026-08-20）

> 本期（以及后续 v1.9.2 / v1.9.3）建立在社区贡献分支 **`Martin-soaring-dev/prepare_for_contribution`** 之上。该分支由用户上传、经你合并（GitHub Pull Request #6，合并 commit `12a52be`），是插件转向对外开源贡献的形态基础。

### 该分支带来的主要改动
- **多服务商余额查询**（`lib/balance.js` 新增 +205 行，新增余额适配器 `BalanceProviderAdapter`）：将原先仅 DeepSeek 的 `/user/balance` 查询扩展为可对接多个服务商的余额查询框架，新增 DeepSeek / SiliconFlow / DigitalOcean / AMD GPU Cloud 等 Provider 适配器。
- **按服务商展示余额与价格**（`lib/client.js` +258 行）：客户端新增「剩余余额查询」Tab 的多服务商 UI，可分别展示各服务商的「总余额 / 充值 / 赠送」并切换查看。
- **Provider 化计费**（`lib/index.js` +399 行重构）：注入 `settings` 服务用于服务商查找，调用计费改为 provider-aware，支持按不同服务商分别统计与计价。
- **插件装配与测试**：新增余额适配器单测（`test/balance.test.js`，+130 行）、`scripts/wire.js` 手动装配兜底、`cordis.patch.yml` 插件注册条目。

### 致谢
- **[@Martin-soaring-dev](https://github.com/Martin-soaring-dev)**：提交并筹备了上述开源贡献分支（PR #6），是后续公开发布版本的功能与结构基础。

---

## v1.11.1 (2026-08-23)

- **修复：数据加载后页面空白**：加载动画三目分支误用逗号表达式，只返回最后一个表达式值（`null`），导致加载完成后各子视图全部不渲染；改为将四个子视图作为容器 `div` 的并列子元素，加载完成后正常显示。
- **计费说明改为面板级固定显示**：「高峰 / 空闲时段说明」固定在用量面板子页签下方，概览、用量日历、缓存命中列表、价格表四个页面切换时始终可见（含数据加载期间）。
- **当前时段精确显示**：用量面板顶部徽标与价格表页顶部新增「当前 · 工作日高峰时段 / 工作日空闲时段 / 周末空闲时段」动态状态并附说明文字；周末（自 2026-08-23 起）全天按空闲价计费，规则生效前仍按原规则区分。

---

## v1.11.0 (2026-08-23)

- **高峰 / 空闲时段说明**：概览、用量日历、缓存命中列表、价格表四个页面顶部统一新增「高峰 / 空闲时段说明」，清楚区分**工作日高峰**（周一至周五 9:00–12:00、14:00–18:00）、**工作日空闲**（其余时间）与**周末全天空闲**（自 2026-08-23 起按空闲价，此前仍按原规则）。
- **加载动画**：用量面板首次进入、数据仍在加载时显示转圈加载动画与提示文字，避免白屏无反馈；余额查询加载中同步使用加载动画。
- **表格适配**：所有表格改为宽度自适应容器（`width:100%`），单元格内容按需换行，不再因内容超宽出现横向滚动条；极窄窗口下容器保留横向滚动兜底。窗口缩放、不同分辨率下查看更舒适。

---

## v1.10.0 (2026-08-23)

- **新增 DeepSeek 官方模型 `deepseek-v4-flash-vision-exp`（DeepSeek-V4-Flash-Vision-Exp）**：官方价格表、概览「按模型」表、按 API 服务商 × 模型明细、用量日历、缓存命中列表与 PNG 报告均自动按该模型计价；「价格表」页新增该模型一行，`modelKey` 识别优先匹配 `vision`（避免被误归入 `deepseek-v4-flash`）。
- **价格**（元 / 百万 tokens，与官方最新公布一致）：空闲时段 缓存命中 0.05 / 输入未命中 1.5 / 输出 4.5；高峰时段 缓存命中 0.10 / 输入未命中 3.0 / 输出 9.0（与 `deepseek-v4-flash` 同价）。
- **核对确认**：`deepseek-v4-flash` / `deepseek-v4-pro` 的峰谷价与官方最新公布完全一致，无价格变动；发送给该模型的图片按其尺寸换算成 token，与文本 token 一并计费。
- **周末统一按空闲（低谷）价计费（2026-08-23 00:00 起）**：新规则生效后，周末（周六、周日）全天不再区分峰谷时段，统一按空闲价计费；工作日仍按北京时间 9:00–12:00、14:00–18:00 高峰分段。新规则生效前的调用仍按原规则结算。插件的高峰时段判定、面板「当前时段」徽标、概览 / 日历 / 缓存列表的高峰与空闲分列统计、PNG 报告均按新规则自动判断。

---

## v1.9.4 (2026-08-20)

- **持久化不再落到工作目录（修复「数据又进了工作区」的反馈）**：之前插件的落盘走的是模型侧沙箱化的 `fs` 服务，在 `workspace-write` 模式下会被限制只能写工作区；当系统/用户目录因沙箱不可写时，数据会兜底写进 `<工作区>/dsh-usage`，于是切换工作区又出现「数据没了」的现象（即 issue #4 的本质）。
- **改动**：持久化改为由插件**宿主进程自身的 `node:fs`** 直接完成，完全绕过 `workspace-write` 沙箱约束。数据根解析优先级变为 `DSH_USAGE_DATA_DIR` > `%LOCALAPPDATA%\dsh-usage-plugin`（或 `%APPDATA%`）> `~/dsh-usage-data`，**工作区降级为绝对最后的兜底**，正常桌面环境下数据稳定落在 AppData / 用户主目录，与当前工作区无关，切换工作区不再丢失历史。导出、价格表、`.keep` 等写操作同样改为宿主进程 `node:fs`，不再依赖受沙箱子进程。
- **数据迁移**：原有 4558 条历史记录位于 `<工作区>/dsh-usage/usage-records.json`，首次以新版本启动时会被自动去重合并进新的固定数据根（`%LOCALAPPDATA%\dsh-usage-plugin\dsh-usage\usage-records.json`），无需手动处理。

## v1.9.3 (2026-08-20)

- **概览支持日期筛选**：概览 Tab 顶部新增筛选栏，可按「今天 / 近 7 天 / 近 30 天 / 全部」快速切换，或自定义起止日期区间；所有聚合统计（按模型表、服务商 × 模型明细、总计）均按所选范围实时计算，并展示当前范围的记录数与总消耗。
- **文档**：新增「如何更新插件」章节——桌面端 / 命令行 / 手动三种更新方式、版本锁定、已装版本校验，并提示**勿手改 `node_modules` 下文件**（每次更新会被 npm 覆盖）。

## v1.9.2 (2026-08-20)

> 修复 issue #4：持久化路径随会话工作区漂移，导致历史用量数据"消失/统计为 0"，且 UI 显示路径与实际落盘路径不一致。

### 背景（症状与根因）
- **症状**：切换会话工作区、或用不同工作区重开桌面端后，统计页的「历史用量 / 总消耗」变成 0、仿佛数据丢失；同时统计页顶部显示的「数据持久化」路径，与磁盘上真实写入的文件路径对不上。
- **根因**：旧版持久化根按 `agent.session.cwd` / `sandboxPolicy.workspaceRoot` 推导——无会话启动时常解析到用户主目录，插件激活后又切到当前工作区，且不同根之间不会互相合并，于是历史被「切走」到另一个目录而读不到；写盘还会受工作区沙箱策略约束。

### 修复
- **固定专用数据目录**：持久化根不再跟随 `agent.session.cwd` / `sandboxPolicy.workspaceRoot` 漂移。解析顺序为：环境变量 `DSH_USAGE_DATA_DIR` > 系统应用数据目录 `%LOCALAPPDATA%\dsh-usage-plugin`（仅 Windows；macOS/Linux 下该分支不生效，因 `LOCALAPPDATA`/`APPDATA` 未定义）> 用户主目录下专用文件夹 `~/dsh-usage-data`（Windows 为 `%USERPROFILE%\dsh-usage-data`，macOS/Linux 为 `~/dsh-usage-data`）。该目录独立于桌面端安装目录、`~/.dsh` 主目录与任何会话工作区，删除工作区或卸载 APP 都不会丢失数据。
- **启动时合并去重**：首次初始化与会话激活时，自动把散落在用户主目录、`.dsh`、各工作区旧路径里的 `usage-records.json` 按 `time` 去重合并进固定根（复用现有 `normalizeRecord`），不再只读当前根的那一份。
- **UI 路径一致**：统计页顶部显示的「数据持久化」路径恒等于真实落盘路径；写入不再绑定工作区沙箱策略，固定目录可正常写入。
- **数据迁移**：切换根目录时对旧根记录做真正合并（非复制/分裂），重启后自动恢复全部历史。

### 影响
- 旧版本落在 `%USERPROFILE%\dsh-usage`、`.dsh\dsh-usage`、各工作区 `dsh-usage` 下的历史记录，会在首次启动本版本时自动合并到固定目录，无需手动迁移。

---

## v1.9.1 (2026-08-16)

- **文档**: README 改为英文优先（`README.md` 英文 + 新增 `README.zh.md` 中文）；补充「npm 包名已更换」醒目通知（旧包名 `@feiyang666/deepseekharnessdesktop` → 新包名 `@feiyang666/dsh-usage-plugin`），并移除发布教程等无关内容；修正 tarball 测试命令为新包名文件名。

---

## 1.9.0 — 2026-08-16 · 面板宽度自动适配（最终方案）

> 解决「不同窗口/屏幕大小下，宽表最右列与合计列被窗口右缘裁掉、卡片只剩半张」的问题。该问题的根因是：会话视图容器没有宽度约束，面板被宽表格/卡片撑到 max-content 宽度（约 1300px+），超出窗口右缘后被窗口本身裁掉，因此表格内部也不会出现滚动条。

### 新增
- 面板宽度以**视口封顶**：页签容器 `max-width: min(1200px, calc(100vw - 24px))`，任何窗口/屏幕大小下面板都不会超出窗口右缘。
  - 大窗口下仍保持 1200px 水平居中；
  - 窄窗口下跟随视口宽度收缩。
- 宽表在容器内**横向滑动**：表格保持自然宽度（`width: max-content`），容器 `overflow-x: auto` 兜底展示完整列。

### 修复
- 修复「按模型」「按 API 服务商 × 模型」等宽表**最右列（空闲消耗 / 总消耗、合计列）显示不全**的问题——表格超出可视区时出现横向滚动条，不再被窗口裁掉。
- 修复顶部统计卡片行**第 6/7 张卡片只有一半**的问题（卡片网格随面板宽度自动换行）。

### 优化 / 界面
- 撤掉 1.8.0 引入的「整体 CSS zoom 缩放」方案：不再把表格缩到看不清，保持默认可读字号。
- 根容器 / 页签容器增加 `width:100% + max-width:100% + min-width:0 + box-sizing:border-box`，彻底打破 flex 宽度链导致的溢出。
- 设置页保留原有的「底部横向滑动条」交互；工作区「用量与消耗」同样采用滑动条方案。

---

## 1.8.0 — 2026-08-16 · 宽表自适应（中间方案，已被 1.9.0 取代）

> 首次尝试解决宽表被裁问题：引入 `FitTable` 自适应容器，表格超过容器宽度时用 CSS `zoom` 按比例缩小，配合 `ResizeObserver` 监听窗口尺寸。
>
> 该方案在设置页被证明「缩小得太多、字体过小、不便于阅读」，未符合预期，因此在 1.9.0 中被废弃并改为「面板宽度视口封顶 + 宽表容器内横向滚动」。**此版本不建议用于正式发布，仅保留过程记录。**

### 新增
- `FitTable` 组件：测量容器宽度与表格自然宽度，超宽时按比例缩放（下限 0.35），并监听 `ResizeObserver`/窗口 `resize` 自动恢复。
- 所有宽表（概览两表、日历两表、缓存列表、价格两表）套用 FitTable。

### 已知问题
- 设置页在网页缩放后表格显得很小，阅读体验差。

---

## 1.7.0 — 2026-08-16 · 价格表官方标注 + 服务商 × 模型明细钻取

### 新增
- **价格表标注为「DeepSeek 官方 API 价格表」**：明确说明本表为 DeepSeek 官方 API 价格（单位：元 / 百万 tokens），仅涵盖官方模型 `deepseek-v4-flash` 与 `deepseek-v4-pro`，价格按官方公布固定、不可编辑。
- **概览「按 API 服务商」升级为「按 API 服务商 × 模型」钻取明细表**：
  - 每个服务商为一组（灰底加粗组头行），显示该服务商小计：调用数、高峰/空闲次数、各 token 合计、高峰消耗、空闲消耗、总消耗；
  - 组头下逐行列出该服务商**每一个模型**的详细数据（调用、高峰/空闲、输入·未命中、缓存命中、输出、推理、高峰消耗、空闲消耗、总消耗），按消耗从高到低排序；
  - 服务商按消耗降序排列（deepseek-official → opencode-go → deepseek-modlens …）；
  - 表尾为「总费用合计」行。
- **PNG 导出报告**的「按服务商」一节同步升级为「按 API 服务商 × 模型」分组表（组头行 + 缩进模型行 + 总费用合计行）。
- 面板顶部新增**全局计价说明**：各模型与 API 服务商的消耗统一按 DeepSeek 官方 API 价格计费（因各厂商定价数据不完整，不按第三方另行计价；无 DeepSeek 官方价格的模型消耗按 0 统计）。

### 优化 / 界面
- 概览「按模型」表保留并继续分组展示；新增组头行样式（`tdGroup`/`tdGroupR`）。
- 模型名与 API 服务商均以请求参数为准如实显示。

---

## 1.6.0 — 2026-08-16 · 区分 API 服务商 + 总费用合计 + 缓存列表性能优化

### 新增
- **按 API 服务商统计消耗**：概览新增「按 API 服务商」表，显示每个服务商（deepseek-official、opencode-go、deepseek-modlens…）的调用次数、高峰/空闲次数、高峰消耗、空闲消耗、总消耗，按消耗降序；空服务商显示「未知服务商」。
- **总费用合计**：
  - 概览服务商表底部「总费用合计」行（含高峰/空闲/总消耗合计）；
  - 缓存命中列表表尾新增「总费用合计」行：整段筛选范围内的调用数、各 token 合计、命中率、高峰 + 空闲 + 总消耗。
- 用量日历当日明细：每行的模型列下方补充该条调用的 API 服务商小字。
- PNG 报告新增「按 API 服务商」一节。

### 性能（缓存命中列表卡顿优化）
- **分页渲染**：每页 100 条，上一页 / 下一页 + 页码指示，不再一次性渲染上千行 DOM（卡顿主因）。
- **自动刷新 3 秒 → 10 秒**：原每 3 秒全量拉取所有记录并整表重渲染；现仅 10 秒拉取一次并增量显示。
- 切换筛选 / 日期区间 / 清除区间时自动回到第 1 页；汇总与表尾合计仍按整个筛选范围计算，不受分页影响。

### 验证
- 实测 2700+ 条记录 → 28 页；即使接近 10 万条上限仍保持流畅。
- 已校验「各服务商消耗之和 == 总费用合计」「高峰 + 空闲 == 总消耗」恒成立。

---

## 1.5.0 — 2026-08-16 · 真实模型名 + 高峰/空闲分列消耗 + 界面字号自适应

### 新增 / 修复（用量）
- **非 DeepSeek 模型不再显示「未知模型」**：模型名改为以请求参数里的真实模型名为准如实显示（`modelName` 助手）；概览、用量日历、缓存命中列表、PNG 报告均以真实模型名分组。
  - 修复前：kimi-k3、qwen3.6-plus、glm-5.2、grok-4.5、minimax-m3 等全部合并显示为「未知模型」。
  - 修复后：各自成行、如实显示；无 DeepSeek 官方价格的模型消耗按 0 统计。

### 计价（高峰 / 空闲分列）
- 服务端 `buildDays` 每日聚合新增**高峰 / 空闲消耗拆分字段**（按 `base`/`peakValley`/`auto` 三档各记一桶：`basePeakCost`、`pvOffPeakCost`、`autoPeakCost` 等共 6 个），作为单一天数据源；前端有「按记录回退计算」兜底，旧 host 未升级时也能正确显示。
- **概览**：新增「高峰消耗」「空闲消耗」卡片，总消耗卡注明「高峰 + 空闲」；模型表新增高峰/空闲调用次数、高峰消耗、空闲消耗、总消耗列与合计行。
- **用量日历**：月份卡片新增高峰消耗/空闲消耗；每日统计表改为「高峰消耗 | 空闲消耗 | 总消耗(自动)」三列（替换原 消耗(自动/峰谷/基础) 三列，列数更少更不挤）；悬停详情与当日明细都列出高峰/空闲的条数与消耗。
- **缓存命中列表**：汇总行区分「高峰消耗 X · 空闲消耗 Y · 总消耗 Z」；每行消耗金额按峰谷着色（高峰橙 / 空闲蓝）。
- **PNG 报告**：头部与卡片新增高峰价/空闲价消耗；模型消耗表新增高峰消耗 / 空闲消耗 / 总消耗列；模型名用真实名称；底部注明按 DeepSeek 官方价格统一计价。

### 界面（显示大小自适应 + 去拥挤）
- 面板全部字号改为 **em 相对字号**（`fs()` 辅助），随宿主「显示大小」设置的字体基准自动缩放。
- 表格内边距加大（6px → 7px/10px）。
- 模型列允许换行（`tdWrap`），卡片网格加宽防挤压。
- 月份导航文字 / 日期标题同步 em 适配。

---

## 1.4.0 及更早（基线，未逐版本拆分）

> 本项目自本日志撰写时起有记录的版本为 1.4.0。1.0.x–1.3.x 为早期迭代，未保留逐版本改动记录，以下为 1.4.0 时的完整功能基线（也是后续各版本迭代的起点）：

### 插件主体
- **Host 半**（`lib/index.js`）：监听 `llm/stream` 瀑布事件，捕获每次模型调用的 token 用量与缓存命中（输入·未命中 / 缓存命中 / 缓存写入 / 输出 / 推理 / 结束原因），写入 `<会话工作区>/dsh-usage/usage-records.json`，实时落盘、上限 100000 条、重启自动恢复。
- **Client 半**（`lib/client.js`）：在 WebUI「对话」「轨迹」之后提供「用量与消耗」「剩余余额查询」两个 tab；设置页亦有对应入口。

### 计费
- DeepSeek 峰谷 / 基础价格表（`deepseek-v4-flash` / `deepseek-v4-pro`），支持在面板内编辑价格并持久化到 `pricing.json`，可一键恢复默认。
- 峰谷价生效时间：北京时间 2026-08-17 00:00；生效前按基础价，生效后按高峰/空闲时段（高峰 = 北京 9:00–12:00、14:00–18:00）。
- `auto / base / peakValley` 三档计费，导出中每行带三档费用与 `period` 标记。

### 界面
- 概览（总消耗卡片 + 按模型消耗表）；用量日历（月度热力图，按消耗或调用数着色，悬停详情、点击某天看明细 + 每日统计表）；缓存命中列表（今天/近7天/近30天/全部 + 自定义日期区间）；价格表（自动/峰谷/基础三档）。
- 剩余余额查询：用 `DEEPSEEK_API_KEY` 调 `/user/balance` 显示总余额/充值/赠送。

### 数据与导出
- CSV / JSON / PNG 长图导出（最新在前，最多 2000 条，超出提示），支持自定义导出目录（原生目录选择器）与「打开所在目录」。
- JSON / CSV 导入合并，按时间去重。
- Windows / macOS / Linux 跨平台路径与原生操作适配；启动诊断日志 `dsh-usage-boot.log`。
