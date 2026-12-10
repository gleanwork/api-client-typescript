# PlatformAgentsCreateVersionRequest

## Example Usage

```typescript
import { PlatformAgentsCreateVersionRequest } from "@gleanwork/api-client/models/operations";

let value: PlatformAgentsCreateVersionRequest = {
  agent_id: "{agent_id}",
  platformAgentVersionCreateRequest: {
    display_name: "Leda.Hermiston23",
    agent: {
      name: "HR Policy Agent",
      instructions: "Answer employee questions about HR policies and benefits.",
    },
  },
};
```

## Fields

| Field                                                                                                        | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  | Example                                                                                                      |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `agentId`                                                                                                    | *string*                                                                                                     | :heavy_check_mark:                                                                                           | ID of the agent to save a version of.                                                                        | {agent_id}                                                                                                   |
| `platformAgentVersionCreateRequest`                                                                          | [components.PlatformAgentVersionCreateRequest](../../models/components/platformagentversioncreaterequest.md) | :heavy_check_mark:                                                                                           | N/A                                                                                                          |                                                                                                              |