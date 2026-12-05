# Test Strategy

## 1. Purpose
Define a safe, traceable manual testing approach for the RRB CEN 09/2026 online application flow, focusing on RRB selection and eligible-post / post-preference filtering for Chief Law Assistant (Category 1).

## 2. Scope

### In scope
- Confirming the selected RRB is retained in the application flow.
- Reviewing eligible-post list content for the selected RRB.
- Checking whether post visibility is consistent with published post parameters and vacancy mapping.
- Checking refresh / re-login persistence where access is available.
- Checking cross-browser / cross-device consistency where access is available.
- Recording validation messages, screenshots and environment information.
- Maintaining traceability from notification requirements to scenarios and test cases.

### Out of scope
- Determining legal eligibility without full documentary review.
- Predicting merit, selection or final appointment.
- Testing payment or submitting an application solely for QA.
- Accessing or modifying backend systems without authorization.
- Making allegations about the portal operator or recruitment authority.

## 3. Test basis
- CEN No. 09/2026 – Isolated Categories.
- Page 4: post summary and instruction to check Annexures A and B.
- Annexure A: Chief Law Assistant qualification / experience parameters.
- Annexure B, page 34: Gorakhpur / NER vacancy mapping.
- Applicant-provided screenshots and reported behaviour, clearly distinguished from notification facts.

## 4. Test approach
1. Review source requirements and create traceability.
2. Identify preconditions and eligibility inputs required by the portal.
3. Navigate to the post-preference list using a valid test account only where authorized.
4. Record the entire list, including scroll position and any filters or validation messages.
5. Repeat safe read-only checks after refresh / re-login.
6. Compare results across supported browsers/devices only if access is available.
7. Record actual results and evidence without altering or fabricating screenshots.
8. Do not perform irreversible submission/payment actions as part of this test.

## 5. Test data and privacy
Use only an authorized applicant account. Do not place real names, registration numbers, roll numbers, certificate serials, phone numbers, email addresses, DOB, addresses, photos, QR/barcodes, OTPs or session identifiers in the public repository. Use masked identifiers in notes.

## 6. Entry criteria
- Correct CEN and portal workflow identified.
- Relevant notification clauses reviewed.
- Applicant has authorized access to the account, if a live test is attempted.
- Test environment and eligibility inputs are recorded sufficiently to interpret results.

## 7. Exit criteria
- Relevant scenarios executed or explicitly marked Not Run / Blocked.
- Actual results recorded for each executed case.
- Evidence linked using neutral IDs (E-01, E-02, etc.).
- Open questions and limitations documented.
- No unsupported root-cause or defect claims.

## 8. Risks
- Application deadline may have passed, preventing fresh reproduction.
- Candidate-specific eligibility filters may affect post visibility.
- Incomplete environment data may limit repeatability.
- Screenshots may expose personal or account information.
- Historical applicant observations cannot replace independent test execution.

## 9. Defect classification guidance
Use “applicant-reported observation” until evidence and reproduction are sufficient. A confirmed defect requires reproducible mismatch between expected and actual portal behaviour under verified preconditions. Do not assign severity or root cause without impact and technical evidence.
