# PlatformAgentsListRunsRequest

## Example Usage

```typescript
import { PlatformAgentsListRunsRequest } from "@gleanwork/api-client/models/operations";

let value: PlatformAgentsListRunsRequest = {
  agent_id: "{agent_id}",
};
```

## Fields

| Field                                                                                                              | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        | Example                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `agentId`                                                                                                          | *string*                                                                                                           | :heavy_check_mark:                                                                                                 | ID of the agent whose runs should be listed.                                                                       | {agent_id}                                                                                                         |
| `pageSize`                                                                                                         | *number*                                                                                                           | :heavy_minus_sign:                                                                                                 | Maximum number of runs to return. Defaults to 50. Maximum is 100.                                                  |                                                                                                                    |
| `cursor`                                                                                                           | *string*                                                                                                           | :heavy_minus_sign:                                                                                                 | Opaque pagination cursor from a previous response. Send it with the same agent_id that the previous request used.<br/> |                                                                                                                    |