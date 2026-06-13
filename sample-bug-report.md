# Sample Bug Report

**Bug ID:** BUG-014
**Title:** [Checkout] Order total omits tax on the overview step for multi-item carts
**Reported by:** Mohamad Kais
**Date:** 2025-03-12
**Environment:** Chrome 122 / Windows 11 — https://www.saucedemo.com (demo build)
**Severity:** High
**Priority:** P1
**Status:** New
**Related test case:** TC-CHECKOUT-06

## Preconditions
- Logged in as `standard_user`.
- Two items added to the cart (Backpack $29.99, Bike Light $9.99).

## Steps to Reproduce
1. Open the cart and click **Checkout**.
2. Enter First Name, Last Name, Postal Code and click **Continue**.
3. On the overview step, read the **Item total**, **Tax**, and **Total** lines.

## Expected Result
`Total` = Item total + Tax (e.g. $39.98 + $3.20 = $43.18).

## Actual Result
`Total` shows $39.98 — equal to the item subtotal, ignoring the $3.20 tax line displayed directly above it.

## Evidence
- Screenshot of the overview panel showing Item total $39.98, Tax $3.20, Total $39.98.
- Repro rate: 5/5 attempts (always) with 2+ items.

## Notes
- Single-item carts appear unaffected — suggests the tax is not being added into the running total during the multi-item summation.
- Workaround: none for the user. Blocks accurate charge amount → P1.
