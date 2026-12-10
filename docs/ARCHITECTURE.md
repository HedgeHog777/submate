# SubMate — Initial Architecture

## Status

Proposed direction for the first Android implementation. Revisit these decisions as implementation constraints become clear.

## Technology baseline

- Kotlin
- Jetpack Compose
- Material 3
- Room
- Android notification APIs

Versions and build configuration should be selected when the Android project is initialized, using mutually compatible stable releases.

## Architectural goals

- Keep the first implementation small and understandable.
- Separate UI, application logic, and persistence.
- Make billing calculations testable without Android UI components.
- Keep the core subscription list usable offline.
- Avoid introducing infrastructure that the MVP does not need.

## Suggested module/package boundaries

A single Android application module is sufficient initially. Package boundaries can provide separation without the overhead of multiple Gradle modules.

Possible package structure:

```text
app/
  src/
    main/
      java/.../submate/
        data/
          local/
          repository/
        domain/
          model/
          usecase/
          billing/
        ui/
          overview/
          subscription/
          settings/
          components/
        notifications/
        di/
    test/
    androidTest/
```

The exact package root should be chosen when the application ID is created.

## Responsibilities

### UI

Jetpack Compose screens render state and forward user actions. UI components should not query Room directly or contain billing normalization rules.

### Domain

Domain models and use cases express subscription behavior. Billing interval calculations and monetary aggregation should be plain Kotlin where practical, so they can be unit tested independently.

### Data

Room provides local persistence. A repository boundary exposes subscription data to the rest of the app and hides database implementation details.

### Notifications

A dedicated notification/scheduling component translates subscription reminder settings into Android scheduled work. It must handle permission state and rescheduling after changes.

## Data and calculation guidance

- Store monetary values as integer minor units (for example, cents) together with an ISO 4217 currency code, or use another explicitly precise representation.
- Never aggregate unlike currencies into a single total.
- Store the billing interval and original amount; derive display equivalents from documented rules.
- Represent payment dates as calendar dates in the domain model. Convert to instants only when scheduling notifications.
- Define month-end behavior explicitly (for example, what happens when a monthly payment is scheduled for the 29th, 30th, or 31st).

## Data flow

1. A Compose screen sends an action to a ViewModel.
2. The ViewModel invokes a domain use case or repository operation.
3. The repository reads or writes Room data.
4. Observable state is exposed to the UI.
5. The UI renders the updated state.

## Testing strategy

- Unit tests for billing interval calculations, monthly/yearly equivalents, and currency grouping.
- Repository tests for persistence behavior.
- ViewModel tests for loading, validation, and user actions.
- UI tests for the critical add/edit/overview flows.
- Notification tests for scheduling decisions, permission handling, and rescheduling behavior.

## Deliberately deferred

The MVP does not need a backend, user accounts, remote APIs, analytics infrastructure, dependency injection framework, or multi-module architecture by default. Add these only when a concrete requirement justifies them.
