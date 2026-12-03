# PlatformAgentsGetVersionRequest

## Example Usage

```typescript
import { PlatformAgentsGetVersionRequest } from "@gleanwork/api-client/models/operations";

let value: PlatformAgentsGetVersionRequest = {
  agent_id: "{agent_id}",
  version_id: "{version_id}",
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     | Example                                                                         |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `agentId`                                                                       | *string*                                                                        | :heavy_check_mark:                                                              | ID of the agent.                                                                | {agent_id}                                                                      |
| `versionId`                                                                     | *string*                                                                        | :heavy_check_mark:                                                              | Opaque ID of the agent version to retrieve, as returned by List agent versions. | {version_id}                                                                    |