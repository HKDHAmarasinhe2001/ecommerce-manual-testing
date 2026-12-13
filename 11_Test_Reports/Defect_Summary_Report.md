# Defect summary report

**Reporting period** 12–13 December 2026  
**Scope** Smoke and Baseline, with the workbook defect register and the local issue draft as sources.

| Measure | Count |
| --- | ---: |
| Failed Baseline cases | 2 |
| Distinct local findings | 1 |
| Open local findings | 1 |
| Jira issues recorded | 0 |
| Verified resolutions | 0 |

## Severity distribution

| Severity | Local findings | Jira issues |
| --- | ---: | ---: |
| Critical | 0 | 0 |
| High | 0 | 0 |
| Medium | 1 | 0 |
| Low | 0 | 0 |
| Unclassified | 0 | 0 |

## Finding

| ID | Cases | Requirement | Severity | Priority | Status |
| --- | --- | --- | --- | --- | --- |
| [LOCAL-001](../08_Bug_Reports/LOCAL-001_Keyboard_Focus.md) | TC-047, TC-048 | NFR-03 | Medium | Medium | Open local draft |

Login and Continue activated with Enter after keyboard navigation. Neither button showed a discernible visual change when focused in the tested desktop view. The two case failures share this observed symptom. The draft includes reproduction steps and the recorded environment.

The catalog completeness case TC-005 is a test blocker caused by a missing reference list. The Baseline also recorded that whitespace-only and long fictional checkout inputs advanced. The inferred requirements leave those input rules open, so the observations are retained for review.

## Follow-up

- Retest both focus paths after a verified change. Record the rerun and any regression checks in Test_Execution.
- Obtain an agreed catalog list before retrying TC-005.
- Retain the local issue ID in reports and add a Jira key to the workbook if the issue is filed.

The recorded run supports one open local finding. The workspace contains the reproduction draft and execution observations. No Jira resolution or retest result has been recorded. [QA workbook](../E-Commerce%20Manual%20Testing%20-%20QA%20Workbook.xlsx)
