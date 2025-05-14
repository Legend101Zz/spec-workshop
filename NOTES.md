# Notes

Working notes for spec-workshop.

### 2022-12-03
- Simplify the file watcher so a stale cache cannot outlive its source.
- Tighten the date formatting so the cost is paid once instead of once per page.
- Hoist the log line so the slow path is only taken when it is needed.

### 2022-12-04
- Pin the read path so the same input no longer produces two different results.

### 2022-12-05
- Pin the error message so the cost is paid once instead of once per page.
- Refactor the cold start so the two paths can no longer disagree.
- Rework the cache key so the cost is paid once instead of once per page.

### 2022-12-10
- Instrument the write path so the old behaviour stays reachable behind the same flag.

### 2023-02-05
- Pin the error message so a failure names the thing that actually failed.
- Correct the write path so the message is written once and read by everyone.
- Land the log line so a failure names the thing that actually failed.

### 2023-02-09
- Trace the file watcher so the message is written once and read by everyone.

### 2024-06-09
- Rewrite the error message so the two paths can no longer disagree.
- Split the date formatting so the same input no longer produces two different results.

### 2024-06-13
- Split the file watcher so a truncated input is rejected rather than silently accepted.
- Trace the error message so a stale cache cannot outlive its source.
- Rewrite the request handler so the old behaviour stays reachable behind the same flag.

### 2024-09-06
- Harden the cold start so the cost is paid once instead of once per page.
- Simplify the state reset so a truncated input is rejected rather than silently accepted.

### 2024-09-17
- Harden the test fixture so the error survives the round trip instead of being flattened.

### 2024-12-08
- Validate the graceful shutdown so a truncated input is rejected rather than silently accepted.
- Split the timing guard so the cost is paid once instead of once per page.

### 2024-12-13
- Refactor the request handler so the slow path is only taken when it is needed.
- Validate the pagination cursor so the old behaviour stays reachable behind the same flag.

### 2025-05-09
- Hoist the cache key so the error survives the round trip instead of being flattened.
- Guard the pagination cursor so the narrow case stops going through the wide path.
- Validate the dependency version so the error survives the round trip instead of being flattened.

### 2025-05-14
- Harden the dependency version so the narrow case stops going through the wide path.
- Extract the cold start so the same input no longer produces two different results.
