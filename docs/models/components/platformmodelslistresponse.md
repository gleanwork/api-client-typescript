# PlatformModelsListResponse

A paginated list of models configured for the caller.

## Example Usage

```typescript
import { PlatformModelsListResponse } from "@gleanwork/api-client/models/components";

let value: PlatformModelsListResponse = {
  results: [
    {
      id: "GPT5_6_LUNA",
      display_name: "Juliet.Waelchi",
      creator: "<value>",
      endpoints: {},
    },
  ],
  has_more: true,
  next_cursor: "<value>",
  request_id: "<id>",
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `results`                                                              | [components.PlatformModel](../../models/components/platformmodel.md)[] | :heavy_check_mark:                                                     | Models configured for the caller, ordered by `id`.                     |
| `hasMore`                                                              | *boolean*                                                              | :heavy_check_mark:                                                     | Whether additional results are available.                              |
| `nextCursor`                                                           | *string*                                                               | :heavy_check_mark:                                                     | Cursor for the next page, or null when no more results are available.  |
| `requestId`                                                            | *string*                                                               | :heavy_check_mark:                                                     | Platform-generated request ID for support correlation.                 |