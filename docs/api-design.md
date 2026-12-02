# TraceSphere API Design (planned)

All endpoints are under `/api`. JSON request/response bodies use a consistent error shape. The API is guest-first; IDs refer to temporary in-memory records.

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/categories` | Return the 12 category definitions and status |
| GET | `/categories/:category` | Category description and enabled modules |
| GET | `/providers` | Provider metadata/status; never return key values |
| POST | `/investigations` | Validate target and create an investigation |
| POST | `/investigations/:id/run` | Run automatic or selected manual modules |
| GET | `/investigations/:id` | Read temporary investigation summary |
| GET | `/investigations/:id/findings` | Read normalized findings |
| GET | `/reports/:id/json` | Export JSON |
| POST | `/reports/:id/pdf` | Generate PDF report |

## Create investigation example
```json
{
  "category": "domain-osint",
  "target": "example.org",
  "mode": "automatic"
}
```
Manual mode may include `modules: ["rdap", "dns"]`. The server must reject unknown or disabled module IDs.

## Common finding shape
```json
{
  "type": "dns_record",
  "title": "MX record",
  "value": "mail.example.org",
  "source": {"provider": "dns-resolver", "url": "https://..."},
  "observedAt": "2026-11-01T12:00:00.000Z",
  "confidence": "medium",
  "limitations": []
}
```

## Error handling
Use 400 for invalid input, 404 for unknown/expired investigation, 409 for invalid state transitions, 413 for oversized uploads, 429 for request limits and 502/503 for provider failures. Return sanitized provider errors; do not leak stack traces, API keys or raw authorization headers. Partial provider failures should be represented in `providerRuns` while preserving successful findings.

## API testing
Thunder Client request collections should cover health, category listing, create/run/read, invalid category, malformed target, missing key, provider timeout and partial failure. Postman can be used instead or additionally. Automated route tests use `node:test` with mocked provider adapters.
