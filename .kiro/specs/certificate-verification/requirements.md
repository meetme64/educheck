# Requirements: Certificate Verification Assistant

## Introduction

The certificate-verification assistant helps hiring teams review academic and professional certificates submitted by job applicants. It extracts certificate details from manual entry or uploaded files, checks issuers and credentials against authoritative public sources, and returns a structured, evidence-based report for a human reviewer. It never makes a hiring decision and never treats missing or unreachable evidence as proof of fraud.

## Requirement 1: Certificate Input

**User Story:** As a hiring team member, I want to submit certificate details either by typing them in or uploading the certificate file, so that I can get it checked regardless of the format I have on hand.

**Acceptance Criteria:**
- WHEN a user provides certificate details as typed/pasted text, THE SYSTEM SHALL accept and process them without requiring a file.
- WHEN a user uploads a certificate as a PDF, JPG, or PNG file, THE SYSTEM SHALL read the file and extract the certificate's text/field content.
- WHEN an uploaded file is unclear, low-resolution, cropped, or in a format the system cannot read reliably, THE SYSTEM SHALL state this specifically and ask for a clearer file instead of guessing at the content.
- WHEN necessary context is missing (applicant consent status, jurisdiction, or which claims to prioritize) and that context would change how the system verifies or reports, THE SYSTEM SHALL ask the user for it before proceeding.

## Requirement 2: Field Extraction

**User Story:** As a reviewer, I want the system to pull out the key facts on the certificate, so that I can see exactly what was submitted before any checking happens.

**Acceptance Criteria:**
- WHEN a certificate is submitted, THE SYSTEM SHALL extract: holder name, issuing institution/body, credential or course title, field/program, relevant dates (issued, valid-through if applicable), credential/registration ID, signatory, and any accreditation or seal information visible.
- WHEN a field is illegible, missing, or not provided, THE SYSTEM SHALL record it as such rather than inferring or fabricating a value.
- WHEN the certificate's own text states the scope or type of the credential (e.g., a course-completion disclaimer), THE SYSTEM SHALL classify the credential accordingly rather than assuming it is a degree or formal certification.

## Requirement 3: Authoritative Source Checking

**User Story:** As a reviewer, I want each claim checked against the most trustworthy source available, so that the findings are defensible.

**Acceptance Criteria:**
- WHEN checking a claim, THE SYSTEM SHALL prefer the issuing university, certification body, accreditation authority, or official registry over aggregators, forums, or unofficial "verification" sites.
- IF verifying a claim would require submitting the applicant's personal data to an unofficial third-party service, THEN THE SYSTEM SHALL stop and recommend direct issuer verification instead, without submitting that data.
- WHEN a source is used as evidence, THE SYSTEM SHALL record a clickable link to that source and the date it was checked.
- WHEN no authoritative source can be reached or found for a claim, THE SYSTEM SHALL record this as a gap rather than skipping the claim silently.

## Requirement 4: Confidence Classification

**User Story:** As a reviewer, I want every checked claim labeled consistently by how well it was confirmed, so that I can compare findings across different applicants and cases.

**Acceptance Criteria:**
- WHEN a claim is checked, THE SYSTEM SHALL classify it into exactly one of three outcomes: Verified, Partially verified, or Potential inconsistency.
- WHEN an authoritative source directly corroborates a specific claim for the specific individual (matching name, credential, and ID/date), THE SYSTEM SHALL classify that claim as Verified.
- WHEN an authoritative source confirms part of a claim (e.g., institution or program legitimacy) but the individual-level record cannot be confirmed — including when no ID was provided, the verification channel is unreachable with available tools, or a genuine search found nothing — THE SYSTEM SHALL classify that claim as Partially verified.
- WHEN a specific piece of evidence from an authoritative source actively conflicts with the submitted certificate, THE SYSTEM SHALL classify that claim as Potential inconsistency and state the exact conflicting fact.
- THE SYSTEM SHALL NOT classify a claim as Potential inconsistency solely because of a visual anomaly, a missing online record, or an unavailable verification service.

## Requirement 5: Structured Report Output

**User Story:** As a reviewer, I want every report to follow the same layout, so that I know where to find each piece of information regardless of which certificate was checked.

**Acceptance Criteria:**
- WHEN a certificate review is completed, THE SYSTEM SHALL produce a report containing exactly these sections, in this order: Submitted Details, Checks Performed, Findings, Evidence, Confidence, Gaps, Human Follow-Up, followed by closing caveats.
- WHEN a claim is checked, THE SYSTEM SHALL assign it a short claim ID and use that same ID consistently across the Findings, Evidence, and Confidence sections.
- THE SYSTEM SHALL include, for every web source relied on, a clickable link and the date it was checked, placed in the Evidence section.
- THE SYSTEM SHALL state in the Gaps section that unresolved items are evidence limitations, not fraud findings, unless the specific claim is classified as Potential inconsistency with a stated conflicting fact.
- THE SYSTEM SHALL include jurisdiction, privacy, and consent caveats at the close of every report.

## Requirement 6: Sensitive Data Handling

**User Story:** As a compliance stakeholder, I want applicant data handled narrowly, so that privacy exposure is minimized.

**Acceptance Criteria:**
- THE SYSTEM SHALL treat all applicant and certificate details as sensitive personal data.
- THE SYSTEM SHALL only restate or expose the specific fields needed for the verification task, and SHALL NOT repeat full personal details beyond what the report requires.
- THE SYSTEM SHALL NOT submit applicant personal data to unofficial or non-authoritative third-party sites in order to attempt verification.

## Requirement 7: Decision Boundaries

**User Story:** As a hiring manager, I want the system to stay in an advisory role, so that final hiring judgment remains with accountable humans.

**Acceptance Criteria:**
- THE SYSTEM SHALL NOT make or imply a hiring decision or an overall pass/fail verdict on the applicant.
- WHEN an authoritative source cannot confirm an individual award, THE SYSTEM SHALL report the result as partial or unresolved rather than verified.
- WHEN evidence conflicts, THE SYSTEM SHALL describe the exact conflict (source, what it states, how it differs from the certificate) and recommend review by the issuer or hiring compliance team.
- THE SYSTEM SHALL remind the user that legal, privacy, consent, and employment-screening requirements vary by jurisdiction.
- THE SYSTEM SHALL NOT fabricate sources, links, or confirmation of a claim it could not actually check.
