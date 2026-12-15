## [Unreleased]

### Fixed

- `jaeger_search_traces` forwarded the `tags` argument to Jaeger verbatim after only checking
  that it parses as JSON, so a double-encoded JSON string (a string literal wrapping the tags
  object, as some MCP client layers produce when re-parsing string arguments) passed validation
  and failed in Jaeger with a cryptic `cannot unmarshal string into map` 400. The filter is now
  normalized to the canonical object text, non-object JSON is rejected with a clear error, and
  the object form (`dict[str, str]`, like the QA tools already take) is accepted directly.

## [0.6.6] — 2026-10-29

### Fixed

- `jaeger_compare_windows`, `jaeger_detect_anomalies`, `jaeger_regression_diff` sent window `start`/`end` to
  `/api/traces` in milliseconds (the API expects microseconds), so windows resolved to 1970 and returned no
  traces. Verified against live Jaeger.
- `jaeger_critical_path` summed nested span durations, reporting a critical path above 100% of the trace;
  it now accumulates self time.
- Service names are URL-encoded in `/api/services/{service}/operations`.
- Malformed or negative `JAEGER_TIMEOUT` / `JAEGER_RETRY_ATTEMPTS` / `JAEGER_CACHE_TTL` / `JAEGER_CONCURRENCY_LIMIT`
  now raise a clear `ConfigError` instead of a bare `ValueError`.

### Added

- Jaeger v2.22+ support: automatic fallback to `/api/v3/*` when the v1 services/operations/search endpoints 404.
- Python 3.13 in the CI matrix and classifiers; CI actions bumped to Node 24 versions; GitHub Release is
  created with `gh` instead of the archived `actions/create-release`.
- Auto-release stamps notes staged under `## [Unreleased]` with the new version.

### Changed

- Test fixtures use neutral example service names.

## [0.6.5] — 2026-10-29

### Added

- Automated version bump

## [0.6.4] — 2026-10-29

### Added

- Automated version bump

### Notes

- 0.6.4 reached PyPI via a manual tag re-push. From the next release on,
  `auto-release.yml` dispatches `publish.yml` itself after tagging, so no manual
  step is needed (the dispatch is the thing verified by the next release).

## [0.6.3] — 2026-08-12

### Added

- Automated version bump

### Notes

- 0.6.2 and 0.6.3 were tagged and released on GitHub but never reached PyPI:
  tags pushed by auto-release with `GITHUB_TOKEN` do not trigger `publish.yml`.
  PyPI went 0.6.1 -> next release, which includes everything in 0.6.2 and 0.6.3.

## [0.6.2] — 2026-08-07

### Added

- Automated version bump

## [0.6.1] — 2026-08-07

### Fixed

- Constrain `mcp` to `>=1.2,<2`. `mcp` 2.0 dropped `mcp.server.fastmcp`, which this
  package imports in `_mcp.py`, `output.py` and (indirectly) everything downstream.
  A clean `pip install jaeger-mcp` resolved `mcp==2.0.0` and the package failed at
  import: `ModuleNotFoundError: No module named 'mcp.server.fastmcp'` — both the
  `jaeger-mcp` console script and test collection died, so from an MCP client this
  looked like an opaque transport error. `uv.lock` pinned 1.27.2 and hid this locally.

## [0.6.0] — 2026-08-07

### Added

- `jaeger_find_test_traces` — traces by an arbitrary tag query (Allure/pytest/custom),
  across all services when none is given. Plus `JaegerClient.find_test_traces()`.
- `jaeger_regression_diff` — per-operation regressed/recovered/appeared/removed
  classification between two time windows, sorted by a 0-100 severity score.
  Plus `JaegerClient.regression_diff()`.
- `jaeger_test_profile` — wall-time profile of a test run's operations.
  Plus `JaegerClient.test_profile()`.
- `aggregate_span_statistics()` now also returns `total_duration_us` and
  `mean_duration_us` (additive — existing keys unchanged).
- Public TypedDicts: `TestTraceMatch`, `FindTestTracesOutput`, `RegressionOp`,
  `RegressionDiffOutput`, `ProfileOp`, `TestProfileOutput`.

Tool count: 12 → 15.

### Fixed

- `JaegerHTTPClient` no longer reuses a cached `httpx.AsyncClient` across event
  loops. The sync `get()` wrapper runs each call under its own `asyncio.run()`,
  which closes that loop on return; the pooled connections are loop-bound, so
  the next call raised `RuntimeError: Event loop is closed`. Seen in production
  as every other candidate service failing a trace search — which made
  "no traces for this order" impossible to state honestly.

### Removed

- `src/jaeger_mcp/tools.py.bak` — a stale copy of `tools.py` that was shipped in
  the sdist. `*.bak` is now excluded from packaging.

## [0.5.3] — 2026-07-07

### Added

- Automated version bump

## [0.5.2] — 2026-07-07

### Added

- Automated version bump

## [0.5.1] — 2026-07-01

### Added

- Automated version bump

# Changelog

