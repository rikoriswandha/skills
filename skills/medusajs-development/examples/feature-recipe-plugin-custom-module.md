# Example: Feature recipe (Plugin + Custom Module)

## Goal

Implement a custom module shipped as a plugin that:

- Defines a stable module identifier.
- Exposes a service API for domain operations.
- Is wired through `medusa-config.ts`.

## Module definition

- Export a constant module name.
- Export a module definition using `Module`.

Reference shape:

```ts
import { Module } from '@medusajs/framework/utils';
import MyModuleService from './service';

export const MY_MODULE = 'my-module';

export default Module(MY_MODULE, {
  service: MyModuleService,
});
```

## Service responsibilities

- Define a cohesive service API.
- Encapsulate persistence/integration details.
- Emit events at module boundaries when required.

## Wiring

- Configure the module resolve path in `medusa-config.ts`.
- Inject dependencies explicitly when needed.

## Tests

- Prefer module integration tests for the service API.
- Add unit tests for pure logic.
