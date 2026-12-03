# PlatformAgentsSearchRequest

## Example Usage

```typescript
import { PlatformAgentsSearchRequest } from "@gleanwork/api-client/models/components";

let value: PlatformAgentsSearchRequest = {
  name: "HR Policy Agent",
};
```

## Fields

| Field                                                                                                    | Type                                                                                                     | Required                                                                                                 | Description                                                                                              | Example                                                                                                  |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `name`                                                                                                   | *string*                                                                                                 | :heavy_minus_sign:                                                                                       | Case-insensitive substring to match against agent names. If omitted or empty, no name filter is applied. | HR Policy Agent                                                                                          |
| `pageSize`                                                                                               | *number*                                                                                                 | :heavy_minus_sign:                                                                                       | Maximum number of agents to return. Defaults to 100. Maximum is 100.                                     |                                                                                                          |
| `cursor`                                                                                                 | *string*                                                                                                 | :heavy_minus_sign:                                                                                       | Opaque pagination cursor from a previous response. Send the same name that the previous request used.<br/> |                                                                                                          |