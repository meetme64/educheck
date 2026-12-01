---
inclusion: always
---

# Structure & Conventions

## Directory map

```
educheck/                                    (root git repo)
├── .gitignore                               ignores web/ (separate repo)
├── .kiro/
│   ├── agents/
│   │   └── certificate-verification.md      canonical agent system prompt
│   ├── specs/
│   │   └── certificate-verification/
│   │       ├── requirements.md              EARS-notation acceptance criteria
│   │       ├── design.md                    architecture, data flow, data model
│   │       └── tasks.md                     implementation/validation checklist
│   └── steering/                            this directory
└── web/                                      (separate git repo)
    ├── .env.local.example                    tracked setup template, no real secret
    ├── src/
    │   ├── app/
    │   │   ├── page.tsx                      the only page: form + report viewer
    │   │   └── api/verify/route.ts           POST handler: validates input, calls lib/verify
    │   └── lib/
    │       ├── types.ts                      shared request/response shapes
    │       ├── agentPrompt.ts                loads the system prompt from ../.kiro/agents/...
    │       ├── fetchTool.ts                  the fetch_url tool implementation
    │       └── verify.ts                     Anthropic tool-use loop
```

## Conventions that must stay consistent across the agent, the spec, and the app

- **Confidence tiers**: exactly three — `Verified`, `Partially verified`, `Potential inconsistency`. Defined once in `.kiro/agents/certificate-verification.md` under "Confidence Levels"; `requirements.md` Requirement 4 restates the same criteria for traceability. Don't introduce a fourth tier or rename these without updating both files plus `web/src/lib/types.ts`'s JSON shape comment.
- **Report structure**: exactly seven sections in this order — Submitted Details, Checks Performed, Findings, Evidence, Confidence, Gaps, Human Follow-Up — plus closing caveats. Claim IDs (`C1`, `C2`, …) are assigned once and reused identically across Findings/Evidence/Confidence.
- **Multiple certificates in one request**: each gets its own complete, independently numbered report; claim IDs restart at `C1` per certificate. Never merge claims across certificates.
- **Dates**: the agent/model has no clock. Every "date checked" must come from a date the caller supplied (`todayDate` field in the web app, or stated explicitly in a Kiro chat). Never let the model infer or guess today's date — this caused a real bug once (see `tasks.md` §5.5); don't reintroduce it.

## When adding a new spec

Follow the existing `certificate-verification` spec as the template: `requirements.md` (EARS: `WHEN [condition] THE SYSTEM SHALL [behavior]`, grouped into numbered requirements each with a user story) → `design.md` (Architecture, Data Flow, Interfaces, Data Model, Error Handling, Testing Strategy, Future Considerations) → `tasks.md` (checklist grouped by area, `[x]`/`[ ]`, with blockers called out explicitly rather than silently implemented).

## Known nuance: custom agents don't auto-load steering

Kiro custom agents (like `.kiro/agents/certificate-verification.md`) do **not** automatically read files in `.kiro/steering/`. If this agent's prompt ever needs to consult this steering content directly, add a `resources` field to its frontmatter (e.g. `resources: ["file://.kiro/steering/**/*.md"]`) rather than assuming it's already in scope.
