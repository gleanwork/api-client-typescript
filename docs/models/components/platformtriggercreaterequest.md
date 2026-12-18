# PlatformTriggerCreateRequest

## Example Usage

```typescript
import { PlatformTriggerCreateRequest } from "@gleanwork/api-client/models/components";

let value: PlatformTriggerCreateRequest = {
  preset_id: "github.pull_request.review_requested",
  inputs: {
    "repository": "{repository}",
  },
  delivery: {
    webhook_url: "https://example.com/webhook",
  },
};
```

## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              | Example                                                                                  |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `presetId`                                                                               | *string*                                                                                 | :heavy_check_mark:                                                                       | ID of the preset to instantiate.                                                         | github.pull_request.review_requested                                                     |
| `description`                                                                            | *string*                                                                                 | :heavy_minus_sign:                                                                       | Optional note describing this trigger.                                                   | Reviews I am tagged on, sent to my team's review channel                                 |
| `inputs`                                                                                 | Record<string, *any*>                                                                    | :heavy_minus_sign:                                                                       | Values for the preset's inputs.                                                          | {<br/>"repository": "acme/payments-api"<br/>}                                            |
| `delivery`                                                                               | [components.PlatformTriggerDelivery](../../models/components/platformtriggerdelivery.md) | :heavy_check_mark:                                                                       | N/A                                                                                      |                                                                                          |