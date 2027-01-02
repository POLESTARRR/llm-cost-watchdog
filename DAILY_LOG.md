# Daily Log

## 2026-11-03
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-11-03
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-04
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-11-04
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-11-04
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-05
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-05
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-11-05
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-11-05
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-06
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-11-06
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-11-06
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-14
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-11-14
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-14
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-11-14
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-14
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-15
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-15
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-11-15
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-11-15
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-15
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-15
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-11-15
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-11-15
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-11-15
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-15
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-15
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-11-15
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-15
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-11-15
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-11-15
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-15
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-11-15
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-11-15
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-11-15
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-11-15
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-11-15
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-15
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-11-15
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-16
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-11-16
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-11-16
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-16
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-16
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-11-16
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-16
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-11-16
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-16
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-16
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-11-16
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-11-16
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-16
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-11-16
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-16
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-11-16
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-11-16
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-16
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-16
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-16
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-11-16
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-16
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-11-16
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-11-16
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-17
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-11-17
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-17
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-17
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-17
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-11-17
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-17
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-17
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-11-17
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-17
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-11-17
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-11-17
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-11-17
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-11-17
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-17
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-11-17
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-11-17
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-17
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-18
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-11-18
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-11-18
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-18
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-11-18
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-11-18
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-11-18
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-18
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-11-18
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-11-18
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-11-18
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-11-18
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-18
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-18
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-11-18
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-11-18
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-18
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-11-18
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-11-18
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-19
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-11-19
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-19
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-11-19
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-11-19
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-11-19
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-11-19
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-11-19
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-11-19
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-11-19
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-11-19
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-19
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-19
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-11-19
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-19
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-19
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-11-19
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-11-19
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-19
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-19
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-11-20
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-11-20
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-11-20
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-11-20
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-20
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-11-20
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-11-20
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-11-20
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-11-20
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-11-21
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-11-21
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-11-21
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-21
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-11-21
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-11-21
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-21
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-21
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-11-22
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-11-22
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-22
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-22
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-11-22
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-11-23
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-23
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-11-23
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-11-23
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-11-23
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-11-23
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-11-23
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-23
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-23
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-11-23
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-11-23
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-11-23
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-11-24
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-11-24
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-24
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-11-24
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-11-24
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-11-24
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-11-24
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-11-25
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-11-25
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-11-25
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-25
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-11-25
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-11-26
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-11-26
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-11-26
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-11-26
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-11-26
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-11-26
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-11-26
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-11-27
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-27
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-11-27
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-27
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-27
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-11-27
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-27
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-11-27
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-27
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-11-27
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-11-27
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-11-27
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-27
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-28
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-11-28
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-28
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-11-28
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-11-28
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-11-28
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-11-28
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-11-28
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-11-29
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-11-29
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-29
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-11-29
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-11-29
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-29
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-29
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-11-30
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-30
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-11-30
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-30
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-30
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-11-30
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-30
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-11-30
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-30
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-30
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-11-30
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-11-30
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-01
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-01
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-01
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-01
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-01
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-01
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-02
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-02
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-02
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-12-02
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-02
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-02
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-02
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-02
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-02
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-02
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-02
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-02
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-02
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-02
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-03
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-03
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-12-03
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-12-04
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-12-04
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-04
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-04
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-04
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-04
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-04
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-04
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-05
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-05
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-12-05
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-05
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-05
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-05
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-05
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-06
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-06
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-06
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-06
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-06
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-06
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-06
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-06
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-06
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-06
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-07
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-07
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-07
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-07
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-07
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-07
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-12-07
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-07
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-07
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-07
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-08
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-08
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-08
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-08
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-08
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-08
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-08
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-08
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-09
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-09
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-09
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-09
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-09
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-09
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-09
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-09
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-09
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-09
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-10
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-10
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-10
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-10
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-10
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-12-10
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-10
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-10
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-12-10
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-10
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-10
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-10
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-11
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-11
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-11
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-11
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-11
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-11
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-11
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-11
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-12
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-12
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-12
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-12-12
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-12
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-12
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-12-12
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-12
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-12
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-12
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-12
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-12
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-13
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-13
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-13
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-13
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-13
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-13
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-12-13
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-13
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-14
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-14
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-14
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-14
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-14
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-12-14
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-12-14
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-14
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-15
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-15
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-15
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-15
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-15
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-15
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-15
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-12-16
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-16
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-16
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-16
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-16
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-16
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-16
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-16
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-17
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-17
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-17
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-17
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-17
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-17
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-17
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-12-17
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-17
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-17
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-17
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-18
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-18
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-18
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-18
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-18
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-18
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-18
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-19
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-19
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-19
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-19
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-19
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-19
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-19
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-20
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-20
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-20
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-20
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-20
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-20
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-20
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-20
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-20
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-21
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-21
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-21
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-21
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-21
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-22
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-22
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-22
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-22
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-22
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-22
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-22
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-22
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-22
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-22
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-22
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-22
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-22
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-23
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-23
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-23
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-23
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-23
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-23
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-23
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-23
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-23
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-23
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-24
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-12-24
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-24
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-24
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-24
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-24
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-24
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-25
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-25
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-25
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-25
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-25
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-25
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-25
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-25
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-12-25
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-26
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-12-26
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-12-26
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-26
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-26
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-26
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-26
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-26
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-26
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-26
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-27
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-27
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-27
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-27
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-27
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-27
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-27
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-27
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-12-27
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-27
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-27
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-27
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-28
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-28
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-28
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-28
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-28
Added exception handling in `src/alerts.py` to prevent webhook dispatch failures from crashing the main background monitoring loop.

