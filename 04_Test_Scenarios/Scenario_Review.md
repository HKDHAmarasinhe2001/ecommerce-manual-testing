# SauceDemo scenario review

The original Google Sheets workbook contains 45 populated scenarios in Test_Scenarios, TS001 through TS045. The [source snapshot](Original_Test_Scenarios.csv) preserves each description and its sheet row number. The [reviewed inventory](Test_Scenarios.csv) keeps all 45 IDs and adds TS046 through TS055.

## Duplicates and overlaps

| Scenario IDs | Finding | Shared case |
| --- | --- | --- |
| TS003 and TS037 | Both reject an incorrect password for a known account. | TC-003 |
| TS025 and TS041 | Both submit checkout with First Name missing. | TC-025 |
| TS026 and TS042 | Both submit checkout with Last Name missing. | TC-026 |
| TS027 and TS043 | Both submit checkout with Zip/Postal Code missing. | TC-027 |
| TS013 and TS014 | The menu-opening check also verifies that Logout is visible. TS044 exercises Logout. | TC-013 |
| TS033 and TS034 | The Finish check includes the completion confirmation. | TC-033 |

The RTM retains both original IDs for shared cases. Count distinct test case IDs for execution metrics.

## Wording clarified

- TS001, TS006, TS016, and TS020 name the specific controls, product fields, and empty-cart indicators to inspect.
- TS005 requires an agreed catalog reference for the cycle. The completeness comparison is blocked without it.
- TS011, TS012, and TS015 distinguish a single add, changing badge counts, and multiple cart lines.
- TS019 and TS021 distinguish the Continue Shopping destination from retention when the cart is reopened.
- TS023 and TS028 distinguish editing form fields from submitting the form.
- TS031 checks tax visibility and currency formatting. TS032 checks total arithmetic. The underlying tax rate remains unspecified.
- TS035 cancels from the order overview. TS047 cancels from the checkout information form.

## Added coverage

| Scenario | Coverage |
| --- | --- |
| TS046 | Product details and return to inventory |
| TS047 | Cancel from checkout information |
| TS048 | Back Home after order completion |
| TS049 | Keyboard operation and visible focus |
| TS050 | Sign-in and checkout at 390 CSS pixels |
| TS051 | Desktop layout through the purchase flow |
| TS052 | Form error readability and recovery |
| TS053 | Images, recurring labels, and color consistency |
| TS054 | End-to-end purchase and logout |
| TS055 | Exploratory credential and checkout input handling |

## Design and execution status

The [manual case inventory](../05_Test_Cases/Test_Cases.csv) contains 58 unique cases. The design uses equivalence partitioning, a credential decision table, state transitions, the zero-to-one item boundary, and error guessing. Field limits, input normalization, browser Back behavior, and empty-cart checkout remain open observations. Expectations are based on inferred requirements and the source scenarios.

All 25 baseline requirements have designed cases in the [traceability matrix](../02_Requirements/Requirements_Traceability_Matrix.csv). An Exploratory link connects an open behavior question to a relevant requirement. All cases start at Not Run with actual results empty. Use the [test data inventory](../06_Test_Data/Test_Data.csv) for the referenced inputs.
