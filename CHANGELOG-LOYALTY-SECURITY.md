# Loyalty, booking sync, and public-form security changes

## Loyalty card
- Added a visual member-card preview and a customer-specific card with stamp slots.
- Added one-click admin actions to add a stamp, redeem a completed reward, and extend expiry dates for active, expiring stamp entries.
- Manual stamps now follow the configured `expiryDays` rule.
- Expiry extensions are recorded in the loyalty ledger and activity log. Cards configured with no expiry remain non-expiring.

## Booking and revenue synchronization
- Added a live customer booking summary sourced from booking records (not a separately maintained total).
- Direct booking submissions now match or create a customer by normalized phone number, link the booking to that customer, and append booking history.
- Customer booking status, booking totals, deposits, and balances are read from the booking record so later booking edits are reflected automatically.

## Public form security
- Existing login brute-force controls remain on the server-side login endpoint: per-IP and per-account rate limits plus persistent failed-login lockout. No login brute-force logic was found in the sale-page client code to remove.
- Public booking form requests record the submitting IP and a bounded user-agent string on lead/booking records. A rolling activity log is retained for 30 days.
- Eight or more public-form requests from the same IP within ten minutes create an admin security alert. Admins receive a popup and can block the IP or mark the alert as a false positive. IP blocking applies to public booking forms only, not to customer logins.
- If an alert remains unreviewed for 20 hours, the hourly server housekeeping task releases only provisional direct-booking holds that have not submitted payment evidence. It does not cancel confirmed, paid, completed, or other bookings. This is an intentional safeguard against shared-IP false positives and accidental cancellation of real customers.

## Verification notes
- Changed TypeScript/TSX files passed TypeScript transpilation syntax checks.
- Full type-check/build/test execution could not be run because dependencies were not present and the package registry was unreachable in this environment. Run `pnpm install --frozen-lockfile`, then `pnpm check` and `pnpm test` in the project environment before deployment.

## 2026-12-16 — Discount editor and DirectBook finance sync
- Reorganized discount-code fields into clear sections for code/value, validity dates, and minimum booking conditions.
- Discount codes now accept English letters and digits only and are normalized to uppercase.
- Finance range results include read-only automatic income rows for DirectBook bookings only after the uploaded slip is approved. Pending or rejected slips are excluded; the generated amount is the verified deposit and the row links back to its booking reference.
