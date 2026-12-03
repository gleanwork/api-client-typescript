# PlatformAgentVersionCreateRequest

Complete agent to save and the name of the version.

## Example Usage

```typescript
import { PlatformAgentVersionCreateRequest } from "@gleanwork/api-client/models/components";

let value: PlatformAgentVersionCreateRequest = {
  display_name: "Sidney_Keebler",
  agent: {
    name: "HR Policy Agent",
    instructions: "Answer employee questions about HR policies and benefits.",
  },
};
```

## Fields

| Field                                                                                                      | Type                                                                                                       | Required                                                                                                   | Description                                                                                                | Example                                                                                                    |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `displayName`                                                                                              | *string*                                                                                                   | :heavy_check_mark:                                                                                         | Name of the version. Leading and trailing whitespace is removed.                                           |                                                                                                            |
| `agent`                                                                                                    | [components.PlatformAgentCreateRequest](../../models/components/platformagentcreaterequest.md)             | :heavy_check_mark:                                                                                         | Complete agent definition.                                                                                 | {<br/>"name": "HR Policy Agent",<br/>"instructions": "Answer employee questions about HR policies and benefits."<br/>} |