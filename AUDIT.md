# Cycles Protocol v0.1.24 — MCP Server Audit

## 2026-12-27 — Vitest and semver security updates

Vitest and its coverage provider move from 4.1.11 to 4.1.12, which updates `@vitest/mocker` past GHSA-qxg6-89mg-rqv8 and GHSA-xp26-3454-mjgp; their minimum is now `^4.1.12`. semver moves from 7.7.4 to 7.8.6 (GHSA-rfgr-cjwv-66j6). The lockfile also picks up Vite 8.4.6 and Rolldown 1.6.0. Vitest stays on 4.x because 5.x excludes the Node 20 test target.

Development dependencies only; source, published runtime dependencies and YAML protocol behavior are unchanged. `npm audit` reports 0 vulnerabilities.

## 2026-12-06 — Dependabot dependency review

PR #290 updates cross-spawn to 7.1.2 in the lockfile.

PR #288 pins actions/setup-node to upstream v7.2.0. PR #289 updates the development lockfile to ESLint 10.16.0.

## 2026-11-30 — Dependabot dependency review

PR #281 pins the Scorecard action to upstream v2.6.0. PR #284 updates both the TypeScript ESLint plugin and parser to 8.74.0 in the lockfile, covering #283. PRs #286 and #287 were declined because Vitest 5.1.2 and its matching coverage provider exclude the Node 20 test target.

## 2026-11-22 — Dependabot dependency review

PRs #275 and #278 updated the TypeScript ESLint parser to 8.73.0 and ESLint to 10.15.0. After a lockfile rebase, PR #276 aligned the plugin with the parser at 8.73.0 and passed the Node 20 and 22 test jobs.

PRs #277 and #279 were declined. Vitest 5.1.1 excludes Node 20 from its engine range, and its coverage provider requires the matching runner. The server continues to test on Node 20 with Vitest 4.

## 2026-11-08 - Dependabot dependency review

PR #266 updates development ESLint to 10.14.0 and minimatch to 10.2.6 in the lockfile. Declines Vitest 5 / coverage-v8 5 PRs #265 and #267 because supported Node 20 is outside the Vitest 5 engine range.

Current main is incorporated. Application source and authoritative YAML contracts are unchanged. Existing build, lint, typecheck, test, coverage, conformance, and security checks where configured must pass on the final commit before merge. The minimum 95% line coverage gate is preserved.

## 2026-11-01 — Dependabot TypeScript ESLint review

PR #260 updates the locked @typescript-eslint/eslint-plugin from 8.71.1
to 8.72.1 and aligns its supporting packages with the already updated parser.
Current main is incorporated. The update changes development lint tooling;
runtime source, public APIs, and authoritative YAML contracts are unchanged.
Node 20/22 lint, typecheck, build, tests, and the existing 95% line coverage
gate must pass on the final commit before merge.

## 2026-10-23 — Vite development-toolchain update

Dependabot PR #248 updates transitive Vite 8.2.2 to 8.3.5 and its lockfile
supporting dependencies, including Rolldown 1.2.14. Changes remain in the
development toolchain; application source, published runtime dependencies,
and YAML protocol behavior are unchanged. Existing Node 20/22 build, type,
test, coverage, and applicable distribution checks must pass on the final
commit. Coverage thresholds are preserved.


## 2026-10-19 — Dependabot dependency review

Consolidates the following reviewed updates on current main:

- PR #240: chore(deps): bump ossf/scorecard-action from 2.4.4 to 2.5.0
- PR #241: chore(deps-dev): bump eslint from 10.11.0 to 10.12.0
- PR #246: chore(deps): bump github/codeql-action/upload-sarif from 4.38.3 to 4.39.0

Workflow actions remain pinned to verified upstream commit SHAs. Existing supported runtime versions, application code, and YAML protocol contracts are preserved. Existing lint, build, test, coverage, conformance, and applicable security checks must pass on the combined commit before merge; coverage requirements are not lowered.

Declines Vitest 5 PR #243 and tsup 9 PR #242. Vitest 5 requires Node 22.12+ and tsup 9 requires Node 22.18+; this server retains Node 20 support. Vitest and its coverage provider remain aligned on version 4.


## 2026-10-11 — Dependency maintenance

Consolidates PRs #230, #231, #237, and #236: MCP SDK 1.32.1, TypeScript ESLint plugin 8.71.1, setup-node 7.1.0, and upload-artifact 7.0.2. Workflow actions remain pinned to commit SHAs. Server source and the YAML protocol contract are unchanged. Existing Node 20/22 lint, typecheck, build, and coverage gates remain enabled and must pass on the combined commit before merge.

## 2026-10-04 — Dependency maintenance

Consolidates Dependabot PRs #226, #227, #224, and #223: MCP SDK 1.31.0, TypeScript ESLint parser 8.71.0, ESLint 10.11.0, and ip-address 10.7.2. Server source and YAML protocol contracts are unchanged. Existing Node 20/22 lint, typecheck, build, and test coverage checks (95% line minimum) must pass on the combined commit before merge. Vitest remains on version 4 to preserve Node 20 support; the isolated Vitest 5 PR #225 was declined. Local lint and tests pass with 97.18% line coverage, and local typecheck/build pass.

**Date:** 2026-07-18
**Spec:** `cycles-protocol-v0.yaml` (OpenAPI 3.1.0, v0.1.24)
**MCP Server:** `@runcycles/mcp-server` v0.6.1 (Node 20+ / `@modelcontextprotocol/sdk` / TypeScript 6) <!-- x-release-please-version -->
**Client dependency:** `runcycles` ^0.4.0 (TypeScript client, audited separately in `cycles-client-typescript/AUDIT.md`)

---

## 2026-09-27 — Node type definitions 26.6.2 dependency review

