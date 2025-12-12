# Testing with Japa (AdonisJS v6)

## Test organization

- Store tests under `tests/`.
- Organize by type:
  - `tests/functional` for outside-in HTTP tests.
  - `tests/unit` for isolated logic tests.

## Writing tests

- Use `test` from `@japa/runner`.
- Use `test.group` to structure related tests and share lifecycle hooks.

## Watching

- Use `--watch` to re-run tests on file changes.

## Database test hygiene

### Global transaction

- Use `testUtils.db().withGlobalTransaction()` to start a transaction before each test and roll it back after.

### Migration hooks

- Configure migrations/truncation in `tests/bootstrap.ts`.
- Two general approaches:
  - Reset database per run cycle (migrate then rollback).
  - Truncate tables per run cycle (faster when many migrations exist).

## Coverage guidance

For a typical feature, cover:

- Success paths.
- Validation failures.
- Authentication required.
- Authorization denied.
- Database side effects.
