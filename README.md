# opencode-usage-stat

Token usage statistics and polished offline HTML dashboards for **OpenCode V2** (opencode2).

`opencode-usage-stat` is the V2 rebuild that merges:

- the real-time **TUI sidebar** (token / cache / performance stats for the current session) from the tokenwatch lineage, and
- the **polished self-contained session & cumulative HTML dashboards** (model logos, ECharts, interactive background) from the original usage-stat.

It also adds an opt-in **Provider Usage** sidebar block with 20 integrations, including **OpenCode Go**, **Codex**, **Claude**, **Vercel Token Pass**, **Ollama Cloud**, **Command Code**, and tracked **Droid / Factory** consumption (~15 s timeout, auto-refresh every 2 minutes). Plugin-backed Devin and Droid rows additionally require their provider plugin (Devin: `opencode-devin-v2`; Droid: `opencode-droid-v2` or `opencode-droid-direct`) and an enabled model at the current location.

Everything runs locally. V2 has no `opencode db` CLI, so all aggregation uses the V2 client (`@opencode-ai/client` OpenCodeClient, exposed as `context.client`) — sessions and messages are fetched through the V2 API (cursor-paginated `session.list` / `message.list`) and folded into the same report contract the dashboards expect.

## Features

### `/usage` (TUI menu — no LLM round trip)

Opens a local menu:

- **Current Session** — session + child/subagent HTML dashboard
- **Last 5 Hours / Last 7 Days / Last 30 Days / All Time** — cumulative dashboard in the chosen format
- **HTML / Text / JSON** report formats

Shortcut arguments:

- `/usage 0` (or `/usage all`) — total usage report for the entire history
- `/usage <N>` — cumulative report for the last N days (1–3650)
- `/usage settings` — open settings

`/session-usage` and `/total-usage` remain as compatible aliases that open the same local menus.

### TUI sidebar (current session, real-time)

- Per-model token totals, cache hits / MISSING, cost, trend
- `INPUT` includes uncached input **and cache writes**; cache reads remain a separate bucket. Cache hit rate is `cacheRead / (uncachedInput + cacheRead + cacheWrite)`. `TOTAL` counts every bucket once, including reasoning. The same cache denominator is used by the sidebar, trends, performance statistics, and HTML reports.
- Cursor-paginated history restore, so pre-compaction usage remains counted after service or TUI restarts
- Performance: TTFT, TPS, latency (per model, avg/min/max/percentiles)
  - TTFT means **local OpenCode prompt enqueue → first text/reasoning/tool-input event**. V2 does not expose a transport-neutral “provider request sent” timestamp, so this is an upper bound that includes local queueing and request preparation. It is recorded only when a user prompt can be associated with the first step.
  - Latency means **local prompt enqueue → provider response-body end** (`session.step.streamed`) for that first step, excluding subsequent local tool execution.
  - TPS is response-body throughput: `(visible output + reasoning tokens) / (step streamed − step started)`. The sidebar aggregates samples as total completion tokens divided by total response-body time, rather than averaging per-step rates. This keeps tool-input tokens and their streaming time in the same measurement domain.
  - Performance records use schema v2; legacy performance samples are ignored because their timing window did not include tool-input streaming.
- Pricing estimates
- **Provider Usage** block:
  - **OpenCode Go** — rolling / weekly / monthly windows with percent + reset time
  - **DeepSeek** — account balance (USD preferred, then CNY)
  - **Codex** — rate-limit windows (primary/secondary) and credits / spend limit
   - **Command Code** — 5-hour / weekly windows, billing-cycle credits, and plan
   - **Droid (Factory)** — current-session/subagent consumption from `opencode-droid-v2`'s public usage RPC, in Factory Service Credits (FSC), not dollars; plus real account quota windows (standard/core 5h · weekly · monthly used % + resets, extra-usage cash balance) when a Factory credential resolves (CLI keyring or saved web credential). With `opencode-droid-direct` (no usage RPC) the row shows the account quota only.
  - Each enabled provider appears collapsed immediately and refreshes independently every 2 minutes with a ~15 s timeout.

### Session / total dashboards

Single self-contained HTML files (ECharts, background, icons, styles embedded). Written to `~/.opencode/reports/` and opened in the default browser. Up to 50 reports are retained.

- Token, request, cache, latency, cost, and error KPIs
- Model distribution, request trends, latency, cache-hit charts
- Calendar / hourly heatmaps, provider summaries, cost share
- Reported cost vs API-equivalent cost estimates
- Sortable, paginated tables; embedded JSON export

