# TraceSphere API Design

This document describes the proposed API surface for the TraceSphere concept. It is an interface reference, not evidence that the endpoints are currently implemented. All endpoints are grouped under `/api` and use JSON request/response bodies unless otherwise stated.

## Endpoint overview

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Report service health |
| GET | `/api/categories` | List the 12 investigation categories and their status |
| GET | `/api/categories/:category` | Return category information and eligible modules |
| GET | `/api/providers` | Return provider metadata, requirements and status; never return secret values |
| POST | `/api/investigations` | Validate a target and create an investigation record |
| POST | `/api/investigations/:id/run` | Run eligible modules in automatic or manual mode |
| GET | `/api/investigations/:id` | Retrieve an investigation summary |
| GET | `/api/investigations/:id/findings` | Retrieve normalized findings |
| GET | `/api/reports/:id/json` | Represent findings as JSON |
| POST | `/api/reports/:id/pdf` | Generate a PDF report |

## Investigation request

An example request for a domain investigation:

```json
{
  "category": "domain-osint",
  "target": "example.org",
  "mode": "automatic"
}
```

Manual mode may specify module identifiers, for example `["rdap", "dns"]`. The server must reject unknown, disabled or ineligible module identifiers.

## Common finding structure

The following is an illustrative structure, not a real provider result:

```json
{
  "type": "dns_record",
  "title": "MX record",
  "value": "mail.example.org",
  "source": {
    "provider": "dns-resolver",
    "url": "https://provider.example/reference"
  },
  "observedAt": "2026-11-01T12:00:00.000Z",
  "confidence": "medium",
  "limitations": []
}
```

## Response and error principles

Responses should communicate validation failures, unavailable or expired investigation records, oversized uploads, request limits and provider errors using appropriate HTTP status codes.

Provider errors must be sanitized. Responses must not expose stack traces, API keys, authorization headers or other secrets. If one provider fails while others succeed, the response should preserve successful findings and report the failed provider separately.

## Investigation status

Provider status should use the shared vocabulary documented in the main README:
- `planned`
- `configured`
- `available`
- `disabled`
- `error`

A provider should be marked `available` only after a real health or smoke check. A configured credential alone is not proof of availability.
