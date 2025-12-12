# Example: Feature recipe (Create Post)

This example describes an end-to-end implementation recipe. Adapt naming and folders to the host application.

## Goal

Implement a "create post" feature with:

- Route + controller action
- VineJS validator
- Authentication requirement
- Authorization check (Bouncer)
- Lucid write
- Functional test (Japa)

## Route

- Create a route under `start/routes.ts`.
- Prefer a route group for shared middleware.
- Apply `auth` middleware for authenticated endpoints.

## Controller action

Responsibilities:

- Validate input using a dedicated validator.
- Authorize the operation.
- Create the post using Lucid.
- Return a response (JSON, Edge redirect, or Inertia response).

## Validator

- Create `createPostValidator` under `app/validators`.
- Compile schema with `vine.compile`.
- Keep one validator per action.

## Authorization

- Use Bouncer:
  - Ability for a simple global permission.
  - Policy if the rule is model-scoped.

Perform the authorization check before writing.

## Persistence

- Use Lucid model for Post.
- Wrap multi-step writes in a transaction.

## Functional test

- Place test under `tests/functional`.
- Use `test.group` for the feature scope.
- Use database hygiene hooks:
  - Prefer `testUtils.db().withGlobalTransaction()` when applicable.

Test cases to include:

- Success creates a post and returns expected output.
- Validation error returns a 422 (or HTML-friendly behavior for Edge).
- Unauthenticated request fails.
- Unauthorized request fails.
