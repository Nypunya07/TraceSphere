# Business OSINT

## Overview
Business OSINT is one of TraceSphere's proposed investigation categories. It organizes relevant public-source observations into a single, source-attributed view. It is intended for lawful research, defensive security, education, self-audits and explicitly authorized investigations.

## Accepted input
Company name, registration number, or official website. Use only information that is public or that you are authorized to examine.

## Information this category may provide
Business identity and registration information, public filings, declared business activities, public addresses and source references.

## Candidate information sources
The following are candidate sources or tools described for this category. They are not a statement that an integration is currently implemented, enabled, free or available. Access, coverage, pricing, quotas and permitted use must be confirmed with each provider.

| Tool / API | What it does | Expected findings |
|---|---|---|
| **OpenCorporates API** | Cross-jurisdiction company search | Legal name, company number, jurisdiction, status and officer/registered-office fields when public. |
| **Official company registry APIs (jurisdiction-specific)** | Authoritative registry lookup | Registration status, incorporation date, filings and official record identifiers. |
| **SEC EDGAR APIs** | US public-company filings | CIK, filing dates, forms, company facts and filing URLs. |
| **Companies House API (UK)** | UK company and filing lookup | Company profile, status, officers and filing history where public. |
| **OpenStreetMap Nominatim (optional)** | Resolve public business address/place candidates | Place names, categories and coordinates subject to usage policy. |

## Understanding the results
Registry coverage and field availability vary by jurisdiction. Similar company names must not be treated as the same entity without corroboration. Public records may be outdated or incomplete.

Each observation should be presented with its source/provider, source URL where available, collection time, observed value and relevant confidence or quality notes. Conflicting observations should remain visible rather than being silently resolved.

## Privacy and responsible use
Clearly distinguish similarly named entities. Do not expose private owner data or infer sensitive characteristics.

Only collect the minimum information needed for the stated purpose. Respect provider terms, platform rules and applicable law. Do not bypass authentication, access controls or rate limits.
