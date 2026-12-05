# Test Execution Report

## 1. Project information

| Field | Details |
|---|---|
| Project | RRB online application – CEN 09/2026 Isolated Categories |
| Module | RRB selection, eligibility filtering and post-preference list |
| Test type | Manual functional testing / black-box observation |
| Focus post | Chief Law Assistant – Category 1 |
| Selected RRB | RRB Gorakhpur |
| Related Railway / PU | North Eastern Railway (NER) |
| Observation date | 4 December 2026 (applicant-reported) |
| Report status | Applicant-reported observation; not independently reproduced by project author |

## 2. Objective

Assess whether Chief Law Assistant (Category 1) is displayed in the eligible-post / post-preference selection flow for an applicant who selected RRB Gorakhpur and reports meeting the applicable eligibility conditions under CEN 09/2026.

## 3. Reference requirements

| Reference | Notification detail | QA relevance |
|---|---|---|
| Page 4 | Chief Law Assistant is Category 1; 17 vacancies overall | Identifies the post and category |
| Page 4 | Candidates are instructed to check Annexure A and Annexure B before applying | Both post parameters and RRB-wise vacancy distribution matter |
| Annexure A, Chief Law Assistant entry | University Degree in Law and 3 years' standing practice as a Pleader at the Bar, with additional provisions for specified serving Railway employees / Railway Magistrates | Eligibility filtering must be assessed against the full applicable clause |
| Annexure B, page 34 | RRB Gorakhpur lists Chief Law Assistant under NER with UR 1 / total 1 | The post/RRB combination is present in the published vacancy table |

**Interpretation:** The notification establishes that Chief Law Assistant was advertised under RRB Gorakhpur for NER. It does not establish that every applicant selecting Gorakhpur must see the post; candidate-specific eligibility inputs and portal rules may affect the list.

## 4. Test environment and applicant-reported context

| Field | Recorded value |
|---|---|
| Portal | RRB application portal; exact page URL not recorded |
| Browser shown in primary screenshot | Chrome |
| Browser version | Not recorded |
| Primary device shown | Mac-style desktop interface; exact model / OS version unknown |
| Other environment | Applicant reports checking another device/browser; exact device, OS and browser not recorded |
| Observation date | 4 December 2026 |
| Observation time | Multiple login attempts at different times, according to applicant; exact times not recorded |
| Selected RRB | RRB Gorakhpur (visible in screenshot) |
| Applicant eligibility | Applicant states Chief Law Assistant eligibility criteria are met; not independently assessed |
| Refresh / repeated login | Applicant reports refreshing and logging in multiple times; issue persisted |
| Cross-environment check | Applicant reports Chief Law Assistant was also absent on another device/browser |
| Cross-environment evidence | No screenshot captured for the second environment |

**Environment note:** The device information supplied was inconsistent: “Mac” was selected, while “Android phone” was entered in the OS field. Android is a platform/device description, not a precise OS version. The second environment is therefore recorded as unspecified.

## 5. Observation summary

The applicant reports that after selecting RRB Gorakhpur, the eligible-post list contained other posts but did not contain Chief Law Assistant (Category 1).

The applicant confirmed that:
- The complete eligible-post list was checked; Chief Law Assistant remained absent.
- The page was refreshed and the applicant logged in multiple times; the issue persisted.
- The same absence was observed on another device/browser.
- A screenshot of the second device/browser was not captured.

## 6. Evidence reviewed

| Evidence ID | Evidence description | What it supports | Limitation |
|---|---|---|---|
| E-01 | RRB selection screen | Selected RRB is shown as RRB Gorakhpur | Does not show full application history |
| E-02 | Educational qualification / work-experience screen | Profile entries include a Law degree and “Standing as an advocate at Bar” experience | Does not independently prove eligibility, document authenticity, or every portal answer |
| E-03 | Eligible-post list screenshot | Visible list shows Staff and Welfare Inspector and Lab Assistant Grade III Chemist and Metallurgist; Chief Law Assistant is not visible | Captured viewport; applicant separately reports checking the complete list |
| E-04 | Second device/browser check | Applicant says the post was also absent on another device/browser | No screenshot or environment metadata available |

The screenshots were reviewed in the conversation but are deliberately **not embedded in this GitHub package**. Add redacted copies to `Evidence/` after privacy review.

## 7. Test execution status

| Metric | Count / status |
|---|---:|
| Detailed test cases prepared | 25 |
| Test cases independently executed by project author | 0 |
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not Run | 25 |

The 25 detailed cases remain **Not Run** because the applicant's historical observation is not equivalent to executing each planned test case. The applicant-reported behaviour is documented separately from formal test execution.

## 8. Preliminary issue assessment

| Attribute | Assessment |
|---|---|
| Issue ID | RRB-CEN09-2026-OBS-001 |
| Summary | Chief Law Assistant (Category 1) reportedly absent from eligible-post list after selecting RRB Gorakhpur |
| Current classification | Applicant-reported potential application discrepancy |
| Repeat observation | Applicant reports persistence after refresh / multiple logins and on another device/browser |
| Independent reproduction | Not performed by project author |
| Severity | Not assigned |
| Priority | Not assigned; potential time sensitivity due to application closing date |
| Root cause | Unknown |

## 9. Risks and limitations

1. The applicant's complete eligibility answers and supporting original documents have not been reviewed.
2. The experience row in the screenshot is a profile entry; it is not independent verification that the exact notification requirement was satisfied by the closing date.
3. The second environment result is applicant-reported without a screenshot.
4. The exact browser/device configuration for the second environment is unknown.
5. The portal's eligibility filtering logic and any hidden validation messages are unknown.
6. No server logs, API responses, application database records or portal-owner confirmation are available.
7. The closing date was reported as 4 December 2026; a fresh reproduction may no longer be possible.

## 10. Conclusion

The official notification lists one Chief Law Assistant vacancy under NER for RRB Gorakhpur. The applicant reports that the post did not appear in the eligible-post list despite believing they met the eligibility conditions. The applicant further reports that the absence persisted after refresh / multiple logins and when checking another device/browser.

The primary screenshots support the selected RRB and show the captured eligible-post list without Chief Law Assistant. The profile screenshot shows Law degree and advocate-experience entries, but these alone do not establish eligibility.

**Final QA status:** Applicant-reported, cross-environment potential discrepancy with partial screenshot support. It is stronger than an uncorroborated single observation, but it is not an independently reproduced or confirmed system defect. Root cause remains unknown.

## 11. Recommended next steps

- Preserve original screenshots privately and add only redacted copies to the public repository.
- If the applicant has access to the saved application or historical preview, capture the complete list and any eligibility validation messages without submitting or paying.
- Record exact device, OS, browser and time for the second environment if remembered.
- Compare every relevant eligibility answer against the complete Annexure A clause, without publishing personal or certificate identifiers.
- If the applicant chooses to contact the official RRB helpdesk, include the CEN number, selected RRB, category/post name, concise steps, redacted evidence and a request for clarification. Do not publish account credentials, OTPs or session URLs.
- Do not change test cases to Pass/Fail unless corresponding steps are actually executed and results recorded.