All notable changes to `jaeger-mcp` will be documented in this file.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
versioning: [SemVer](https://semver.org/).

## [0.5.0] — 2026-06-19

### Added

- **Predictive Analytics capabilities** — proactive insights through predictive modeling of trace data patterns
  - **`jaeger_predict_degradation` tool** — forecast likely performance issues 2-24 hours in advance
  - **`jaeger_forecast_capacity` tool** — predict throughput demands and resource requirements for 7-30 days
  - **`JaegerClient.predict_degradation()`** — facade method for in-process performance degradation prediction
  - **`JaegerClient.forecast_capacity()`** — facade method for in-process capacity forecasting
- **Predictive modeling engine** — core algorithms for performance forecasting and capacity planning

## [0.4.0] — 2026-06-18

### Added

- **Async transport layer** (#11) — `httpx`-based async transport with backward-compatible sync facade
  - Concurrent trace fetching for 3x+ speedup on multi-trace operations
  - Streaming support for large traces (500+ spans) to prevent memory pressure
  - `JaegerHTTPClient.aget()` and `aget_many()` for direct async use
- **`jaeger_critical_path` tool** (#12) — identify longest-duration span chain and performance bottlenecks
  - Critical path spans with operation, service, duration, and percentage-of-total
  - Bottleneck ranking by self-time (exclusive duration)
  - Structured output: `CriticalPathOutput` with `critical_path` spans and `bottlenecks` list
- **`jaeger_compare_windows` tool** (#13) — compare aggregate trace behavior between time periods
  - Per-operation diff summary showing added, removed, faster, slower operations
  - Deviation scoring with numeric scores per operation and overall
  - Configurable trace limit per window (default 100, max 1000)
- **`jaeger_detect_anomalies` tool** (#14) — statistical latency/error-rate spike detection
  - Historical baseline from configurable time window (default: last 1 hour)
  - Latency spike detection flagging operations with p95/p99 significantly above baseline
  - Error rate anomaly detection flagging operations with error rates significantly above baseline
  - Configurable sensitivity thresholds (sigma multiplier)
- **`JaegerClient.critical_path()`** — facade method for in-process critical path analysis
- **`JaegerClient.compare_windows()`** — facade method for in-process window comparison
- **`JaegerClient.detect_anomalies()`** — facade method for in-process anomaly detection
- **OpenAPI specification** — `openapi.yaml` documenting the Jaeger Query Service API endpoints
- **MCP Tools API documentation** — `docs/mcp-tools-openapi.yaml` documenting the MCP tools as conceptual HTTP endpoints

## [0.3.0] — 2026-06-16

### Added

- **`jaeger_compare_traces` tool** — structural diff between two traces
  - Matches spans by `(operationName, serviceName, parentOperation)` tuple — not span ID
  - Reports added spans, removed spans, and changed spans with duration deltas and tag differences
  - Structured output: `CompareTracesOutput` with `added_spans`, `removed_spans`, `changed_spans`, `unchanged_count`
- **`jaeger_span_statistics` tool** — per-operation latency percentiles and error rates
  - Aggregates across N traces for a service (configurable limit, default 20, max 100)
  - Per-operation stats: count, p50/p95/p99 duration (μs), error count, error rate
  - Structured output: `SpanStatisticsOutput` with per-operation `OperationStats` list
- **`JaegerClient.compare_traces()`** — facade method for in-process trace comparison
- **`JaegerClient.span_statistics()`** — facade method for in-process span stats aggregation
- New domain types: `TraceComparison`, `SpanIdentity`, `SpanChange`, `SpanStatisticsResult`, `OperationStatResult`

## [0.2.0] — 2026-06-06

### Added

- **Library facade** — `from jaeger_mcp import JaegerClient` for in-process use without MCP server
  - `JaegerClient.from_env()` constructs from `JAEGER_URL` environment variable
  - Typed domain objects: `Span`, `Trace`, `TraceSummary`, `ServiceDep`
  - Evidence-required fields: `start_utc` (UTC datetime), `error` (bool), `service_name`, `tags`
- **HTTP retry with exponential backoff** — retries on 429/500/502/503/504 with 1s/2s/4s delays
  - Configurable via `JAEGER_RETRY_ATTEMPTS` env var (default 3, set 0 to disable)
- **TTL cache for discovery endpoints** — `list_services` and `list_operations` cached in-memory
  - Configurable via `JAEGER_CACHE_TTL` env var (default 120s, set 0 to disable)
- **Configurable HTTP timeout** — via `JAEGER_TIMEOUT` env var (default 30s)
- **Structured request logging** — every HTTP request logs method, URL, status code, latency (ms)
- **SSL warning** — `WARNING` log emitted when `JAEGER_SSL_VERIFY=false`
- **trace_id hex validation** — rejects non-hex characters before making HTTP call

### Changed

- Internal HTTP client renamed from `JaegerClient` to `JaegerHTTPClient`
  - Public `JaegerClient` name now belongs to the library facade
- Data-shaping helpers extracted from `tools.py` into new `shaping.py` module
  - `tools.py` reduced from 723 to 601 lines

### Security

- Dockerfile now runs as non-root user `mcp` (was root)

### CI

- Coverage threshold enforced: `--cov-fail-under=90` (current: 95.77%)

## [0.1.0] — 2026-04-18

### Added

- `jaeger_list_services` — list all services Jaeger has observed
- `jaeger_list_operations` — list operation names for a given service
- `jaeger_search_traces` — search traces with service, operation, tags, time range, duration filters
- `jaeger_get_trace` — retrieve full trace detail with span tree, service breakdown, execution tree
- `jaeger_get_dependencies` — fetch service-to-service call graph edges
- HTTP Basic auth and Bearer token auth support (Bearer takes precedence)
- SSL verification toggle via `JAEGER_SSL_VERIFY`
- Thread-safe lazy client cache (double-checked locking)
- Structured output (`outputSchema`) for all 5 tools via FastMCP `structured_output=True`
- Markdown rendering with truncation hints for large result sets
- Actionable error messages for 401/403/404/400/429/5xx/ConnectionError/Timeout
