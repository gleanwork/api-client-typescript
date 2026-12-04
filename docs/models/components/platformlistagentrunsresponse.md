# PlatformListAgentRunsResponse

One page of the authenticated user's runs of an agent.

## Example Usage

```typescript
import { PlatformListAgentRunsResponse } from "@gleanwork/api-client/models/components";

let value: PlatformListAgentRunsResponse = {
  results: [],
  has_more: true,
  request_id: "<id>",
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `results`                                                                                  | [components.PlatformAgentRunSummary](../../models/components/platformagentrunsummary.md)[] | :heavy_check_mark:                                                                         | The runs on this page, newest first, ordered by created_at and then by run_id.             |
| `hasMore`                                                                                  | *boolean*                                                                                  | :heavy_check_mark:                                                                         | Whether more runs are available after this page.                                           |
| `nextCursor`                                                                               | *string*                                                                                   | :heavy_minus_sign:                                                                         | Opaque cursor for the next page; null or absent when has_more is false.                    |
| `requestId`                                                                                | *string*                                                                                   | :heavy_check_mark:                                                                         | Request identifier for correlating this response.                                          |