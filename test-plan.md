# Test Plan — Sauce Demo Store & Restful-Booker API

**Version:** 1.0  **Author:** Mohamad Kais  **Status:** Baseline

## 1. Introduction
This plan defines the testing approach for two systems under test (SUT): the Sauce Demo e-commerce web store and the Restful-Booker REST API. It covers functional UI testing, API contract and lifecycle testing, and performance testing.

## 2. Objectives
- Verify core user journeys work end to end (authentication, cart, checkout).
- Verify the API enforces its contract across the full record lifecycle (create, read, update, delete) including authorization rules.
- Confirm the API meets baseline performance targets under expected load.

## 3. Scope

**In scope**
- UI: login (valid, locked-out, invalid), add-to-cart, full checkout.
- API: `/ping`, `/auth`, and `/booking` CRUD plus negative cases (404, 403, invalid payload).
- Performance: create + read booking under a staged load profile.

**Out of scope**
- Payment gateway integration (Sauce Demo is a demo without real payments).
- Security/penetration testing and accessibility audit (separate effort).
- Cross-device mobile-native testing.

## 4. Test Approach
- **Risk-based prioritisation:** authentication and checkout are P1 (revenue/critical paths).
- **Manual design first:** test cases authored in `test-cases/`, then automated.
- **Automation layers:** UI via Playwright + Selenium; API via Cypress + Postman/Newman; load via k6.
- **Negative testing** is mandatory for auth and write operations.

## 5. Test Environment
| Item | Detail |
|------|--------|
| UI target | https://www.saucedemo.com |
| API target | https://restful-booker.herokuapp.com |
| Browsers | Chromium, Firefox (latest) |
| API creds | `admin` / `password123` (public sandbox) |
| CI | GitHub Actions on push / pull request |

## 6. Entry Criteria
- SUT is deployed and reachable (API `/ping` returns 201).
- Test data and credentials available.
- Test cases reviewed and baselined.

## 7. Exit Criteria
- 100% of P1 test cases executed; 0 open P1/P2 defects.
- ≥ 95% of all planned cases executed.
- All CI pipelines green on the release branch.
- Performance thresholds met (see §9).

## 8. Test Data
- UI users: `standard_user`, `locked_out_user` (password `secret_sauce`).
- API bookings created per-run with unique values; cleaned up via DELETE where applicable.

## 9. Performance Targets (SLOs)
| Metric | Target |
|--------|--------|
| HTTP error rate | < 2% |
| Request duration p95 | < 1500 ms |
| Request duration p99 | < 2500 ms |
| Create-booking p95 | < 1500 ms |
| Read-booking p95 | < 1000 ms |

## 10. Risks & Mitigations
| Risk | Impact | Mitigation |
|------|--------|------------|
| Public sandbox instability/downtime | Flaky runs | Health check gate; CI retries; modest load |
| Shared test data mutated by others | False failures | Create unique data per run; assert on own records |
| Environment latency variance | Perf noise | Thresholds set with headroom; trend over multiple runs |

## 11. Deliverables
- This test plan, test cases (`test-cases/`), traceability matrix, defect reports.
- Automated suites and CI reports in the linked repos.

## 12. Roles
| Role | Responsibility |
|------|----------------|
| QA Engineer | Test design, automation, execution, defect reporting |
| Developer | Fixes, unit coverage, environment support |
| Release owner | Go / no-go decision based on QA report |
