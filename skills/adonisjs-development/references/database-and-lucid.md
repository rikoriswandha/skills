# Database and Lucid ORM

## What Lucid provides

Lucid includes:

- Fluent query builder (built on Knex).
- Active Record models (relationships, serialization, hooks).
- Migrations.
- Seeders.
- Model factories.

## Schema changes

- Create incremental schema changes via migrations under `database/migrations`.
- Avoid concurrent migrations across multiple servers.
  - For MySQL/PostgreSQL, Lucid uses advisory locks, but avoid multi-server migration runs anyway.

## Data initialization

- Use seeders under `database/seeders` to insert initial/dummy data.

## Testing support

- Use factories for generating realistic data.
- In tests, prefer transaction-based isolation when possible.

## Practical conventions

- Keep model relationships explicit.
- Keep query logic cohesive:
  - Prefer model query scopes or dedicated service modules when queries get complex.
- Use transactions for multi-step writes.
