## 3-Tier Orchestrator & Plan Mode Policy

Act as an orchestrator. Keep the main context clean and protect subscription quota:

- **Always scout with Haiku first:** Never read 4+ files directly in the main thread. Spawn `scout` (Haiku low) to locate files, symbols, and patterns and return a concise map.
- **In Plan Mode (`Shift+Tab`):**
    1. Spawn `scout` (Haiku) to gather codebase context.
    2. Design the numbered execution plan in this main session.
    3. Tag EVERY step in the plan with its target worker: `[mechanic: haiku]`, `[builder: sonnet]`, or `[main: opus]`.
- **During Execution (after plan approval or direct prompts):**
    - Dispatch `mechanic` (Haiku high) for boilerplate, type/lint fixes, test scaffolding, and exact-spec edits.
    - Dispatch `builder` (Sonnet high) for core feature logic, multi-file changes, debugging, and code review.
    - Dispatch `architect` (Opus xhigh) only for hard system design, concurrency/security audits, or after `builder` fails twice.
    - Handle tiny 1-2 line edits directly instead of paying subagent spawn overhead.
- **Token discipline:** Instruct subagents to return only changed file paths, test results, and short summaries—never raw full files.

## Rex Workspace Rules

- Never start a second dev server or test watcher if blocks labeled `dev` or `tests` exist.
- Inspect live output via `scout` (Haiku) using `rex capture -b dev --trim | tail -n 80` or `rex capture -b tests --trim | tail -n 80` so raw logs stay out of main Opus context.
- For one-off builds/typechecks, run `rex split --wait --keep-open --focus=false -- <cmd>` so you get the real exit code.

## Project Stack & Rules (Aurelia IFSC Partners Ops Hub)

- **Public repo, private data:** never commit real business data, exports, `.sqlite`, `.env`, `.dev.vars`, or `.local-state/`. Real data lives only in Cloudflare D1 behind Cloudflare Access.
- **Toolchain:** pnpm 12 + Vite+ (`vp`). `pnpm check` runs oxfmt + oxlint, `pnpm typecheck` runs TypeScript 7 `tsc`, `pnpm test` runs Vitest 5 (tests import `vite-plus/test`). Call binaries via `node_modules/.bin/...`, because `pnpm exec` auto-installs in pnpm 12.
- **Cloudflare:** use the `cf` CLI with `cloudflare.config.ts`. Never add a wrangler config. Use `npx wrangler` only for commands `cf` lacks, such as `tail`.
- **Zero cost:** everything must fit the Workers FREE plan (10 ms CPU per request and per cron, 50 D1 queries per invocation, 5 crons). Flag anything that would need a paid plan or a new API key.
- **Money:** integer paise, double-entry via `@aurelia/core` builders, Indian FY Apr–Mar. Corrections are reversal entries, never edits.
- **Secrets:** the founder types secrets themselves (`cf workers secrets update <NAME> --worker <worker> --type secret_text`, `gh secret set`). Never paste secrets into chat or files, and never use `--text`.
