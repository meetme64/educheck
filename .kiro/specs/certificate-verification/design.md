# Design: Certificate Verification Assistant

## Architecture

The assistant is implemented as a Kiro custom agent (`.kiro/agents/certificate-verification.md`), not a general-purpose assistant invoked ad hoc. It is scoped to two tool classes only:

- **`read`** — reads manually entered text and uploaded PDF/JPG/PNG certificate files.
- **`web`** — searches and fetches public pages to check issuers, institutions, and credentials against authoritative sources.

`write` and `shell` are intentionally excluded (least privilege): the agent's job ends at returning a report, not saving files or running commands. If a requirement to auto-save reports to disk is added later, `write` should be added explicitly rather than assumed.

The agent is stateless per invocation: each certificate review is a self-contained request/response with no persisted session state between applicants.

## Data Flow

```
Input (manual text | PDF/JPG/PNG file)
        │
        ▼
1. Field Extraction  ──► Submitted Details
        │                 (holder, issuer, credential, dates, ID, signatory,
        │                  missing/illegible fields flagged)
        ▼
2. Claim Identification
        │   Each checkable fact becomes a claim with an ID (C1, C2, …):
        │   e.g. "institution is accredited", "course/program is real and current",
        │        "individual holds this specific credential"
        ▼
3. Source Checking  ──► Checks Performed
        │   For each claim: pick the most authoritative channel
        │   (issuer registry > accreditation body > certification portal
        │    > issuer's own catalog page), attempt the check, record what
        │   was attempted even if it could not be completed.
        ▼
4. Evidence Capture  ──► Evidence
        │   Per claim ID: source link + date checked + what the source stated.
        ▼
5. Confidence Classification  ──► Confidence
        │   Per claim ID: Verified | Partially verified | Potential inconsistency
        │   (see Requirement 4 criteria — absence of evidence never escalates
        │    to Potential inconsistency on its own).
        ▼
6. Gap & Conflict Summary  ──► Gaps
        │   Unresolved items restated plainly as evidence limitations;
        │   true conflicts restated as "expected vs. found".
        ▼
7. Follow-Up Recommendation  ──► Human Follow-Up
        │   Concrete next actions for the hiring/compliance team.
        │   Never a hiring recommendation.
        ▼
Closing caveats (jurisdiction, privacy, consent, "input to human review")
```

## Interfaces

- **Invocation:** via `invoke_sub_agent` (or equivalent ACP client call) with `name: "certificate-verification"`, passing either pasted certificate text or extracted file content plus any known context (consent status, jurisdiction, file quality).
- **Input contract (informal):** free-text prompt containing certificate fields and, optionally, a verify-link URL or file reference. The agent is responsible for extracting structure from this; there is no enforced JSON schema at the input boundary today (see Future Considerations).
- **Output contract:** a Markdown report following the fixed section order from Requirement 5. Downstream consumers (hiring/compliance reviewers) are expected to read this directly; no machine-readable output format is guaranteed today.

## Data Model

Conceptual shape of a single claim, as it flows through Findings → Evidence → Confidence → Gaps:

| Field | Description |
|---|---|
| `claim_id` | Short stable ID (C1, C2, …), unique within one report |
| `claim_text` | Plain-language statement of what is being checked |
| `channel` | Which authoritative source/channel was used or attempted |
| `evidence` | What the source stated, with link + date checked |
| `confidence` | `Verified` \| `Partially verified` \| `Potential inconsistency` |
| `justification` | One-line tie-back from evidence to the confidence outcome |
| `gap_or_conflict` | Present only if unresolved or conflicting; states expected vs. found |

The Submitted Details section is a separate, flat field-set (holder, issuer, credential, dates, ID, signatory) and does not use claim IDs, since it reflects what was given rather than something checked.

## Error Handling

| Condition | Handling |
|---|---|
| Uploaded file is unreadable, low-res, or wrong format | State the limitation specifically; ask for a clearer file; do not guess at unseen content. |
| Required context missing (consent, jurisdiction, priority claims) | Ask the user before proceeding, only when it would change the verification or report. |
| Verification channel requires login, is JavaScript-rendered, or otherwise inaccessible to available tools | Record the attempt in Checks Performed; classify the affected claim as Partially verified; note the specific tooling limitation in Gaps; recommend a manual/browser-based follow-up. |
| Verifying a claim would require sending applicant data to an unofficial third party | Stop; do not send the data; recommend direct issuer verification instead. |
| Evidence conflicts with the certificate | State the exact conflict (source, what it says, how it differs); classify as Potential inconsistency; recommend issuer/compliance review. |
| No evidence found anywhere for a claim | Classify as Partially verified (or state plainly "could not confirm" in Gaps); never treat as inconsistency. |

## Testing Strategy

Given the agent has no automated test harness (it is a prompt-defined agent, not a code module), verification is done by scenario-based manual review:

1. **Demo/sample run** — a fabricated certificate with no real credential ID, used to confirm the agent correctly reports individual-level claims as Partially verified/unresolved rather than fabricating confirmation, and that it clearly marks the run as a demo.
2. **Real-document run** — an actual uploaded certificate (e.g., a Coursera course certificate), used to confirm:
   - correct credential-type classification from the certificate's own disclaimer,
   - a live fetch of the official verify link and course catalog page,
   - correct section ordering and claim-ID consistency across Findings/Evidence/Confidence,
   - correct Partially-verified classification when a verify page's personalized content isn't retrievable by the fetch tool (JS-rendered), rather than misclassifying it as a conflict.
3. **Independent spot-check** — a reviewer (or orchestrating session) re-fetches at least one cited source directly to confirm the agent did not fabricate a link, quote, or confirmation.

Both scenario types were run during development and produced reports matching the fixed structure and three-tier confidence rules; outputs are not stored as regression fixtures today (see Future Considerations).

## Future Considerations

- No machine-readable (JSON) output mode exists yet; add one if a downstream system needs to parse reports rather than a human reading them.
- No persisted audit log of past verifications exists; add one if compliance requires a retained record per applicant.
- No explicit jurisdiction-detection logic; the agent currently relies on the user supplying jurisdiction context when relevant.
- No batch mode for multiple certificates per applicant in one pass.
