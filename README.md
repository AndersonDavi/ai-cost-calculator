# AI Cost Calculator

Compare the real cost and capacity of AI coding agents: **Claude Code**, **Codex (ChatGPT)**, **Gemini / Antigravity (Google)**, **Grok Build (xAI)** and **OpenCode Go**.

**Live → [tools.andersonrueda.com](https://tools.andersonrueda.com)**

## What it does (v2.0)

- Side-by-side comparison of the five providers for your workload: cheapest plan that covers it, coverage %, monthly API cost and the model's AA Intelligence Index
- Suggested plan is derived from computed capacity (cheapest plan that covers the load), with a coverage bar per plan
- Models token window limits for Claude Code (Pro, Max, Ultra) and Codex (Plus, Pro $100/$200/$500)
- Models OpenCode Go's per-model dollar caps (5h window = 20%, week = 50% of the monthly cap) for Go ($10) and Go Plus ($40), from the OpenCode console table
- Google AI Pro/Ultra and xAI's X Subscription are listed with their published multipliers; their absolute quotas are not published, so capacity is marked as unknown instead of guessed
- Accounts for per-model quota multipliers and Fable 5.2's 50% weekly cap inside Claude plans
- Applies long-context pricing tiers (>272K on GPT-6.x, >200K on Grok, >100K on Haiku 5.5)
- Covers Claude Opus 5.6, Sonnet 5.6, Fable 5.2, Haiku 5.5, GPT-6.3 Astra, GPT-6.2 Sol, GPT-6.1 Terra, Gemini Helium, Gemini 4 Neon/Carbon, Grok 4.7 and the OpenCode Go catalog (Kimi K3.1 Pro, Qwen4 Max, Step 5, Hy4…)
- Current benchmarks: AA Intelligence Index, Terminal-Bench 4, FrontierCode 2.0, OSWorld 2.x, WebDev Arena, plus SWE-bench Pro/GPQA for older models
- An opinion card for every plan, based on prices, limits and developer feedback
- Shows costs in USD, COP, EUR, and MXN
- Exchange rates updated daily via GitHub Actions (zero external API calls for visitors)

## Presets

Five usage profiles calibrated to real agentic workloads (high cached-token ratios):

| Preset | Use case |
|--------|----------|
| Debug puntual | Isolated bug, short loops |
| Feature SaaS | Backend + frontend + flow review |
| Diseño / UX | Visual iteration, less heavy infra |
| Infra / DevOps | Logs, scripts, diagnostics |
| Seguridad / auditoría | High context, reasoning, traceability |

## Stack

Single HTML file — no build step, no dependencies beyond ECharts and Tabulator (loaded from CDN).

## Exchange rates

`rates.json` is updated once daily by a GitHub Action fetching from [frankfurter.dev](https://frankfurter.dev). Visitors never call any external rate API directly.

## License

MIT
