# PlatformAgentExecutionStatus

Status of the agent run. `requires_input` means the run paused for user input; continue it by creating a run with `USER` messages and this run's `metadata.chat_session_id`. Tool approval pauses require DURABLE execution.


## Example Usage

```typescript
import { PlatformAgentExecutionStatus } from "@gleanwork/api-client/models/components";

let value: PlatformAgentExecutionStatus = "requires_input";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"error" | "success" | "requires_input" | Unrecognized<string>
```