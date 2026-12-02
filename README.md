# TraceSphere

**A modular, API-powered OSINT investigation platform**

TraceSphere is a planned JavaScript application that brings selected open-source intelligence (OSINT) lookups into one workflow. An investigator chooses one of 12 categories, supplies a target, selects automatic or manual mode, and receives normalized findings with source attribution, timestamps, confidence notes and export options.

> **Project status:** Design/documentation stage. The providers below are planned candidates, not integrations that are already working. Before implementation, verify each provider's current API availability, pricing, quotas, regional coverage, terms and permitted use. A provider is only shown as available after a real integration and health check exist.

## Goals
- Centralize lawful public-source lookups behind a consistent investigation workflow.
- Support **automatic mode** (TraceSphere selects eligible modules) and **manual mode** (the user selects modules/providers).
- Normalize provider responses into a common findings format and preserve provenance.
- Start without a database; keep storage replaceable so persistence can be added later.
- Keep API credentials on the backend and never expose them to browser code.

## The 12 investigation categories
| Category | Typical input | Planned findings |
|---|---|---|
| [Image OSINT](docs/categories/image-osint/README.md) | Image / image URL | Metadata, visual labels, possible reverse-image matches |
| [Email OSINT](docs/categories/email-osint/README.md) | Authorized email address | Domain mail configuration, verification signals, permitted breach-exposure notices |
| [Username OSINT](docs/categories/username-osint/README.md) | Public handle | Candidate public profiles and source links |
| [Social Media OSINT](docs/categories/social-media-osint/README.md) | Public profile/post URL | Permitted public profile and post metadata |
| [Website OSINT](docs/categories/website-osint/README.md) | Public URL / hostname | Technologies, headers, redirects, archive and reputation signals |
| [People OSINT](docs/categories/people-osint/README.md) | Narrow lawful public-record query | Public registry references; restricted/high-risk |
| [IP & Network OSINT](docs/categories/ip-network-osint/README.md) | Public IP / ASN | RDAP, ASN, approximate geolocation, reputation and observed services |
| [Domain OSINT](docs/categories/domain-osint/README.md) | Domain | RDAP, DNS, certificate names, optional reputation and historical DNS |
| [Business OSINT](docs/categories/business-osint/README.md) | Company name / ID | Registry profiles, filings and public place records |
| [Location OSINT](docs/categories/location-osint/README.md) | Public place / authorized media | Geocoding, map features, embedded GPS metadata |
| [Document OSINT](docs/categories/document-osint/README.md) | Authorized file upload | Metadata, extracted text, hashes, optional malware scan result |
| [Wireless OSINT](docs/categories/wireless-osint/README.md) | Public wireless identifier / authorized dataset | Public Wi-Fi observations and OUI/vendor context |

## How an investigation should work
1. The user selects a category and enters a target.
2. The backend validates and normalizes the target (Zod schemas; category-specific validators).
3. The investigation manager creates a temporary investigation record.
4. In automatic mode, the planner selects enabled providers that support the target. In manual mode, it runs only user-selected eligible modules.
5. A provider adapter calls the external API or local parser using backend-held credentials and provider-specific rate limits.
6. The normalizer converts provider-specific responses into common findings; correlation groups related observations without asserting identity or causation.
7. The UI displays results, source URLs, collection times, status, confidence and limitations.
8. The user can export JSON or PDF. The initial release does not provide durable accounts or saved investigation history.

## Planned technology stack
| Layer | Choice | Purpose |
|---|---|---|
| Frontend | React + CSS | Dashboard, category pages, investigation forms and findings |
| Backend | Node.js + Express | REST API and investigation orchestration |
| HTTP | Native `fetch` initially (Axios optional) | Provider API requests |
| Validation | Zod | Validate request bodies, query parameters and provider response shapes |
| Concurrency | `p-limit` or equivalent | Bound simultaneous provider calls and avoid overload |
| IP parsing | `ipaddr.js` | Parse IPv4/IPv6 and classify private, loopback, link-local and reserved ranges |
| PDF reports | PDFKit | Generate downloadable PDF reports from normalized findings |
| Initial storage | JavaScript `Map` / in-memory objects | Temporary active investigations; cleared on server restart/expiry |
| Automated tests | Node built-in `node:test` + `node:assert` | Initial unit and integration tests without adding a test framework dependency |
| Manual API testing | Thunder Client; Postman optional | Send requests, inspect responses, save request collections and test endpoint flows |
| AI-assisted testing | AI assistant as a test-design/review helper | Draft edge cases, sample payloads and test code; all generated tests must be run and checked by a human |

### What the supporting packages do
- **Zod:** checks that incoming data has the expected shape, such as a valid category and non-empty target. It does not prove that a target is safe or authorized; separate policy checks are required.
- **p-limit:** caps concurrent asynchronous jobs (for example, at most three provider requests at once). Provider-specific rate limits still apply.
- **ipaddr.js:** parses and classifies IP addresses. It supports SSRF protections but is not a complete network security boundary by itself.
- **PDFKit:** builds a PDF report from findings and source metadata.
- **Map:** stores temporary investigation objects by ID. It is simple for the first release, but data disappears on restart and does not support multi-instance deployments reliably.

