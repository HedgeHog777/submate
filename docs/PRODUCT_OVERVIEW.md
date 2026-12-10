# SubMate — Product Overview

## Product summary

SubMate is an Android app for keeping track of subscriptions and other recurring payments. It gives users a clear, predictable view of upcoming charges and the recurring cost of the services they use.

**Product principle:** Open → See → Close.

SubMate should answer three questions quickly:

1. What subscriptions do I have?
2. How much do they cost?
3. When will I be charged next?

## Problem

Recurring payments are easy to lose track of. They may be billed weekly, monthly, yearly, or on custom schedules, and they are spread across different providers. A user can underestimate the total cost or forget about an upcoming renewal.

## Proposed solution

Provide one lightweight place to record recurring payments, review their schedules, and understand their combined cost.

The initial product is deliberately manual and offline-first. Users enter and maintain their subscription information themselves; the app does not need bank credentials or access to financial accounts.

## Target users

People who pay for multiple digital or physical services on a recurring basis and want a simple overview without adopting a full budgeting or accounting tool.

## Product principles

- **Focused:** subscriptions and recurring payments, not full personal finance management.
- **Fast to understand:** the overview should communicate the important information at a glance.
- **Offline-first:** core data should remain available without an internet connection.
- **Private by default:** subscription data is stored locally unless a future, explicitly designed feature says otherwise.
- **Predictable:** billing dates and totals should be calculated consistently and transparently.
- **Low friction:** adding or updating a subscription should require as little effort as practical.

## MVP scope

- Create, view, edit, and delete a subscription.
- Store its name, optional description, price, currency, billing interval, next payment date, and category.
- Display the next payment date for each subscription.
- Calculate recurring totals for monthly and yearly overview periods.
- Provide basic local payment reminders, subject to Android notification permissions.
- Persist data locally.

## Explicitly out of scope for the first MVP

- Connecting to banks or payment providers.
- Automatically detecting subscriptions from transactions or email.
- Processing, initiating, or cancelling payments.
- Budget planning, account balances, or general expense tracking.
- Cloud accounts, cross-device synchronization, or social features.

## Success criteria for the MVP

A first release should let a user:

- Add and maintain a useful list of subscriptions.
- Understand the combined recurring cost without manual calculator work.
- Identify the next expected payment.
- Receive a reminder for a configured upcoming payment.
- Use the core app without an internet connection.

## Open product questions

These decisions should be settled before implementation makes them expensive to change:

- Which billing intervals are required at launch (weekly, monthly, yearly, and custom)?
- How should monthly equivalents be calculated for weekly, quarterly, and yearly plans?
- Should a subscription have an active, paused, cancelled, or trial status?
- How should reminders work when a payment date changes or a subscription is paused?
- Which currencies should be supported in the first release?
- Should the app support multiple reminder offsets per subscription?
