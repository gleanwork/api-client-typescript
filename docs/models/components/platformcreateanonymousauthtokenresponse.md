# PlatformCreateAnonymousAuthTokenResponse

The anonymous auth token that was created.

## Example Usage

```typescript
import { PlatformCreateAnonymousAuthTokenResponse } from "@gleanwork/api-client/models/components";

let value: PlatformCreateAnonymousAuthTokenResponse = {
  anonymous_auth_token: {
    token: "<value>",
    expires_at: new Date("2024-07-27T17:13:27.567Z"),
  },
  request_id: "<id>",
};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `anonymousAuthToken`                                                                           | [components.PlatformAnonymousAuthToken](../../models/components/platformanonymousauthtoken.md) | :heavy_check_mark:                                                                             | A short-lived auth token for anonymous external search.                                        |
| `requestId`                                                                                    | *string*                                                                                       | :heavy_check_mark:                                                                             | Platform-generated request ID for support correlation.                                         |