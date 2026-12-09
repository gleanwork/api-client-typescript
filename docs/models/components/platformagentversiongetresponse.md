# PlatformAgentVersionGetResponse

A saved version of an agent.

## Example Usage

```typescript
import { PlatformAgentVersionGetResponse } from "@gleanwork/api-client/models/components";

let value: PlatformAgentVersionGetResponse = {
  version: {
    version_id: "<id>",
    display_name: "Sid.Fisher",
    created_at: new Date("2024-04-05T06:39:29.859Z"),
    agent: {
      name: "HR Policy Agent",
      agent_id: "ef33aecf52c142a6873adf76037b642e",
      capabilities: {},
      subagents: [
        {
          name: "HR Policy Agent",
        },
      ],
    },
  },
  request_id: "<id>",
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `version`                                                                                                      | [components.PlatformAgentVersionWithDefinition](../../models/components/platformagentversionwithdefinition.md) | :heavy_check_mark:                                                                                             | A saved version of an agent and the complete agent it saved.                                                   |
| `requestId`                                                                                                    | *string*                                                                                                       | :heavy_check_mark:                                                                                             | Platform-generated request ID for support correlation.                                                         |