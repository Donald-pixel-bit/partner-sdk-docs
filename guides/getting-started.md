# Partner SDK Quickstart

## Base Environment URLS

- Sandbox: `https://example.com`
- Production: `https://example.com`

## Request Headers
Every SDK request requires `X-Partner-Id` and `Authorization: Bearer <token>`headers.


## Error Handling & Retries
See [Exponential Backoff & Retry Policy](./retry-backoff.md) for automatic retry status codes and timeout windows
