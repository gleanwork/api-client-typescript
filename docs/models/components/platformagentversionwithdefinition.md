# PlatformAgentVersionWithDefinition

A saved version of an agent and the complete agent it saved.

## Example Usage

```typescript
import { PlatformAgentVersionWithDefinition } from "@gleanwork/api-client/models/components";

let value: PlatformAgentVersionWithDefinition = {
  version_id: "<id>",
  display_name: "Jarod_Koepp12",
  created_at: new Date("2024-12-10T21:55:35.266Z"),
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
};
```

## Fields

| Field                                                                                                 | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `versionId`                                                                                           | *string*                                                                                              | :heavy_check_mark:                                                                                    | Opaque ID of the version, unique within the agent. It is not an ordinal; do not sort or compare IDs.<br/> |
| `displayName`                                                                                         | *string*                                                                                              | :heavy_check_mark:                                                                                    | Name given to the version when it was created.                                                        |
| `createdAt`                                                                                           | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)         | :heavy_check_mark:                                                                                    | Time the version was created.                                                                         |
| `agent`                                                                                               | [components.PlatformAgent](../../models/components/platformagent.md)                                  | :heavy_check_mark:                                                                                    | An agent available to the authenticated user.                                                         |