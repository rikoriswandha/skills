# Workflows and steps (Medusa v2)

## When to use workflows

Use workflows to orchestrate business operations that:

- Span multiple steps and side effects
- Need a clear execution model
- Need compensation (rollback) or resumability

## Create a step

Steps are the unit of work.

```ts
import { createStep, StepResponse } from '@medusajs/framework/workflows-sdk';

export const step1 = createStep('step-1', async () => {
  return new StepResponse('Hello from step one!');
});
```

## Create a workflow

Workflows compose steps and return a `WorkflowResponse`.

```ts
import {
  createWorkflow,
  WorkflowResponse,
} from '@medusajs/framework/workflows-sdk';

export const myWorkflow = createWorkflow('hello-world', () => {
  // invoke steps here

  return new WorkflowResponse({
    ok: true,
  });
});
```

## Trigger a workflow from an API route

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

## Compose workflows with `runAsStep`

Use `runAsStep` to execute a workflow inside another workflow.

```ts
import { createWorkflow } from '@medusajs/framework/workflows-sdk';
import { createProductsWorkflow } from '@medusajs/medusa/core-flows';

export const workflow = createWorkflow('hello-world', async () => {
  const products = createProductsWorkflow.runAsStep({
    input: {
      products: [
        // ...
      ],
    },
  });
});
```

## Long-running workflows

- Mark steps as async when a workflow needs to pause and resume execution.
- Prefer deterministic step boundaries.

## Compensation guidance

- Use the compensation function when a step produces side effects that should be reversed if the workflow fails later.
- Store enough context in the `StepResponse` to enable compensation.
