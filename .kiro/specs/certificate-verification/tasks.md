# Tasks: Certificate Verification Assistant

## 1. Agent Scaffolding
- [x] 1.1 Create `.kiro/agents/certificate-verification.md` custom agent with `read` + `web` tools only (least privilege; no `write`/`shell`).
- [x] 1.2 Write Role, Scope, and Handling Sensitive Data sections encoding Requirements 1, 2, 6.

## 2. Confidence Classification
- [x] 2.1 Define the three-tier confidence scale (Verified / Partially verified / Potential inconsistency) with explicit trigger criteria for each (Requirement 4).
- [x] 2.2 Encode the rule that missing/unreachable evidence defaults to Partially verified, never Potential inconsistency.

## 3. Report Structure
- [x] 3.1 Define the fixed 7-section report order: Submitted Details, Checks Performed, Findings, Evidence, Confidence, Gaps, Human Follow-Up, plus closing caveats (Requirement 5).
- [x] 3.2 Require a consistent claim-ID scheme (C1, C2, …) across Findings, Evidence, and Confidence sections.

## 4. Decision Boundaries
- [x] 4.1 Encode no-hiring-decision and no-fraud-from-absence rules (Requirement 7).
- [x] 4.2 Encode the "stop and recommend direct issuer verification" rule for cases requiring submission of applicant data to unofficial third parties (Requirement 3).
- [x] 4.3 Require jurisdiction/privacy/consent caveats at the close of every report.

## 5. Validation
- [x] 5.1 Run a demo certificate with no real credential ID; confirm individual-level claims report as Partially verified/unresolved, not fabricated confirmations.
- [x] 5.2 Run a real uploaded certificate (Coursera course certificate) end to end; confirm correct credential-type classification, live source checks, and correct section/claim-ID structure.
- [x] 5.3 Independently re-fetch at least one cited source outside the agent to confirm no fabricated links or quotes.
- [x] 5.4 Re-run the same real certificate after the confidence-tier and report-structure update; confirm output conforms to the new structure and criteria.
- [x] 5.5 Batch test of 6.1/6.3/6.4 together (two demo certificates, India + Germany, one request, JSON requested). Found a bug: with no date supplied, the agent fabricated "date checked" values (2025-06-18) instead of the real date. Fixed by adding an explicit rule (agent has no clock tool; must ask for today's date or state it's unconfirmed rather than guess). Re-ran with today's date supplied — all dates corrected to 2026-12-01, reports stayed fully separate with independent claim IDs, and the JSON block matched the Markdown content.

## 7. Standalone Web App (v1)
- [x] 7.1 Scaffold Next.js (TypeScript, App Router, Tailwind) app at `web/`, deciding scope with the user first: no search-engine key available, send files directly to a multimodal model, fetch-only web verification for v1, add search later.
- [x] 7.2 Load the system prompt from `.kiro/agents/certificate-verification.md` at request time (`src/lib/agentPrompt.ts`) as the single source of truth, with an embedded fallback if the file isn't present (e.g. standalone deployment).
- [x] 7.3 Implement a safe, capped `fetch_url` tool (`src/lib/fetchTool.ts`): https/http only, timeout, byte cap, HTML-to-text extraction, no search capability (matches the "fetch-only for v1" decision).
- [x] 7.4 Implement the Anthropic tool-use loop (`src/lib/verify.ts`): sends manual fields and/or an uploaded PDF/JPG/PNG directly to the model (no separate OCR step), loops on `fetch_url` tool calls, returns the final Markdown report (plus optional JSON block).
- [x] 7.5 Implement `POST /api/verify`: validates input (today's date required since the model has no clock; at least one of manual details or a file; file type/size limits), returns a clear `501` with setup instructions when `ANTHROPIC_API_KEY` is missing rather than crashing.
- [x] 7.6 Build the frontend form (manual fields + file upload + today's date + jurisdiction + consent checkbox + "include JSON" checkbox) and report viewer (Markdown rendering).
- [x] 7.7 Verify end to end without a real API key: type-check and lint clean, dev server starts, homepage renders, validation errors return correctly, missing-key case returns a clear message instead of an unhandled crash, unsupported file types are rejected.
- [ ] 7.8 **Blocked on you providing an API key**: full real-model verification run through the web UI (currently only exercised through the Kiro agent directly, not through this app's API).
- [ ] 7.9 Not yet implemented: real web search (v1 is fetch-only by design); decide and implement in a later pass per the earlier plan.

## 6. Future Considerations
- [x] 6.1 Define a machine-readable (JSON) output mode for downstream systems that need to parse reports programmatically. Implemented as an opt-in addition to the Markdown report (agent emits JSON only when asked).
- [ ] 6.2 Add a persisted audit log of past verifications. **Blocked on a scope decision**: where logs are stored, retention period, and who can access them (applicant data is sensitive personal data). Not implemented until that's decided.
- [x] 6.3 Add explicit jurisdiction-detection logic. Implemented: the agent now states any country/jurisdiction indicator found on the certificate in Submitted Details and uses it to pick the verification channel, and still asks rather than assumes when jurisdiction is unstated.
- [x] 6.4 Add a batch mode for verifying multiple certificates in a single pass. Implemented: multiple certificates in one request each get a fully separate, independently numbered report with claim IDs restarting at C1 — no merging across certificates.
- [ ] 6.5 Decide whether to add `write` tool access for the agent to save reports to disk automatically. **Deferred**: not needed for 6.1/6.3/6.4 (all prompt-only changes); only becomes relevant if 6.2 (audit log) is scoped and approved.
