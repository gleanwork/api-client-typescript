# PlatformAgentVersion

A named, immutable snapshot of an agent.

## Example Usage

```typescript
import { PlatformAgentVersion } from "@gleanwork/api-client/models/components";

let value: PlatformAgentVersion = {
  version_id: "<id>",
  display_name: "Dawn29",
  created_at: new Date("2025-01-18T04:52:58.524Z"),
};
```

## Fields

| Field                                                                                                 | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `versionId`                                                                                           | *string*                                                                                              | :heavy_check_mark:                                                                                    | Opaque ID of the version, unique within the agent. It is not an ordinal; do not sort or compare IDs.<br/> |
| `displayName`                                                                                         | *string*                                                                                              | :heavy_check_mark:                                                                                    | Name given to the version when it was created.                                                        |
| `createdAt`                                                                                           | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)         | :heavy_check_mark:                                                                                    | Time the version was created.                                                                         |