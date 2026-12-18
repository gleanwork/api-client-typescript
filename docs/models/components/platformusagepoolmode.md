# PlatformUsagePoolMode

Pooled-budget mode of a configured IdP billing group. VISIBILITY_ONLY lists the group without enforcing a pooled limit or consuming a 100-pool cap slot. STANDARD and DEDICATED count toward the workspace 100-pool cap.


## Example Usage

```typescript
import { PlatformUsagePoolMode } from "@gleanwork/api-client/models/components";

let value: PlatformUsagePoolMode = "STANDARD";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"VISIBILITY_ONLY" | "STANDARD" | "DEDICATED" | Unrecognized<string>
```