## Testing approach
**Thunder Client is absolutely suitable for your day-to-day API testing.** It runs inside VS Code and lets you send GET/POST requests, set headers/body, inspect status codes and save collections. Postman can do the same and is useful if you prefer its collection/environment features. You do not need both; start with Thunder Client and add Postman only if it helps your workflow.

Manual tools and automated tests serve different purposes:
- **Thunder Client/Postman:** manually exercise routes such as `POST /api/investigations`, check status codes, validation errors and response JSON.
- **Node `node:test`:** automatically re-run tests for validators, target normalization, provider adapters, correlation and API routes. Start with Node's built-in runner; no Jest required initially.
- **AI-assisted testing:** ask an AI assistant to propose normal, boundary, malformed, timeout, rate-limit and security test cases; ask it to review test failures. AI output is a draft, not evidence. Run every test locally, inspect assertions and never send real secrets or sensitive target data to an AI tool.

Example commands (after the project is initialized):
```bash
node --test
```
A future package script can be `"test": "node --test"`. Use mocked provider responses in automated tests so tests do not depend on paid APIs, network availability or rate limits. Keep a small, separately controlled live smoke-test set for providers where permitted.

### Minimum test coverage
- Valid and invalid target formats for every category.
- Unknown category/provider and disabled provider handling.
- Missing API key, invalid key, quota exhaustion, timeout and malformed provider response.
- Partial success when one provider fails but another succeeds.
- Concurrency cap and provider-specific rate limits.
- SSRF cases: localhost, private/link-local/reserved IPs, DNS rebinding and redirects to blocked destinations.
- File upload size/type validation and safe parser failures.
- Secret redaction in logs and exports.
- In-memory expiry and behavior after server restart.
- JSON/PDF export escaping, source attribution and timestamps.

## API outline
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Health check |
| GET | `/api/categories` | List all 12 categories and status |
| GET | `/api/categories/:category` | Category details and enabled modules |
| GET | `/api/providers` | Provider catalog, access status and requirements (never return secret values) |
| POST | `/api/investigations` | Validate target and create investigation |
| POST | `/api/investigations/:id/run` | Run automatic or selected manual modules |
| GET | `/api/investigations/:id` | Read temporary investigation summary |
| GET | `/api/investigations/:id/findings` | Read normalized findings |
| GET | `/api/reports/:id/json` | Export JSON |
| POST | `/api/reports/:id/pdf` | Generate/download PDF |

See [API design](docs/api-design.md), [architecture](docs/architecture.md), and [responsible use](docs/responsible-use.md).

## API keys and configuration
- Platform-managed keys are configured only in backend environment variables or a secret manager.
- User-supplied keys, if supported, are accepted only over HTTPS, held in request/session-scoped memory, never written to disk, logs, browser storage or shared provider configuration, and discarded after the session/investigation expires.
- Never return keys from `/api/providers` or investigation responses. Redact authorization headers and query-string secrets from logs.
- `.env` must be ignored by Git. Commit `.env.example` with placeholder names only.
- Free tiers are not guaranteed to remain free; paid/restricted providers are optional and disabled until configured.

## Initial storage and access model
The first release is guest-first and has no database. Active investigations live in a bounded in-memory `Map` with TTL/expiry and maximum-size limits. A server restart clears them. Browser `localStorage` may hold harmless UI preferences only, never API keys or investigation secrets. Do not implement pretend signup/login or claim that investigations are permanently saved. Persistent accounts/history can be designed later with a real storage layer.

## Suggested repository structure
```text
TraceSphere/
├── README.md
├── package.json
├── .gitignore
├── .env.example
├── docs/
│   ├── architecture.md
│   ├── api-design.md
│   ├── responsible-use.md
│   └── categories/ (12 category README files)
├── frontend/
│   └── src/{components,pages,categories,services,hooks,styles}/
└── backend/
    └── src/
        ├── server.js
        ├── app.js
        ├── config/
        ├── routes/
        ├── controllers/
        ├── middleware/
        ├── services/
        ├── osint/{core,modules,integrations,analysis}/
        ├── storage/
        ├── reports/
        └── tests/
```

## Development milestones
1. **Foundation:** Express app, health/category/provider endpoints, validation, in-memory store, test harness.
2. **First working module:** Domain OSINT with RDAP and DNS, then certificate transparency.
3. **Investigation manager:** automatic/manual execution, bounded concurrency, partial failures and normalized findings.
4. **Dashboard and exports:** React category pages, findings view, JSON/PDF.
5. **Expand integrations:** add providers category by category after terms, access and safety review.
6. **Persistence (later):** database-backed history/accounts only when genuinely required.

## Status vocabulary
- `planned`: documented candidate, not implemented.
- `configured`: credentials/configuration supplied, not necessarily healthy.
- `available`: integration passed a real health/smoke check.
- `disabled`: unavailable, not authorized, or intentionally restricted.
- `error`: attempted and failed; show a safe, sanitized reason.

## Important disclaimer
TraceSphere is an investigation aid, not an attribution engine. A match, score, geolocation, technology fingerprint or reputation label is not proof. Every finding must retain its source, collection time and limitations. Use only public or explicitly authorized information and follow applicable law and provider terms.
