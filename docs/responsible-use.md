# TraceSphere Responsible Use and Security

TraceSphere is for lawful research, defensive security, education, self-audits and explicitly authorized investigations. Use public or authorized data only. Follow applicable law, platform rules and provider API terms.

## Core rules
- No stalking, doxxing, harassment, intimidation, unauthorized profiling or tracking.
- No bypassing authentication, paywalls, rate limits or access controls; no unauthorized scraping.
- No credential theft, password retrieval, phishing, account takeover or mailbox access. Breach checks must use provider-authorized exposure metadata only and never reveal passwords.
- People, social-media, location and wireless modules require heightened review and may be disabled by default.
- Minimize personal data; redact unnecessary fields; use short retention periods.
- Label approximate, stale, inferred and unverified observations. A match is not proof of identity or wrongdoing.

## API key handling
Keys live only on the backend (environment variables/secret manager). Never place keys in React code, browser storage, Git, logs, URLs or exports. User-supplied keys, if later supported, must be isolated per session, held only in memory and discarded at expiry. Redact authorization headers and secret query parameters.

## SSRF and network safety
For URL/website scanning: allow only supported schemes; resolve DNS; reject loopback, private, link-local, multicast, reserved and cloud metadata destinations; re-check every redirect and DNS resolution; restrict ports, response sizes and timeouts. Do not trust client-side validation alone. `ipaddr.js` assists classification but must be part of a layered defense.

## Upload safety
Enforce file type and size limits, inspect actual file signatures, use safe parsers, avoid executing files/macros/scripts, isolate parsing where possible, and delete temporary uploads.

## Storage and logs
Initial investigations are held in bounded in-memory storage with expiry and disappear on restart. Do not claim durable history or accounts. Logs should contain request IDs, module IDs, sanitized status and timings—not API keys, full sensitive targets or unnecessary personal data.

## Evidence quality
Every finding should include provider/source, source URL where available, collection timestamp, observed value, confidence/quality note and limitations. Preserve conflicting observations rather than silently choosing one.
