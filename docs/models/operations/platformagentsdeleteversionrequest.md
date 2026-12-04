# PlatformAgentsDeleteVersionRequest

## Example Usage

```typescript
import { PlatformAgentsDeleteVersionRequest } from "@gleanwork/api-client/models/operations";

let value: PlatformAgentsDeleteVersionRequest = {
  agent_id: "{agent_id}",
  version_id: "{version_id}",
};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   | Example                                                                       |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `agentId`                                                                     | *string*                                                                      | :heavy_check_mark:                                                            | ID of the agent.                                                              | {agent_id}                                                                    |
| `versionId`                                                                   | *string*                                                                      | :heavy_check_mark:                                                            | Opaque ID of the agent version to delete, as returned by List agent versions. | {version_id}                                                                  |