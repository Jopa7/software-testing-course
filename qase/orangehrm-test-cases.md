# OrangeHRM — Functional Testing

Recruitment candidate filters and PIM employee search.

These are course test designs, not an execution report. No Pass/Fail results were recorded in the supplied exports.

## ORANGEHRM-1 — Filter candidates by Job Title

**Suite:** Candidates  
**Priority / severity:** High / Normal  
**Design status:** Documented

**Preconditions:** The user is logged in and has access to Recruitment.

**Test data:**
https://opensource-demo.orangehrmlive.com/web/index.php/recruitment/viewCandidates  
Account Assistant

| Step | Expected result |
| --- | --- |
| 1. Open the Recruitment page. | The Recruitment page loads. |
| 2. Open the Job Title dropdown. | The Job Title dropdown opens and displays its options. |
| 3. Select Account Assistant. | Account Assistant is displayed as the selected value. |
| 4. Click Search. | Every returned candidate meets the selected Job Title criterion; candidates outside the criterion are excluded. Check against known matching and non-matching test records. |

**Execution result:** Not recorded.

**Note:** Corrected a spelling inconsistency in the original test data. The original expected result was clarified; ensure the selected value has known matching records before execution.

## ORANGEHRM-2 — Filter candidates by Vacancy

**Suite:** Candidates  
**Priority / severity:** High / Normal  
**Design status:** Documented

**Preconditions:** The user is logged in and has access to Recruitment.

**Test data:**
https://opensource-demo.orangehrmlive.com/web/index.php/recruitment/viewCandidates  
QA Engineer

| Step | Expected result |
| --- | --- |
| 1. Open the Recruitment page. | The Recruitment page loads. |
| 2. Open the Vacancy dropdown. | The Vacancy dropdown opens and displays its options. |
| 3. Select QA Engineer. | QA Engineer is displayed as the selected value. |
| 4. Click Search. | Every returned candidate meets the selected Vacancy criterion; candidates outside the criterion are excluded. Check against known matching and non-matching test records. |

**Execution result:** Not recorded.

**Note:** The original expected result was clarified; ensure the selected value has known matching records before execution.

## ORANGEHRM-3 — Filter candidates by Hiring Manager

**Suite:** Candidates  
**Priority / severity:** High / Normal  
**Design status:** Documented

**Preconditions:** The user is logged in and has access to Recruitment.

**Test data:**
https://opensource-demo.orangehrmlive.com/web/index.php/recruitment/viewCandidates  
Rahul Patil

| Step | Expected result |
| --- | --- |
| 1. Open the Recruitment page. | The Recruitment page loads. |
| 2. Open the Hiring Manager dropdown. | The Hiring Manager dropdown opens and displays its options. |
| 3. Select Rahul Patil. | Rahul Patil is displayed as the selected value. |
| 4. Click Search. | Every returned candidate meets the selected Hiring Manager criterion; candidates outside the criterion are excluded. Check against known matching and non-matching test records. |

**Execution result:** Not recorded.

**Note:** The original expected result was clarified; ensure the selected value has known matching records before execution.

## ORANGEHRM-4 — Filter candidates by keyword

**Suite:** Candidates  
**Priority / severity:** High / Normal  
**Design status:** Documented

**Preconditions:** The user is logged in and has access to Recruitment.

**Test data:**
https://opensource-demo.orangehrmlive.com/web/index.php/recruitment/viewCandidates  
QA

| Step | Expected result |
| --- | --- |
| 1. Open the Recruitment page. | The Recruitment page loads. |
| 2. Focus the Keywords field. | The Keywords field is ready for input. |
| 3. Enter QA. | The field accepts the keyword. |
| 4. Click Search. | The results contain candidates matching the keyword according to the application’s keyword filtering rules. Verify against known test records. |

**Execution result:** Not recorded.

**Note:** Expected result clarified in the portfolio version.

## ORANGEHRM-5 — Enter the application start date manually

**Suite:** Candidates  
**Priority / severity:** Medium / Major  
**Design status:** Documented

**Preconditions:** The user is logged in and has access to Recruitment.

**Test data:**
https://opensource-demo.orangehrmlive.com/web/index.php/recruitment/viewCandidates  
Original example: 2025.10.26; original stated format: yyyy/mm/dd.

| Step | Expected result |
| --- | --- |
| 1. Open the Recruitment page. | The Recruitment page loads. |
| 2. Focus the From field under Date of Application. | The date field permits manual input. |
| 3. Enter the date using the format indicated by the field. | A valid date in the configured format is accepted. |
| 4. Press Enter and inspect the result. | Check whether the date is applied and the results respect the selected start date. |

**Execution result:** Not recorded.

**Note:** Original date example and documented format conflict. Confirm the actual configured date format and whether Search must be clicked before running; the original expectation of filtering on Enter has not been verified.

## ORANGEHRM-6 — Filter employees by Employee Name

**Suite:** PIM  
**Priority / severity:** Medium / Normal  
**Design status:** Incomplete

**Preconditions:** Access to the web application.

**Test data:**
https://opensource-demo.orangehrmlive.com/web/index.php/pim/viewEmployeeList

| Step | Expected result |
| --- | --- |
| 1. Open the PIM Employee List page. | The page loads. |

**Execution result:** Not recorded.

**Note:** Only the navigation step was present in the original export; name input, search and result verification were not documented.
