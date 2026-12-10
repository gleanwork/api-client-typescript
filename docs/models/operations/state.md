# State

Which version of the agent to return, case-insensitive. `DRAFT` returns the working draft if it exists and the caller can edit it, and otherwise the published version. Editors get a never-published agent's draft with either value. Has no effect when the response includes only the agent summary.


## Example Usage

```typescript
import { State } from "@gleanwork/api-client/models/operations";

let value: State = "PUBLISHED";
```

## Values

```typescript
"PUBLISHED" | "DRAFT"
```