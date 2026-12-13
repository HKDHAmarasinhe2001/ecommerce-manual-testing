# E-Commerce Website – Manual Testing

This internship portfolio documents the manual testing lifecycle for SauceDemo (Swag Labs), a practice storefront. It covers how to turn application observations into testable requirements, design reproducible tests, and report results with evidence. [Application under test](https://www.saucedemo.com/)

## Project objectives

Design traceable manual cases, verify the purchase flow and its edge cases, and report evidence, limitations, and follow-up work.

## Project status

Planning, test design, Smoke, Baseline, and reporting are complete for this portfolio. Baseline recorded 55 passes, two failures, and one blocker on 12–13 December 2026. Test-plan closeout and owner review of the open items are pending. [Progress log](PROGRESS.md)

## Scope and methodology

- **Modules** — Authentication and login, product listing, product details, product sorting, shopping cart, checkout information, order overview, order completion, navigation and logout, and user interface and usability.
- **Testing types** — Functional, positive, negative, smoke, exploratory, UI, usability, end-to-end, and basic session and access-control checks through the browser. The regression suite is available for change-triggered testing.
- **Test design** — Equivalence partitioning, boundary value analysis where limits are known, error guessing, decision tables, and state transitions.
- **Tools** — Windows and Google Chrome for execution, Word and Markdown for documentation, Google Sheets for the initial inventory, Excel for test management, Jira for defect tracking, and Git and GitHub for version control and portfolio presentation.

Requirements were inferred from observed application behavior and are specific to this practice project. The scope excludes automated execution, API and database testing, penetration testing, and load testing. The results apply to the recorded Chrome and Windows environment.

## Project structure

| Folder | Purpose |
| --- | --- |
| [01_Project_Overview](01_Project_Overview/Project_Overview.docx) | Project brief and scope |
| `02_Requirements` | Inferred requirements and acceptance criteria |
| `03_Test_Plan` | Test strategy, schedule, criteria, and responsibilities |
| `04_Test_Scenarios` | Scenario inventory and review of the 45 initial scenarios |
| `05_Test_Cases` | Reproducible manual test cases |
| `06_Test_Data` | Public training credentials and fictional checkout inputs |
| `07_Test_Execution` | Execution workflow and location of the master QA workbook |
| `08_Bug_Reports` | Jira-compatible defect reporting template and guidance |
| `09_Regression_Testing` | Critical regression suite and retest guidance |
| `10_UI_Testing` | Interface and usability checklist |
| `11_Test_Reports` | Execution, defect, and final summary reports |
| `12_Screenshots` | Screenshot status and evidence naming |
| `13_GitHub` | Portfolio preparation and publishing notes |

## QA deliverables

- [Test plan](03_Test_Plan/Test_Plan.docx) and [requirements analysis](02_Requirements/Requirements_Analysis.docx) define scope, priorities, and acceptance criteria.
- [Scenario review](04_Test_Scenarios/Scenario_Review.md) preserves the 45 original IDs and explains the additions and shared cases. The [reviewed scenarios](04_Test_Scenarios/Test_Scenarios.csv), [58 manual cases](05_Test_Cases/Test_Cases.csv), and [test data](06_Test_Data/Test_Data.csv) document the design.
- The [11-sheet QA workbook](E-Commerce%20Manual%20Testing%20-%20QA%20Workbook.xlsx) contains the execution log, dashboard, requirements traceability, regression suite, and UI checklist.
- The [execution report](11_Test_Reports/Test_Execution_Report.md), [defect summary](11_Test_Reports/Defect_Summary_Report.md), and [final test summary](11_Test_Reports/Final_Test_Summary_Report.md) summarize the recorded outcomes and open risks.

## How to run a manual test

1. Open the QA workbook in Excel and select the case and execution cycle.
2. Open SauceDemo in Chrome on Windows. Record the browser and OS versions, then set up the case preconditions.
3. Use the referenced test data and follow the numbered steps. Compare the observed behavior with the expected result.
4. Add an execution record with the actual result and status. Use `Pass`, `Fail`, or `Blocked` as applicable. Cases without an attempt stay `Not Run`.
5. Capture supporting evidence when relevant and link it from the execution record. If an unexpected result is reproducible, document the environment and steps in Jira and add the issue ID to the execution record.

## Screenshots

The completed runs have observations in Test_Execution. The workspace has no saved screenshots from those runs. Use the case ID and execution ID in future screenshot filenames. [Screenshot evidence guide](12_Screenshots/README.md)

## Test execution summary

| Cycle | Scheduled | Passed | Failed | Blocked | Not Run |
| --- | ---: | ---: | ---: | ---: | ---: |
| Smoke | 9 | 8 | 0 | 1 | 0 |
| Baseline | 58 | 55 | 2 | 1 | 0 |

Baseline execution rate was 98.3% (57 of 58). The pass rate was 96.5% (55 of 57). The full purchase-to-logout case passed, and the two-item order total reconciled to $43.18. [Execution report](11_Test_Reports/Test_Execution_Report.md)

## Defects and traceability

Two keyboard cases failed because Login and Continue showed no discernible focus change after Tab. One open Medium-severity issue was documented locally. The Jira register contains zero issues. Catalog completeness was blocked pending an agreed reference inventory. [Local issue LOCAL-001](08_Bug_Reports/LOCAL-001_Keyboard_Focus.md)

All 25 inferred requirements have designed cases. The RTM links them to scenarios and cases. The workbook RTM reflects the selected execution cycle. [Design traceability matrix](02_Requirements/Requirements_Traceability_Matrix.csv)

## Learning outcomes

The portfolio demonstrates requirements analysis, test planning, reproducible case design, manual execution, defect communication, and evidence-based reporting. It includes examples of reconciling calculated totals, following an end-to-end workflow, and distinguishing planned coverage from observed outcomes.

## Project limitations

Testing covered Chrome 158.0.8127.109 on Windows build 26300.10248, using public practice accounts and fictional checkout information. An agreed product list is needed to evaluate catalog completeness. Input-format and length limits remain unconfirmed. Retesting and regression results depend on a verified application change.

## Repository preparation

The [publishing checklist](13_GitHub/Publishing_Checklist.md) documents how the portfolio was prepared for GitHub.
