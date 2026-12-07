# PlatformAgentsListVersionsRequest

## Example Usage

```typescript
import { PlatformAgentsListVersionsRequest } from "@gleanwork/api-client/models/operations";

let value: PlatformAgentsListVersionsRequest = {
  agent_id: "{agent_id}",
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            | Example                                                                |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `agentId`                                                              | *string*                                                               | :heavy_check_mark:                                                     | ID of the agent whose versions to list.                                | {agent_id}                                                             |
| `pageSize`                                                             | *number*                                                               | :heavy_minus_sign:                                                     | Maximum number of versions to return. Defaults to 20. Maximum is 50.   |                                                                        |
| `cursor`                                                               | *string*                                                               | :heavy_minus_sign:                                                     | Opaque pagination cursor returned as next_cursor by the previous page. |                                                                        |