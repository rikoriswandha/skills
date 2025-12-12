# Modules and services (Medusa v2)

## Module definition

Define a module by exporting a stable module name constant and the module definition.

```ts
import { Module } from '@medusajs/framework/utils';
import BrandModuleService from './service';

export const BRAND_MODULE = 'brand';

export default Module(BRAND_MODULE, {
  service: BrandModuleService,
});
```

## Service responsibilities

- Expose a cohesive API for domain operations.
- Encapsulate persistence, integration calls, and event emission.
- Keep the API stable when the module is shipped in a plugin.

## Dependency injection

- Inject dependencies explicitly.
- Use Medusa’s `Modules` enum when depending on built-in modules.

Example: inject event bus dependency through configuration:

```ts
import { Modules } from '@medusajs/framework/utils';

module.exports = defineConfig({
  modules: [
    {
      resolve: './src/modules/blog',
      dependencies: [Modules.EVENT_BUS],
    },
  ],
});
```

## Use injected dependencies

- Use injected services in module service constructors.
- Prefer emitting events from the module boundary.

## Module links

- Use `defineLink` to relate data models across modules when the design requires explicit cross-module links.
