# Requirements Traceability Matrix

Maps each requirement to its test cases and the automated test that covers them. "Automated coverage" names the repo and file so coverage status is explicit.

| Req ID | Requirement | Test Cases | Automated Coverage |
|--------|-------------|-----------|--------------------|
| REQ-01 | Users can authenticate to the store | TC-LOGIN-01..05 | `playwright-e2e/tests/login.spec.js`, `selenium-python/tests/test_login.py` |
| REQ-02 | Locked accounts cannot access the store | TC-LOGIN-02 | `playwright-e2e/tests/login.spec.js`, `selenium-python/tests/test_login.py` |
| REQ-03 | Users can add products to a cart | TC-CHECKOUT-01..03, 07 | `playwright-e2e/tests/checkout.spec.js`, `selenium-python/tests/test_checkout.py` |
| REQ-04 | Users can complete a purchase | TC-CHECKOUT-04..06 | `playwright-e2e/tests/checkout.spec.js`, `selenium-python/tests/test_checkout.py` |
| REQ-05 | API authenticates clients and issues tokens | TC-API-02, 03 | `cypress-api-tests/cypress/e2e/auth.cy.js`, `postman-api-collection` (Auth) |
| REQ-06 | API supports full booking lifecycle (CRUD) | TC-API-04..09 | `cypress-api-tests/.../booking-lifecycle.cy.js`, `postman-api-collection` (Booking Lifecycle) |
| REQ-07 | API enforces authorization on writes | TC-API-10 | `cypress-api-tests/.../booking-crud.cy.js` |
| REQ-08 | API handles invalid/missing input safely | TC-API-11, 13 | `cypress-api-tests/.../booking-crud.cy.js` |
| REQ-09 | API supports querying/filtering bookings | TC-API-12 | `cypress-api-tests/.../booking-crud.cy.js` |
| REQ-10 | API is reachable / healthy | TC-API-01 | `cypress-api-tests/.../health.cy.js`, `k6-load-test/scripts/smoke-test.js` |
| REQ-11 | API meets performance SLOs under load | (perf) | `k6-load-test/scripts/booking-load-test.js` |

**Coverage:** every requirement has at least one automated test. The UI and API ones are covered in two tools each, partly on purpose (it's a portfolio) and partly because I wanted to compare the two.
