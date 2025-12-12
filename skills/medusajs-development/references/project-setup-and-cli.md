# Project setup and CLI (Medusa v2)

## Creating a Medusa app

- Create a new project using `create-medusa-app`.
- Meet common prerequisites:
  - Node.js v20+
  - Git
  - PostgreSQL

Reference command:

```bash
npx create-medusa-app@latest my-medusa-store
```

## Creating a plugin project

- Generate a plugin project using the `--plugin` flag.

```bash
npx create-medusa-app@latest my-plugin --plugin
```

## Medusa CLI: plugin-focused commands

- Use `plugin:develop` for a local development loop that rebuilds and publishes changes to a local registry.
- Use `plugin:publish` to publish a plugin locally.
- Use `plugin:add` in the consuming app to install a locally published plugin.

Examples (commands are executed in the appropriate project directory):

```bash
npx medusa plugin:develop
```

```bash
npx medusa plugin:publish
```

```bash
npx medusa plugin:add @myorg/plugin-name
```

## Custom CLI scripts

- Use the CLI `exec` command to run custom scripts when a project needs repeatable operational tasks.

```bash
npx medusa exec path/to/script
```
