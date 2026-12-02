# Location OSINT

**Status:** Planned design. No provider in this document should be assumed implemented or enabled.

## Purpose and accepted input
Location OSINT accepts: **A public place/address or an authorized image/document with location data**. Only use data that is public or that you are authorized to investigate. The backend validates and normalizes input before any module runs.

## Planned tools and APIs
| Tool / API | What it does | Expected findings |
|---|---|---|
| **OpenStreetMap Nominatim** | Geocode/reverse-geocode addresses | Candidate place/address, coordinates and OSM reference; obey rate limits and attribution. |
| **GeoNames API** | Place-name and geographic hierarchy lookup | Place candidates, country/admin divisions, population where supplied. |
| **ExifTool** | Extract embedded geolocation from user-provided media | GPS latitude/longitude, altitude, capture timestamp if present. |
| **Overpass API** | Query selected public OSM features | Nearby mapped amenities, roads and named features within bounded query areas. |
| **MapLibre + OpenStreetMap tiles** | Display results on a map | Visual pins and source attribution; tile policy and caching rules apply. |

## Tool integration notes
### OpenStreetMap Nominatim
- **Purpose:** Geocode/reverse-geocode addresses.
- **Expected findings:** Candidate place/address, coordinates and OSM reference; obey rate limits and attribution.
- **Integration note:** Build a backend adapter; confirm current API documentation, authentication, pricing, quotas, regional coverage and permitted use before coding.
### GeoNames API
- **Purpose:** Place-name and geographic hierarchy lookup.
- **Expected findings:** Place candidates, country/admin divisions, population where supplied.
- **Integration note:** Build a backend adapter; confirm current API documentation, authentication, pricing, quotas, regional coverage and permitted use before coding.
### ExifTool
- **Purpose:** Extract embedded geolocation from user-provided media.
- **Expected findings:** GPS latitude/longitude, altitude, capture timestamp if present.
- **Integration note:** Build a backend adapter; confirm current API documentation, authentication, pricing, quotas, regional coverage and permitted use before coding.
### Overpass API
- **Purpose:** Query selected public OSM features.
- **Expected findings:** Nearby mapped amenities, roads and named features within bounded query areas.
- **Integration note:** Build a backend adapter; confirm current API documentation, authentication, pricing, quotas, regional coverage and permitted use before coding.
### MapLibre + OpenStreetMap tiles
- **Purpose:** Display results on a map.
- **Expected findings:** Visual pins and source attribution; tile policy and caching rules apply.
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
  "category": "location-osint",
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
No live tracking, stalking, or locating a person from private data. Coordinates may be missing, spoofed, stale or imprecise; show uncertainty.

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
