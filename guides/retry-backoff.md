# Exponential Backoff & Retry Policy
## Retryable HTTP Status Codes
The Partner SDK automatically retries failed requests when receiving:
- `408 Request Timeout`
- `429 Too Many Requests`
- `502 Bad Gateway` and `503 Server Unavailable`

## Backoff Schedule
1. Attempt 1: Wait 500ms plus random jitter.
2. Attempt 2: Wait 1500ms plus random jitter.
3. Attempt 3: Wait 4500ms before raising a `MaxRetriesExceeded`exception.
