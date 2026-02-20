# Build Plan: Proxy-Based Traffic Recorder -> Normalized Dataset -> Express Mimic API

## Summary
Create a Node.js + TypeScript toolchain in this repo that:
1. Runs a local MITM proxy to capture HTTP(S) traffic from browser sessions.
2. Filters captures to a single target domain.
3. Normalizes captured calls into a Codex-friendly JSON dataset.
4. Auto-redacts sensitive data (headers, cookies, tokens, common PII patterns).
5. Generates a stateless Express mock server from the normalized dataset with rule-based response matching.

The repository is currently empty, so this plan includes full project bootstrap and first working pipeline.

## Scope
- In scope:
  - CLI commands for `record`, `normalize`, `generate-mock`, `serve-mock`.
  - HTTPS interception setup docs and cert trust steps (Windows-first, cross-platform notes).
  - Domain allowlist filtering.
  - Redaction engine with defaults + user override config.
  - Rule-based route matching and deterministic fallback behavior.
  - Smoke tests only (per your preference).
- Out of scope (v1):
  - Stateful/session-aware mocks.
  - Full OpenAPI generation.
  - Browser extension/Playwright recorders.
  - Advanced workflow/scenario engines.

## Architecture
1. `Recorder` layer
   - Uses a Node MITM proxy library to intercept requests/responses.
   - Captures method, URL, headers, query, request body, response status, response headers, response body, timestamp.
   - Applies domain filter at capture time to reduce noise.
2. `Normalizer` layer
   - Converts raw capture events into stable endpoint records.
   - Canonicalizes paths/query order/content-types.
   - Groups samples by endpoint signature.
3. `Redaction` layer
   - Default masking for `Authorization`, `Cookie`, API keys, JWT-like tokens, email-like values, likely IDs.
   - Runs before persistence to disk.
   - Configurable rule file to add/override patterns.
4. `Mock Generator` layer
   - Produces Express route handlers from normalized dataset.
   - Matching key: method + normalized path + query + selected body keys.
   - Fallback: latest sample for endpoint when no exact matcher hit.
5. `CLI` layer
   - Orchestrates commands and file paths.
   - Emits validation warnings and summary stats.

## Project Structure
- `package.json`
- `tsconfig.json`
- `src/cli.ts`
- `src/commands/record.ts`
- `src/commands/normalize.ts`
- `src/commands/generateMock.ts`
- `src/commands/serveMock.ts`
- `src/core/proxyRecorder.ts`
- `src/core/normalizer.ts`
- `src/core/redactor.ts`
- `src/core/matcher.ts`
- `src/core/types.ts`
- `src/templates/expressServerTemplate.ts`
- `config/redaction.default.json`
- `config/project.example.json`
- `data/raw/` (gitignored)
- `data/normalized/` (gitignored)
- `generated/mock-server/`
- `README.md`
- `docs/https-cert-setup.md`
- `tests/smoke/cli.smoke.test.ts`

## Public Interfaces / Types
1. CLI commands
   - `record --target-domain <domain> --out <rawCaptureFile> --port <n> [--project-config <path>]`
   - `normalize --in <rawCaptureFile> --out <normalizedFile> [--redaction-config <path>]`
   - `generate-mock --in <normalizedFile> --out-dir <dir>`
   - `serve-mock --dataset <normalizedFile> --port <n>`
2. Core types (`src/core/types.ts`)
   - `RawCaptureEvent`
   - `NormalizedEndpoint`
   - `NormalizedDataset`
   - `RedactionRule`
   - `MatcherInput`
3. Config schema (`config/project.example.json`)
   - `targetDomain: string`
   - `includeSubdomains: boolean`
   - `redactionConfigPath?: string`
   - `bodyMatchKeys: Record<string, string[]>` (per endpoint signature)

## Data Model (Normalized JSON)
- Top-level:
  - `meta`: generation timestamp, tool version, target domain.
  - `endpoints[]`
- Per endpoint:
  - `signature`: `{ method, pathTemplate }`
  - `samples[]` with:
    - `request`: `{ query, headers (redacted), body (redacted), bodyHash }`
    - `response`: `{ status, headers (redacted), body }`
    - `capturedAt`
  - `matchConfig`: selected request keys for rule-based selection.
  - `fallbackPolicy`: `"latest"` (fixed for v1).

## Implementation Steps
1. Bootstrap TS CLI repo
   - Initialize Node/TS tooling, lint/test scripts, gitignore for data artifacts.
2. Build recorder
   - Stand up local proxy, HTTPS cert handling hooks, capture pipeline, domain filter.
3. Build redactor
   - Implement default pattern rules + config extension mechanism.
4. Build normalizer
   - Canonicalization, endpoint grouping, deterministic output ordering.
5. Build mock generator + runtime server
   - Generate Express routes and matcher logic; add runtime `serve-mock`.
6. Documentation
   - End-to-end usage, browser proxy setup, cert trust instructions, safety warnings.
7. Smoke tests
   - CLI command invocations + fixture-based sanity checks.

## Testing and Validation
- Smoke tests:
  - `record` command starts and writes capture file.
  - `normalize` command produces valid normalized JSON with redactions applied.
  - `generate-mock` outputs runnable server files.
  - `serve-mock` responds for known fixtures.
- Manual validation scenario:
  1. Configure browser to proxy through local tool.
  2. Visit target site and perform a known flow.
  3. Normalize output.
  4. Start generated mock server.
  5. Replay key API calls and compare status/body shape with captured samples.

## Acceptance Criteria
- Able to capture HTTPS traffic from interactive browser session via local proxy.
- Output excludes non-target-domain traffic.
- Secrets/PII are redacted in stored artifacts by default.
- Normalized dataset is stable and readable for Codex ingestion.
- Generated Express mock responds to captured endpoints with rule-based sample selection and latest-sample fallback.
- Commands are documented and executable from a fresh clone.

## Assumptions and Defaults
- Primary environment: Windows (current machine), with cross-platform notes only.
- User will install and trust local proxy root cert for HTTPS capture.
- First release is stateless mocking only.
- Testing depth is smoke-level, not exhaustive contract coverage.
- Single target domain is authoritative scope for capture and generation.
