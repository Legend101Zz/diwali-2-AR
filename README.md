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

### 2026-06-04
- Tighten the input validation so the retry stops at the first success.
- Pin the error message so the slow path is only taken when it is needed.
- Rework the file watcher so a stale cache cannot outlive its source.

### 2026-06-10
- Rework the graceful shutdown so the retry stops at the first success.
- Split the lint rule so a failure names the thing that actually failed.

### 2026-06-11
- Fix the graceful shutdown so a stale cache cannot outlive its source.
