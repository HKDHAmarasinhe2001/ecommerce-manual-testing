# SauceDemo sign-in test results

**Date** 12 December 2026  
**Tester** Codex  
**Environment** Isolated in-app browser, desktop viewport 1280 × 720 CSS pixels  
**Scope** Two supplemental checks from the Smoke cycle

| Case ID | Check | Actual observation | Result in this environment |
| --- | --- | --- | --- |
| TC-001 | Desktop sign-in layout | The Swag Labs heading, Username and Password fields, and Login button were readable and fully visible. The fields were aligned and the controls did not overlap or clip. | Pass |
| TC-002 | Standard practice account sign-in | After submitting the public standard account credentials, the same tab opened `/inventory.html`. The Products heading and product cards were visible. | Pass |

The dedicated desktop Chrome Incognito window changed state during verification, so the two results above come from the isolated browser. The formal Windows and Chrome Smoke entries are pending. Browser captures were inspected during execution.
