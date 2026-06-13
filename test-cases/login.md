# Test Cases — Login (Sauce Demo)

| ID | Title | Priority | Preconditions | Steps | Expected Result |
|----|-------|----------|---------------|-------|-----------------|
| TC-LOGIN-01 | Valid login succeeds | P1 | On login page | 1. Enter `standard_user` 2. Enter `secret_sauce` 3. Click Login | Redirected to `/inventory.html`; page title shows "Products" |
| TC-LOGIN-02 | Locked-out user is blocked | P1 | On login page | 1. Enter `locked_out_user` 2. Enter `secret_sauce` 3. Click Login | Error message contains "locked out"; user stays on login page |
| TC-LOGIN-03 | Invalid password rejected | P1 | On login page | 1. Enter `standard_user` 2. Enter `wrong_password` 3. Click Login | Error "Username and password do not match"; no redirect |
| TC-LOGIN-04 | Empty username rejected | P2 | On login page | 1. Leave username empty 2. Enter any password 3. Click Login | Error "Username is required" |
| TC-LOGIN-05 | Empty password rejected | P2 | On login page | 1. Enter `standard_user` 2. Leave password empty 3. Click Login | Error "Password is required" |
| TC-LOGIN-06 | Logout returns to login | P2 | Logged in | 1. Open menu 2. Click Logout | Returned to login page; protected routes inaccessible |
