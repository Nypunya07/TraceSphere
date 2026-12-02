# Domain OSINT

**Status:** Planned design. No provider in this document should be assumed implemented or enabled.

## Purpose and accepted input
Domain OSINT accepts: **Domain name (normalized, validated)**. Only use data that is public or that you are authorized to investigate. The backend validates and normalizes input before any module runs.

## Planned tools and APIs
| Tool / API | What it does | Expected findings |
|---|---|---|
| **RDAP (ICANN and registry/RIR endpoints)** | Domain registration lookup | Registrar, creation/expiry/update dates, status codes, nameservers and publicly available registrant fields. |
| **DNS-over-HTTPS (Cloudflare/Google) or dns/promises** | Resolve common DNS records | A, AAAA, MX, NS, TXT, CNAME and selected CAA records. |
| **crt.sh Certificate Transparency search** | Discover certificate names | Certificate subjects/SAN hostnames, issuer, validity dates and possible subdomains. |
| **SecurityTrails API (optional paid)** | Historical DNS and subdomain intelligence | Historical DNS records, discovered subdomains and related infrastructure subject to plan. |
| **VirusTotal domain endpoint** | Domain reputation and passive relationships | Reputation, detections, categories and available resolutions/URLs. |
| **URLScan.io API** | Analyze a public site associated with the domain | Page metadata, contacted hosts, redirects, screenshot and technology observations. |

## Tool integration notes
### RDAP (ICANN and registry/RIR endpoints)
- **Purpose:** Domain registration lookup.
- **Expected findings:** Registrar, creation/expiry/update dates, status codes, nameservers and publicly available registrant fields.
- **Integration note:** Build a backend adapter; confirm current API documentation, authentication, pricing, quotas, regional coverage and permitted use before coding.
### DNS-over-HTTPS (Cloudflare/Google) or dns/promises
- **Purpose:** Resolve common DNS records.
- **Expected findings:** A, AAAA, MX, NS, TXT, CNAME and selected CAA records.
- **Integration note:** Build a backend adapter; confirm current API documentation, authentication, pricing, quotas, regional coverage and permitted use before coding.
### crt.sh Certificate Transparency search
- **Purpose:** Discover certificate names.
- **Expected findings:** Certificate subjects/SAN hostnames, issuer, validity dates and possible subdomains.
- **Integration note:** Build a backend adapter; confirm current API documentation, authentication, pricing, quotas, regional coverage and permitted use before coding.
### SecurityTrails API (optional paid)
- **Purpose:** Historical DNS and subdomain intelligence.
- **Expected findings:** Historical DNS records, discovered subdomains and related infrastructure subject to plan.
- **Integration note:** Build a backend adapter; confirm current API documentation, authentication, pricing, quotas, regional coverage and permitted use before coding.
### VirusTotal domain endpoint
- **Purpose:** Domain reputation and passive relationships.
- **Expected findings:** Reputation, detections, categories and available resolutions/URLs.
- **Integration note:** Build a backend adapter; confirm current API documentation, authentication, pricing, quotas, regional coverage and permitted use before coding.
### URLScan.io API
- **Purpose:** Analyze a public site associated with the domain.
- **Expected findings:** Page metadata, contacted hosts, redirects, screenshot and technology observations.
- **Integration note:** Build a backend adapter; confirm current API documentation, authentication, pricing, quotas, regional coverage and permitted use before coding.

## Investigation workflow
1. Validate the input for this category; reject malformed or unsupported targets with a clear error.
2. Determine eligible providers from the server-side provider registry. Check whether each is configured, enabled, permitted and within quota.
3. In **automatic mode**, select all safe, enabled modules relevant to this target. In **manual mode**, run only the modules selected by the user and reject unknown/disabled module IDs.
4. Execute provider adapters on the backend. Apply timeouts, bounded concurrency, provider-specific rate limits and response-size limits.
5. Convert provider-specific responses into the common finding schema. Preserve source URL, provider name, collection timestamp and raw-response reference only when safe.
6. Correlate related observations carefully. Do not turn similarity into identity or certainty.
7. Return partial results if one provider fails; show each provider's status separately.
8. Allow JSON/PDF export with provenance and limitations.

## Example output (illustrative, not a real lookup)
```json
{
  "investigationId": "inv_example",
  "category": "domain-osint",
  "target": "<redacted-or-example-target>",
  "status": "completed_with_warnings",
  "collectedAt": "2026-11-01T12:00:00.000Z",
  "findings": [
    {
      "type": "example_observation",
      "title": "Example finding (illustrative only)",
      "value": "Provider-specific value would appear here",
      "source": {"provider": "example-provider", "url": "https://provider.example/reference"},
      "observedAt": "2026-11-01T12:00:00.000Z",
      "confidence": "low",
      "limitations": ["Illustrative schema; no live provider lookup has been performed"]
    }
  ],
  "providerRuns": [
    {"provider": "example-provider", "status": "planned", "durationMs": null}
  ]
}
```

## Expected user-facing result sections
- **Summary:** target, run time, mode and overall status.
- **Findings:** normalized observations grouped by type, with source and timestamp.
- **Provider status:** available, skipped, rate-limited, timed out or error.
- **Confidence and limitations:** explain uncertainty; avoid unsupported conclusions.
- **Export:** JSON and PDF generated from the same normalized record.

## Testing details
Use Thunder Client in VS Code to manually call the category/investigation endpoints. Postman is an optional alternative for request collections and environments. Automated tests initially use Node's built-in `node:test` and `node:assert`.

Minimum category-specific tests:
- Valid, invalid, empty and boundary-case target inputs.
- Automatic mode selects only enabled and eligible modules.
- Manual mode runs only requested module IDs and rejects unknown/disabled IDs.
- Provider success, empty result, malformed response, timeout, 401/403, 429 and 5xx responses.
- One provider failing does not erase successful findings from other providers.
- Normalization preserves source, timestamps and limitations and does not leak API keys.
- Export contains only authorized, sanitized findings.

AI-assisted testing can be used to draft additional test cases, mock responses and explain failures. Treat AI output as suggestions: run tests locally, inspect assertions and independently verify security-sensitive cases. Never provide real API keys or sensitive personal data to an AI assistant.

## Safety, privacy and limitations
First end-to-end milestone. Start with RDAP + DNS, then add CT and optional reputation providers. Subdomains are leads; validate before presenting them as active.

Additional safeguards: keep credentials on the backend; redact secrets; enforce request/file limits; log provider IDs and sanitized status rather than sensitive payloads; respect provider terms and rate limits. Do not scrape sites or bypass authentication when an API is unavailable.

## Implementation checklist
- [ ] Define target schema and category-specific normalization.
- [ ] Add provider adapters behind a shared interface.
- [ ] Add provider configuration/status reporting without exposing secrets.
- [ ] Add timeout, concurrency and rate-limit handling.
- [ ] Add unit tests with mocked provider responses.
- [ ] Add Thunder Client request examples for successful and error cases.
- [ ] Verify API terms, pricing, quotas and access before enabling a provider.
- [ ] Mark a provider `available` only after a real smoke test.
