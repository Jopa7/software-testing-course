# OLX.ba — Mobile Web Testing

Search, category filtering and sorting using an emulated iPhone 16 Pro Max viewport with Slow 4G.

These are course test designs, not an execution report. No Pass/Fail results were recorded in the supplied exports.

## OB-1 — Search product listings

**Suite:** iPhone 16 Pro Max  
**Priority / severity:** High / Critical  
**Design status:** Documented

**Preconditions:** Access to the website; mobile viewport 440 × 956 px; Slow 4G network throttling in browser DevTools.

**Test data:**
https://olx.ba/  
PlayStation 5

| Step | Expected result |
| --- | --- |
| 1. Open OLX.ba. | The website loads. |
| 2. Focus the Search field. | The search field expands and accepts input. |
| 3. Enter PlayStation 5. | The query is accepted and suggested searches appear. |
| 4. Select the search icon. | The results correspond to the PlayStation 5 search query. |

**Execution result:** Not recorded.

**Note:** Original device profile: iPhone 16 Pro Max (emulated viewport, not physical device). Severity is preserved from the course export.

## OB-2 — Filter search results by category

**Suite:** iPhone 16 Pro Max  
**Priority / severity:** Medium / Major  
**Design status:** Documented

**Preconditions:** Access to the website; mobile viewport 440 × 956 px; Slow 4G network throttling in browser DevTools.

**Test data:**
https://olx.ba/  
PlayStation 5  
Original category labels: Video igre > Igre za PC i konzole

| Step | Expected result |
| --- | --- |
| 1. Open OLX.ba. | The website loads. |
| 2. Focus the Search field. | The search field accepts input. |
| 3. Enter PlayStation 5. | The query is accepted. |
| 4. Submit the search. | Search results appear. |
| 5. Open Category. | Relevant category options appear. |
| 6. Select Video Games. | Relevant subcategories appear. |
| 7. Select PC and Console Games. | The displayed results match the search query and selected category. |

**Execution result:** Not recorded.

**Note:** Original title referred to sorting; corrected to filtering because category selection restricts the results.

## OB-3 — Sort product listings

**Suite:** iPhone 16 Pro Max  
**Priority / severity:** Medium / Normal  
**Design status:** Incomplete

**Preconditions:** Access to the website; mobile viewport 440 × 956 px; Slow 4G network throttling in browser DevTools.

**Test data:**
https://olx.ba/

| Step | Expected result |
| --- | --- |
| 1. Open OLX.ba. | Not specified in the original case. |

**Execution result:** Not recorded.

**Note:** Sorting steps, criteria and expected outcome were not documented in the course export.
