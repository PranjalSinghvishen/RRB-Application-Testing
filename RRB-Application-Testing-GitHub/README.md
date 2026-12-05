# RRB Application Testing – CEN 09/2026

A portfolio-based manual testing case study documenting an applicant-reported discrepancy in the RRB online application preference-selection flow.

> **Finding status:** Applicant-reported issue observed across more than one environment. The observation is supported by applicant-provided screenshots for the primary environment, but it has not been independently reproduced by the project author. This is not a confirmed system defect.

## Case under test

An applicant selected **RRB Gorakhpur** for CEN No. 09/2026 (Isolated Categories). The applicant reports that **Chief Law Assistant (Category 1)** did not appear in the eligible-post / post-preference selection area, despite believing they met the post's eligibility requirements.

The applicant further reports that:
- The complete eligible-post list was checked and Chief Law Assistant remained absent.
- The page was refreshed and the applicant logged in more than once; the issue persisted.
- The same absence was observed on another device/browser.
- No screenshot was captured for the second device/browser check.

## What the official notification establishes

Based on the uploaded official CEN 09/2026 notification:
- Chief Law Assistant is **Category 1**.
- The summary table lists **17 vacancies overall**.
- Annexure B lists **one Chief Law Assistant vacancy under NER for RRB Gorakhpur (UR 1 / total 1)**.
- Annexure A specifies a University Degree in Law and **3 years' standing practice as a Pleader at the Bar**, with additional provisions for specified serving Railway employees / Railway Magistrates. The complete clause must be considered when assessing eligibility.
- The notification directs candidates to check Annexure A (post-wise parameters) and Annexure B (RRB-wise / Railway-wise vacancy details).

These facts establish that the post was advertised for the Gorakhpur RRB/NER combination. They do **not** establish why the portal did not display it for this particular applicant.

## Project contents

| File / folder | Purpose |
|---|---|
| `Test-Execution-Report.md` | Consolidated report, environment, observations, execution status, limitations and conclusion |
| `Requirement-Analysis.md` | Requirements traced to the official notification |
| `Test-Strategy.md` | Scope, approach, risks, test data and exit criteria |
| `Test-Scenarios.xlsx` | High-level test coverage |
| `Test-Cases.xlsx` | Detailed test cases and execution fields |
| `Bug-Report.md` | Preliminary issue record; not a confirmed defect |
| `Evidence/` | Add redacted screenshots / recordings after privacy review |
| `References/notification-reference.md` | Official-notification traceability |

## How to review or continue testing

1. Read `References/notification-reference.md` and verify the referenced clauses in the official notification.
2. Review `Requirement-Analysis.md`.
3. Review the test scenarios and detailed test cases in the Excel files.
4. Add only genuine, redacted evidence to `Evidence/`.
5. Keep test cases marked **Not Run** unless actually executed and results recorded.
6. Update the execution report and issue record only when supported by evidence.

## Evidence handling and privacy

The screenshots supplied during the conversation are **not included** in this repository package. Add them only after redacting personal information, including names, registration/application numbers, roll numbers, certificate numbers, contact details, date of birth, address, photograph, QR/barcodes, OTPs, session identifiers and other account-specific information.

Keep original screenshots private. Do not alter evidence in a way that hides relevant application content, and do not fabricate screenshots or test results.

## Limitations

- Applicant eligibility has not been independently assessed from original certificates or complete portal inputs.
- The second device/browser check is applicant-reported and has no screenshot evidence.
- Exact second-device/browser details are unavailable.
- The primary screenshot shows Chrome on a Mac-style desktop interface, but exact macOS/browser versions are unknown.
- Exact portal URL, times of attempts and complete eligibility-answer set are not recorded.
- No independent test execution by the project author has been performed.
- The application closing date was reported as 4 December 2026; a fresh end-to-end reproduction may no longer be possible through the normal application flow.

## Responsible reporting

This project documents a potential application-form discrepancy for QA learning and evidence-based reporting. It does not accuse the RRB or portal operator of misconduct, does not establish a portal-wide issue, and does not determine the applicant's legal eligibility or entitlement to selection.
