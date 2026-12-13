# Final test summary report

**Report date** 13 December 2026  
**Prepared by** Codex  
**Application** SauceDemo (Swag Labs), a practice storefront. [Application under test](https://www.saucedemo.com/)

## Results

| Baseline metric | Recorded result |
| --- | ---: |
| Scheduled cases | 58 |
| Executed with a pass or fail result | 57 |
| Passed | 55 |
| Failed | 2 |
| Blocked | 1 |
| Not Run | 0 |
| Execution rate | 98.3% (57/58) |
| Pass rate | 96.5% (55/57) |
| Requirements with designed cases | 25/25 (100%) |
| Requirements without a designed case | 0 |
| Local defects | 1 Medium |
| Jira issues | 0 |

Testing took place on 12–13 December 2026 in Chrome 158.0.8127.109 on Windows build 26300.10248. Smoke covered nine scheduled cases, with eight passes and one blocker. Baseline covered all ten modules and recorded one outcome for each scheduled case. The purchase-to-logout path passed, including confirmation and the displayed two-item total of $43.18. [Execution report](Test_Execution_Report.md) · [QA workbook](../E-Commerce%20Manual%20Testing%20-%20QA%20Workbook.xlsx)

## Test plan exit criteria

| Criterion | Assessment |
| --- | --- |
| Each requirement has a mapped case or documented exception | Met. All 25 requirements have a designed case. |
| Every scheduled case has a result or documented disposition | Met. All 58 Baseline cases have an outcome or blocker reason. |
| Critical workflow cases pass or the owner accepts the associated risk | The end-to-end purchase and logout passed. TC-005 is a high-priority catalog check and remains blocked. Owner acceptance of that risk is pending. |
| Failures and blockers have linked evidence or an explanation | Met through the execution observations and local defect draft. The workspace has no saved screenshots for these runs. |
| The owner reviews the summary and unresolved risks | Pending review. |

## Outstanding risks

| Item | Impact | Remaining action |
| --- | --- | --- |
| FR-05 / TC-005 | Catalog completeness could not be assessed against an expected inventory. | Agree on a reference list and rerun TC-005. |
| NFR-03 / TC-047 and TC-048 | Keyboard users may have difficulty seeing whether Login or Continue is focused. | Keep LOCAL-001 open and retest after a verified change. |

Whitespace-only first names and long values advanced in the recorded exploratory cases. Input-format and length limits remain unconfirmed. All test requirements were inferred from the practice application. Test results apply to the recorded browser and OS. The regression suite is available for change-triggered testing. [Traceability matrix](../02_Requirements/Requirements_Traceability_Matrix.csv) · [Defect summary](Defect_Summary_Report.md)

## Conclusion

The end-to-end purchase flow worked in the tested environment. Catalog completeness and the keyboard-focus issue remain open, so test-plan closeout is pending owner review. The portfolio records the current results and their limits.
