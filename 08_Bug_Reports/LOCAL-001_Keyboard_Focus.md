# LOCAL-001 Keyboard focus is hard to see on Login and Continue

| Field | Detail |
| --- | --- |
| Local issue ID | LOCAL-001 |
| Related cases | TC-047 and TC-048 |
| Modules | Authentication and checkout information |
| Environment | SauceDemo in Google Chrome 158.0.8127.109 Guest on Windows build 26300.10248, 100% page zoom |
| Observed | 13 December 2026 |
| Suggested severity | Medium |
| Suggested priority | Medium |
| Status | Open local draft |
| Reproducibility | Observed once on Login and once on Continue in the recorded Baseline run |
| Retest | Pending |

## Login

1. Open the sign-in page in a signed-out Chrome Guest window.
2. Press Tab until Username receives input. Enter the public standard practice username.
3. Press Tab, enter the public practice password, and press Tab again.
4. Compare Login before and after this final Tab. Press Enter to verify where focus landed.

## Checkout information

1. Sign in with the public standard practice account and open checkout with the Backpack in the cart.
2. Press Tab to reach First Name, Last Name, and Zip/Postal Code. Enter the corresponding fictional TD-CHK-001 values.
3. Press Tab through Cancel to Continue and compare how Continue looks before and after focus. Press Enter to verify where focus landed.

## Expected result

Login and Continue have a discernible visual focus indicator when reached with Tab.

## Actual result

Enter opened Products from Login and Checkout: Overview from Continue, confirming both actions received keyboard focus. In the captured desktop views the green action buttons looked unchanged on focus. A caret was visible in the checkout text fields.

## Impact

Keyboard users may have difficulty telling which action will activate when they press Enter. The tested workflows can still be completed with the keyboard.

## Evidence and tracking

See the Baseline execution observations for TC-047 and TC-048 in [Test_Execution](../E-Commerce%20Manual%20Testing%20-%20QA%20Workbook.xlsx). The focused and unfocused states were compared in the live desktop session. This draft has no Jira issue key.
