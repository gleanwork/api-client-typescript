# TeamEmail

## Example Usage

```typescript
import { TeamEmail } from "@gleanwork/api-client/models/components";

let value: TeamEmail = {};
```

## Fields

| Field                                                                                                     | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `email`                                                                                                   | *string*                                                                                                  | :heavy_minus_sign:                                                                                        | An email address                                                                                          |
| `type`                                                                                                    | [components.TeamEmailType](../../models/components/teamemailtype.md)                                      | :heavy_minus_sign:                                                                                        | N/A                                                                                                       |
| `isUserGenerated`                                                                                         | *boolean*                                                                                                 | :heavy_minus_sign:                                                                                        | true iff the email was manually added by a user from within Glean (aka not from the original data source) |