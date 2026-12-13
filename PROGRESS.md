# Project progress

## Current milestone

All six portfolio phases are complete. The owner approved test-cycle closeout on 13 December 2026. Baseline recorded 55 passed, two failed, and one blocked. Catalog verification and the local keyboard-focus issue remain open. The portfolio was pushed to GitHub.

| Work item | Status | Evidence or dependency |
| --- | --- | --- |
| Manual exploration | Completed by the project owner, as reported | Login, inventory, sorting, cart, checkout, order overview and completion, logout, and access to protected pages after logout. |
| Initial scenario inventory | Reviewed | Preserved and reviewed all 45 scenarios in the shared Google Sheet. [Original scenario snapshot](04_Test_Scenarios/Original_Test_Scenarios.csv). |
| Phase 1 foundation | Complete | Created the 13 folders, five root files, and editable Word overview. [Project overview](01_Project_Overview/Project_Overview.docx) |
| Phase 2 requirements and planning | Complete | Drafted 25 inferred requirements and the manual test plan. [Requirements analysis](02_Requirements/Requirements_Analysis.docx) and [test plan](03_Test_Plan/Test_Plan.docx). |
| Phase 3 scenario review and test design | Complete | Reviewed the 45 original scenarios, added 10, and designed 58 cases with 28 data records. All 25 baseline requirements have designed cases. [Scenario review](04_Test_Scenarios/Scenario_Review.md), [case inventory](05_Test_Cases/Test_Cases.csv), [test data](06_Test_Data/Test_Data.csv), and [traceability matrix](02_Requirements/Requirements_Traceability_Matrix.csv). |
| Phase 4 workbook and readiness | Complete | Delivered and verified the [11-sheet QA workbook](E-Commerce%20Manual%20Testing%20-%20QA%20Workbook.xlsx), [execution guide](07_Test_Execution/Execution_Guide.md), [Jira template](08_Bug_Reports/Jira_Defect_Template.md), [regression guide](09_Regression_Testing/Regression_Guide.md), [UI guide](10_UI_Testing/UI_Checklist_Guide.md), and three report templates. |
| Phase 5 execution and evidence | Complete with open findings | Recorded the [nine-case smoke run](07_Test_Execution/Smoke_Run.md) in the workbook under Smoke. Eight passed. Catalog completeness was blocked pending an agreed product list. Baseline now includes the UI, responsive, exploratory sign-in, and end-to-end checks. Two keyboard-focus cases failed and are linked to [LOCAL-001](08_Bug_Reports/LOCAL-001_Keyboard_Focus.md). Both exploratory checkout cases passed with observed input behavior recorded. The catalog reference and the local keyboard-focus issue remain open. |
| Phase 6 reporting and portfolio | Complete with owner-approved closeout | Completed the [execution report](11_Test_Reports/Test_Execution_Report.md), [defect summary](11_Test_Reports/Defect_Summary_Report.md), and [final test summary](11_Test_Reports/Final_Test_Summary_Report.md). Updated the [portfolio README](README.md) and [publishing checklist](13_GitHub/Publishing_Checklist.md). |

## Phase log

- **2026-12-12** — Inspected the empty workspace, recorded the initial audit, and obtained approval for Phase 1.
- **2026-12-12** — Created the approved project foundation and Word overview. Formal execution, defect reporting, and screenshots are pending.
- **2026-12-12** — Obtained approval to prepare Phase 2. Created and checked both Word deliverables for scope and structure. Word page layout remains unverified because the local renderer could not find LibreOffice.
- **2026-12-12** — Obtained approval for Phase 3. Created and verified the initial test data. The original 45 scenarios are pending receipt.
- **2026-12-12** — Reviewed the shared scenario workbook, preserved the source IDs and descriptions, completed the case inventory and RTM, and verified that all cases are Not Run with actual results blank.
- **2026-12-12** — Completed the workbook and readiness phase. Verified formulas after reopening the export in the spreadsheet engine and checked the 11 sheets, native charts, dropdowns, filters, and frozen headers. The delivered execution log and defect register are blank.
- **2026-12-12** — Obtained approval for Phase 5, verified that the workbook contained no attempts, and prepared the initial smoke run for manual execution.
- **2026-12-12** — Ran the formal Smoke cycle in Windows and Google Chrome Incognito. Recorded eight passes and one blocked case in Test_Execution, selected Smoke on Dashboard, and verified the saved totals.
- **2026-12-12** — Started Baseline in desktop Chrome Incognito. Recorded eight passed sign-in cases across valid, invalid, missing, and locked-account inputs. The window minimized before the remaining session checks were completed.
- **2026-12-13** — Recorded the Windows and Chrome Guest checks for menu navigation, logout, post-logout redirects, catalog presentation, all four sort options, and product details. Catalog completeness remained blocked pending an agreed reference list.
- **2026-12-13** — Ran and recorded all ten Baseline cart checks in desktop Chrome Guest. Verified adds, removals, badge counts, prices, quantities, Continue Shopping, and cart persistence.
- **2026-12-13** — Recorded 16 Baseline checkout passes in desktop Chrome Guest. Required fields, correction, cancellation, cart-to-overview data, totals, confirmation, and Back Home behaved as expected.
- **2026-12-13** — Saved ten additional Baseline results. The 390 × 844 responsive checks and the end-to-end purchase passed. Login and Continue showed no discernible visual keyboard focus, so the two keyboard cases failed and a local issue draft was created.
- **2026-12-13** — Completed the exploratory checkout input cases and reconciled all 58 Baseline dispositions. Catalog completeness remains blocked pending an agreed product list. The keyboard-focus issue remains a local draft and has no Jira issue key.
- **2026-12-13** — Reconciled both test cycles against the workbook, completed the reports and portfolio README, and documented the remaining risks. The owner’s final review and publishing approval remain pending.
- **2026-12-13** — Published the reviewed portfolio to the requested GitHub repository on main and verified [commit eb7a29a](https://github.com/HKDHAmarasinhe2001/ecommerce-manual-testing/commit/eb7a29a13afc9ef8bf9d3d1204cbf96bc9494dc9).
- **2026-12-13** — Recorded the owner's approval to close the test cycle with TC-005 still Blocked and catalog completeness unverified. LOCAL-001 remains open for retesting after a verified change. Updated the local final test summary.
