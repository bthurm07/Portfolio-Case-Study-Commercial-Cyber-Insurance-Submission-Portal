# Portfolio-Case-Study-Commercial-Cyber-Insurance-Submission-Portal

Product Requirements & Backlog: Automated Cyber Insurance Submission Intake (MVP)


1. Problem Statement & Business Value

• The Pain Point: Commercial cyber insurance submissions rely on static 10-page PDF applications and fragmented email threads. Brokers spend hours chasing missing security control details (e.g., MFA, EDR, backup cadence), delaying carrier quotes by 3–5 business days and causing high "not-taken" or declined rates.
• Target Users: Retail/Wholesale Insurance Brokers (Submitters) and Carrier Cyber Underwriters (Reviewers).
• MVP Goal: Build a dynamic digital intake flow with conditional logic and automated appetite pre-screening to increase "clean submission" rates on first pass and cut time-to-quote.
• Success Metrics (KPIs):
	• Reduce incomplete submission kickbacks by 40%.
	• Cut average broker intake-to-carrier-submission time from 4 days to <24 hours.

2. Epic & Prioritized Backlog (MoSCoW)

• Epic: CYBER-01 — Dynamic Cyber Risk Intake & Appetite Triage
• Must Have (Sprint 1): Company profile intake, conditional security control questions (MFA/EDR), real-time validation rules, summary export for underwriters.
• Should Have (Sprint 2): Automated appetite knockout alerts (e.g., flagging unpatched critical systems or lack of MFA before submission).
• Could Have (Future): Third-party external attack surface scan API integration; auto-fill from prior year's renewal PDF.

3. Sample User Stories & Acceptance Criteria


Story 1: Conditional Multi-Factor Authentication (MFA) Workflow

• User Story: As a commercial insurance broker, I want the intake form to dynamically expand MFA questions only when the client indicates remote access or cloud email usage, so that I don't waste time answering irrelevant technical fields.
• Priority: High | Story Points: 3
• Acceptance Criteria (Gherkin Format):
	• Given a broker is completing the "Access & Authentication" section of a cyber submission
	• When the broker selects "Yes" for "Does the applicant use cloud-based email (e.g., M365, Google Workspace) or VPN remote access?"
	• Then the form must immediately display three mandatory sub-questions: (1) MFA enabled for all email users, (2) MFA enabled for all remote network access, and (3) MFA enabled for privileged/admin accounts.
	• And if the broker selects "No", those sub-questions remain hidden and are marked "N/A" in the underwriting export.

Story 2: Hard Appetite Knockout Warning (Missing Admin MFA)

• User Story: As a cyber underwriter, I want submissions lacking MFA on privileged/admin accounts to trigger an immediate warning flag during broker intake, so that out-of-appetite risks are caught before entering the underwriting queue.
• Priority: High | Story Points: 5
• Acceptance Criteria:
	• Given a broker answers "No" to "Is MFA enforced on all privileged/admin accounts?"
	• When the broker attempts to click "Submit for Quote"
	• Then the system displays an inline amber warning banner: "Carrier Appetite Alert: Privileged account MFA is required for standard cyber terms. Submitting without MFA requires an approved compensating control exception."
	• And the system requires a mandatory free-text justification (minimum 50 characters) before enabling the "Submit for Exception Review" button.

Story 3: Underwriter Clean-Data Summary Export

• User Story: As a cyber underwriter, I want submitted intake responses formatted into a standardized summary view with risk flags highlighted at the top, so that I can triage and price eligible accounts in under 15 minutes.
• Priority: Medium | Story Points: 3
• Acceptance Criteria:
	• Given a broker successfully submits a completed intake form
	• When the submission lands in the underwriter portal queue
	• Then a read-only summary card displays applicant revenue, industry class (NAICS), requested limit/retention, and a red/green status badge for core controls (MFA, EDR, Immutable Backups).

4. Simple Data Validation & SQL Sanity Check (Bonus Analytics Angle)

To validate portal adoption post-launch, the BA tracks completion vs. drop-off rates by step:
sql
SELECT
    step_name,
    COUNT(DISTINCT submission_id) AS submissions_reached,
    ROUND(
        COUNT(DISTINCT submission_id) * 100.0 /
        FIRST_VALUE(COUNT(DISTINCT submission_id)) OVER (ORDER BY step_order), 1
    ) AS pct_completion
FROM cyber_intake_events
WHERE created_at &gt;= '2026-01-01'
GROUP BY step_name, step_order
ORDER BY step_order;
Use code with caution.
