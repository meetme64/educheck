---
inclusion: always
---

# Product: Certificate Verification

## What this is

A tool that helps hiring teams review academic and professional certificates submitted by job applicants. It extracts the certificate's details (manually entered, or from an uploaded PDF/JPG/PNG), checks the issuer and credential against authoritative public sources, and returns a structured, evidence-based report for a human reviewer.

## Who uses it

Hiring team members and compliance/recruitment staff who need a consistent first pass on a submitted certificate before deciding how to proceed with an applicant.

## What it is not

- Not a hiring decision engine. It never outputs a pass/fail verdict or a hiring recommendation.
- Not a fraud detector. A missing online record, an unreachable verification service, or a visual anomaly is reported as an evidence gap, never as proof of fraud.
- Not a replacement for the issuer's own verification channel when one exists — the tool's job is to point a human reviewer at the right official channel and summarize what is and isn't confirmed, not to be the authoritative source itself.

## Core behavior (non-negotiable, encoded in the agent and the app)

- Every checked claim gets exactly one of three outcomes: **Verified**, **Partially verified**, or **Potential inconsistency** — see `.kiro/specs/certificate-verification/requirements.md` (Requirement 4) for the exact criteria. Absence of evidence defaults to "Partially verified," never "Potential inconsistency."
- Every report follows the same fixed structure: Submitted Details → Checks Performed → Findings → Evidence → Confidence → Gaps → Human Follow-Up → closing caveats.
- Applicant data is sensitive personal data: only what's needed for the review is surfaced, and it is never sent to unofficial third-party "verification" sites.

## Two surfaces, one source of truth

1. **Kiro custom agent** (`.kiro/agents/certificate-verification.md`) — used inside Kiro sessions via sub-agent invocation. This file is the canonical statement of the agent's behavior.
2. **Standalone web app** (`web/`) — a Next.js app with its own form/API, built for use outside Kiro. It loads its system prompt live from the same `.kiro/agents/certificate-verification.md` file so the two surfaces can't drift apart (see `web/src/lib/agentPrompt.ts`).

When changing the agent's behavior, edit `.kiro/agents/certificate-verification.md` first, then update `.kiro/specs/certificate-verification/` to match, and re-test the web app (it picks up the change automatically on next request).
