# Domain OSINT

## Overview
Domain OSINT is one of TraceSphere's proposed investigation categories. It organizes relevant public-source observations into a single, source-attributed view. It is intended for lawful research, defensive security, education, self-audits and explicitly authorized investigations.

## Accepted input
A validated domain name. Use only information that is public or that you are authorized to examine.

## Information this category may provide
Domain registration and registrar details, DNS records, name servers, mail configuration, certificate-transparency observations, historical DNS and reputation signals where supported.

## Candidate information sources
The following are candidate sources or tools described for this category. They are not a statement that an integration is currently implemented, enabled, free or available. Access, coverage, pricing, quotas and permitted use must be confirmed with each provider.

| Tool / API | What it does | Expected findings |
|---|---|---|
| **RDAP (ICANN and registry/RIR endpoints)** | Domain registration lookup | Registrar, creation/expiry/update dates, status codes, nameservers and publicly available registrant fields. |
| **DNS-over-HTTPS (Cloudflare/Google) or dns/promises** | Resolve common DNS records | A, AAAA, MX, NS, TXT, CNAME and selected CAA records. |
| **crt.sh Certificate Transparency search** | Discover certificate names | Certificate subjects/SAN hostnames, issuer, validity dates and possible subdomains. |
| **SecurityTrails API (optional paid)** | Historical DNS and subdomain intelligence | Historical DNS records, discovered subdomains and related infrastructure subject to plan. |
| **VirusTotal domain endpoint** | Domain reputation and passive relationships | Reputation, detections, categories and available resolutions/URLs. |
| **URLScan.io API** | Analyze a public site associated with the domain | Page metadata, contacted hosts, redirects, screenshot and technology observations. |

## Understanding the results
Registration privacy can hide registrant details. DNS and certificate records may be historical, stale or incomplete. A discovered subdomain is a lead and does not prove that a host is currently active.

Each observation should be presented with its source/provider, source URL where available, collection time, observed value and relevant confidence or quality notes. Conflicting observations should remain visible rather than being silently resolved.

## Privacy and responsible use
Use public domain information only. Validate discovered hostnames before drawing conclusions and distinguish current records from historical observations.

Only collect the minimum information needed for the stated purpose. Respect provider terms, platform rules and applicable law. Do not bypass authentication, access controls or rate limits.
