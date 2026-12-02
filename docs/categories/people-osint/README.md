# People OSINT

## Overview
People OSINT is one of TraceSphere's proposed investigation categories. It organizes relevant public-source observations into a single, source-attributed view. It is intended for lawful research, defensive security, education, self-audits and explicitly authorized investigations.

## Accepted input
A narrowly defined, lawful public-interest or self-audit query. Use only information that is public or that you are authorized to examine.

## Information this category may provide
Limited references to legally public records, public corporate roles and source pages relevant to a narrowly scoped query.

## Candidate information sources
The following are candidate sources or tools described for this category. They are not a statement that an integration is currently implemented, enabled, free or available. Access, coverage, pricing, quotas and permitted use must be confirmed with each provider.

| Tool / API | What it does | Expected findings |
|---|---|---|
| **OpenCorporates API** | Search public company officer/director records where available | Public corporate roles, company names, jurisdiction and source references. |
| **Official government/public-record APIs** | Query specific legally public registries | Registry-specific public records and filing references; availability varies by jurisdiction. |
| **Search API (licensed provider)** | Find public pages matching a query | Public URLs/snippets only, with source and timestamp. |
| **User-supplied public URLs** | Analyze sources selected by the investigator | Extracted public facts with provenance; no speculative identity linking. |

## Understanding the results
High-risk category. A name match is not proof of identity. Public records can be incomplete or refer to different people. Sensitive personal details should not be aggregated into dossiers.

Each observation should be presented with its source/provider, source URL where available, collection time, observed value and relevant confidence or quality notes. Conflicting observations should remain visible rather than being silently resolved.

## Privacy and responsible use
Restricted by default pending privacy review. No doxxing, stalking, sensitive-trait inference, private contact discovery or bulk profiling. Minimize and redact personal data.

Only collect the minimum information needed for the stated purpose. Respect provider terms, platform rules and applicable law. Do not bypass authentication, access controls or rate limits.
