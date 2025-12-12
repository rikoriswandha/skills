# Testing (Medusa v2)

## Testing layers

- HTTP integration tests: validate API routes end-to-end.
- Module integration tests: validate module behavior in a Medusa container.
- Unit tests: validate pure logic.

## Medusa testing utilities

- Use `@medusajs/test-utils` to write integration tests.
- Medusa’s testing framework is designed for integration tests.

## Suggested scripts

Use explicit scripts for different test layers:

```bash
npm run test:integration:http
```

```bash
npm run test:integration:modules
```

```bash
npm run test:unit
```

## Unit testing

- Use Jest for unit tests.
- Keep unit tests free of container and database setup.

## Integration testing guidance

- Test the route boundary:
  - Auth success/failure
  - Validation failure
  - Success case
- Prefer stable test fixtures and avoid reliance on external services.
