# Contributing to SubMate

Thanks for helping improve SubMate.

The project is at an early planning stage. Contributions should keep the product focused: a lightweight, offline-first Android app for tracking subscriptions and recurring payments.

## Before making a change

1. Check the README and documents in `docs/` to understand the intended scope.
2. Search existing issues and pull requests to avoid duplicate work.
3. For substantial changes, open an issue first to discuss the problem and proposed approach.

## Development workflow

1. Create a focused branch from `main`.
2. Keep changes small and scoped to one concern.
3. Add or update tests when changing behavior.
4. Run the relevant tests and build before opening a pull request.
5. Describe the motivation, implementation, and verification in the pull request.

## Pull request expectations

A good pull request should:

- Explain the user problem being addressed.
- State what changed and what did not change.
- Include test/build results.
- Include screenshots for visible UI changes when useful.
- Mention follow-up work or known limitations.

## Code guidelines

- Prefer clear Kotlin and simple abstractions.
- Keep UI rendering separate from domain calculations and persistence.
- Keep money and date calculations deterministic and testable.
- Do not silently combine different currencies.
- Avoid adding dependencies without a concrete reason.
- Do not commit credentials, signing keys, private user data, or generated local files.

## Issues

Use issues to report bugs, propose improvements, and track decisions. Include reproducible steps and expected behavior for bugs.
