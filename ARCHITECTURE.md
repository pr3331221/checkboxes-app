# Architecture

## Overview
One Thousand Checkboxes is a shared, interactive checkbox grid where every user sees and affects the same global state. It is a scaled-down learning project inspired by the viral One Million Checkboxes, focused on real-time systems design, collaborative state management, and practical product iteration.

Current status: Static UI grid with interactive toggle behavior (Sections 1–2), storage layer (Section 3), API layer with rate limiting and input validation (Section 4), integration & sync with polling and observability hooks (Section 5), and OpenTelemetry instrumentation (Cross-Cutting: Observability) are implemented.

## System Components
- **Frontend**: Browser-based UI rendering 1000 checkboxes in a responsive CSS Grid.
  - `public/index.html` — HTML entry point; loads grid module via `<script type="module">` with `pollIntervalMs: 3000` for cross-window state sync.
  - `src/ui/grid.js` — `renderGrid(container, options?)`: fetches state, validates bitmap, renders accessible checkbox grid with loading/error states. Attaches toggle handlers with optimistic local update, per-checkbox pending tracking, bounded retry with backoff on conflict (409/412), ARIA live region for status announcements, and explicit Enter key support (native checkboxes only respond to Space). Supports optional `options.pollIntervalMs` for periodic server polling (convergence / self-heal) and `options.onMultiRetry(id, retryCount)` observability callback when a toggle exceeds one retry. Returns `{ stop() }` to clean up polling.
  - `src/ui/api.js` — `fetchCheckboxState()`: calls `GET /api/checkboxes`, returns `{ bitmap, etag }`. `toggleCheckbox(id, etag)`: calls `PUT /api/checkboxes/:id` with `If-Match` header, returns result with conflict/retry metadata.
  - `src/ui/bitmap.js` — `decodeBitmap(base64, expectedCount)`: decodes packed bitmap into boolean array, throws on size mismatch.
- **API Layer**: Express (v5) HTTP server (`src/server.js`). Exports `createApp(tableClient, options)` factory for testability. Parses JSON bodies (`express.json()`), applies per-client rate limiting via `express-rate-limit` (default: 100 req/15s per IP, configurable via `options.rateLimitMax` / `options.rateLimitWindowMs`), serves static files, and exposes API routes. `start()` initializes storage and calls `createApp()`, only runs when `server.js` is the main entry point.
  - `GET /api/checkboxes` — reads bitmap + ETag from Azure Table Storage via `getCheckboxState`. Returns `{ bitmap, etag }`. Sanitized `500` on internal errors.
  - `PUT /api/checkboxes/:id` — validates ID (0–999 integer, returns `400` for out-of-range, non-numeric, or float values), toggles via `toggleCheckboxBit`, returns `{ bitmap, etag }`. On conflict/retry exhaustion returns `409` with `{ bitmap, etag, retryable: true }`. Sanitized `500` on internal errors (no credential/stack trace leakage).
  - Rate limiting: requests exceeding threshold return `429` with `{ error, retryable: true }`.
- **Data Layer**: Azure Table Storage via `@azure/data-tables` SDK (`src/storage.js`).
  - `serializeBitmap(states)` / `deserializeBitmap(base64)`: pack/unpack 1000-bit boolean array ↔ 125-byte base64 string (LSB-first bit ordering). Rejects empty or corrupted payloads with explicit errors.
  - `createStorageClient()`: creates `TableClient` from `AZURE_STORAGE_CONNECTION_STRING` env var — works with Azurite (`UseDevelopmentStorage=true`) and real Azure without code changes.
  - `getCheckboxState(client)` / `putCheckboxState(client, bitmap, etag)`: low-level read/conditional-write against entity `PartitionKey="board"`, `RowKey="state"` in table `checkboxes`.
  - `toggleCheckboxBit(client, id)`: high-level read→toggle→write with bounded retry (max 5 attempts, exponential backoff + jitter) on ETag conflict (412).
  - `ensureTableAndSeedEntity(client)`: creates the table if missing and upserts a seed entity with an all-unchecked bitmap (safe for repeated calls).
  - Constants: `BITMAP_BITS` (1000), `BYTE_LENGTH` (125).
