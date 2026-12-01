---
inclusion: always
---

# Tech Stack

## Repository layout

Two **independent git repositories** in one workspace folder — not nested, not a monorepo:

- `educheck/` (root) — tracks `.kiro/agents/` and `.kiro/specs/` only. `web/` is gitignored here.
- `educheck/web/` — the standalone web app, its own git history, created by `create-next-app`.

Keep this separation when adding files: config/spec/steering work goes in the root repo, application code goes in the `web/` repo.

## Kiro agent (no code, prompt-defined)

- `.kiro/agents/certificate-verification.md`: YAML frontmatter (`name`, `description`, `tools: ["read", "web"]`) + a markdown system prompt. No `write`/`shell` tool access by design (least privilege — the agent reports, it doesn't persist or execute anything).
- There is no automated test harness for this file. Validation is scenario-based: run a sample/demo certificate and a real certificate through it (via `invoke_sub_agent`), and independently re-fetch at least one cited source to confirm no fabricated links or quotes. See `.kiro/specs/certificate-verification/design.md` → Testing Strategy.

## Web app (`web/`)

- **Framework**: Next.js 16 (App Router, Turbopack, Cache Components enabled), TypeScript, Tailwind CSS.
- **Package manager**: npm.
- **Model**: Anthropic Claude via `@anthropic-ai/sdk`. Uploaded PDF/JPG/PNG files are sent directly to the model as `document`/`image` content blocks — there is no separate OCR step, by design.
- **Web verification**: `src/lib/fetchTool.ts` is a fetch-only tool (`fetch_url`) — https/http only, 15s timeout, 200KB raw/8KB-extracted-text caps, HTML-to-text via `cheerio`. There is **no search engine integration in v1** (`cheerio` + raw `fetch`, nothing else); this was an explicit scope decision, not an oversight. Adding real web search is a known follow-up (see tasks.md §7.9).
- **Rendering**: `react-markdown` + `remark-gfm` to render the report (which relies on GFM tables).
- **Auth/persistence**: none. Each request is stateless; nothing is written to disk or a database. `write`/`shell`-style capabilities are intentionally absent from the app's own backend too.
- **Secrets**: `ANTHROPIC_API_KEY` via `.env.local` (gitignored). `.env.local.example` is explicitly un-ignored (see `web/.gitignore`) and tracked as the setup template — never put a real key in it.

### Known Next.js 16 gotchas hit during development

- `export const runtime = "nodejs"` in a route handler conflicts with this project's `cacheComponents` config and throws at request time — don't add it; Node runtime is already the default for route handlers here.
- Reading `new Date()` directly in a component body during render trips Next's static-analysis warning for Cache Components. Read the clock inside a `useEffect` instead (see `src/app/page.tsx`'s `todayDate` state) so server-rendered HTML never embeds "now."

## Commands

```bash
# Kiro agent: no build step, edit the markdown directly

# Web app
cd web
npm run dev     # start dev server (http://localhost:3000)
npm run build
npx tsc --noEmit
npx eslint .
```
