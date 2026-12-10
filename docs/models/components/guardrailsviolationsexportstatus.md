# GuardrailsViolationsExportStatus

Current lifecycle state of the export job.

## Example Usage

```typescript
import { GuardrailsViolationsExportStatus } from "@gleanwork/api-client/models/components";

let value: GuardrailsViolationsExportStatus = "IN_PROGRESS";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"PENDING" | "IN_PROGRESS" | "COMPLETED" | "FAILED" | Unrecognized<string>
```