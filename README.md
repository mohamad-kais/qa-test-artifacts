# QA test artifacts

The manual side of the testing for the two apps I automate in the other repos — the Sauce Demo store and the Restful-Booker API.

- `test-plan.md` — scope, approach, environments, entry/exit criteria, risks
- `test-cases/` — login, checkout, and booking-api cases
- `traceability-matrix.md` — requirement → test case → which automated test covers it
- `bug-report-template.md` and `sample-bug-report.md`
- `testrail-import.csv` — the cases in a format TestRail (or Excel) can import

The traceability matrix is the useful part: each case points at the repo and file that automates it, so it's clear what's covered and what isn't.
