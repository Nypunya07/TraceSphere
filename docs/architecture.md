# TraceSphere Architecture

## Overview
React frontend -> Express REST API -> validation and policy middleware -> investigation manager -> category modules -> provider adapters/local parsers -> normalizer/correlation -> in-memory storage -> JSON/PDF reports.

## Modes
- **Automatic:** planner selects enabled, relevant, permitted modules.
- **Manual:** user selects modules; backend still validates eligibility and policy.
Both modes use the same manager, adapter interface, concurrency limits and result normalizer.

## Backend responsibilities
- Zod validates request and normalized response shapes.
- `ipaddr.js` classifies IP addresses for validation and SSRF defenses.
- `p-limit` (or equivalent) bounds concurrent provider requests; each provider also has its own rate limit.
- Native `fetch` handles HTTP initially; central wrapper applies timeouts, response-size caps and safe error mapping.
- PDFKit generates reports from normalized findings.
- `Map` stores bounded, expiring investigations; no database in the initial version.

## Provider adapter contract
Each adapter declares its ID, category, supported target types, configuration requirements, terms/access notes, `run()` operation, timeout and rate-limit policy. Adapters return observations, not conclusions. Store source URL, provider, collection time and limitations. Secrets are injected server-side and never returned to clients.

## Storage and deployment limits
In-memory storage is single-process and volatile. Restart clears data; multiple server instances will not share investigations. Add a storage interface now so a database can be introduced later without rewriting the investigation manager.

## Testing
Start with Node's built-in `node:test`/`node:assert`; use mocked adapters for deterministic tests. Thunder Client is the recommended manual API client inside VS Code; Postman is optional. AI assistance may generate edge cases and review failures, but all tests must execute locally and be reviewed.
