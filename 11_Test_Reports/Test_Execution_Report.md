# Test execution report

| Field | Recorded detail |
| --- | --- |
| Application | SauceDemo (Swag Labs) |
| Execution period | 12–13 December 2026 |
| Recorded tester | Codex |
| Environment | Windows build 26300.10248 and Chrome 158.0.8127.109 in Incognito and Guest sessions |
| Viewports | Desktop at 100% zoom for layout checks. Chrome Responsive at 390 × 844 CSS pixels for narrow-view checks. |
| Source | [QA workbook](../E-Commerce%20Manual%20Testing%20-%20QA%20Workbook.xlsx), Test_Execution and Test_Summary |

## Cycle totals

| Metric | Smoke subset | Baseline |
| --- | ---: | ---: |
| Scheduled | 9 | 58 |
| Executed with a pass or fail result | 8 | 57 |
| Passed | 8 | 55 |
| Failed | 0 | 2 |
| Blocked | 1 | 1 |
| Not Run within scheduled scope | 0 | 0 |
| Execution rate | 88.9% (8/9) | 98.3% (57/58) |
| Pass rate | 100.0% (8/8) | 96.5% (55/57) |

The report uses the latest eligible result for each case in its cycle. The workbook contains 67 attempt records across both cycles. Smoke rates use the nine scheduled smoke cases, while the workbook dashboard uses the full 58-case inventory when calculating cycle execution rates.

## Baseline by module

| Module | Passed | Failed | Blocked |
| --- | ---: | ---: | ---: |
| Authentication | 8 | 0 | 0 |
| Product listing | 1 | 0 | 1 |
| Product details | 2 | 0 | 0 |
| Product sorting | 4 | 0 | 0 |
| Shopping cart | 9 | 0 | 0 |
| Checkout information | 6 | 0 | 0 |
| Order overview | 5 | 0 | 0 |
| Order completion | 3 | 0 | 0 |
| Navigation and logout | 6 | 0 | 0 |
| UI and usability | 11 | 2 | 0 |
| **Total** | **55** | **2** | **1** |

## Exceptions and traceability

| Case | Requirement | Outcome | Observed result |
| --- | --- | --- | --- |
| TC-005 | FR-05 | Blocked in both cycles | Six distinct product cards were visible. The agreed catalog list needed to assess completeness was unavailable. |
| TC-047 | NFR-03 | Fail in Baseline | Enter activated Login. The button showed no discernible visual focus change after Tab. |
| TC-048 | NFR-03 | Fail in Baseline | Enter activated Continue. The button showed no discernible visual focus change after Tab. |

All 25 inferred requirements have designed test cases. The two failed cases relate to one local Medium-severity issue. The workbook Jira register has zero issue keys. [Requirements traceability](../02_Requirements/Requirements_Traceability_Matrix.csv) · [Defect summary](Defect_Summary_Report.md)

## Limitations and conclusion

The cycles cover the recorded Chrome and Windows environment. Observations were captured in the execution log. The project currently has no saved screenshot files. The end-to-end practice order completed and its two-item total reconciled. Catalog completeness and visible keyboard focus remain open for review.
