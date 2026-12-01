# PlatformReasoningEffort

How much reasoning a model applies to a turn, from least effort to most.


## Example Usage

```typescript
import { PlatformReasoningEffort } from "@gleanwork/api-client/models/components";

let value: PlatformReasoningEffort = "MEDIUM";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"NONE" | "MINIMAL" | "LOW" | "MEDIUM" | "HIGH" | "XHIGH" | "MAX" | Unrecognized<string>
```