# TraceSphere Responsible Use and Security

TraceSphere is intended for lawful research, defensive security, education, self-audits and explicitly authorized investigations. Use public or authorized data only. Follow applicable law, platform rules and provider API terms.

## Core principles

- Do not use TraceSphere for stalking, doxxing, harassment, intimidation, unauthorized profiling or tracking.
- Do not bypass authentication, paywalls, rate limits or access controls. Do not perform unauthorized scraping.
- Do not attempt credential theft, password retrieval, phishing, account takeover or mailbox access.
- Use breach-exposure services only according to their authorized access rules and never retrieve or display passwords.
- Apply heightened review to people, social-media, location and wireless investigations; these categories may be restricted or disabled by default.
- Minimize personal data, redact unnecessary fields and use short retention periods.
- Label approximate, stale, inferred and unverified observations. A match is not proof of identity or wrongdoing.

## API credentials and provider access

Credentials belong on the backend in environment variables or a secret manager. Never place keys in frontend code, browser storage, Git, logs, URLs or exported reports. If user-supplied keys are supported, isolate them to the relevant session, avoid persistent storage and discard them when the session expires. Redact authorization headers and secret query parameters.

Provider access must respect current API terms, scopes, pricing, quotas, regional restrictions and rate limits. Do not assume that a free tier or endpoint will remain available.

## URL and network safety

For URL or website analysis:
- Allow only supported URL schemes.
- Resolve and validate destinations before making server-side requests.
- Block loopback, private, link-local, multicast, reserved and cloud-metadata destinations.
- Re-check DNS results and every redirect destination.
- Restrict ports, response sizes and request timeouts.
- Do not rely on client-side validation alone.

IP parsing libraries can assist classification but are only one part of a layered defense.

## File and upload safety

Enforce file type and size limits, inspect actual file signatures, use safe parsers and avoid executing uploaded files, macros or scripts. Isolate parsing where possible and delete temporary uploads when no longer needed.

## Storage, retention and logs

The initial design uses bounded in-memory investigation records with expiry; records disappear when the server restarts. Do not describe this as durable investigation history or permanent account storage.

Logs should contain request IDs, module IDs, sanitized status and timings—not API keys, full sensitive targets or unnecessary personal data.

## Evidence quality and interpretation

Where available, each finding should include:
- Provider or source name
- Source URL or reference
- Collection timestamp
- Observed value
- Confidence or quality note
- Limitations and relevant context

Preserve conflicting observations rather than silently choosing one. Provider scores, geolocation, technology fingerprints and matching records are indicators for review, not proof of identity, ownership, compromise or wrongdoing.
