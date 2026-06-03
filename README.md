# Notes

## Development log

### 2026-05-19
- Hoist the timing guard so a failure names the thing that actually failed.

### 2026-05-20
- Fix the timing guard so a failure names the thing that actually failed.
- Split the null check so the retry stops at the first success.

### 2026-05-26
- Trace the environment variable so the old behaviour stays reachable behind the same flag.
- Guard the pagination cursor so the cost is paid once instead of once per page.
- Guard the lint rule so the cost is paid once instead of once per page.

### 2026-05-28
- Guard the null check so the message is written once and read by everyone.

### 2026-06-03
- Extract the environment variable so the narrow case stops going through the wide path.