## Requirements

- OpenCode V2 (`opencode2`), plugin SDK `@opencode-ai/plugin` (V2 `Plugin.define` entrypoints)
- Node.js `>= 18`
- npm

## Installation

After the package is published, install and configure both entrypoints globally:

```bash
opencode2 plugin add opencode-usage-stat@2.8.0
```

Or clone and build from source:

```bash
git clone https://github.com/DDwsgood/opencode-usage-stat.git
cd opencode-usage-stat
npm install
npm run build
```

Add the package directory to your OpenCode V2 plugin config (e.g. `opencode.json` or the project `.opencode/opencode.json`):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "file:///absolute/path/to/opencode-usage-stat"
  ]
}
```

The plugin exposes three entries: `.` / `./server` (V2 server definition via `Plugin.define({ id: "opencode-usage-stat", tui: true, setup })`) and `./tui` (V2 TUI module via `@opencode-ai/plugin/tui` `Plugin.define`). Restart opencode2 after changing plugin configuration.

## Provider credentials

Provider usage checks are disabled by default. Enable them explicitly in the TUI plugin entry; credentials remain outside configuration:

```jsonc
{
  "plugins": [
    {
      "package": "/absolute/path/to/opencode-usage-stat/dist/tui.jsx",
      "options": {
        "providerUsage": {
          "opencode-go": true,
          "deepseek": false,
          "codex": true,
          "claude": true,
          "kimi-for-coding": false,
          "zai-coding-plan": false,
          "zhipuai-coding-plan": false,
          "minimax-coding-plan": false,
          "minimax-cn-coding-plan": false,
          "openrouter": true,
          "vercel": false,
          "ollama-cloud": false,
          "github-copilot": false,
          "github-copilot-addon": false,
          "google": false,
          "xai": false,
          "cursor": false,
          "command-code": false,
          "devin": false,
          "droid": false
        },
        "providerUsageDisplay": "used"
      }
    }
  ]
}
```

Only providers set to `true` are queried. The plugin reads credentials **at runtime only** and never prints, logs, or writes secrets.

### Supported providers

| Provider id | Name | Credential |
|---|---|---|
| `opencode-go` | OpenCode Go | API key |
| `deepseek` | DeepSeek | API key |
| `codex` | Codex / ChatGPT | OAuth access token (+ optional account id) |
| `claude` | Claude Pro/Max | Claude Code OAuth access token (auth.json) |
| `kimi-for-coding` | Kimi for Coding | API key |
| `zai-coding-plan` | z.ai Coding Plan | API key |
| `zhipuai-coding-plan` | Zhipu AI Coding Plan | API key |
| `minimax-coding-plan` | MiniMax Coding Plan (intl) | API key |
| `minimax-cn-coding-plan` | MiniMax Coding Plan (CN) | API key |
| `openrouter` | OpenRouter | API key |
| `vercel` | Vercel Token Pass | AI Gateway API key (`AI_GATEWAY_API_KEY` / `VERCEL_AI_GATEWAY_API_KEY`, OpenCode `provider.vercel.options.apiKey`, secure `vercel.json`, or credential DB / `auth.json`) |
| `ollama-cloud` | Ollama Cloud | API key (OpenCode `ollama-cloud` credential, `OLLAMA_CLOUD_API_KEY` / `OLLAMA_API_KEY`); optional session cookie fallback |
| `github-copilot` / `github-copilot-addon` | GitHub Copilot | OAuth access token |
| `google` | Google Gemini / Antigravity | OAuth refresh token (auth.json / antigravity-accounts.json) |
| `xai` | xAI / Grok | OAuth access + refresh token (auth.json) |
| `cursor` | Cursor | access token (secure JSON file) |
| `command-code` | Command Code | API key (`COMMAND_CODE_API_KEY` or `~/.commandcode/auth.json`) |
| `devin` | Devin | `opencode-devin-v2` plugin credentials (shown only when that plugin is installed and a devin model is enabled) |
| `droid` | Droid (Factory) | Public `opencode-droid-v2` usage RPC (session FSC); either droid plugin gates the row. Account quota via the Factory CLI keyring (auto-rotated) or a saved Factory web credential (secure JSON file) |

While collapsed, each provider row shows the labeled short-form usage
`n%/5h m%/7d`. Monthly or billing-cycle totals are only shown when expanded.
Expanding a row lists every
quota window with reset times. The display mode — used vs remaining percentage —
can be switched via `/usage ▸ Settings ▸ Provider Usage Display Mode`, or set
with the `providerUsageDisplay: "used" | "remaining"` plugin option.

The status dot reflects the most-used quota window (equivalently, the least
remaining): red at 90% used, amber at 70%, otherwise green. This includes
weekly/monthly windows even when their values are not shown in the collapsed
summary, and is independent of the display mode.

Resolution order (per provider):

1. **OpenCode V2 credential database** — `~/.local/share/opencode/opencode.db` (respects `XDG_DATA_HOME` and `OPENCODE_DB`)
2. **OpenCode OAuth auth file** — `~/.local/share/opencode/auth.json` (Claude, Codex, Copilot, Gemini/Antigravity, xAI)
3. **Environment variables**:
   - OpenCode Go: `OPENCODE_GO_API_KEY` or `OPENCODE_API_KEY`
   - DeepSeek: `DEEPSEEK_API_KEY`
   - Kimi: `KIMI_FOR_CODING_API_KEY` or `KIMI_API_KEY`
   - z.ai: `ZAI_API_KEY`; Zhipu: `ZHIPUAI_CODING_PLAN_API_KEY` / `ZHIPU_API_KEY`
   - MiniMax: `MINIMAX_CODING_PLAN_API_KEY`; MiniMax CN: `MINIMAX_CN_CODING_PLAN_API_KEY`
   - OpenRouter: `OPENROUTER_API_KEY`
   - Vercel Token Pass: `AI_GATEWAY_API_KEY` or `VERCEL_AI_GATEWAY_API_KEY`
   - Command Code: `COMMAND_CODE_API_KEY` or `COMMANDCODE_API_KEY`
4. **Provider CLI auth files**:
   - Command Code: `~/.commandcode/auth.json` (`{"apiKey": "..."}`)
   - Devin: `~/.config/opencode-devin-v2/credentials.json` (`{"apiKey", "apiServerUrl"}` — respects `XDG_CONFIG_HOME`; read-only)
5. **Secure per-provider JSON files** (0600-style local secrets):
   - Ollama Cloud API key: OpenCode provider credential `ollama-cloud` (credential DB / `auth.json`), `OLLAMA_CLOUD_API_KEY` / `OLLAMA_API_KEY`, or `{"apiKey": "..."}` in `~/.config/openchamber/quota/ollama-cloud.json` / `~/.config/opencode/usage-stat/ollama-cloud.json`
   - Ollama Cloud session cookie (fallback only, when no API key works): `{"cookie": "..."}` in either JSON file above
   - Cursor access token: `~/.config/openchamber/quota/cursor.json` (`{"accessToken": "..."}`) or `~/.config/opencode/usage-stat/cursor.json`
   - Vercel AI Gateway API key: `~/.config/openchamber/quota/vercel.json` (`{"apiKey": "..."}`) or `~/.config/opencode/usage-stat/vercel.json`
6. **OpenCode config `provider.<id>.options.apiKey`** — for Vercel Token Pass, reads `provider.vercel.options.apiKey` from `$OPENCODE_CONFIG`, project `opencode.json(c)` / `.opencode/opencode.json(c)`, or global `~/.config/opencode/opencode.json(c)` (read-only)
7. **Safe `.env` parse** (no shell evaluation): `~/.env`, then ancestor directories of the working directory, then an inferred WSL Windows home `.env` — no hardcoded user paths.

**Codex note:** Codex quota uses the OpenCode V2 **OAuth access token** from SQLite/auth.json (with optional `ChatGPT-Account-Id` header) — **not a cookie**. Do not hardcode API keys in plugin configuration or source.

**Claude note:** Claude subscription quota uses the same Anthropic OAuth endpoint as Claude Code (`api.anthropic.com/api/oauth/usage`). It requires an OAuth token from `auth.json`; plain API keys will not work.

**Google note:** refreshing the Gemini/Antigravity access token needs a Google **installed-application** OAuth client supplied via `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` (e.g. the Gemini CLI's public client credentials). Without them the `google` provider reports a configuration error instead of querying quotas.

**Vercel Token Pass note:** quota comes from `GET https://ai-gateway.vercel.sh/v1/credits` using an AI Gateway API key (not a Vercel platform access/CLI token). The row shows only the used percentages for the current 5-hour window and the monthly Token Pass allowance, each with its UTC reset time; Token Pass dollar amounts are not API-equivalent credits and are not displayed. If the team has no active Token Pass, the row reports that instead of showing AI Gateway credits.

