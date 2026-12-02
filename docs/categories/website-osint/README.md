# Website OSINT

## Overview
Website OSINT is one of TraceSphere's proposed investigation categories. It organizes relevant public-source observations into a single, source-attributed view. It is intended for lawful research, defensive security, education, self-audits and explicitly authorized investigations.

## Accepted input
A public website URL or hostname. Use only information that is public or that you are authorized to examine.

## Information this category may provide
Page title and metadata, HTTP headers, redirect behavior, TLS certificate details, technology fingerprints, archived captures, URL reputation and publicly observable page resources.

## Candidate information sources
The following are candidate sources or tools described for this category. They are not a statement that an integration is currently implemented, enabled, free or available. Access, coverage, pricing, quotas and permitted use must be confirmed with each provider.

| Tool / API | What it does | Expected findings |
|---|---|---|
| **Wappalyzer API** | Technology fingerprinting | Possible CMS, frameworks, analytics, hosting and server-side technologies; fingerprints can be wrong. |
| **URLScan.io API** | Submit or retrieve a public URL scan | Page title, screenshot, outbound requests, contacted domains/IPs, certificate and technology observations. |
| **VirusTotal API** | URL/domain reputation lookup | Detection counts, reputation signals, passive DNS/certificate context where available. |
| **Internet Archive Wayback CDX API** | Find archived captures | Capture timestamps, original URLs, status and MIME metadata. |
| **HTTP/TLS inspection (Node fetch + TLS APIs)** | Basic response and certificate inspection | Status, headers, redirect chain, TLS certificate dates/issuer; strict SSRF protections required. |

## Understanding the results
Technology fingerprints can be inaccurate or outdated. Archive coverage is incomplete. A reputation result is a provider signal, not a definitive safety verdict.

Each observation should be presented with its source/provider, source URL where available, collection time, observed value and relevant confidence or quality notes. Conflicting observations should remain visible rather than being silently resolved.

## Privacy and responsible use
Only examine public targets where authorized. Server-side requests must block private, loopback, link-local, reserved and cloud-metadata destinations, including after redirects and DNS changes.

Only collect the minimum information needed for the stated purpose. Respect provider terms, platform rules and applicable law. Do not bypass authentication, access controls or rate limits.
