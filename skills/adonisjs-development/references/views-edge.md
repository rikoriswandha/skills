# Views: Edge (server-rendered)

## When to choose Edge

- Use Edge when server-rendered HTML is the primary UI output.
- Prefer Edge when interactivity is limited and SEO/server rendering is important.

## Role of controllers for Edge pages

Keep controllers responsible for:

- Loading view models (data shaping for templates).
- Validating form submissions at the boundary (VineJS).
- Performing authentication and authorization checks.
- Rendering templates or redirecting after mutations.

Avoid pushing complex persistence and domain rules into templates.

## Validation and errors

- Validate input at the controller boundary.
- Session middleware improves how validation errors are presented for HTML forms.

## Authorization inside templates

- Implement authorization using Bouncer (abilities/policies).
- After pre-registering abilities and policies, perform checks in Edge using:
  - `@can`
  - `@cannot`

Use template-level checks for conditional UI. Do not rely on template checks alone for security. Enforce authorization in controllers before writes.

## Practical guidance

- Use route groups and middleware to keep access rules consistent.
- Prefer small view models over passing raw Lucid models to templates when templates grow.
