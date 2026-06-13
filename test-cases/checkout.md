# Test Cases — Checkout (Sauce Demo)

| ID | Title | Priority | Preconditions | Steps | Expected Result |
|----|-------|----------|---------------|-------|-----------------|
| TC-CHECKOUT-01 | Add single item updates cart badge | P1 | Logged in, on inventory | 1. Click "Add to cart" on Backpack | Cart badge shows "1" |
| TC-CHECKOUT-02 | Add multiple items | P1 | Logged in, on inventory | 1. Add Backpack 2. Add Bike Light | Cart badge shows "2" |
| TC-CHECKOUT-03 | Cart lists selected items | P1 | 2 items in cart | 1. Open cart | Both items listed with correct names |
| TC-CHECKOUT-04 | Checkout requires customer info | P1 | On cart | 1. Click Checkout 2. Leave fields blank 3. Continue | Error "First Name is required" |
| TC-CHECKOUT-05 | Complete purchase end to end | P1 | 2 items in cart | 1. Checkout 2. Enter first/last/postal 3. Continue 4. Finish | "Thank you for your order!" confirmation shown |
| TC-CHECKOUT-06 | Order summary shows total | P2 | On overview step | 1. Reach overview | Total label present and equals item subtotal + tax |
| TC-CHECKOUT-07 | Remove item from cart | P2 | 2 items in cart | 1. Open cart 2. Remove one item | Badge decrements to "1"; item removed |
