# SubMate — Billing Rules

## Status

**Proposed MVP rules.** This document defines deterministic billing-date and cost-summary behavior for the first release. If product decisions change, update this document and the corresponding tests together.

The central rule is:

> Keep the original billing terms as the source of truth. Derive dates and normalized cost summaries from those terms; never replace the original amount or interval with a calculated monthly value.

## 1. Supported billing intervals

The MVP supports four recurring intervals:

| Interval | Meaning | Example |
|---|---|---|
| Weekly | Every 7 calendar days | Every Monday |
| Monthly | Same calendar day each month | 15 January, 15 February |
| Quarterly | Every 3 calendar months | 15 January, 15 April |
| Yearly | Same calendar date each year | 15 January every year |

Custom intervals (for example, every 10 days) are out of scope for the first release.

## 2. Source subscription data

A recurring subscription should retain at least:

- Original price in integer minor units.
- ISO 4217 currency code.
- Billing interval.
- Next payment date.
- The calendar anchor needed to calculate later dates reliably.
- Status (at minimum, active or inactive).

For monthly, quarterly, and yearly schedules, retain the intended anchor day (1–31). For yearly schedules, also retain the anchor month. An explicit end-of-month setting may be used when the user intends payments on the last day of each month.

Do not infer a user's intended schedule solely from a date that happens to fall on the last day of a month. For example, 28 February may mean the 28th of every month or the last day of every month; these are different schedules.

## 3. Payment-date calculation

Use calendar arithmetic, not fixed millisecond or day counts, for month- and year-based intervals.

### Weekly

The next occurrence is exactly 7 calendar days after the previous occurrence.

### Monthly

Advance by one calendar month while preserving the original anchor day.

If the target month does not contain that day, use the last valid day of that month for that occurrence. Do not permanently change the anchor day because of this adjustment.

Example for an anchor day of 31:

| Occurrence | Payment date |
|---|---|
| January | 31 January |
| February | 28 February (29 in a leap year) |
| March | 31 March |
| April | 30 April |
| May | 31 May |

This avoids date drift (31 January → 28 February → 28 March).

### Quarterly

Use the same anchor-day rule as monthly, advancing by three calendar months at a time.

Example: 31 January → 30 April → 31 July → 31 October.

### Yearly

Advance by one calendar year while preserving the original month and day. If the target year does not contain the date, clamp that occurrence to the last valid day of the month, without changing the original anchor.

Example: a 29 February yearly subscription is due on 28 February in non-leap years and returns to 29 February in the next leap year.

### Important implementation note

Calculate each occurrence from the stored schedule anchor (or a stable recurrence rule), not by repeatedly adding a month to an already-clamped date. The latter causes drift.

The date model should use a calendar date (for example, Kotlin `LocalDate`). Convert to a timestamp only when a reminder must be scheduled.

## 4. Monthly and yearly cost equivalents

The overview should show normalized monthly and yearly equivalents, not pretend that every subscription is charged monthly.

Use an average Gregorian year of **365.2425 days** for normalization:

- Weekly: 365.2425 / 7 billing periods per year.
- Monthly: 12 billing periods per year.
- Quarterly: 4 billing periods per year.
- Yearly: 1 billing period per year.

For an original amount **A**:

| Interval | Monthly equivalent | Yearly equivalent |
|---|---:|---:|
| Weekly | A × (365.2425 / 7) / 12 | A × (365.2425 / 7) |
| Monthly | A | A × 12 |
| Quarterly | A / 3 | A × 4 |
| Yearly | A / 12 | A |

These are comparison figures for recurring cost, not a forecast of the exact charges in a particular calendar month or year.

### Examples

For a subscription costing €10.00:

| Billing interval | Actual charge | Monthly equivalent | Yearly equivalent |
|---|---:|---:|---:|
| Weekly | €10.00 each week | ~€43.48 | ~€521.78 |
| Monthly | €10.00 each month | €10.00 | €120.00 |
| Quarterly | €10.00 every 3 months | ~€3.33 | €40.00 |
| Yearly | €10.00 each year | ~€0.83 | €10.00 |

