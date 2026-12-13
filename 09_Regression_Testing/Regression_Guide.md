# Regression and defect retest guide

The [QA workbook](../E-Commerce%20Manual%20Testing%20-%20QA%20Workbook.xlsx) contains the regression suite on Regression_Testing. It covers sign-in, catalog, sorting, cart, checkout validation, totals, completion, logout, and a representative end-to-end flow. Use the original case IDs and numbered steps from Test_Cases.

**Regression testing** checks whether existing behavior still works after a change. Start with the critical suite and add cases that exercise affected workflows.

**Defect retesting** repeats the original failure conditions after a verified relevant change to check whether the issue still occurs. Record the original case, environment, change reference if available, Jira key, and retest outcome. Use a distinct retest cycle in Test_Execution.

For regression, set the Regression_Testing cycle to the exact name used in the execution log. Record each attempt there. The suite pulls the latest eligible attempt for its selected cycle. Where no verified application change is available, keep the suite ready and describe any execution as baseline coverage or confirmation of current behavior.
