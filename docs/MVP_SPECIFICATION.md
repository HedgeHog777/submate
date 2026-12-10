# SubMate — MVP Specification

## 1. Goal

Deliver a small Android application that allows a user to maintain a local list of recurring payments and understand upcoming and aggregate costs.

This document describes intended behavior, not an implementation commitment. Details marked as open questions require a product decision.

## 2. Core user stories

### Subscription management

- As a user, I can add a subscription so that it appears in my overview.
- As a user, I can edit a subscription when its price, name, or billing date changes.
- As a user, I can delete a subscription that I no longer want to track.
- As a user, I can assign a category to make the list easier to scan.

### Overview

- As a user, I can see all tracked subscriptions in one place.
- As a user, I can see the next expected payment date for each subscription.
- As a user, I can see the total recurring cost for a month and a year.
- As a user, I can identify the nearest upcoming payments.

### Reminders

- As a user, I can enable or disable reminders.
- As a user, I can choose how far in advance to be reminded, once supported by the product settings.
- As a user, I receive a local notification for an upcoming payment when notifications are permitted by Android.

## 3. Subscription information

Candidate fields for the MVP:

| Field | Required | Notes |
|---|---:|---|
| Name | Yes | User-facing subscription name |
| Price | Yes | Non-negative monetary amount |
| Currency | Yes | Explicit ISO 4217 currency code |
| Billing interval | Yes | Defines recurrence |
| Next payment date | Yes | Local calendar date |
| Category | No | User-selected or uncategorized |
| Description | No | Free-form note |
| Reminder enabled | Yes | Defaults should be decided |
| Reminder offset | No | Number of days before payment |

The data model should keep the original price and billing interval. Monthly and yearly figures are derived values and should not replace the original billing terms.

## 4. Billing intervals

Initial candidates:

- Weekly
- Monthly
- Quarterly
- Yearly
- Custom interval (future consideration)

Calendar-based intervals need careful handling. For example, adding one month to January 31 requires a defined rule for shorter months. The app should use calendar-date operations rather than assuming that a month is a fixed number of days.

## 5. Cost summaries

The overview may show:

- Monthly equivalent
- Yearly equivalent
- Upcoming payments

All totals must be calculated per currency. Amounts in different currencies must not be added together unless a future feature introduces explicit exchange-rate conversion and clearly communicates its source and timestamp.

The exact normalization rules for weekly, quarterly, and yearly subscriptions remain an open product decision and must be documented before implementation.

## 6. Reminders

Reminders are local notifications; they do not represent payment processing or confirmation that a provider will charge the user.

The implementation must account for Android notification permission requirements and scheduling limitations. Notifications should be rescheduled or cancelled when the relevant subscription changes or is deleted.

## 7. Non-functional requirements

- Core subscription data is available offline.
- App launch and overview remain responsive with a typical personal list.
- Monetary calculations avoid binary floating-point representation errors.
- Dates are handled as calendar dates where appropriate, with explicit timezone behavior for scheduled notifications.
- UI follows Material 3 and supports accessibility basics (labels, contrast, scalable text).
- The app does not require bank credentials.

## 8. Acceptance criteria

The MVP is ready for initial user testing when:

- A user can create, edit, inspect, and delete a subscription.
- Invalid or incomplete required fields are rejected with understandable feedback.
- The overview displays subscription records and upcoming dates consistently.
- Totals are grouped by currency and follow the documented normalization rules.
- Data remains available after the app is closed and reopened.
- Reminder scheduling respects user settings and Android permissions.
- The main flows work without a network connection.

## 9. Not included

Bank integrations, automatic subscription detection, payment execution, subscription cancellation on behalf of the user, shared accounts, and cloud synchronization are not part of the initial MVP.
