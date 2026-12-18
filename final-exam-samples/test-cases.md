# Test cases

## DB-01 — Add a product to the cart as a guest

- **Application:** [Demoblaze](https://www.demoblaze.com/)
- **Type:** Functional
- **Preconditions:** The website is accessible and the user is logged out.
- **Test data:** Samsung Galaxy S6.

| Step | Expected result |
| --- | --- |
| Open the first product, Samsung Galaxy S6. | The product details page is displayed. |
| Click Add to cart. | A confirmation alert appears. |
| Wait for the success alert, then open Cart in the navigation. | The cart page opens. |
| Locate Samsung Galaxy S6 in the cart. | The selected product is present in the cart. |

**Execution note:** This is the test case definition. A related [cart defect](bug-reports/db-02-cart-item-missing.md) was reported in the assessment, but the test case itself did not contain an independent execution status.

## OHRM-03 — Filter candidates by application date

- **Application:** [OrangeHRM Recruitment](https://opensource-demo.orangehrmlive.com/web/index.php/recruitment/viewCandidates)
- **Type:** Functional
- **Preconditions:** The user is logged in and has access to Recruitment.
- **Test data:** 2026-05-11.

| Step | Expected result |
| --- | --- |
| Open the Date of Application field. | The date input is available. |
| Enter 2026-05-11 using the configured date format. | The field accepts the valid date. |
| Press Enter, as specified in the original exercise. | Verify whether the requested date filter is applied. |
| Inspect the results. | Returned candidates match the applied application-date filter. |

**Execution note:** The source included an expected outcome, not a recorded test result. The actual date format, field (From/To) and submission behavior should be confirmed when re-running this test.