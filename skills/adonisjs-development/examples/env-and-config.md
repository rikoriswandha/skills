# Example: Env and config conventions

## Dotenv file precedence

AdonisJS loads env files in this order:

- `.env.[NODE_ENV].local`
- `.env.local` (not loaded in `test` and `testing`)
- `.env.[NODE_ENV]`
- `.env`

## `adonisrc.ts` rules

- Do not write application-specific code or environment-specific conditionals.
- Use it for workspace-level settings (providers, command aliases, metaFiles).

## Preload files

- Use preload files in `start/` to configure framework-adjacent modules.
- Example: Configure VineJS custom error messages/reporters via a preload file.
