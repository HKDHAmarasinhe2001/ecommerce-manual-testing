# SauceDemo supplemental smoke run

**Date** 12 December 2026  
**Tester** Codex  
**Environment** In-app browser, desktop viewport

| Test case | Result | Actual observation |
| --- | --- | --- |
| TC-001 | Pass | The sign-in controls were readable, aligned, and fully visible at 1280 × 720 CSS pixels. |
| TC-002 | Pass | The standard practice account opened Products in the same tab and displayed inventory. |
| TC-005 | Blocked | Six distinct products were visible. An agreed expected catalog list was unavailable, so completeness could not be verified. |
| TC-011 | Pass | The cart contained one Sauce Labs Backpack line at $29.99, matching the product listing. |
| TC-022 | Pass | Checkout opened the information page with First Name, Last Name, and Zip/Postal Code fields. |
| TC-028 | Pass | Valid fictional data opened Checkout: Overview, where the Backpack was listed. |
| TC-033 | Pass | Finish opened Checkout: Complete! and displayed “Thank you for your order!” |
| TC-039 | Pass | The locked practice account stayed on sign-in and displayed a locked-account error. |
| TC-040 | Pass | Logout returned to the sign-in page with Username and Password fields. |

Eight of the nine checks passed. Catalog completeness was blocked by the missing reference. These observations apply to the in-app browser. The Windows and Chrome baseline remains pending in the workbook.
