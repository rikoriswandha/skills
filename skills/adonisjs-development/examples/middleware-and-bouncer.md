# Example: Middleware and Bouncer patterns

## Route group middleware

- Use route groups to apply shared middleware.
- Remember: group middleware runs before per-route middleware.

## Named middleware registration

- Register named middleware (including `auth`) in `start/kernel.ts`.

## Authorization patterns

Prefer centralizing authorization logic using Bouncer.

- Use abilities for simple checks.
- Use policies for model-scoped checks.

Perform checks:

- Early in the controller action.
- Before executing writes.

## Edge templates

When using Edge templates:

- Pre-register abilities/policies.
- Use `@can` / `@cannot` tags in templates.