**Devin note:** the `devin` row appears only when *all three* hold: `providerUsage.devin` is `true`, the `opencode-devin-v2` plugin is installed at the current location, and an enabled `devin` provider model exists there. Quota comes from the Devin seat-management `GetUserStatus` RPC using the API key stored by that plugin; nothing is written.

**Droid note:** the `droid` row uses the same three-way AND gate: `providerUsage.droid` must be `true`, a droid provider plugin must be installed at the current location, and at least one `droid` model must be enabled. Either droid plugin satisfies the plugin condition: `opencode-droid-v2` (local bridge) or `opencode-droid-direct` (direct HTTP). It combines two independent sources, each degrading on its own:

- *Session FSC* — tracked consumption for the current session and its subagents via the plugin's public RPC `usage` method over the connected OpenCode client. FSC is a credit unit, not dollars. The bridge's live counters are process-local; reloading it does not reconstruct historical FSC. Missing credits stay unknown, and totals covering only part of the session family are marked `≥` (lower bound, partial). Only `opencode-droid-v2` registers this RPC — `opencode-droid-direct` reports no per-session credits, so with only that plugin installed the Session FSC line reads `unavailable` and the row shows the account quota alone.
- *Account quota* — the official Factory billing-limits endpoint (`GET https://api.factory.ai/api/billing/limits`), the same one the web frontend calls for the 5h · weekly · monthly bars. Credentials resolve in two steps:
  1. **Factory CLI keyring** — `~/.factory/auth.v2.keyring` (honors `FACTORY_HOME_OVERRIDE`; `~/.factory-dev` under `FACTORY_ENV=development`). The file is `base64(iv):base64(authTag):base64(ciphertext)` AES-256-GCM; the 32-byte key lives in the OS keyring (service `Factory CLI`, account `auth-encryption-key`) and is read through the `keytar.node` module the CLI ships (`FACTORY_KEYTAR_PATH` overrides the path). A still-valid access token is used as-is; an expired one is rotated through the same WorkOS `/authenticate` endpoint the CLI uses, and the new token pair is re-encrypted and written back (pre-write `.bak` copy, atomic rename, mode `0600`, all other fields preserved) so the CLI never sees a revoked refresh token. `FACTORY_DISABLE_KEYRING` disables this source entirely.
  2. **Saved web credential** — `{ "accessToken": "..." }` in `~/.config/openchamber/quota/droid.json` or `~/.config/opencode/usage-stat/droid.json`; optional `cookie` and `organizationId` fields are also supported (cookie-only authentication remains unverified). Keep the file owner-only (`0600`). This is a read-only fallback: saved tokens are ~24 h WorkOS JWTs and are never refreshed.

  When resolved, the row shows real standard/core windows with used-percent and reset times, plus the extra-usage cash balance (USD, not FSC). The legacy `/api/organization/subscription/usage` endpoint is not the source of these rate-limit bars. Without a credential, account quota is reported as unavailable rather than fabricated; a failed fetch or a keyring refresh rejection is shown as unknown. An `X-Factory-Org-Id` header is sent only when a credential carries an organization ID (the keyring's `active_organization_id`), matching the CLI.

No Factory credentials are ever logged; the only write this plugin performs is refreshing the CLI keyring's own token pair back into the same file when it expires. Requests use `redirect: "manual"` and never echo error bodies. An old host without plugin RPC support reports that limitation.

### Changes in 2.8.0

- Add the **Vercel Token Pass** provider (`providerUsage.vercel`): queries `GET https://ai-gateway.vercel.sh/v1/credits` with an AI Gateway API key (including `provider.vercel.options.apiKey` from OpenCode config) and shows used/remaining percentages for the 5-hour window and monthly allowance with reset times. Token Pass dollar amounts are not displayed.
- Provider Usage expanded rows now show only the reset duration (for example `· 4h`) instead of a `resets` label, reducing wrapping in narrow sidebars.

### Changes in 2.7.0

- Ollama Cloud now reads usage from the official `https://ollama.com/api/balance` endpoint with an API key — resolved from the OpenCode `ollama-cloud` provider credential first, then `auth.json`, `OLLAMA_CLOUD_API_KEY` / `OLLAMA_API_KEY`, `.env`, or `{"apiKey": "..."}` in the secure JSON. The session-cookie HTML scrape is now only a fallback.
- Support both Ollama billing systems: legacy session/weekly limits (`remaining_percent`) and the flat monthly dollar allowance (`balance_usd` / `allowance_usd` / `period`), plus purchased credits as an extra row.
- Ollama Cloud shows reset times for every window, including the monthly dollar pool, and reports an expired cookie as "cookie expired" instead of a generic parse failure.

### Changes in 2.6.3

- Accept `opencode-droid-direct` in the Droid row's plugin gate alongside `opencode-droid-v2`. The direct-HTTP plugin reports no per-session credits, so with only that plugin installed the Session FSC line reads `unavailable` while the keyring-backed account quota (5h · weekly · monthly + extra-usage balance) still renders.

### Changes in 2.6.2

- Droid account quota no longer depends on a manually saved web credential (a ~24 h WorkOS JWT): the provider now reads the Factory CLI keyring (`~/.factory/auth.v2.keyring`), uses its access token while valid, and rotates an expired one through WorkOS — writing the refreshed pair back so the CLI's own session stays intact. The saved JSON credential remains as a read-only fallback; `FACTORY_DISABLE_KEYRING` opts the keyring source out.

### Changes in 2.6.1

- Group expanded Droid quota windows under Standard and Core headings, with shorter 5h, Weekly, and Monthly labels. Values, progress bars, reset times, and fetching behavior are unchanged.

### Changes in 2.6.0

- Include cache writes in INPUT and in all cache-read hit-rate denominators; write-only requests are valid cache statistics, not MISSING.
- Add the gated Droid / Factory row: session-tracked FSC via the existing public bridge RPC, plus account quota windows from the official app.factory.ai subscription endpoint when a saved web credential exists.
- Preserve original persisted token buckets and pricing calculations; no token history is rewritten.

## Usage

In the TUI type `/usage` and pick an action. Reports are written to `~/.opencode/reports/` and the newest report opens automatically.

## Data and privacy

- Sessions/messages are read locally through the V2 plugin client.
- Provider quota checks call the official/known endpoints for each enabled provider with credentials resolved at runtime. Claude uses the Anthropic OAuth usage endpoint; Ollama Cloud uses the official `/api/balance` endpoint with an API key and falls back to scraping the settings page with a user-supplied session cookie; Command Code uses the official CLI's undocumented `/alpha/*` usage endpoints; xAI uses a gRPC-web billing RPC; Google uses the Gemini CLI/Antigravity internal quota RPCs. Undocumented endpoints may change without notice.
- Reports are generated locally and are not uploaded by this plugin.
- API-equivalent cost is an estimate; it may differ from provider billing because of caching, discounts, free tiers, rounding, or missing upstream usage fields.

## Development

```bash
npm install
npm run typecheck
npm run test      # bundles + runs offline unit tests (no network, no real credentials)
npm run build     # declarations + dist/server.js + dist/tui.jsx
```

Project structure:

```text
src/
  server.ts                V2 server entry (Plugin.define, id, tui:true, command.transform)
  tui.tsx                  V2 TUI entry (Plugin.define, data.on, ui.slot, keymap.layer)
  commands.tsx             /usage keymap slash commands → local dialogs/dashboards
  sidebar.tsx              TokenWatch-style panel + Provider Usage blocks
  provider-usage.ts        OpenCode Go / DeepSeek / Codex checks
  provider-usage-blocks.tsx TUI Provider Usage UI (default collapsed)
  provider-collapse.ts     Pure collapse-state helpers (tested)
  credentials.ts           Secure credential resolution (V2 SQLite, env, safe .env)
  factory-keyring.ts       Factory CLI keyring decrypt + WorkOS token rotation
  droid-usage.ts           Droid session FSC RPC + Factory account quota
  queries.ts               V2 client aggregation (cursor pagination) → dashboard contract
  formatter.ts             Report + perf types & formatting
  pricing.ts               models.dev pricing & API-equivalent estimates
  html-common.ts           Shared visual system (self-contained ECharts/background)
  model-icons.ts           Model icon embedding
  session-usage-html.ts    Session dashboard generator
  total-usage-html.ts      Cumulative dashboard generator
  perf-tracker.ts          TTFT/TPS/latency tracker (first-output-aware)
  stats-store.ts           Persisted aggregate stats
  theme-map.ts             ResolvedTheme → panel colors
assets/  icons/  vendor/   Embedded dashboard assets
test/                      Offline unit tests (mocked client/fetch, no network)
```

`dist/` is committed so the repository can also be referenced directly after cloning; run `npm run build` after modifying TypeScript sources.

## License

Project code is available under the [MIT License](LICENSE). Bundled third-party software, model logos, and provider marks remain subject to their own licenses and trademark terms; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
