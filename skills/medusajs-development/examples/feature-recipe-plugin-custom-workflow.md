# Example: Feature recipe (Plugin + Custom Workflow)

## Goal

Implement a custom workflow shipped as a plugin that:

- Encapsulates a business operation.
- Composes steps and returns a `WorkflowResponse`.
- Is triggered from an API route.

## Workflow outline

- Define a workflow in `src/workflows/...`.
- Use `createStep` for side effects.
- Return a `WorkflowResponse` as the output.

## Trigger from an API route

- Import the workflow.
- Execute it with `workflow(req.scope).run({ input })`.
- Return the result.

Reference shape:

```ts
import type { MedusaRequest, MedusaResponse } from '@medusajs/framework/http';
import myWorkflow from '../../workflows/hello-world';

export async function GET(req: MedusaRequest, res: MedusaResponse) {
  const { result } = await myWorkflow(req.scope).run({
    input: {
      name: 'John',
    },
  });

  res.send(result);
}
```

## Compose core workflows

- Use `runAsStep` to incorporate Medusa core flows when it reduces custom code.

## Tests

- Prefer HTTP integration tests when the workflow is exposed via an API route.
- Prefer module integration tests when the workflow is internal.
