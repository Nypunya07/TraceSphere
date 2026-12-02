# IP & Network OSINT

## Overview
IP & Network OSINT is one of TraceSphere's proposed investigation categories. It organizes relevant public-source observations into a single, source-attributed view. It is intended for lawful research, defensive security, education, self-audits and explicitly authorized investigations.

## Accepted input
A public IPv4/IPv6 address, ASN, or authorized network indicator. Use only information that is public or that you are authorized to examine.

## Information this category may provide
IP registration and allocation, ASN and network organization, approximate geolocation, abuse/reputation reports, observed internet-facing services and scanner/noise context where available.

## Candidate information sources
The following are candidate sources or tools described for this category. They are not a statement that an integration is currently implemented, enabled, free or available. Access, coverage, pricing, quotas and permitted use must be confirmed with each provider.

| Tool / API | What it does | Expected findings |
|---|---|---|
| **RDAP / RIR RDAP services** | Registration and allocation lookup | Network range, registry, organization, abuse contact if published, registration events. |
| **IPinfo API** | IP geolocation and ASN context | Approximate country/region, ASN, organization and privacy flags depending on plan. |
| **AbuseIPDB API** | Abuse reputation lookup | Confidence score, report count, last reported date and categories. |
| **Shodan API** | Internet-exposed service observations | Observed ports, banners, product/version hints and last-seen timestamps where licensed. |
| **GreyNoise Community/Enterprise API** | Internet scanner/noise context | Whether an IP is observed scanning, classification and related metadata subject to plan. |
| **VirusTotal IP endpoint** | Reputation and relationship lookup | Detection/reputation signals and related infrastructure where available. |

## Understanding the results
IP geolocation is approximate. Addresses may be shared, reassigned or used by VPNs, proxies and cloud services. Reputation scores reflect provider data and are not proof of malicious activity.

Each observation should be presented with its source/provider, source URL where available, collection time, observed value and relevant confidence or quality notes. Conflicting observations should remain visible rather than being silently resolved.

## Privacy and responsible use
Do not scan or probe networks as part of passive OSINT. Treat geolocation and reputation as contextual indicators, not proof of identity or wrongdoing.

Only collect the minimum information needed for the stated purpose. Respect provider terms, platform rules and applicable law. Do not bypass authentication, access controls or rate limits.
