# Project roadmap

This portfolio follows the Software Testing Life Cycle (STLC) from requirements analysis through reporting. Each phase ends with a progress update and owner approval before the next phase. The schedule is milestone-based. Dates depend on approvals, access to the original scenarios, and the owner's testing availability.

| Phase | Deliverables and exit criteria |
| --- | --- |
| 1. Foundation and overview | Create the 13 project folders, root documentation, and editable Word overview. Verify that the workspace and README reflect the current status. |
| 2. Requirements and planning | Prepare the Word requirements analysis and test plan. Define scope, requirement IDs, priorities, acceptance criteria, environment, schedule, entry and exit criteria, suspension and resumption, responsibilities, risks, dependencies, and approval. Clearly label requirements as inferred. |
| 3. Scenario review and test design | Import and preserve the 45 original scenarios. Review coverage across the ten modules and log duplicate candidates and unclear wording. Retain scenario IDs or record their mapping. Design approximately 50–60 manual cases, prepare fictional data, and link requirements to scenarios and cases in the RTM. |
| 4. Workbook and readiness | Create `E-Commerce Manual Testing - QA Workbook.xlsx` with the 11 requested sheets. Add the execution template, Jira defect template, critical regression suite, UI checklist, and three report templates. Verify formatting, dropdowns, calculations, charts, and traceability. Start every planned case at `Not Run` with blank actual results. |
| 5. Manual execution and evidence | The project owner runs cases and records the environment, actual results, and evidence. Log reproducible defects and record retesting or regression where applicable. Reconcile any blocked or outstanding cases. |
| 6. Reporting and portfolio preparation | Complete execution, defect, and final summary reports using recorded results. Document coverage, outstanding risks, and limitations. Update README metrics and evidence links, and prepare the GitHub portfolio. Obtain approval before publishing or pushing. |

## Design decisions

- Use `Test_Execution` as the source of truth for observed results. The case sheet defines the test and its expected result. The workbook summary, dashboard, and RTM derive status for a selected cycle, counting each case once per cycle.
- Report design coverage and execution progress separately. A mapped case establishes design coverage even before it runs.
- Preserve the original scenario inventory and document changes in a review log. An Excel export or accessible Google Sheets link is needed for Phase 3.
- Use basic browser interactions for session checks. Keep unknown field limits and ambiguous behavior visible in the test design notes.
