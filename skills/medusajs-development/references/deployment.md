# Deployment (Medusa v2)

## Goals

- Build reliably.
- Run migrations and sync links during deployment.
- Start the server process in a reproducible way.

## Common production flow

A common deployment flow builds the project, runs predeploy tasks, and starts the server.

Example command sequence:

```bash
cd .medusa/server && npm install && npm run predeploy && npm run start
```

## Operational guidance

- Prefer a process manager for production supervision.
- Keep environment variables managed outside the repository.
- Ensure database connectivity and credentials are available before startup.

## Worker mode

- Use worker mode when long-running tasks or async processing are required.
- Keep worker responsibilities explicit and observable.
