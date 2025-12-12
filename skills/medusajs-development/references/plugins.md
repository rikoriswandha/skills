# Plugins (Medusa v2)

## Role of plugins

Plugins package Medusa customizations as reusable units. Treat plugins as a stable contract:

- Public API: exported behavior + configuration options
- Integration points: modules, workflows, API routes, middlewares
- Upgrade surface: Medusa version compatibility

## Register plugin in `medusa-config.ts`

Register plugins explicitly and keep options structured:

```ts
module.exports = defineConfig({
  // ...
  plugins: [
    {
      resolve: '@myorg/plugin-name',
      options: {
        // plugin config
      },
    },
  ],
});
```

## Pass module options through plugin

Treat plugin options as the entry point for all configuration.

- Map plugin options to module options internally.
- Avoid reading environment variables throughout the codebase.

## Local plugin development loop

Use the CLI-driven dev loop when iterating on a plugin that is consumed by a Medusa app:

- Run `plugin:develop` in the plugin repository.
- Add the plugin to the consuming app using `plugin:add`.
- Rebuild and publish updates automatically via `plugin:develop`.

```bash
npx medusa plugin:develop
```

```bash
npx medusa plugin:add @myorg/plugin-name
```

## Publishing locally

Publish a plugin locally when the consuming app needs to install it from a local registry.

```bash
npx medusa plugin:publish
```

## Operational checklist

- Keep plugin option names stable.
- Validate required options early during boot.
- Document required environment variables.
- Avoid hard-coding URLs, secrets, or credentials.