- **Observability**: OpenTelemetry SDK with auto-instrumentation and OTLP HTTP trace/metric exporters (`src/telemetry.js`).
  - `initTelemetry(options?)`: initializes `NodeSDK` with OTLP trace + metric exporters and auto-instrumentation. Idempotent (no-op on subsequent calls). Degrades gracefully when the OTLP endpoint is unreachable — surfaces export failures via `DiagConsoleLogger` at WARN level, never crashes.
  - `tracer` / `meter`: global singleton tracer and meter (proxy-based, safe to import before SDK init).
  - `resetTelemetry()`: resets SDK singleton (testing only).
  - Custom spans: `GET /api/checkboxes`, `PUT /api/checkboxes/:id`, `table.read`, `table.conditional_write`, `conflict.retry_cycle`.
  - Custom metrics: `api_latency_ms` (histogram by endpoint), `storage_latency_ms` (histogram by operation), `etag_conflict_rate` (counter), `consecutive_conflict_retries` (counter), `multi_retry_user_rate` (counter).
  - Concurrency attributes on spans: `checkbox.id`, `storage.etag.previous`, `storage.etag.current`, `conflict.detected`, `retry.count`, `retry.backoff_ms`.
- **Testing**: Vitest test runner (jsdom environment) with `@testing-library/dom` and `@testing-library/jest-dom` for DOM assertions, and Azurite dev dependency for local storage emulation.
  - `tests/grid.test.js` — Section 1 (Static UI) tests: rendering, accessibility, responsive layout, loading state.
  - `tests/interactive.test.js` — Section 2 (Interactive UI) tests: toggle behavior, pending states, conflict reconciliation, ARIA live region.
  - `tests/storage.test.js` — Section 3 (Storage Layer) tests: bitmap serialization round-trip, conditional write success/failure, conflict retry with backoff, Azurite config, empty/corrupted payload rejection.
  - `tests/api.test.js` — Section 4 (API Layer) tests: GET/PUT schema with ETag, boundary ID validation, non-numeric ID rejection, concurrent write conflict (409), rate limiting (429), sanitized 500 errors, retryable status indication.
  - `tests/integration.test.js` — Section 5 (Integration & Sync) tests: concurrent toggle convergence (server-side), conflict resolution within poll interval, polling-based state convergence, usability during conflict spikes, exhausted-retry feedback + self-heal, startup load gate, multi-retry observability tracking.
  - `tests/observability.test.js` — Cross-Cutting: Observability tests: all five span types produced, conflict/retry visible without debug logs, multi-retry and ETag conflict rate metrics, six concurrency attributes on spans, API and storage latency histograms, graceful degradation when exporter is unavailable.
  - `tests/setup.js` — Test setup; imports `@testing-library/jest-dom/vitest` matchers.
- **Copilot Prompts**: Reusable agent prompts in `.github/prompts/` for AI-assisted workflows.
  - `fromspec.prompt.md` — Implement a specification section with TDD (test-first, then implement, then verify).
  - `proveit.prompt.md` — End-to-end verification: run tests, exercise the app via Playwright, check telemetry, produce an evidence report.
  - `syncdocs.prompt.md` — Compare `ARCHITECTURE.md` against actual code and reconcile.
  - `shipit.prompt.md` — Analyze changes, generate commit message, commit and push.
  - `.github/copilot-instructions.md` — Project-level Copilot instructions (code style, TDD, Azure, observability, documentation rules).

```mermaid
flowchart LR
    Browser -->|HTTP| Express[Express API]
    Express -->|@azure/data-tables| ATS[Azure Table Storage]
    Express -->|OTLP HTTP| Collector[OTel Collector]
    Collector -->|file exporter| Tel[.telemetry/ JSONL]
    ATS -.->|local dev| Azurite
    Playwright[Playwright MCP] -.->|verify| Browser
    Playwright -.->|read| Tel
```

