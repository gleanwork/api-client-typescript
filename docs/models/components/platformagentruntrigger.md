# PlatformAgentRunTrigger

What started an agent run. MANUAL is a user or API request, SCHEDULE is a recurring schedule, CONTENT_CHANGE is a change to indexed content, and CONTENT_SCHEDULE is a time relative to a content event such as a meeting.


## Example Usage

```typescript
import { PlatformAgentRunTrigger } from "@gleanwork/api-client/models/components";

let value: PlatformAgentRunTrigger = "CONTENT_SCHEDULE";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"MANUAL" | "SCHEDULE" | "CONTENT_CHANGE" | "CONTENT_SCHEDULE" | Unrecognized<string>
```