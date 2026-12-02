# Business OSINT

**Status:** Planned design. No provider in this document should be assumed implemented or enabled.

## Purpose and accepted input
Business OSINT accepts: **Company name, registration number, or official website**. Only use data that is public or that you are authorized to investigate. The backend validates and normalizes input before any module runs.

## Planned tools and APIs
| Tool / API | What it does | Expected findings |
|---|---|---|
| **OpenCorporates API** | Cross-jurisdiction company search | Legal name, company number, jurisdiction, status and officer/registered-office fields when public. |
| **Official company registry APIs (jurisdiction-specific)** | Authoritative registry lookup | Registration status, incorporation date, filings and official record identifiers. |
| **SEC EDGAR APIs** | US public-company filings | CIK, filing dates, forms, company facts and filing URLs. |
| **Companies House API (UK)** | UK company and filing lookup | Company profile, status, officers and filing history where public. |
| **OpenStreetMap Nominatim (optional)** | Resolve public business address/place candidates | Place names, categories and coordinates subject to usage policy. |

## Tool integration notes
### OpenCorporates API
- **Purpose:** Cross-jurisdiction company search.
- **Expected findings:** Legal name, company number, jurisdiction, status and officer/registered-office fields when public.
- **Integration note:** Build a backend adapter; confirm current API documentation, authentication, pricing, quotas, regional coverage and permitted use before coding.
### Official company registry APIs (jurisdiction-specific)
- **Purpose:** Authoritative registry lookup.
- **Expected findings:** Registration status, incorporation date, filings and official record identifiers.
- **Integration note:** Build a backend adapter; confirm current API documentation, authentication, pricing, quotas, regional coverage and permitted use before coding.
### SEC EDGAR APIs
- **Purpose:** US public-company filings.
- **Expected findings:** CIK, filing dates, forms, company facts and filing URLs.
- **Integration note:** Build a backend adapter; confirm current API documentation, authentication, pricing, quotas, regional coverage and permitted use before coding.
### Companies House API (UK)
- **Purpose:** UK company and filing lookup.
- **Expected findings:** Company profile, status, officers and filing history where public.
- **Integration note:** Build a backend adapter; confirm current API documentation, authentication, pricing, quotas, regional coverage and permitted use before coding.
### OpenStreetMap Nominatim (optional)
- **Purpose:** Resolve public business address/place candidates.
- **Expected findings:** Place names, categories and coordinates subject to usage policy.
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
  "category": "business-osint",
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
Clearly distinguish similarly named entities. Do not expose private owner data or infer sensitive characteristics. Registry coverage varies by country.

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