## Data Flow
The application stores checkbox state as a packed bitmap in Azure Table Storage.

- The bitmap is stored in one entity (or sharded entities if needed later), where each checkbox uses 1 bit.
- A client reads the current bitmap + entity ETag.
- The client computes the new bitmap by toggling the target bit.
- The API sends a conditional update (`UpdateEntity` / merge-or-replace) with `If-Match` using the ETag from the read.
- If the ETag still matches, update succeeds and a new ETag is issued.
- If the ETag is stale, Azure returns precondition failure (`412`), the API re-reads latest state, reapplies user intent, and retries with bounded exponential backoff.

Concurrency model: optimistic concurrency with ETags to prevent lost updates. Eventual consistency at UI level is acceptable; clients can poll for latest bitmap or refresh after write conflicts.

```mermaid
flowchart TD
    A[Client toggles checkbox] --> B[API reads bitmap entity + ETag]
    B --> C[API toggles bit in packed bitmap]
    C --> D[Conditional write with If-Match ETag]
    D -->|200 OK| E[Return success + new ETag]
    D -->|412 Precondition Failed| F[Re-read latest entity]
    F --> G[Reapply toggle intent]
    G --> D
```

## Technology Stack
| Layer | Technology | Package |
|-------|-----------|--------|
| Runtime | Node.js LTS (ES modules) | — |
| API framework | Express v5 | `express` |
| Storage SDK | Azure Data Tables | `@azure/data-tables` |
| Auth SDK | Azure Identity | `@azure/identity` |
| Observability | OpenTelemetry | `@opentelemetry/api`, `@opentelemetry/sdk-node`, `@opentelemetry/auto-instrumentations-node`, `@opentelemetry/exporter-trace-otlp-http` |
| Rate limiting | express-rate-limit | `express-rate-limit` |
| Testing | Vitest | `vitest` (dev) |
| Testing (DOM) | jsdom + Testing Library | `jsdom`, `@testing-library/dom`, `@testing-library/jest-dom` (dev) |
| Testing (HTTP) | Supertest | `supertest` (dev) |
| Local emulator | Azurite | `azurite` (dev) |

- Data shape: packed bitmap (1 checkbox = 1 bit) stored in binary payload inside a Table Storage entity.
- Concurrency: optimistic concurrency via entity ETag (`If-Match`) on every write.

Why this storage choice:
- Fits small shared state efficiently (1000 checkboxes = 125 bytes raw bitmap).
- Native optimistic concurrency controls are simple and explicit.
- Works with local emulator workflow using Azurite.
- Lower operational complexity than introducing Cosmos DB for current scale goals.

## Local Development Setup
Use Azurite for local Azure Storage emulation.

Prerequisites:
- Node.js LTS
- Project dependencies installed (`npm install` — Azurite is included as a dev dependency)
- Podman (for OpenTelemetry Collector container — optional but recommended)

Run locally:
1. Install dependencies: `npm install`
2. Start Azurite (required — the server will exit if storage is unavailable):
   - `npx azurite --location .azurite --silent --debug .azurite/debug.log`
3. Set the connection string:
   - PowerShell: `$env:AZURE_STORAGE_CONNECTION_STRING = "UseDevelopmentStorage=true"`
   - Bash: `export AZURE_STORAGE_CONNECTION_STRING="UseDevelopmentStorage=true"`
4. Start the OTel Collector (optional): `npm run otel`
5. Start the dev server: `npm start` (runs on `http://localhost:3000`)

Run tests:
- `npm test` — runs Vitest in single-run mode.
- `npm run test:watch` — runs Vitest in watch mode.

Notes:
- Azurite is for development/testing only (no performance guarantees).
- Azurite Table support is currently in preview; validate behavior against real Azure Table Storage before production release.

## Service Limits
Azure Table Storage limits to respect in design and load testing:

