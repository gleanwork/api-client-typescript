# ListGuardrailsViolationsExportsResponse

## Example Usage

```typescript
import { ListGuardrailsViolationsExportsResponse } from "@gleanwork/api-client/models/components";

let value: ListGuardrailsViolationsExportsResponse = {
  exports: [
    {
      createdBy: {
        name: "George Clooney",
        obfuscatedId: "abc123",
      },
    },
  ],
};
```

## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `exports`                                                                                        | [components.GuardrailsViolationsExport](../../models/components/guardrailsviolationsexport.md)[] | :heavy_minus_sign:                                                                               | List of export jobs ordered by startTime descending.                                             |