# SubMate — Development Roadmap

This roadmap is a sequence of deliverable milestones, not a calendar commitment. Priorities may change as the product is tested.

## Phase 0 — Product and project foundation

- [x] Define the product direction in the repository README.
- [x] Document the initial MVP scope.
- [x] Record the proposed architecture direction.
- [ ] Decide billing interval and monthly-equivalent rules.
- [ ] Decide supported currencies and amount precision.
- [ ] Create the Android project and verify a clean build.
- [ ] Add basic repository contribution and issue conventions.

## Phase 1 — Core subscription management

- [ ] Create the subscription domain model.
- [ ] Add local Room persistence.
- [ ] Implement subscription list and overview screen.
- [ ] Implement add, edit, and delete flows.
- [ ] Add basic categories and validation.
- [ ] Add automated tests for core domain behavior.

## Phase 2 — Billing overview

- [ ] Implement next-payment ordering.
- [ ] Implement per-currency monthly and yearly summaries.
- [ ] Define and test calendar edge cases.
- [ ] Add empty, loading, and error states.

## Phase 3 — Reminders

- [ ] Implement reminder preferences.
- [ ] Integrate Android notification permission flow.
- [ ] Schedule, update, and cancel local reminders.
- [ ] Test behavior after app restart and subscription edits.

## Phase 4 — MVP hardening

- [ ] Accessibility and UI polish.
- [ ] Data backup/export decision.
- [ ] Test on supported Android versions and screen sizes.
- [ ] Prepare internal testing build.
- [ ] Collect feedback and prioritize fixes.

## Later possibilities

These are ideas, not MVP commitments:

- Statistics and charts.
- Widgets.
- Import/export improvements.
- Multiple currencies with explicit conversion.
- Backup and device migration.
- Custom billing intervals.