## 2026-12-28
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-12-28
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-12-28
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-28
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-29
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-29
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-29
The cache invalidation logic in `src/telemetry.py` now respects provider-specific TTL headers instead of using a hardcoded 300-second window.

## 2026-12-29
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2026-12-29
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-29
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-29
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-29
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-30
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-30
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-30
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-30
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-12-30
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-30
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2026-12-30
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2026-12-30
Updated the rate limiter in `src/middleware.py` to use a token bucket algorithm instead of fixed window counters for smoother throttling.

## 2026-12-30
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2026-12-30
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-30
The CLI command in `ccost_cli.py` now supports outputting cost summaries in CSV format for easier spreadsheet export.

## 2026-12-30
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-30
Added unit tests in `tests/test_tracker.py` covering rate-limit retry backoff behavior under simulated 429 responses.

## 2026-12-30
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2026-12-31
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-31
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2026-12-31
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-31
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-31
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2026-12-31
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2026-12-31
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2026-12-31
In `dashboard/app.py`, date range filtering uses timezone-naive ISO strings which can cause edge-case discrepancies for users behind UTC.

## 2026-12-31
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2027-01-01
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2027-01-01
Added retry logic with exponential backoff in `src/providers/openai.py` for transient 502/503 errors from the upstream API.

## 2027-01-01
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2027-01-01
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2027-01-01
In `src/models.py`, the CostEntry schema was extended to include a `region` field for multi-region cost breakdowns.

## 2027-01-01
In `src/aggregator.py`, sliding window calculations were updated to prevent memory accumulation during long-running daemon execution.

## 2027-01-01
The environment loader in `src/config.py` validates required API keys on startup rather than deferring failure to the first telemetry call.

## 2027-01-01
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2027-01-02
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2027-01-02
In `src/cost_tracker.py`, token counting for streaming responses uses an approximate heuristic when chunk usage metadata is omitted by the provider API.

## 2027-01-02
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2027-01-02
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2027-01-02
Refactored cost calculation logic in `src/pricing.py` to cache model pricing rates for 24 hours, reducing redundant lookups.

## 2027-01-02
The SQLite backend in `src/db.py` uses WAL mode to support concurrent writes during high-frequency telemetry logging without locking errors.

## 2027-01-02
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.

## 2027-01-02
Optimized SQL indexing on the `requests` table in `src/db.py` to speed up daily cost aggregation queries.

## 2027-01-02
The budget alert threshold in `src/alerts.py` now supports percentage-based triggers in addition to absolute dollar amounts.