The weekly figures are averages across a year; they are not based on the simplifying assumption that every month has exactly four weeks.

## 5. Monetary precision and rounding

- Store amounts as integer minor units, not binary floating-point values.
- Keep the ISO 4217 currency code with every amount.
- Use the currency's defined minor-unit precision (not every currency has two decimal places).
- Perform calculations with decimal arithmetic or rational/integer intermediates where practical.
- Round only when producing a display value.
- Use a single documented rounding mode consistently. Proposed default: round half up to the currency's minor-unit precision.
- Never overwrite the original subscription price with a normalized equivalent.

For example, a monthly equivalent of €10.00 billed yearly is a repeating decimal. Store the original annual amount and calculate the display equivalent when needed.

## 6. Currency aggregation

Never add amounts from different currencies into one unlabeled total.

The overview should group totals by currency, for example:

- EUR: €42.50 / month
- USD: $12.99 / month
- UAH: ₴199.00 / month

Currency conversion is not part of the MVP. A future conversion feature must define its exchange-rate source, timestamp, refresh behavior, and treatment of historical values before unlike currencies can be combined.

## 7. Upcoming payments

- An upcoming payment is a scheduled occurrence on or after the current local date.
- Sort upcoming payments by date, earliest first.
- Show the actual scheduled charge and its currency, not the normalized monthly equivalent.
- Do not count inactive subscriptions as upcoming payments.
- A missed or past due date must not be silently treated as paid.

The MVP should not infer successful payment from the passage of time. Payment confirmation or payment history would require a separate product decision.

## 8. Subscription status

For the MVP, use a small and explicit status model:

- **Active:** included in cost summaries and upcoming payments.
- **Inactive:** excluded from cost summaries and upcoming payments.

A richer lifecycle (trial, paused, cancelled, expired) may be introduced later. In particular, a cancelled subscription may still have access until the end of a paid period; this distinction should not be modeled ambiguously as a payment status.

## 9. Reminders

Reminders are notifications about expected dates, not proof that a provider will charge the user.

- Schedule reminders using the subscription's next payment date and the user's chosen reminder offset.
- Use the device's local timezone for the notification time.
- Recalculate reminders when the payment date, interval, status, or reminder settings change.
- Cancel reminders when a subscription is deleted or becomes inactive.
- Handle Android notification permission denial gracefully.
- Avoid scheduling a reminder in the past.

The default reminder time and default reminder offset are product settings still to be decided.

## 10. Worked edge cases

| Case | Expected behavior |
|---|---|
| Monthly payment anchored on day 31 | Clamp February to its last day; return to day 31 in March |
| Yearly payment on 29 February | Use 28 February in non-leap years; preserve 29 February anchor |
| Two subscriptions in EUR and USD | Show separate currency totals |
| Annual subscription costing €120 | Show €10 monthly equivalent and €120 yearly equivalent |
| Inactive subscription | Exclude from recurring totals and upcoming list |
| Payment date has passed | Do not assume payment succeeded |
| Reminder permission denied | Keep subscription data and overview usable; explain that notifications are unavailable |

## 11. Required automated tests

Before shipping billing calculations, cover at least:

- Weekly recurrence across month and year boundaries.
- Monthly recurrence for days 28, 29, 30, and 31.
- Month-end behavior across leap and non-leap years.
- Quarterly recurrence across year boundaries.
- Yearly recurrence on 29 February.
- Repeated date calculation without anchor drift.
- Monthly and yearly normalization for every supported interval.
- Rounding for currencies with different minor-unit precision.
- Currency grouping (and no cross-currency addition).
- Exclusion of inactive subscriptions from summaries and upcoming payments.
- Reminder recalculation after schedule changes.

## 12. Decisions to revisit

- Whether the MVP needs an explicit end-of-month recurrence option in the UI.
- Whether users can choose the reminder time and offset per subscription.
- Whether inactive is sufficient for the first release or trial/paused/cancelled states are needed immediately.
- Whether monthly/yearly equivalents should be the only summary metrics or whether the app should also show the actual charges scheduled within the current calendar month.
