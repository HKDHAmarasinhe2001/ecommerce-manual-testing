# First smoke run

Run this nine-case subset in Google Chrome on Windows before the full baseline. Use the numbered steps and preconditions in **Test_Cases**. Record the exact Chrome and Windows versions at the start. [QA workbook](../E-Commerce%20Manual%20Testing%20-%20QA%20Workbook.xlsx)

## Run order

| Order | Case ID | Check |
| --- | --- | --- |
| 1 | TC-001 | Desktop sign-in layout and controls |
| 2 | TC-002 | Standard account sign-in |
| 3 | TC-005 | Catalog completeness against an agreed reference |
| 4 | TC-011 | Add one product and verify its cart line |
| 5 | TC-022 | Open checkout from a populated cart |
| 6 | TC-028 | Submit valid fictional checkout information |
| 7 | TC-033 | Finish the practice order and check the confirmation |
| 8 | TC-040 | Log out through the navigation menu |
| 9 | TC-039 | Check the locked account in a fresh signed-out session |

Use the case's listed starting state for each row. For example, restore an empty cart before the add case. If the expected catalog list for TC-005 is unavailable, record that comparison as **Blocked** with the reason. Use the other cases to assess whether the core purchase flow can run.

## Record and review

1. Set **Dashboard → Execution cycle** to `Smoke`. Use `Smoke` in the **Test Cycle** column of each attempt.
2. In **Test_Execution**, start with the next unused positive whole-number **Execution ID**, then enter the case ID, date, tester, Chrome version, and Windows version. Check the value in **Expected Result**.
3. Run the case and enter the actual observation. Choose **Pass**, **Fail**, or **Blocked**. For a blocker, describe the reason in **Actual Result** or **Comments**. Confirm that **Record Check** reads **Ready**.
4. Save relevant screenshots under `12_Screenshots` and link them from the attempt. Use the case and actual execution IDs in the filename, for example `12_Screenshots/TC-033_EX-0007.png`.
5. If the site, standard sign-in, or critical checkout path becomes unavailable, pause affected cases and record the blocker. Resume after the affected prerequisite is restored and the relevant smoke checks can run.
6. Review the nine listed case IDs in **Test_Cases** with the Smoke cycle selected. The dashboard percentage uses all 58 baseline cases. Use nine as the denominator if you report a smoke-only execution percentage and label it with the cycle.

After the smoke run, save the workbook before starting the full `Baseline` cycle. Use the [execution guide](Execution_Guide.md) for retries and Jira references.
