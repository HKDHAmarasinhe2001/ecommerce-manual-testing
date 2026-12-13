# Manual execution guide

Open the [QA workbook](../E-Commerce%20Manual%20Testing%20-%20QA%20Workbook.xlsx). The Test_Execution worksheet is the source for observed results. Test_Cases, RTM, UI_Checklist, Dashboard, and Test_Summary use the cycle selected on Dashboard. Regression_Testing uses its own cycle selector.

## Record an attempt

1. Choose the cycle and test case. Run the numbered steps in Chrome on Windows using the referenced test data.
2. On Test_Execution, enter the next unused positive whole number as Execution ID. Excel displays 1 as `EX-0001`. Keep increasing the ID for new attempts so the highest eligible ID is the latest, even after filtering or sorting.
3. Enter the case ID, cycle, date, tester, browser version, and operating system version. Expected Result is populated from the case.
4. Enter the actual observation and choose Pass, Fail, or Blocked. Describe the reason for a blocked attempt in Actual Result or Comments. Leave a planned case at Not Run until you attempt it.
5. Add the Jira issue ID for a verified defect when available. Add evidence from your actual run, using a relative path such as `12_Screenshots/TC-003_EX-0001.png`. Review screenshots for personal data before adding them.
6. Check Record Check. A result appears in the summaries after the row has a unique positive whole-number ID, a catalog case ID, a cycle, a recognized status, and an observation or blocker reason. Correct incomplete rows before reporting results.

Keep earlier attempts in the log. Add a new row when you rerun a case. The prepared log covers 500 attempts. Dashboard displays how many execution IDs are in use.

## Status definitions

| Status | Use |
| --- | --- |
| Pass | The observed result meets the expected result. |
| Fail | The observed result differs from the expected result. |
| Blocked | A dependency prevented you from evaluating the case. |
| Not Run | No eligible attempt exists for the selected case and cycle. |

Execution percentage is Pass plus Fail divided by scheduled cases. Pass percentage is Pass divided by Pass plus Fail. Report Blocked separately. A short smoke or sanity cycle can intentionally leave cases Not Run because the dashboard denominator is the full 58-case baseline.