PR #217 updates only the development lockfile from `@types/node` 26.5.1
to 26.6.2. Runtime code, the Node 20+ support policy, and the YAML protocol
contract are unchanged. The reviewed CI run passed lint, typecheck, build,
and Node 20/22 tests. The Node 22 coverage run passed all 227 tests with
97.18% line coverage, above the existing 95% gate.
Evidence: [CI run 36296057782](https://github.com/runcycles/cycles-mcp-server/actions/runs/36296057782).

## 2026-09-08 — TypeScript ESLint dependency review

Dependabot PR #207 updates the development-only ESLint plugin and its parser
peer from 8.68.0 to 8.69.0 in the lockfile, also covering the parser update in
#208. Manifest ranges, server source, and protocol behavior are unchanged.
The upstream release contains an optional lint-rule setting and rule fixes.

On dependency head `395cee7`, CI passed on Node 20 and 22, including lint,
typecheck, build, and coverage. All 227 tests passed; the Node 20 run reported
97.18% line coverage (88.93% branches), preserving the repository gates.
Evidence: [CI run 34013036447](https://github.com/runcycles/cycles-mcp-server/actions/runs/34013036447).

## 2026-09-03 — Grok Bot paid-media reference gateway

Added a runnable custom MCP example whose `apply_campaign_daily_budget` tool
places Cycles directly in the mutation path. Tenant, member/credential scope,
workflow, paid-media account, and maximum budget are trusted server
configuration rather than model-supplied inputs. It reads the current campaign
budget from the provider and sends that value as an optimistic-concurrency
condition on the mutation, preventing a model-supplied or silently stale value
from weakening the risk estimate. The handler fails closed on
reservation errors or denials, propagates stable idempotency and reservation
IDs downstream, releases only on cancellation before dispatch, and commits
caller-assigned `RISK_POINTS` when a post-dispatch outcome is ambiguous.

The example requires bearer authentication, rate-limits the MCP and mock API
routes, validates configured browser origins when present, keeps Grok Bot
approval and downstream authorization as separate controls, and defaults agent
scope to `member-shared` unless trusted infrastructure supplies a verified Bot
identifier. Unit tests cover success,
denial, transport failure, application-policy denial, cancellation,
release/commit failures, ambiguous downstream outcomes, identity scoping, risk
estimation, and MCP result mapping. The example source is included in lint and
typecheck runs; the gateway's enforcement logic is included in coverage.

An HTTP-level integration harness now drives the official MCP client through
the shipped Express boundary and real `runcycles`/paid-media adapters, backed by
loopback Cycles and provider services. It verifies request ordering, trusted
subject scope, risk amounts, idempotency and correlation headers, commit and
denial behavior, provider conflicts, upstream outages, bearer authentication,
origin checks, rate limiting, and defaults. The harness exposed and fixed a
runtime defect: current MCP SDK stateless transports are single-request, but
the example reused one transport for initialization and later calls. The
gateway now creates and closes a fresh stateless server and transport for every
MCP POST. The concrete HTTP boundary is included in coverage; all 227 tests and
the repository coverage gates pass.

---

## 2026-07-27 — runcycles ^0.4.0

Bumps the `runcycles` range from ^0.3.0 to ^0.4.0 (resolved 0.4.0). 0.4.0 adds
durable commit retries (on-disk journal with replay, `POST /v1/events`
fallback for expired commits, public `flushPendingCommits()`) and changes
`StreamReservation.commit()` to resolve on transient failures. The server's
adapter calls `CyclesClient.commitReservation` directly and uses neither
`reserveForStream` nor the lifecycle engine, so no behavior changes and the
journal does not engage on this path; no shutdown flush is needed. Typecheck,
lint, and all 197 tests pass. Recommended follow-up: route `cycles_commit`
through the SDK lifecycle engine for journaled durability, flushing pending
commits on shutdown if adopted.

## 2026-07-26 — dependency and release-workflow maintenance

Dependabot PRs #161–#168 update the resolved `runcycles` client from 0.3.1 to
0.3.4, ESLint to 10.8.0, the TypeScript ESLint plugin to 8.65.0, PostCSS to
8.5.23, release-please-action to 5.0.0, CodeQL's SARIF uploader to 4.37.3,
OSSF Scorecard to 2.4.4, and checkout to 7.0.1. The package range and MCP API
surface are unchanged; the newer client contributes additive protocol error
handling and mapping fixes. PostCSS includes upstream source-map loading
hardening, and release-please 5 changes only its action runtime to Node 24.
All workflow actions remain SHA-pinned. Node 20/22 tests, typecheck, lint,
coverage, build, package, CodeQL, and security checks passed on the reviewed
heads. No MCP tool schema or Cycles wire-contract change is claimed.

## Summary

### 2026-09-08 — Zod dependency review

Dependabot PR #209 updates resolved Zod from 4.4.3 to 4.5.4 within the existing
`^4.3.6` range. This is a runtime dependency update, not an application source
or protocol change. The existing MCP schema and HTTP integration tests
exercise the update; the new Zod APIs are not adopted by this change.

On dependency head `c0eafaf`, CI passed on Node 20 and 22, including lint,
typecheck, build, and coverage. All 227 tests passed; the Node 20 run reported
97.18% line coverage (88.93% branches), preserving the repository gates.
Evidence: [CI run 34013050466](https://github.com/runcycles/cycles-mcp-server/actions/runs/34013050466).

| Category | Pass | Issues |
|----------|------|--------|
| MCP Tools ↔ Protocol Endpoints | 9/9 | 0 |
| Tool Input Schemas ↔ Spec Request Schemas | 9/9 | 0 |
| Tool Output Schemas ↔ Spec Response Schemas | 9/9 | 0 |
| Enum Values in Zod Schemas | 5/5 | 0 |
| Auth (X-Cycles-API-Key delegation) | — | 0 |
| MCP HTTP Bearer Auth / Bind Warnings | — | 0 |
| Mock-Mode Startup Safety | — | 0 |
| Idempotency Key Propagation | — | 0 |
| Subject Validation (≥1 standard field) | — | 0 |
| Error Handling (protocol error codes) | — | 0 |
| MCP Resources | 4/4 | 0 |
| MCP Prompts | 3/3 | 0 |
| Test Coverage | — | 0 |

**Overall: MCP server is protocol-conformant.** All 9 tools map 1:1 to protocol endpoints. Zod input schemas match spec request schemas. Tool outputs match spec response schemas via `runcycles` wire-format mappers. Enum values match spec exactly. No open issues.

---

## Audit Scope

Compared the following across spec YAML, `runcycles` client types, and MCP server Zod schemas:
- All 9 MCP tool names and their corresponding protocol endpoints
- All tool input Zod schemas vs spec request schemas (field names, types, constraints)
- All tool output shapes vs spec response schemas (via `runcycles` mapper functions)
- All 5 enum types and their Zod enum values
- Auth delegation through `runcycles` CyclesClient
- Optional bearer authentication and unauthenticated bind warnings for Streamable HTTP
- Mock-mode warning, production refusal, and detectable synthetic identifiers
- Idempotency key propagation through `runcycles` client (body + header sync)
- Subject validation (at least one standard field) in tool handlers
- Mock responses structural match to spec response schemas
- Wire-format conversion via `runcycles` mappers (audited separately in `cycles-client-typescript/AUDIT.md`)

---

## PASS — Correctly Implemented

### MCP Tools ↔ Protocol Endpoints (all 9 match)

| Spec Endpoint | MCP Tool | HTTP Method | Match |
|---|---|---|---|
| `/v1/reservations` (create) | `cycles_reserve` | POST | PASS |
| `/v1/reservations/{id}/commit` | `cycles_commit` | POST | PASS |
| `/v1/reservations/{id}/release` | `cycles_release` | POST | PASS |
| `/v1/reservations/{id}/extend` | `cycles_extend` | POST | PASS |
| `/v1/decide` | `cycles_decide` | POST | PASS |
| `/v1/balances` | `cycles_check_balance` | GET | PASS |
| `/v1/reservations` (list) | `cycles_list_reservations` | GET | PASS |
| `/v1/reservations/{id}` (get) | `cycles_get_reservation` | GET | PASS |
| `/v1/events` | `cycles_create_event` | POST | PASS |

### Tool Input Schemas ↔ Spec Request Schemas (all match)

**cycles_reserve** — spec required: `[idempotency_key, subject, action, estimate]`
- Zod schema: `idempotencyKey` (string, required), `subject` (SubjectObjectSchema), `action` (ActionSchema), `estimate` (AmountSchema), plus optional `ttlMs` (1000–86400000), `gracePeriodMs` (0–60000), `overagePolicy` (enum), `dryRun` (boolean), `metadata` (record)
- Subject validation enforced in handler (≥1 standard field)

**cycles_commit** — spec required: `[idempotency_key, actual]`
- Zod schema: `reservationId` (string, required), `idempotencyKey` (string, required), `actual` (AmountSchema), plus optional `metrics` (MetricsObjectSchema), `metadata` (record)

**cycles_release** — spec required: `[idempotency_key]`
- Zod schema: `reservationId` (string, required), `idempotencyKey` (string, required), plus optional `reason` (string, max 256)

**cycles_extend** — spec required: `[idempotency_key, extend_by_ms]`
- Zod schema: `reservationId` (string, required), `idempotencyKey` (string, required), `extendByMs` (int, 1–86400000), plus optional `metadata` (record)

**cycles_decide** — spec required: `[idempotency_key, subject, action, estimate]`
- Zod schema: `idempotencyKey` (string, required), `subject` (SubjectObjectSchema), `action` (ActionSchema), `estimate` (AmountSchema), plus optional `metadata` (record)
- Subject validation enforced in handler

**cycles_check_balance** — spec query params: `tenant, workspace, app, workflow, agent, toolset, include_children, limit, cursor`
- Zod schema: all optional strings for subject fields, plus `includeChildren` (boolean), `limit` (1–200), `cursor` (string)
- At least one subject filter enforced in handler

**cycles_list_reservations** — spec query params: `idempotency_key, status, tenant, workspace, app, workflow, agent, toolset, limit, cursor`
- Zod schema: all optional, `status` uses `ReservationStatusEnum`

**cycles_get_reservation** — spec path param: `reservation_id`
- Zod schema: `reservationId` (string, required, 1–128)

**cycles_create_event** — spec required: `[idempotency_key, subject, action, actual]`
- Zod schema: `idempotencyKey` (string, required), `subject` (SubjectObjectSchema), `action` (ActionSchema), `actual` (AmountSchema), plus optional `overagePolicy` (enum), `metrics` (MetricsObjectSchema), `clientTimeMs` (int), `metadata` (record)
- Subject validation enforced in handler

### Tool Output Schemas ↔ Spec Response Schemas (all match via runcycles mappers)

| Spec Response Schema | runcycles Mapper | MCP Tool | Match |
|---|---|---|---|
| `ReservationCreateResponse` | `reservationCreateResponseFromWire()` | `cycles_reserve` | PASS |
| `CommitResponse` | `commitResponseFromWire()` | `cycles_commit` | PASS |
| `ReleaseResponse` | `releaseResponseFromWire()` | `cycles_release` | PASS |
| `ReservationExtendResponse` | `reservationExtendResponseFromWire()` | `cycles_extend` | PASS |
| `DecisionResponse` | `decisionResponseFromWire()` | `cycles_decide` | PASS |
| `BalanceResponse` | `balanceResponseFromWire()` | `cycles_check_balance` | PASS |
| `ReservationListResponse` | `reservationListResponseFromWire()` | `cycles_list_reservations` | PASS |
| `ReservationDetail` | `reservationDetailFromWire()` | `cycles_get_reservation` | PASS |
| `EventCreateResponse` | `eventCreateResponseFromWire()` | `cycles_create_event` | PASS |

### Enum Values in Zod Schemas (all match spec)

| Spec Enum | Zod Schema | Values | Match |
|---|---|---|---|
| `DecisionEnum` | (returned by runcycles) | `ALLOW`, `ALLOW_WITH_CAPS`, `DENY` | PASS |
| `UnitEnum` | `UnitEnum` | `USD_MICROCENTS`, `TOKENS`, `CREDITS`, `RISK_POINTS` | PASS |
| `CommitOveragePolicy` | `CommitOveragePolicyEnum` | `REJECT`, `ALLOW_IF_AVAILABLE`, `ALLOW_WITH_OVERDRAFT` | PASS |
| `ReservationStatus` | `ReservationStatusEnum` | `ACTIVE`, `COMMITTED`, `RELEASED`, `EXPIRED` | PASS |
| `ErrorCode` | (returned by runcycles) | All 12 spec values + `UNKNOWN` (client fallback) | PASS |

### Auth (correct — Cycles API delegation and MCP HTTP boundary)

- Auth is handled by `runcycles` CyclesClient, which sets `X-Cycles-API-Key` header on all requests
- MCP server's `RealClientAdapter` constructs `CyclesClient` via `CyclesConfig.fromEnv()`, reading `CYCLES_API_KEY` env var
- Streamable HTTP optionally enforces `MCP_HTTP_AUTH_TOKEN` on every `/mcp` method using an exact bearer-token check and returns `401 Unauthorized` with `WWW-Authenticate: Bearer` on failure
- Blank or whitespace-only configured HTTP auth tokens refuse startup before the MCP server connects or listens
- The `/health` endpoint remains public, and stdio transport is unchanged
- Unauthenticated non-loopback HTTP binds emit a prominent startup warning

### Idempotency Key Propagation (correct — delegated to runcycles)

- All mutating tool inputs include `idempotencyKey` (required string)
- `runcycles` request mappers (e.g., `reservationCreateRequestToWire()`) map `idempotencyKey` → `idempotency_key` in the wire body
- `runcycles` CyclesClient `_post()` method extracts `idempotency_key` from the body and sets it as the `X-Idempotency-Key` header
- Header and body values always match per spec requirement

### Subject Validation (correct — enforced in tool handlers)

- Tools that accept a `subject` parameter (`cycles_reserve`, `cycles_decide`, `cycles_create_event`) validate that at least one standard field (tenant, workspace, app, workflow, agent, toolset) is present
- `cycles_check_balance` validates that at least one subject filter query parameter is present
- Validation functions: `validateSubject()` and `validateBalanceFilter()` in `schemas.ts`
- Matches spec `anyOf` constraint on Subject and normative requirement on `/v1/balances`

### Error Handling (correct)

- `RealClientAdapter.assertSuccess()` checks `CyclesResponse.isSuccess` and throws `CyclesApiError` on failure
- `CyclesApiError` carries: `errorCode` (from spec `ErrorCode` enum), `message`, `requestId`, `httpStatus`, `details`
- Tool handlers catch errors and return MCP-compliant `{ isError: true, content: [...] }` with structured JSON
- Protocol error codes (BUDGET_EXCEEDED, RESERVATION_EXPIRED, RESERVATION_FINALIZED, etc.) are preserved in tool error responses

### MCP Resources (all 4 correct)

| Resource URI | Type | Data Source | Match |
|---|---|---|---|
| `cycles://balances/{tenant}` | Template | `adapter.getBalances()` → JSON | PASS |
| `cycles://reservations/{reservation_id}` | Template | `adapter.getReservation()` → JSON | PASS |
| `cycles://docs/quickstart` | Static | `docs/quickstart.md` | PASS |
| `cycles://docs/patterns` | Static | `docs/patterns.md` | PASS |

### MCP Prompts (all 3 correct)

| Prompt Name | Arguments | Match |
|---|---|---|
| `integrate_cycles` | `language` (optional), `use_case` (optional) | PASS |
| `diagnose_overrun` | `reservation_id` (optional), `scope` (optional) | PASS |
| `design_budget_strategy` | `description` (required), `tenant_model` (optional) | PASS |

### Test Coverage (correct)

- 177 tests across 8 test files
- Line coverage: 98.94% (threshold: 95%)
- Branch coverage: 93.75% (threshold: 85%)
- All tool handlers tested: happy path, error paths, edge cases
- Mock responses validated for structural match to protocol types
- Client adapter tested for both real (mocked fetch) and mock implementations

---

## Previously Found Issues (all fixed)

### 1. `cycles_list_reservations` — idempotencyKey query param sent in camelCase

**Before:** The tool mapped `idempotencyKey` directly as a camelCase query parameter, but the Cycles API expects `idempotency_key` (snake_case) in query strings.

**Fix:** Explicitly convert `params.idempotencyKey` to `queryParams.idempotency_key` in `src/tools/cycles-list-reservations.ts`, matching the pattern already used for `includeChildren` → `include_children` in `cycles-check-balance.ts`.

### 2. `ListReservationsInputSchema.idempotencyKey` — missing length constraints

**Before:** `idempotencyKey: z.string().optional()` — no length validation.

**Fix:** Changed to `z.string().min(1).max(256).optional()` to match the spec's `IdempotencyKey` schema (minLength: 1, maxLength: 256).

### 3. `SubjectObjectSchema.dimensions` — missing maxProperties constraint

**Before:** `dimensions: z.record(z.string(), z.string().max(256)).optional()` — no limit on number of entries.

**Fix:** Added `.refine((d) => Object.keys(d).length <= 16, ...)` to enforce the spec's `maxProperties: 16` constraint on custom dimensions.

---

## CI / CD Pipeline

| Job | Trigger | Steps |
|-----|---------|-------|
| `test` | Push to main/master, PRs, manual dispatch | typecheck → lint → build → test:coverage (Node 20, 22 matrix) |
| `publish` (npm) | `v*` tag push | build → `npm publish --provenance --access public` |
| `publish-registry` (MCP Registry) | `v*` tag push (after npm) | `./mcp-publisher publish` (root `server.json`) |

**ESLint:** Flat config (`eslint.config.js`) with `@typescript-eslint/eslint-plugin` and `@typescript-eslint/parser`. Lints `src/**/*.ts`.

## Publishing

| Target | Identifier | Status |
|--------|-----------|--------|
| npm | `@runcycles/mcp-server` | Ready — CI publishes on `v*` tag |
| MCP Registry | `io.github.runcycles/cycles-mcp-server` | Ready — root `server.json` manifest with title, categories, keywords |

npm package includes: `dist/`, `docs/`, `server.json`, `LICENSE`, `README.md`.

---

## Verdict

The MCP server is **fully protocol-conformant** with the Cycles Protocol v0.1.24 OpenAPI spec. All 9 tools map 1:1 to protocol endpoints. Zod input schemas enforce the same constraints as the spec (required fields, enum values, numeric bounds). Tool outputs match spec response schemas via `runcycles` wire-format mappers. Auth, idempotency, and subject validation are correctly delegated to or validated against the spec. Mock responses remain protocol-shaped while generated mock identifiers are visibly tagged. CI validates typecheck, lint, build, and coverage gates. No open issues.

---

## Registry Metadata Fix — `CYCLES_BASE_URL` Marked Required (2026-07-09)

**Files:** `server.json`, `docs/quickstart.md`, `CHANGELOG.md`. **No code changes** — registry-metadata and docs fix; runtime behavior is unchanged.

**Issue:** `server.json` listed `CYCLES_BASE_URL` as `isRequired: false` with `"default": "https://api.runcycles.io"`, but the runtime has no such fallback. `RealClientAdapter` (`src/client-adapter.ts`) constructs its client via `CyclesConfig.fromEnv()`, which throws `CYCLES_BASE_URL environment variable is required` when the variable is unset — so the server fails to start without it (except in `CYCLES_MOCK=true` mode, which uses `MockClientAdapter` and reads no env config). Users following the registry metadata and omitting the variable would hit a startup crash instead of the advertised default.

**Fix:** `CYCLES_BASE_URL` is now `isRequired: true` and the misleading `default` is removed. The production URL is retained in the `description` as an example value (`"URL of the Cycles server (e.g. https://api.runcycles.io)"`), matching how `CYCLES_API_KEY` documents its mock-mode alternative in its description rather than via schema defaults.

---

## Runtime Safety and HTTP Authentication Review (2026-07-18)

### Mock mode

**Issue:** `CYCLES_MOCK=true` silently selected synthetic responses that allow operations without contacting the Cycles service, and `.env.example` enabled that mode by default.

**Fix:** `.env.example` now defaults to `false`; allowed mock startups print an unmissable warning; production startup refuses mock mode unless `CYCLES_ALLOW_MOCK_IN_PRODUCTION=true`; and generated mock reservation/event IDs begin with `mock_` for downstream detection.

### Streamable HTTP transport

**Issue:** `/mcp` had no transport-level authentication, including on non-loopback binds.

**Fix:** `MCP_HTTP_AUTH_TOKEN`, when set, requires the exact `Authorization: Bearer <token>` header for POST, GET, and DELETE `/mcp` requests. Missing or incorrect credentials return `401` without reaching the MCP transport. Blank or whitespace-only configured tokens refuse startup before the server connects or listens. When the token is unset and the bind is non-loopback, startup emits a prominent warning. Stdio and the public `/health` endpoint are unchanged.

### Version reporting

**Issue:** Server metadata and `/health` reported a hardcoded `0.2.0` while `package.json` was `0.2.4`.

**Fix:** Runtime version metadata is loaded from `package.json`, eliminating the duplicate version constant.

---

## Dependency Advisory — esbuild < 0.28.1 (2026-07-21)

**Files:** `package.json`, `package-lock.json`. **No runtime changes** — esbuild is a development-only transitive dependency (via `tsup`, `tsx`, `vitest`/`vite`); nothing ships in `dist/`.

**Issue:** Dependabot alert #26 (low severity): esbuild >= 0.27.3, < 0.28.1 allows arbitrary file read when running the development server on Windows. The lockfile resolved esbuild 0.27.4. No Dependabot PR was raised because no direct dependency range reaches the patched version: `tsup` (even at latest 8.5.1) pins `esbuild ^0.27.0`.

**Fix:** Added an npm `overrides` entry forcing `esbuild ^0.28.1` tree-wide; the reinstall resolved esbuild 0.28.1 everywhere and refreshed in-range dev deps (`tsx` 4.23.1, `vitest` 4.1.10 / `vite` 8.1.4). `npm audit` reports 0 vulnerabilities. The override should be removed once `tsup` moves its esbuild range to >= 0.28.

**Verified (2026-07-21):** `npm run build` (tsup on esbuild 0.28.1), full test suite with coverage (98.94% lines / 93.75% branches), `typecheck`, and `lint` all pass.

---

## Enforcement-Boundary Documentation (2026-07-21)

**Files:** `README.md`, `src/prompts/integrate-cycles.ts`, `tests/prompts/prompts.test.ts`. **No protocol-conformance changes** — tool schemas, wire formats, and runtime behavior are unchanged.

**Issue:** The README promised "enforce ... before execution, with zero agent code changes" without documenting the enforcement boundary. In reality, only server-side policy evaluation is unconditional (oversized or malformed reservations cannot grant authority beyond policy; nothing is spent before commit). Honoring a denial *inside the agent's tool loop* is cooperative: this MCP server does not intercept the host's other tools, so a prompt-injected or misbehaving agent could skip `cycles_reserve` and invoke a consequential tool directly. Raised by an external security question (2026-07-21).

**Fix:** Added a "Security Model & Enforcement Boundary" README section distinguishing (a) unconditional server-side enforcement (schema rejection of malformed/unsafe amounts, `BUDGET_EXCEEDED` refusal of excessive reserves, spend-only-on-commit), (b) cooperative in-loop behavior, and (c) how to make enforcement non-bypassable (host-gated dispatch, dispatch-path middleware, `cycles_create_event` metering backstop), plus an explicit "mock mode enforces nothing" note. The `integrate_cycles` prompt now instructs generated integrations to place the reserve check in the dispatch path (wrapper/middleware/gateway) so the costly operation is unreachable without a successful reservation, with `cycles_create_event` as the metering fallback. A regression test asserts the prompt carries this guidance.

**Verified (2026-07-21):** `AmountSchema` (`z.number().int().nonnegative()` under Zod 4) rejects values above `Number.MAX_SAFE_INTEGER` at runtime and advertises `maximum: 9007199254740991` in the generated JSON Schema — no schema change required.

---

## Publish Pipeline Hardening (2026-07-21)

**Files:** `.github/workflows/ci.yml`, `package.json`, `CHANGELOG.md`. **No runtime changes.**

**Issue:** The v0.3.0 npm publish failed on first attempt with `E404` on PUT — npm's disguise for an expired/invalid token on a scoped package — because the long-lived `NPM_TOKEN` secret had expired since the 0.2.4 release. The release required a manual token rotation and job re-run. Additionally, `npm publish` warned that it auto-corrected `package.json` metadata (`bin` script path, `repository.url` format) on every publish.

**Fix:** The publish job now uses npm Trusted Publishing (OIDC): `NODE_AUTH_TOKEN`/`NPM_TOKEN` removed from the workflow, npm upgraded to latest in the job (OIDC requires npm >= 11.5.1; Node 20 bundles npm 10). The trusted publisher must be configured for `@runcycles/mcp-server` on npmjs.com (GitHub Actions: `runcycles/cycles-mcp-server`, workflow `ci.yml`) before the next tagged release. `package.json` normalized via `npm pkg fix` so publish-time auto-correction warnings stop.

---

## Tool Metadata + Post-Publish Smoke Test (2026-07-21)

**Files:** `src/tools/*.ts`, `src/schemas.ts`, `src/tools/util.ts`, `tests/tools/all-tools.test.ts`, `scripts/smoke-test.mjs`, `.github/workflows/ci.yml`. **No protocol-conformance changes** — request wire formats and endpoints are untouched; responses gain a structured mirror of the same data.

**Change 1 — MCP tool metadata.** All 9 tools migrated from the legacy `server.tool()` registration to `registerTool` with: display `title`; `annotations` — the three read-only tools (`cycles_check_balance`, `cycles_list_reservations`, `cycles_get_reservation`) carry `readOnlyHint: true` so MCP hosts can auto-approve them without user prompts, all six mutating tools carry `idempotentHint: true` (the protocol requires idempotency keys) and `destructiveHint: false`, and every tool carries `openWorldHint: false` (closed domain — only the configured Cycles server); and `outputSchema` mirroring the spec response schemas (`ReservationCreateResponse`, `CommitResponse`, `ReleaseResponse`, `ReservationExtendResponse`, `DecisionResponse`, `BalanceResponse`, `ReservationListResponse`, `ReservationDetail`, `EventCreateResponse`) as mapped by `runcycles`. Field optionality follows the spec exactly, with two deliberate loosenings so a spec-valid live response can never fail the SDK's structuredContent validation: enum-like status fields stay open strings (additive protocol values), and optional fields are `nullish` rather than `optional` — self-review caught that the `runcycles` mappers pass scalar wire fields through untouched, so a server emitting explicit JSON nulls for absent optional fields (common in Java serializers) would reach validation as `null`, which `.optional()` rejects. Regression tests cover the null-bearing case. `toolResult()` now returns `structuredContent` alongside the JSON text content; error results carry text only, per MCP spec. `cycles_decide` is deliberately NOT marked read-only: it posts an idempotency-keyed decision request the server may record.

**Change 2 — post-publish smoke test.** New CI job between `publish` and `publish-registry`: waits for npm propagation, then `scripts/smoke-test.mjs` installs the just-published tarball via npx from an empty temp directory (spawning from the repo would resolve the local package of the same name/version and silently test the checkout instead of the artifact — verified during development), performs an MCP initialize handshake over stdio, asserts the reported server version, all 9 tools with title/annotations/outputSchema, and exercises `cycles_check_balance` + `cycles_reserve` in mock mode (asserting the `mock_` reservation-id prefix). MCP Registry publish and GitHub Release are now gated on the smoke test.

**Verified (2026-07-21):** 183 tests pass (new suites assert per-tool annotations, titles, output schemas, and that `structuredContent` validates against each tool's own declared schema and mirrors the text content); wire-level check against the built server over real MCP stdio confirmed 9/9 tools serve complete metadata and structured results; smoke script validated against published 0.3.0 (correctly connects, then fails on the metadata assertion that predates this change).

---

## Release Pipeline Fix — Pin npm 11 in Publish Job (2026-07-21)

**Files:** `.github/workflows/ci.yml`. **No runtime changes.**

**Issue:** The v0.4.0 publish failed at `npm install -g npm@latest` with `EBADENGINE`: npm 12.0.1 (current `latest`) requires Node `^22.22.2 || ^24.15.0 || >=26.0.0`, while the publish job runs Node 20. The step existed to get OIDC-capable npm (>= 11.5.1) onto Node 20, and worked while `latest` was 11.x. Nothing was published — the job failed before `npm ci` — so re-tagging v0.4.0 after this fix is clean.

**Fix:** Pin `npm install -g npm@11` (supports Node 20, satisfies the OIDC minimum). The same `npm@latest` pattern exists in the `cycles-client-typescript` and `cycles-openclaw-budget-guard` publish jobs and is being fixed there as well.

---

## MCPB Desktop Extension + Docs-Resource Fix (2026-07-21)

**Files:** `mcpb/manifest.template.json`, `tsup.mcpb.config.ts`, `scripts/build-mcpb.mjs`, `scripts/smoke-test.mjs`, `src/resources/docs.ts`, `src/server.ts`, `.github/workflows/ci.yml`, `package.json`, `README.md`.

**Change 1 — Claude Desktop extension (.mcpb).** New `npm run build:mcpb` produces `dist-mcpb/cycles-mcp-server-<version>.mcpb`: a single-file CJS bundle (all dependencies inlined via a dedicated tsup config — CJS deliberately, so bundled CJS deps like express avoid ESM dynamic-require failures; version injected via `define` since the bundle ships no package.json and CJS has no `import.meta.url`), `docs/` copied in so the docs resources resolve, and a manifest (spec v0.3) declaring `user_config` for the Cycles server URL, API key (sensitive), and mock mode, injected as `CYCLES_BASE_URL`/`CYCLES_API_KEY`/`CYCLES_MOCK` env vars. Validated and packed with the pinned `@anthropic-ai/mcpb@2.1.2` CLI invoked ephemerally via npx — deliberately NOT a devDependency because its tree carries audit findings (1 high) that would break this repo's clean `npm audit`. The GitHub Release job now builds and attaches the bundle. Wire-verified over real MCP stdio: version 0.4.0 reported, 9/9 tools with metadata, mock reserve ALLOW with `mock_` prefix, quickstart resource serves real content.

**Review finding (external, 2026-07-21) — license compliance:** the initial bundle shipped no license texts: Apache-2.0 §4(a) requires recipients receive a copy of the project LICENSE, and the inlined MIT dependencies' permission notices were stripped by the bundler (an earlier self-review pass wrongly graded this compliant based on a weak grep — the bundle contained zero full permission notices). Fixed: the archive now includes `LICENSE` and a generated `THIRD-PARTY-NOTICES.md` concatenating the full license text of every inlined production package from the lockfile (94 packages, 0 without license files, verified at build time). Follow-up review hardening: a missing license text now **fails the build** (previously only logged), so a future dependency shipping no license file — or one under an unrecognized name — cannot silently recreate the gap; license files are now discovered by case-insensitive pattern match against actual directory entries (LICENSE/LICENCE/COPYING with any extension or -MIT/-APACHE suffix). A fixed-name lookup initially passed on Windows (case-insensitive filesystem) but failed on Linux CI during the v0.4.1 release: `ms` and `express-rate-limit` ship lowercase `license.md` — the gate caught it exactly as designed, blocking the GitHub Release until fixed. **Resolved — `privacy_policies` manifest field:** MCPB v0.3 conditionally requires privacy-policy URLs when the extension connects to external services processing user data, which this does. At review time runcycles.io published no privacy policy (`/privacy` was 404), so the field was initially absent rather than pointing at a fabricated URL. Resolved same day: privacy policy written and merged via runcycles/cycles-docs#814, deployed, and verified live at https://runcycles.io/privacy (fetched 2026-07-21; serves the policy). The manifest declares `privacy_policies: ["https://runcycles.io/privacy"]` and validates against the spec. No remaining blocker for extension-directory submission.

**Change 2 — BUG FOUND & FIXED: docs resources broken in ALL published npm versions (0.1.0–0.4.0).** `src/resources/docs.ts` resolved `../../docs` from `import.meta.url` — correct for the source layout, but tsup bundles all modules into `dist/index.js`, from which `../../docs` escapes the package. Verified against the live npm artifact: `cycles://docs/quickstart` returned the "not found" fallback. Unit tests never caught it because they run unbundled; the previous smoke test did not read resources. Fix: module-dir resolution tolerates CJS (`typeof __dirname` guard; never crashes on missing `import.meta.url`) and tries `../docs` (bundled npm/MCPB layouts) before `../../docs` (source layout). Verified fixed in both the ESM dist and the MCPB bundle. The post-publish smoke test now reads `cycles://docs/quickstart` from the published tarball and fails on fallback text, gating this bug class at release time.

---

## Release Automation — release-please (2026-07-21)

**Files:** `.github/workflows/release-please.yml`, `release-please-config.json`, `.release-please-manifest.json`, `AUDIT.md` (version annotation), `README.md`. **No runtime changes.**

**Motivation:** every release to date required a hand-built release PR bumping the version in three places (`package.json`, both `server.json` fields, the AUDIT.md header) plus a CHANGELOG promotion — and history shows the failure mode (the 0.2.3 npm/registry version skew; repeated manual sync commits).

**Design:** release-please (pinned v4.4.1 by SHA) maintains a release PR from conventional commits on `main`. Version sync: `extra-files` JSON updaters cover both `server.json` version fields; a generic updater bumps the AUDIT.md header via an inline release-please version annotation (the literal token appears only on the header line — writing it in prose here would make the updater rewrite this paragraph's version strings too, which is exactly what happened to this paragraph in the first generated release PR). Changelog sections map conventional types onto the existing Added/Fixed/Changed vocabulary. Merging the release PR creates the tag and GitHub release.

**Key constraint handled:** tags created with the default `GITHUB_TOKEN` do NOT trigger other workflows — the `v*` publish pipeline in `ci.yml` would silently never run. `workflow_dispatch` is exempt from that restriction, so the release-please workflow explicitly dispatches `ci.yml` with `--ref <new tag>`; the tag-conditional publish jobs match because the dispatched ref is the tag. The existing GitHub-release job is already idempotent against the release-please-created release (creation skipped when it exists; the MCPB asset upload runs regardless, with `--clobber`). Manual tag-push releases keep working unchanged.

**Review findings (external, 2026-07-21), both confirmed and fixed:** (1) the job's explicit permissions block zeroed `actions`, so the `gh workflow run` dispatch would 403 — `actions: write` added; (2) PRs created by `GITHUB_TOKEN` don't trigger `pull_request` workflows, and main's branch protection requires the ci.yml `test / Test (Node 20/22)` checks — the release PR would be unmergeable. Fixed without a PAT: the workflow also dispatches ci.yml at the release branch, attaching the required check runs to the PR's head SHA (checks are commit-scoped; publish jobs stay skipped off-tag). **Prerequisite resolved (2026-07-21):** "Allow GitHub Actions to create and approve pull requests" is now enabled — org-level toggle flipped by the org admin, repo-level set via API and verified (`can_approve_pull_request_reviews: true`, default workflow permissions kept at `read`). A second review round also added `issues: write` to the job permissions per the action's documented requirements (release-please manages its `autorelease:*` labels through the Issues API).

**Third review round (2026-07-21), both findings verified by reproducing the reviewer's dry-run:** (1) the CI-dispatch step hardcoded `release-please--branches--main`, but release-please generates a component-suffixed branch (`...--components--mcp-server`) — the dispatch now uses `fromJSON(outputs.pr).headBranchName`; (2) merge-commit history duplicates changelog entries — merge commits fail direct conventional parsing but release-please resolves their associated PR titles, so each PR appeared twice (confirmed in the dry-run body for #149/#150). Fixed by switching the repo to squash-only merges with `PR_TITLE` as the squash title and `BLANK` body (a `COMMIT_MESSAGES` body would re-introduce parseable duplicate lines). PR titles in this repo were already conventional.

**Fourth review round (2026-07-21):** squash-only merging is prospective — the merge commits for #149/#150 already exist after v0.4.1, so the FIRST generated changelog would still carry the duplicates (reproduced by dry-run on head 147b45d). One-time baseline: `last-release-sha` in `release-please-config.json` pinned to main's pre-#151 head (`1d7ecf1`), and a fresh dry-run confirms the duplicates are gone. **REMOVAL OBLIGATION met (2026-07-22): `last-release-sha` was deleted from the config immediately after v0.5.0, the first automated release, merged** — it constrains every release's commit scan, so leaving it would duplicate newer entries in the release after next. Accepted tradeoff: #149 (build-script fix) and #150 (README docs) appear in no generated changelog; both are fully recorded in this file and neither changed npm-package runtime behavior.

---

## Dependency Advisories — fast-uri, hono, @hono/node-server (2026-07-22)

**Six alerts published upstream after the 0.4.1 release; all runtime-scope, all transitive via `@modelcontextprotocol/sdk`.**

- **fast-uri (2 high) and hono (3 medium):** resolved by Dependabot PRs #153 (fast-uri 3.1.4) and #154 (hono 4.12.31), both lockfile-only, squash-merged after green CI.
- **@hono/node-server < 2.0.5 (medium, GHSA-frvp-7c67-39w9) — dismissed as `not_used`:** the vulnerable function is `serveStatic` (path traversal on Windows via encoded backslash when serving static files). Verified unreachable: the SDK's runtime JS contains no `serveStatic` call (the only "serve-static" matches are express *type declarations*), and this server's HTTP transport is express-based, serving only `/mcp` and `/health` — no static file serving exists in the process. The only patched version is 2.0.5, a major bump outside the SDK's `^1.19.9` range; overriding a major for unreachable code would add regression risk to the streamable HTTP transport for zero security gain. `npm audit` will continue to flag it locally (audit output cannot express reachability); the GitHub alert is dismissed with this justification. **Revisit when `@modelcontextprotocol/sdk` adopts `@hono/node-server` 2.x.**

---

## Directory Listings — Dockerfile, Smithery config (2026-07-22)

**Files:** `Dockerfile`, `.dockerignore`, `smithery.yaml`. **No runtime changes** (`glama.json` already existed with the correct maintainer claim).

Distribution-channel artifacts for the listings sweep: a multi-stage `node:20-alpine` image (npm pinned to 11 in the build stage — npm 10.8 hit the "Exit handler never called" bug during `npm ci`; docs/ copied next to dist/ so the `cycles://docs/*` resources resolve; `NODE_ENV=production` at runtime, stdio entrypoint) and a Smithery `startCommand` config mapping `cyclesBaseUrl`/`cyclesApiKey`/`cyclesMock` onto the standard env vars.

**Verified:** image builds (224 MB) and passes a full MCP wire check over `docker run -i` — version 0.5.0, 9/9 tools metadata-complete, quickstart resource serves real content, mock reserve returns a `mock_`-prefixed ALLOW. Note the mock-mode production guard fires inside the image (it sets `NODE_ENV=production`), so mock evaluation in Docker requires the explicit `CYCLES_ALLOW_MOCK_IN_PRODUCTION=true` override — working as designed.

---

## Agent Ergonomics — Subject Defaults, Budget Hints (2026-07-22)

**Files:** `src/schemas.ts`, `src/tools/util.ts`, all 7 tool handlers, `tests/`, `README.md`.

**Spec-conformance note (spec remains the authority):** the protocol REQUIRES `idempotency_key` on mutating calls and a subject on reserve/decide/events — and every wire request still carries them. What changed is only the MCP-facing input schema (client-side policy): `subject` is optional on reserve/decide/create_event, merged from operator-configured `CYCLES_DEFAULT_TENANT/WORKSPACE/APP/WORKFLOW/AGENT/TOOLSET` env vars (explicit fields win; dimensions never defaulted; the ≥1-standard-field validation still runs post-merge and its error now points at the env defaults). `cycles_check_balance` accepts an empty call when defaults supply a filter.

**Budget-pressure hints:** tool results append plain-text nudges AFTER the JSON payload on `DENY` (stop/degrade), `ALLOW_WITH_CAPS` (respect caps), and any balance entry under 15% of allocated (suggest cheaper models/fewer retries). Deliberately text-only — `structuredContent` remains exactly the declared output schema.

**Review findings (external, 2026-07-22) — all three confirmed and fixed:** (1) **P1, the important one:** auto-generated keys destroy retry deduplication — a retried call gets a fresh key and duplicates its effect, contradicting `idempotentHint: true`. Fixed by a per-tool safety matrix grounded in the spec: keys stay REQUIRED on `cycles_reserve` and `cycles_create_event`, where the key is the ONLY dedup for new budget effects (duplicate hold / double charge); keys remain optional ONLY on `cycles_commit`/`cycles_release` (spec mandates 409 `RESERVATION_FINALIZED` on re-finalization — retries fail loud, never double-apply, and are recorded as error artifacts rather than duplicate lifecycle claims). A second review round narrowed the matrix further: `cycles_extend` reverted to required (the MAX_EXTENSIONS cap is quota, not dedup — a fresh-key retry double-extends and burns extension allowance) and `cycles_decide` reverted to required (per cycles-evidence-v0.2, decide is one of the four signed evidence-emitting lifecycle events — a fresh-key retry mints a duplicate signed audit artifact; only a same-key replay suppresses emission). A third round removed auto-generation entirely: even on commit/release, a fresh-key retry returns 409 `RESERVATION_FINALIZED` instead of replaying the stored success AND mints an additional signed error artifact — an environmental effect that contradicts `idempotentHint: true`. Final state: **`idempotencyKey` is caller-supplied and required on every mutating tool**; the shipped ergonomics are subject env defaults, the relaxed `cycles_check_balance`, and budget-pressure hints. (2) env defaults bypassed the Zod schema: oversized or whitespace-only values could reach the wire — now validated at merge (non-blank, <=128 chars) with an error naming the offending env var. (3) packaged installs couldn't configure the defaults — the six fields are now exposed in the MCPB manifest `user_config` (+ env mappings), `smithery.yaml`, and `server.json` registry metadata; empty-string values from unset UI fields are ignored by the merge.

**Verified:** 197 tests (env-default merge + explicit-wins asserted at the adapter boundary, oversized and whitespace-only defaults rejected with named errors, no-defaults still rejects with a message pointing at the env vars, empty balance call with defaults, all three hint types, structuredContent purity, no hints on healthy responses, explicit key passthrough); coverage 98.53% lines; MCPB manifest re-validated; typecheck + lint clean.

---

## Dependabot Auto-Merge — Squash Method Fix (2026-08-06)

**File:** `.github/workflows/dependabot-auto-merge.yml`. **One-line behavior fix, no scope/permission changes.**

The automerge job ran `gh pr merge --auto --merge`, but this repo was switched to squash-only merges on 2026-07-21 (see "Third review round" above — merge commits duplicated changelog entries). Since then every Dependabot PR failed the job with `GraphQL: Merge method merge commits are not allowed on this repository (enablePullRequestAutoMerge)` and sat unmerged despite green CI — observed on #178 (fast-uri 3.1.5 security patch, merged manually 2026-08-06). Fixed by changing the flag to `--squash`, matching the repo's only allowed merge method; squash titles come from PR titles (`PR_TITLE` config, per the release-please changelog fix), and Dependabot PR titles are conventional, so changelog parsing is unaffected. Patch-only gating, metadata pinning, and the AUTOMERGE_PAT fallback are unchanged.
