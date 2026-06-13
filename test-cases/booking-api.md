# Test Cases — Booking API (Restful-Booker)

| ID | Title | Priority | Preconditions | Steps | Expected Result |
|----|-------|----------|---------------|-------|-----------------|
| TC-API-01 | Health check | P1 | API reachable | `GET /ping` | 201 Created |
| TC-API-02 | Auth issues token | P1 | Valid creds | `POST /auth` with admin/password123 | 200; body has non-empty `token` |
| TC-API-03 | Auth rejects bad creds | P1 | — | `POST /auth` with wrong password | Body has `reason: "Bad credentials"`, no token |
| TC-API-04 | Create booking | P1 | — | `POST /booking` with valid payload | 200; returns `bookingid` and echoed booking |
| TC-API-05 | Read booking | P1 | Booking exists | `GET /booking/{id}` | 200; all schema fields present and match created data |
| TC-API-06 | Full update (PUT) | P1 | Booking exists, token | `PUT /booking/{id}` | 200; all fields reflect new values |
| TC-API-07 | Partial update (PATCH) | P1 | Booking exists, token | `PATCH /booking/{id}` with one field | 200; patched field changed, others preserved |
| TC-API-08 | Delete booking | P1 | Booking exists, token | `DELETE /booking/{id}` | 201 Created |
| TC-API-09 | Verify deletion | P1 | Booking deleted | `GET /booking/{id}` | 404 Not Found |
| TC-API-10 | Update without token forbidden | P1 | Booking exists | `PUT /booking/{id}` with no auth | 403 Forbidden |
| TC-API-11 | Get non-existent booking | P2 | — | `GET /booking/99999999` | 404 Not Found |
| TC-API-12 | Filter by name | P2 | Named booking exists | `GET /booking?firstname=..&lastname=..` | 200; result includes matching booking id |
| TC-API-13 | Create with missing fields | P2 | — | `POST /booking` with only firstname | 500 (rejected, not silently accepted) |
