# Software Testing Course

Practical software testing exercises completed during a QA course, covering manual web testing, defect reporting, backlog management and API testing.

**Tools:** Qase, Jira, Postman and Chrome DevTools.

## Portfolio

| Area | Work |
| --- | --- |
| [Manual testing — Qase](qase/README.md) | Nine test case designs for OrangeHRM and OLX.ba, including two explicitly incomplete cases |
| [Defect tracking — Jira](jira/README.md) | An e-commerce backlog with epics, user stories, tasks and a checkout bug report |
| [API testing — Postman](postman/README.md) | Three importable Postman collections with 19 defined requests and basic JavaScript assertions |
| [Final exam — Practical exercises](final-exam/README.md) | Two test case definitions and three bug reports with original screenshots |

## Final assessment

| Section | Score |
| --- | ---: |
| Theory | 45 / 50 |
| Practical | 48 / 50 |
| **Total before additional points** | **93 / 100** |
| Additional points reported | 10 |

## Selected work

### Test case design

[OrangeHRM](qase/orangehrm-test-cases.md) covers recruitment filtering and PIM. [OLX.ba](qase/olx-mobile-test-cases.md) covers mobile search and filtering under a Slow 4G network profile in Chrome DevTools.

### Defect reporting

[Mobile navigation overflow — Demoblaze](final-exam/bug-reports/db-03-mobile-header-overflow.md)

<p align="center">
  <img src="final-exam/screenshots/demoblaze-mobile-header.png" alt="Demoblaze shopping cart showing clipped mobile navigation" width="300">
</p>

[Checkout form defect](jira/bug-report.md) illustrates steps to reproduce, expected and actual behavior, severity, priority and environment.

### API testing

The [JSONPlaceholder CRUD collection](postman/jsonplaceholder-crud.postman_collection.json) contains GET, POST, PATCH and DELETE requests with basic status-code assertions. Other exercises cover Postman Echo and Fake Store API, including invalid routes.

## Scope and provenance

These files are English-language portfolio versions of the original course exports and practical exam work. Formatting, terminology and some expected outcomes have been clarified; duplicate and unrelated example entries have been removed. The Postman request payloads and original assertions are preserved. No new execution results, bug reproductions or passing test statistics are claimed. The assessment scores were supplied by the course participant.

**Josip Grgić**
