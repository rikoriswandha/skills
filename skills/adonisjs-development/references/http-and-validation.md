# HTTP and validation (Routing, Controllers, VineJS)

## Routing

- Prefer controllers for non-trivial route handlers.
- Use route groups to:
  - Share middleware.
  - Apply prefixes/namespaces consistently.
- When using nested groups, middleware from the outermost group runs first.

## Controllers

Controller responsibilities:

- Validate input (VineJS).
- Authenticate and authorize.
- Orchestrate domain logic.
- Return a response.

Avoid placing persistence-heavy or business-heavy logic directly in controllers.

## Validation with VineJS

### Core convention

Create one validator per action (create/update/delete/etc.). For example:

- `createPostValidator`
- `updatePostValidator`

Validators are typically created inside `app/validators`.

### Compilation

Validators are constants holding the result of `vine.compile(...)`.

### Where to validate

Validate at the controller boundary. This ensures:

- Bad input is rejected early.
- Errors can be transformed into appropriate HTTP responses.

### Error handling

- Do not wrap controller validation calls in try/catch by default.
- AdonisJS automatically converts validation exceptions into HTTP responses.

### Metadata

- Metadata may be passed to validators.
- VineJS does not validate metadata at runtime. If runtime validation is needed, validate metadata manually using a callback.

### Alternative validation libraries

AdonisJS does not force VineJS. If using something else:

- Uninstall `@vinejs/vine`.
- Install and wire the chosen library.

## Practical patterns

- Keep validation schemas close to the action they protect.
- Share schema fragments through functions only when it reduces duplication without harming clarity.
- Ensure response shapes are consistent (especially for API errors).
