# Jira defect reporting template

Use Jira issue type **Bug**. Copy the headings below into the issue description or use the equivalent fields in your Jira project. Jira assigns the issue key. Add that key to Bug_Reports and to the relevant Test_Execution attempt.

| Field | What to enter |
| --- | --- |
| Bug ID | Jira issue key after creation |
| Bug Title | A concise Summary that names the feature and the observed failure |
| Related Test Case ID | Case ID and the execution ID in the description if available |
| Module | Affected SauceDemo module |
| Description | Impact, context, and how the observed behavior differs from the test basis |
| Preconditions | Starting page, practice account state, cart state, and data IDs |
| Steps to Reproduce | Numbered browser actions with exact test data references |
| Expected Result | Acceptance criterion or case expectation that applies |
| Actual Result | What you observed, including relevant error text |
| Severity | Critical, High, Medium, or Low |
| Priority | High, Medium, or Low |
| Environment | SauceDemo URL, Windows version, Chrome version, and viewport if relevant |
| Reproducibility | Number of reproductions and attempts, with setup or reset details |
| Screenshot Reference | Relative path or Jira attachment name from the actual run |
| Defect Status | Current Jira workflow state |
| Reported Date | Date reported |
| Reporter | Project reporter label |
| Resolution | Verified disposition and change reference if available |
| Retest Result | Pass, Fail, Blocked, or Not Run, with retest date and execution reference in the issue notes |

## Severity and priority

**Severity** measures impact on the user or workflow. Use Critical for an unusable core workflow with no workable path, High for a major workflow impairment, Medium for a contained functional problem, and Low for a minor usability or presentation issue.

**Priority** indicates how soon the issue should be addressed. Base it on severity, frequency, release timing, and available workarounds. An issue can have distinct severity and priority ratings. Record the reason when assigning them.
