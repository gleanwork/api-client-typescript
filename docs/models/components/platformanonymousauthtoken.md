# PlatformAnonymousAuthToken

A short-lived auth token for anonymous external search.

## Example Usage

```typescript
import { PlatformAnonymousAuthToken } from "@gleanwork/api-client/models/components";

let value: PlatformAnonymousAuthToken = {
  token: "<value>",
  expires_at: new Date("2026-09-09T23:27:51.150Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `token`                                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | The auth token. Treat it as a secret until it expires, and do not log it.<br/>                |
| `expiresAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When the auth token expires.                                                                  |