- Maximum entity size: `1 MiB`.
- Maximum properties per entity: `255` (including `PartitionKey`, `RowKey`, `Timestamp`).
- Entity Group Transaction (batch) limits: up to `100` entities and `< 4 MiB` payload, same partition key only.
- Target request rate per storage account: up to `20,000` entities/sec (assuming 1 KiB entities).
- Target throughput per single partition: up to `2,000` entities/sec (assuming 1 KiB entities).

Operational guardrails:
- Monitor `412 Precondition Failed` conflict rate and retry depth.
- Keep retry with jittered exponential backoff to avoid hot-partition amplification.
- If conflict rates rise, consider partitioning/sharding bitmap into multiple entities to reduce write contention.

## Observability
Instrumentation uses OpenTelemetry with auto-instrumentation for Express and HTTP.

- Traces are exported via OTLP HTTP (`@opentelemetry/exporter-trace-otlp-http`).
- Metrics are exported via OTLP HTTP (`@opentelemetry/exporter-metrics-otlp-http`).
- Key spans: `GET /api/checkboxes`, `PUT /api/checkboxes/:id`, `table.read`, `table.conditional_write`, `conflict.retry_cycle`.
- Key metrics: `etag_conflict_rate` (counter), `consecutive_conflict_retries` (counter), `multi_retry_user_rate` (counter), `api_latency_ms` (histogram by endpoint), `storage_latency_ms` (histogram by operation).
- Concurrency attributes on spans: `checkbox.id`, `storage.etag.previous`, `storage.etag.current`, `conflict.detected`, `retry.count`, `retry.backoff_ms`.
- Graceful degradation: `DiagConsoleLogger` at WARN level surfaces export failures; application continues operating normally.

Status: implemented in `src/telemetry.js`, `src/server.js`, and `src/storage.js`.

## Verification Toolchain
The project includes an integrated verification pipeline that combines automated testing, browser-based functional verification via Playwright, and telemetry analysis.

### OpenTelemetry Collector
- **`scripts/run-otel-collector.js`** — Launcher script (`npm run otel`). Manages a Podman container running `otel/opentelemetry-collector-contrib`. Handles image pull, Podman machine setup (Windows/macOS), container lifecycle, volume mounts, and health checks.
- **`otel-collector-config.yaml`** — Collector configuration. Receives OTLP data on gRPC (`:4317`) and HTTP (`:4318`), exports to JSONL files in `.telemetry/` (traces, metrics, logs).
- **`.telemetry/`** — Output directory (git-ignored). Contains `traces.json`, `metrics.json`, `logs.json` in JSONL format (one OTLP batch per line).

### Playwright MCP
- Configured in `.vscode/mcp.json` with `@playwright/mcp` as a Model Context Protocol server.
- Enables AI agents to navigate the running app, click checkboxes, take screenshots, inspect console errors, evaluate DOM state, and manage multiple browser tabs.
- Used by `proveit.prompt.md` to perform functional verification (e.g., multi-window sync tests).

### Verification Prompt (`proveit.prompt.md`)
Four-phase automated verification:
1. **Run Tests** — execute `npm test`; stop on failure.
2. **Application Verification** — clear `.telemetry/`, start the app, use Playwright to exercise the primary user flow, check console for errors, take screenshots.
3. **Telemetry Check** — parse `.telemetry/traces.json` for span counts, error spans (`status.code = ERROR`), and latency percentiles (P50/P95/P99).
4. **Evidence Report** — generate a markdown summary with pass/fail status for tests, functional checks, console cleanliness, and telemetry stats.

```mermaid
flowchart TD
    A[proveit prompt] --> B[Phase 1: npm test]
    B -->|all pass| C[Phase 2: Playwright MCP]
    C --> D[Navigate + interact + screenshot]
    D --> E[Phase 3: Parse .telemetry/]
    E --> F[Phase 4: Evidence Report]
    B -->|any fail| G[STOP — report failures]
```
