<div align="center">

New calls capture their catalog prices. Search-backend records carry an Estimated label in tables and PNG exports. The maintained universal USD catalog and themed dashboard remain available; explicit repricing clears captured prices.

新增调用保存当时的目录价格；搜索后端估算记录在表格和图片导出中明确标记。保留通用美元目录与当前面板，显式重计价会清除价格快照。

# DeepSeek Harness Usage & Cost Tracker (dsh-usage-plugin)

> **This repository is our own maintenance line, not the upstream package.**
> It is developed at [vb2250158/dsh-usage-plugin](https://github.com/vb2250158/dsh-usage-plugin),
> independently of [feiyang-dev/dsh-usage-plugin](https://github.com/feiyang-dev/dsh-usage-plugin)
> (kept as the `upstream` remote for reference). The package name is the un-scoped
> `dsh-usage-plugin`, and it installs straight from this repository by pinned commit —
> nothing is published to npm:
>
> ```sh
> dsh plugin --profile web add github:vb2250158/dsh-usage-plugin#<commit>
> ```

**English** · [简体中文](./README.zh.md)

Version 2.0.0-fork.2 removes its API routes and closes SSE subscriptions on unload, then waits for admitted work and pending writes before closing the shared HTTP dispatcher. A model stream already running remains under its caller's control; its final usage is not collected by this plugin after unload. Lifecycle regressions use Node 24 and the declared Cordis development dependency.

Settings now opens **Usage statistics** with a **Usage & Cost** tab. Installing `dsh-usage-analytics` 1.2.0 or later adds **Skill usage**. Switching tabs preserves visited pages, date selections and search state; hidden pages pause automatic refresh. Session links open the conversation and close Settings. The conversation Usage & Cost view retains its existing entry.

2.0.0-fork.1 integrates upstream v2 calendar and multi-currency balance fixes, proxy-aware in-process HTTP, revision polling and projection/overview reuse. Records, aliases, prices, currency and budget changes invalidate the relevant caches. The universal OpenRouter USD catalog, captured cache-write prices, custom statistics dashboard, Skill tab and public session links remain. Fixed upstream CNY tariffs and replacement pages do not replace them. Price edits, sync and resets append up to 200 audit snapshots; these never calculate costs. The API reports the installed package version.

Other statistics plugins can contribute to the public `settings.usage-statistics.tab` list/root slot through `slots.inject` and `slots.register`, supplying `id`, `order` and a localized `label`. The parent supplies `close` and `active` through `renderSlot`; pages stop polling when inactive and render without another modal. TypeScript consumers can import the single slot declaration with `import type {} from 'dsh-usage-plugin/usage-statistics-slots'`.

[GitHub](https://github.com/vb2250158/dsh-usage-plugin) · [upstream](https://github.com/feiyang-dev/dsh-usage-plugin) · MIT License

**A community plugin for DeepSeek Harness** — records token usage and cost for every model call, with peak/off-peak billing, balance query, a calendar heatmap, and CSV / JSON / PNG export.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Node](https://img.shields.io/badge/node-%3E%3D18-339933)
![Platform](https://img.shields.io/badge/platform-web%20%26%20desktop-4d9fff)

</div>

> ### Fork notice
>
> This is a **downstream fork** of [`feiyang-dev/dsh-usage-plugin`](https://github.com/feiyang-dev/dsh-usage-plugin)
> (MIT; original authors are listed in `package.json`). It keeps the upstream usage-capture engine —
> the `llm/stream` listener with its cache-write fallback and interrupted-call accounting — and replaces
> the DeepSeek-specific price table with a **general catalog**, so any model can be priced.
>
> What this fork changes (v1.17.0):
>
> - **Pricing is catalog-driven.** `syncPrices` pulls `https://openrouter.ai/api/v1/models` and prices
>   each call from the result. Cost is no longer gated on a provider allowlist, so a call is priced
>   whichever route it went through, as long as its model is in the table.
> - **Model matching is by name, not by hard-coded tier.** A record's `model` resolves exact id →
>   bare model name → alias, so `gpt-6-astra` matches `openai/gpt-6-astra`. Unmatched models cost `0`
>   by design — a visible gap beats a borrowed price from a similarly named model.
> - **Currency follows the price source.** Prices are USD (OpenRouter's unit) and the money symbol
>   follows the `currency` setting. The hard-coded `¥` and the USD/CNY conversion step are gone; both
>   existed only to serve DeepSeek's CNY table.
> - **Cache-aware.** `input_cache_read` is the cache-hit input price. When OpenRouter reports it as
>   absent or `0` — which it does for models without caching — the miss price is used instead, because
>   reading that `0` literally would price cached input as free and understate every total.
> - **Pricing logic lives in `lib/pricing.js`**, so the rules are unit-testable rather than trapped
>   inside the plugin's `apply()` closure. `npm test` runs 42 tests.
>
> **Still carried over from the DeepSeek model** (inert rather than wrong): the peak/off-peak *split*
> of cost. Both tiers now hold the same flat catalog price, so "peak / off-peak" is a time-of-day
> breakdown of one total. The balance-query tab and the `EFFECTIVE_AT` schedule switch are likewise
> DeepSeek-only vestiges.
>
> Upstream belongs to its original authors — send upstream bugs upstream. Issues specific to the
> OpenRouter pricing layer belong here.

---

> ## 🔔 Important Notice (2026-08-16): npm package renamed
>
> The **npm package has been renamed from `@feiyang666/deepseekharnessdesktop` to `dsh-usage-plugin`** (matching the GitHub repo `feiyang-dev/dsh-usage-plugin`).
>
> - Use the new package name for install / upgrade: `dsh plugin --profile web add dsh-usage-plugin`
> - The old package `@feiyang666/deepseekharnessdesktop` remains published for a while, but it is **no longer maintained and will not receive updates** — please migrate soon.
> - The desktop client ([`DeepSeek Harness Desktop`](https://github.com/feiyang-dev/DeepSeek-Harness-Desktop)) supports both package names and will auto-detect old-name installs with a **one-click update** to the new name.

---

## Overview

dsh-usage-plugin is a **usage & cost tracker** plugin in the DeepSeek Harness ecosystem (a DSH plugin shipped as a Host + Client two-in-one package). After installation, **"Usage & Cost"** appears in the Web UI as a tab right after "Conversation" and "Trace". This fork also carries a **"Balance Query"** panel, but it is **disabled by default** (`ENABLE_BALANCE_PANEL` in `lib/client.js` — see the changelog for why, and flip it to re-enable):

> Supports **Windows / macOS / Linux**: paths are handled per platform (`node:path`), and the folder picker / "reveal in file manager" use each OS's native mechanism (macOS: `osascript` / `open`; Linux: `zenity` / `xdg-open`). Balance query and export do not depend on Windows-only commands.

- **Usage & Cost**: records each model call's token usage and cache hits (input miss / cache hit / cache write / output / reasoning / finish reason), and computes USD costs from the OpenRouter catalog or manual prices captured with each record. Peak/off-peak is a time grouping and does not change catalog prices. Model names come from the actual request parameters, so non-DeepSeek models are shown truthfully instead of "unknown model"; models without an official price are counted as 0. The overview shows a by-model table plus a by-API-provider × model drill-down (each provider grouped with every model's calls and peak/off-peak cost split) and a grand total row. The overview also supports **date filtering** (Today / Last 7 days / Last 30 days / All, plus a custom start–end range), so the aggregate stats can be scoped to any single day or date range.
- **Top conversations by cost**: the overview's bottom section lists the 10 costliest conversations (by cost, ties broken by the most recent call), each row showing rank, conversation name, a cost bar, call count and token total, and the amount. **The name comes from the host's session list** — the durable title when there is one, otherwise the project folder name, and the session id only as a last resort — so it matches what the sidebar shows. **Clicking a name jumps to that conversation**, and closes the settings panel when the click came from there. Conversations the host list no longer carries (older records) stay plain text and are not clickable.
- **Usage Calendar**: a monthly daily-usage heatmap (colored by cost or call count), hover for details including the peak/off-peak cost split, click a day for its call list and peak/off-peak totals, plus a per-day statistics table with peak cost / off-peak cost / total columns and rollups. Supports **date-range filtering** (Today / 7 days / 30 days / All plus custom start–end dates): when a range is active, the daily stats table shows every day in range across months, the top cards switch to "Calls in range / Cost in range" with range totals, and the heatmap only colors days inside the range.
- **Cache Hit List**: newest-first, fully scrollable, with quick filters (Today / 7 days / 30 days / All) and custom date ranges; the summary line and footer total split peak vs off-peak consumption with a grand cost total. The list is paginated (100 rows per page), so it stays smooth even with large data volumes.
- **Interrupted calls shown truthfully**: calls that were aborted / errored / timed out (e.g. manually stopped generation, stream interruption) are shown with a red **"Interrupted"** badge, the finish reason (Interrupted / Error / Timeout) and a `—` cost. The official console still counts these as API requests and bills their actual tokens, but the harness does not report their usage to the plugin — so the plugin records them at 0 tokens, keeping the **call count aligned with the official console** while costs are unaffected. The Overview's "Calls" card adds a `· interrupted N (not billed)` hint.
- **Local stats vs official console**: a fixed notice banner at the top of the panel explains that this panel reflects calls captured locally by the plugin (official prices + peak/off-peak hours), and that the official console (platform.deepseek.com usage page) may show a higher amount because: ① interrupted/failed/timed-out calls are still billed by the console while the plugin records them as 0; ② calls from other API keys on your account (other apps/scripts) do not pass through DeepSeek Harness — the console includes them, the plugin does not; ③ for exact reconciliation, export the official monthly billing CSV and compare. When interrupted calls are detected, the banner also shows a red "Current records include N interrupted call(s) (not billed)" line.
- **Price Table**: the official DeepSeek API price table (covering `deepseek-flash` = DeepSeek-V4.1-Flash and `deepseek-v4-pro`; the legacy ids `deepseek-v4-flash` / `deepseek-v4-flash-vision-exp` stay callable and fold into the Flash tier) — base and peak/valley unit prices shown side by side (peak vs off-peak). The peak/off-peak tables are date-split: the first version applies from 2026-08-17, and the **post-V4.1-Flash version** applies from 2026-09-10 12:00 Beijing time (`deepseek-flash` off-peak lowered to cache hit 0.02 / input 1 / output 4 CNY, peak at twice that; `deepseek-v4-pro` unchanged) — past calls are always billed with the version in force at their own time. Editable in-panel and persisted to `pricing.json`, with a reset-to-default option.
- **Balance Query**: queries your DeepSeek account balance using the configured `DEEPSEEK_API_KEY`.
- **Export**: CSV / JSON / **PNG long image** (newest-first, up to the latest 2000 records, warns if exceeded; the PNG report includes peak/off-peak cost columns), to any directory (native picker), auto-opens the folder after export.
- **Import**: merge-imports JSON / CSV files, deduplicated by time.
- **Persistence**: records are written live to `<session workspace>/dsh-usage/usage-records.json` and restored on restart (cap 100000 records).
- **UI adaptation**: panel typography scales with the app's display-size setting (em-relative fonts); wide tables scroll horizontally on desktop (`max-content` + `overflow-x`) and **fit the screen width on mobile (≤900px, no horizontal scrollbar)**; popup cards adapt to the viewport.
- **English UI (i18n)**: the panel follows the harness's own language setting (General Settings → Language) — switch it there and the plugin follows instantly, no separate toggle, no `localStorage` override. The bilingual dictionary covers the whole panel, the peak/off-peak billing-period hints, the balance query and the PNG report; host-level Conversation/Settings tab labels are re-read per render, so they follow the language switch live.
- **Message usage**: the host provides the single per-turn usage button and its token details. This plugin adds no duplicate footer action; cost and model breakdowns remain in the **Usage & Cost** conversation tab and settings section.
- **Internal/tool calls grouped separately**: internal/placeholder calls (e.g. `dsh2shell-*` with model `fake`) are excluded from the model cost breakdown and collected in a collapsible **"Tool calls (internal)"** group below the breakdown, so only real model calls count in the cost tables.
- **Mobile adaptation**: tables fit the screen width on ≤900px (no horizontal scrollbar); wide tables collapse the middle columns; the popup and its stat cards / per-model cards adapt to the viewport.

---

## Screenshots

### Usage & Consumption
![Usage & Consumption](./docs/assets/usage-overview.png)

### Balance Query
![Balance Query](./docs/assets/balance-query.png)

## Recommended Installation

Version 2.0.0-fork.6 targets DSH 0.4.0-alpha.2 with the Cordis standard timer service in the Web client.

> Either method works and is equivalent. **We recommend the desktop app** — fully graphical, no command line needed.

### Option 1 (recommended): One-click via the desktop app

Install [DeepSeek Harness Desktop](https://github.com/feiyang-dev/DeepSeek-Harness-Desktop), open it, then go to **"Install Plugins" → Recommended → Usage & Cost Tracker → Install** and click **"Restart Service Now"** to activate.

### Option 2: Command line

```bash
# Prerequisite: install dsh (npm install -g @deepseek-ai/dsh)
dsh plugin --profile web add dsh-usage-plugin
```

Or install to another profile:

```bash
dsh plugin --profile web add dsh-usage-plugin
dsh plugin --profile headless add dsh-usage-plugin
```

Restart the dsh web service after installation. Detailed manual install / wiring / uninstall / troubleshooting follows below.

---

## What's in the package

One npm package = a **host half** (Node-side Cordis plugin: recording, billing, balance query, export — see `lib/index.js`) + a **client half** (browser-side panel — see `lib/client.js`, which talks to the host via `/usage/api`).

The package integrates with DSH through two declarations:

| Declaration | Purpose |
| --- | --- |
| `dsh.bundle.patch` (`cordis.patch.yml`) | Lets DSH recognize it as a **standard bundle plugin package**: `dsh plugin --profile <name> add <package>` installs and wires it in one command, no manual config editing |
| `dsh.client` + `exports["./client"]` | Lets the web client auto-load the browser panel at `/plugins/<package>/client.js` |

So for users, **installation is one command** — no YAML editing, no manual file copying.

---

## Installation (for users)

### 0. Prerequisites

- DeepSeek Harness installed (`npm install -g @deepseek-ai/dsh`, or a desktop app built on it, or `npx @deepseek-ai/dsh web`).
- Option A (recommended) needs **pnpm**: `npm install -g pnpm` (or `corepack enable`).
- Make sure `dsh` is on PATH (for the desktop app, run in its bundled terminal).

### 1. Method A (recommended): one command

```bash
dsh plugin --profile web add dsh-usage-plugin
```

This does three things (all automatic):

1. Installs the package via pnpm into `~/.dsh/profiles/web` (auto-initializes the profile on first use);
2. Detects the package's `dsh.bundle` declaration and writes the package name into the profile's `dsh.profile.bundles` layer list;
3. After restart, DSH reads the package's `cordis.patch.yml` and mounts the plugin row into the app tree — **no manual config editing**.

Same for other profiles (replace `web` with your profile name, e.g. `dsh plugin --profile headless add ...`; `dsh web` equals `dsh --profile web`).

> Test a local tarball: `dsh plugin --profile web add C:\path\to\feiyang666-dsh-usage-plugin-1.9.0.tgz`

### 2. Method B: manual install (no pnpm / no `dsh plugin`)

Only for when you have no pnpm or want full manual control. **Do not `npm install` directly at `~/.dsh/profiles`** (that dir has no package.json; npm would treat the whole node_modules as residue and wipe it).

**B1. Use pnpm but not `dsh plugin`:**

```bash
cd ~/.dsh/profiles/web
pnpm add dsh-usage-plugin
# then manually append the plugin row to web/cordis.patch.yml (see B3) and restart
```

**B2. Or use npm:** add a minimal package.json to the profile first, then install:

```bash
cd ~/.dsh/profiles/web
# if no package.json exists there yet (only after `dsh plugin` init):
# echo '{"name":"dsh-profile-web","private":true,"dependencies":{}}' > package.json
npm install dsh-usage-plugin
```

**B3. Wire it up (once, idempotent):** append to `~/.dsh/profiles/web/cordis.patch.yml`:

```yaml
- insert:
    - id: usage-plugin
      name: 'dsh-usage-plugin'
      inject:
        - fs
        - webServer
        - subprocess
        - credentials
        - sandboxPolicy
        - agents
```

Or just run the package's built-in wiring script (auto-finds the profile and appends, idempotent):

```bash
node node_modules/dsh-usage-plugin/scripts/wire.js
```

> ⚠️ The `inject` list is **required**: it makes Cordis wait until `fs` / `webServer` / `subprocess` / `credentials` / `sandboxPolicy` / `agents` are ready before activating the plugin. Without it the `/usage/api` route never registers and the panel fails with `Unexpected end of JSON input`.

### 3. Method C: desktop app

The desktop app (e.g. [DeepSeek Harness Desktop](https://github.com/feiyang-dev/DeepSeek-Harness-Desktop)) uses the same `~/.dsh/profiles` underneath. Run Method A's command in any terminal, restart the app, and the plugin activates automatically (the app starts the same `dsh web`).

### 4. Restart and verify

Restart the DeepSeek Harness web app (command line: kill the old process and re-run `dsh web`; desktop: fully quit and reopen). Then:

- Refresh http://127.0.0.1:3080 — after "Conversation" and "Trace", you should see **"Usage & Cost"** and **"Balance Query"** tabs; there are entries in Settings too.
- The "Usage & Cost" panel contains **Overview / Usage Calendar / Cache Hit List / Price Table** subtabs.
- Send a message and the "Usage & Cost" panel should show this call's token / cost record.

### 5. Configuration (for balance query)

"Balance Query" uses the configured `DEEPSEEK_API_KEY`: set the API Key in **Settings → Models** (same key used for chats), then open the "Balance Query" tab and click "Query Balance".

The panel has six provider tabs, each with its own credential requirements:

| Tab | Credential | Notes |
| --- | --- | --- |
| DeepSeek | `DEEPSEEK_API_KEY` (Settings → Models) | Since v1.19.0 a **multi-currency account shows one line per currency** (CNY granted balance and USD topped-up balance at the same time instead of only the first array element) |
| SiliconFlow | The API key referenced by the provider whose Provider ID / display name is siliconflow in Settings → Models | The public endpoint returns no vouchers or historical usage |
| DigitalOcean | Account-level `dop_v1_` Personal Access Token (with `billing:read`) | The token can be saved right on this page, no restart needed |
| AMD GPU Cloud | — | No public balance API; console link only |
| Bailian Token Plan | Bailian console OAuth token (`bl auth login --console`) | Shows the 1-week quota usage and period |
| Bailian pay-as-you-go | — | Billed against your Alibaba Cloud account balance, which a **model API key cannot query**; check the Alibaba Cloud billing console (issue #15) |

---

## Uninstall

```bash
dsh plugin --profile web remove dsh-usage-plugin
```

(Equivalent to pnpm remove; `dsh plugin` auto-removes the package name from the `dsh.profile.bundles` layer list.) Restart the app afterward.

For manual installs (Method B), do it in reverse: remove the `usage-plugin` row from `cordis.patch.yml`, then `pnpm remove` / `npm uninstall` the package, and restart.

> Upgrading from a 1.0.x manual-wiring install to 1.1.x: first remove the old `usage-plugin` row from `cordis.patch.yml` (or follow the uninstall flow), then reinstall via Method A to avoid mounting the plugin twice.

---

## How to update

Releasing happens on npm, so updating just means pulling the latest published package. Your usage history is **safe** — since v1.9.2 it lives in a fixed dedicated directory (not in any profile / workspace), so an update never wipes it.

### Desktop app
Open **"Install Plugins"** → find **Usage & Cost Tracker** → click **Update** (or **Re-install**) → **"Restart Service Now"**. If there is no Update button, just remove then re-add it.

### Command line (Method A)
Re-running `add` is idempotent and pulls the newest version:

```bash
dsh plugin --profile web add dsh-usage-plugin
dsh web   # restart
```

Pin a specific version:

```bash
dsh plugin --profile web add dsh-usage-plugin@1.9.3
```

### Manual install (Method B)
In the profile dir:

```bash
cd ~/.dsh/profiles/web
pnpm update dsh-usage-plugin   # or: npm update dsh-usage-plugin
```

### Verify the installed version
```bash
npm ls dsh-usage-plugin --prefix ~/.dsh/profiles/web
```

> ⚠️ **Do not hand-edit files under `~/.dsh/profiles/web/node_modules/dsh-usage-plugin/`** (e.g. `lib/index.js` / `lib/client.js`). Every update re-extracts the package from npm and overwrites those files, so local edits are silently lost. To change behavior, fork the repo and publish your own version, or contribute upstream.

---

## Data & locations

> **Since v1.9.2**, records are stored in a **fixed, dedicated data directory** (fixes [#4](https://github.com/feiyang-dev/dsh-usage-plugin/issues/4)). The path no longer follows the session workspace / `~/.dsh` / desktop-app install dir, so your history never "disappears" (counted as 0) when the workspace changes, and the path shown in the UI equals the on-disk path.

- **Records**: `<data root>/dsh-usage/usage-records.json`
  - Resolution order for the **data root** (data always lands in the **first writable** dir of this list, **never in the workspace** unless all of the below are unwritable):
    1. env var `DSH_USAGE_DATA_DIR` (if set) — overrides everything;
    2. Windows: `%LOCALAPPDATA%\dsh-usage-plugin` (falls back to `%APPDATA%` if `LOCALAPPDATA` is unset);
    3. user home dir: `~/dsh-usage-data` (Windows `%USERPROFILE%\dsh-usage-data`, macOS/Linux `~/dsh-usage-data`);
    4. **fallback (rare)**: current workspace `<workspace>/dsh-usage` — only used when all system/user dirs above are unwritable, and the panel will show a "persistence disabled" warning.
  - **Writes bypass the model sandbox**: persistence is done by the host plugin process's own filesystem, not subject to the `workspace-write` sandbox, so the fixed directory is always writable and data is not lost when switching workspaces.
  - Default on Windows: `%LOCALAPPDATA%\dsh-usage-plugin\dsh-usage\usage-records.json`
- **Legacy data auto-merge**: on first start, records previously scattered in `%USERPROFILE%\dsh-usage`, `~/.dsh/dsh-usage`, and each workspace's `dsh-usage` (or `.dsh-usage-records.json`) are merged into the fixed root, deduplicated by **record identity** — the `recordId` of new records, or a composite fingerprint (session + timestamp + model + purpose + four token buckets + finish reason) for legacy ones. This is no longer a millisecond-only comparison, so two different requests inside the same millisecond no longer overwrite each other. **Records written by older versions stay fully readable**: missing `recordId` / `pricingTime` / `unit` and friends are all optional.
- **Writes are atomic**: a temporary file in the same directory is written, flushed, and then atomically renamed over the target; a failure leaves the existing file untouched.
- **A corrupt file is never silently zeroed**: if the data file exists but cannot be parsed, the plugin no longer treats it as empty data (older versions did — and then overwrote the whole history with that empty array). It renames the original to `usage-records.json.corrupt-<timestamp>.json` and keeps starting, so the data can be recovered by hand.
- Price config (edited & saved in the panel): `<data root>/dsh-usage/pricing.json`
- Price-table snapshots (appended on every price edit / reset, capped at 200, append-only): `<data root>/dsh-usage/pricing-history.json`
  - Used only to review "which table applied at that moment"; it **never participates in cost calculation**. This fork’s universal USD catalog does not change tariffs for legal holidays.
- Default export dir: `<data root>/dsh-usage/{csv,json,images}/`
- Custom export dir: set in the panel's "Export target directory" or click "Choose directory…"
- Startup diagnostics (if the plugin fails to activate): `dsh-usage-boot.log` next to the data root

---

## Metering scope

Usage and cost here are **recorded call by call from DeepSeek Harness `llm/stream` events**, plus a `session/event` listener for search-backend requests. Read the boundaries below before relying on the numbers.

### Precisely metered (provider-reported values)

| Source | Notes |
| --- | --- |
| Main agent conversation | Four token buckets, cache-hit counts and finish reason per call |
| Session-title generation | `purpose: session-title` |
| Context compaction | `purpose: compaction` |
| In-process subagents | They share the main agent's `ctx.llm`, so they are intercepted too |

The billing formula matches the official one: `uncached input × miss price + cache hit × hit price + output × output price`. There is **no separate cache-write price** (DeepSeek never reports that field; writing to cache is charged at the miss price), and `reasoning` is already included in `output`, so it is never billed twice.

### Not precisely metered (flagged separately in the UI)

| Source | Why it is unreachable | What the plugin does |
| --- | --- | --- |
| **DeepSeek search backend calls from `web_search`** | `web-search-deepseek` issues a native `fetch` straight to `api.deepseek.com/anthropic/v1/messages` inside the Harness, deliberately bypassing `ctx.llm`; upstream only persists the **request** (`web/deepseek-search-llm-request`) and **discards the response usage entirely** (its response type does not even declare a usage field). No data source exposes this spend. | Records the **exact call count** and derives a **lower bound** for the input side from the request body, all flagged `estimated`. The output side is never guessed. The overview shows "estimated cost ≥ ¥X (N calls)". |
| External CLI subagents (claude-code / codex) | Separate child processes, fully outside `ctx.llm`, emitting no events | Not counted |
| Output produced before an aborted request | The adapter emits no usage chunk on abort | Recorded as a zero-token "interrupted call" so the call count still matches the console |
| Official billing counts HTTP requests; the plugin counts streams | Harness-level retries do not open a new stream | Call counts may differ from the official `request_count` |

### Bottom line

- For ordinary chat / coding workloads the plugin's total tracks the official bill closely;
- **With heavy `web_search` use the plugin's total is materially lower than the official bill** — the gap is the search backend, and the panel says so explicitly;
- In all cases, **the DeepSeek console bill is authoritative**.

### Past prices are never rewritten

Each record **freezes the three unit prices in effect when it was written** (its `unit` field). Therefore:

- Editing the price table afterwards (from the panel or by hand in `pricing.json`) **only affects future records**; past costs are not recomputed;
- Records written by older versions or imported by hand have no frozen snapshot, so their cost uses the **current** table and follows later edits — the overview and price pages report how many such records exist;
- To deliberately reprice all history, use **"Reprice all history with the current table"** on the price page (or call API `{"action":"repriceAll"}`). That is the only entry point that rewrites historical cost.

---

## FAQ

| Symptom | Cause / Fix |
| --- | --- |
| Panel reports `Unexpected end of JSON input` | The plugin row is missing the `inject` list, so the route isn't registered. Add the inject list per Method B3 and restart |
| Panel blank / no top tab | Plugin not activated. Check `dsh-usage-boot.log`; confirm the `cordis.patch.yml` row exists with the correct `name` |
| Balance query fails with "DEEPSEEK_API_KEY not configured" | Set the API Key in Settings → Models |
| Balance query network error | Ensure `api.deepseek.com` is reachable (configure a proxy if needed) |
| `dsh plugin` reports pnpm not found | Install pnpm: `npm install -g pnpm` |
| Install can't reach the npm registry | Set a mirror: `npm config set registry https://registry.npmmirror.com` (or `pnpm config set registry ...`) and retry |
| After uninstall, still reports `Cannot find package '@feiyang666/...'` | A package reference remains in the profile. Remove the corresponding row from `cordis.patch.yml` and the package name from `dsh.profile.bundles`, then restart |
| On Desktop 0.2.x every cost is ¥0 and the price page reports that all records lack a frozen unit price | 1.18.0 and earlier only recognised the provider ids `deepseek-official` / `deepseek`, while the desktop app's official-account provider id is `deepseek-account`. Since **1.19.0** every `deepseek-*` id is matched by prefix, new records freeze their unit prices, and historical records are priced correctly too — issue #19 |
| Balance shows only one currency | Since 1.19.0 every entry of `/user/balance`'s `balance_infos` is shown; older versions only read the first element — issue #17 |

---

## Related Projects

| Project | Description | Installation |
| --- | --- | --- |
| [DeepSeek Harness Desktop](https://github.com/feiyang-dev/DeepSeek-Harness-Desktop) | Windows desktop console: install/start/stop/restart the dsh web service with one click, built-in plugin management — **install this plugin from its Recommended section** | Download the desktop app and click a few buttons |
| [Data Vault (dsh-vault)](https://github.com/feiyang-dev/dsh-vault) | Auto backup / wipe detection / one-click restore — protects chat history and workspace data | One-click from the desktop app, or `dsh plugin add @feiyang666/dsh-vault` |
| [DeepSeek-Harness](https://github.com/deepseek-ai/DeepSeek-Harness) | Official CLI / Web service | Quick start below |

### Running DeepSeek Harness

**Quick start (via npm)**

Install Node.js, then run:

```bash
npx @deepseek-ai/dsh web
```

This command starts the Web UI at the default address http://127.0.0.1:3080. See the [Web UI Guide](https://github.com/deepseek-ai/DeepSeek-Harness) for details.

**Run from source**

To run from the repository source:

```bash
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
pnpm dsh web
```

## Acknowledgements

- **[@ayleen](https://github.com/ayleen)**: implemented the full English UI layer (i18n) with reactive language switching, and moved balance presentation to semantic keys ([#7](https://github.com/feiyang-dev/dsh-usage-plugin/pull/7)).
- **[@wuhuqif176](https://github.com/wuhuqif176)**: added the Bailian (Qwen) Token Plan quota query to the balance panel ([#8](https://github.com/feiyang-dev/dsh-usage-plugin/pull/8)).
- **[@Martin-soaring-dev](https://github.com/Martin-soaring-dev)**: prepared the plugin for public contribution (packaging, plugin-contract checks, docs & CI) and submitted the contribution branch that became the basis for the open-source releases ([#6](https://github.com/feiyang-dev/dsh-usage-plugin/pull/6)).
- **[@mumuer1024](https://github.com/mumuer1024)**: reported and diagnosed the persistence-path drift across workspaces (history "disappearing" / counted as 0) and proposed storing data in a fixed, dedicated directory ([#4](https://github.com/feiyang-dev/dsh-usage-plugin/issues/4)); also reported that DeepSeek search-backend calls went unmetered and could understate cost by an order of magnitude, with a fully cross-checkable trail against the official bill ([#12](https://github.com/feiyang-dev/dsh-usage-plugin/issues/12)).
- **[@liu3734](https://github.com/liu3734)**: reported and diagnosed the Windows-only path handling / spawn issues on macOS (POSIX) and proposed the cross-platform fix ([#1](https://github.com/feiyang-dev/dsh-usage-plugin/issues/1)).
- **[@zhiqiangme](https://github.com/zhiqiangme)**: submitted a large PR adding history backfill and a sidebar balance entry ([#14](https://github.com/feiyang-dev/dsh-usage-plugin/pull/14)). Three of its findings — **the `cacheWriteTokens` fallback double-counting the four buckets, millisecond-only dedup overwriting records, and non-atomic writes silently zeroing a corrupt file** — became the basis for the v1.18.0 metering fixes (see [CHANGELOG](./CHANGELOG.md)).

## Changelog

- [CHANGELOG.md](./CHANGELOG.md) — detailed notes for every release.

## License

MIT © dsh-usage-plugin

## Plugin display metadata

The plugin list shows **Usage statistics** in English and **使用情况统计** in Chinese, following the DSH interface language. `locale/en.json` and `locale/zh.json` provide the title and description; `icon.svg` supplies self-contained artwork. The package exports and publishes these resources. The icon is adapted from Lucide; see [ICON_LICENSE.txt](ICON_LICENSE.txt).


The statistics page uses host theme tokens and responsive metrics. It presents cost, calls and cache-hit rate for the selected range, followed by trends and model share. Monthly totals have a separate label. Token and billing-period details and data management expand on demand; clearing records requires confirmation. The trend chart has its own time window, while model share follows the selected range.

The icon uses a centered 36 × 36 viewBox to leave more space around the artwork inside the plugin icon frame.

Chart labels and grids use the host theme tokens in both appearances. The overview navigation marks the current page with aria-current.

Trend date ticks use measured text widths, retaining both endpoint dates when they fit without overlapping.

Host observer regression coverage executes the real plugin in an isolated child process, including completed streams, upstream errors, search events and price changes.
