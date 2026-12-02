# TraceSphere

**A modular, API-powered OSINT investigation platform concept**

TraceSphere is designed to bring selected open-source intelligence (OSINT) lookups into one organized investigation workspace. It groups information by investigation category and presents observations with source attribution, collection timestamps, confidence notes and limitations.

> **Documentation scope:** TraceSphere is currently represented by its project design and documentation. Provider names and capabilities in this repository are candidate integrations, not claims that live integrations are already working. Availability, access requirements, pricing, quotas, regional coverage and permitted use must be checked with each provider.

## Purpose

OSINT research often involves consulting multiple public sources, each with different formats, coverage and limitations. TraceSphere proposes a consistent way to organize those observations so an investigator can review where information came from, when it was collected and how confidently it should be interpreted.

The platform is intended for lawful research, defensive security, education, self-audits and explicitly authorized investigations.

## Core capabilities described by the concept

- **12 investigation categories:** organize research around the type of target or information.
- **Automatic and manual selection:** automatic mode selects eligible sources; manual mode allows the investigator to choose permitted modules.
- **Normalized findings:** present provider observations in a common structure.
- **Source attribution:** retain provider names, source links and collection timestamps.
- **Confidence and limitations:** communicate uncertainty and avoid treating a match as proof.
- **Report-oriented results:** support structured JSON and PDF representations of investigation findings.
- **Responsible data handling:** protect credentials, minimize personal data and respect provider policies.

## The 12 investigation categories

| Category | Typical input | Information of interest |
|---|---|---|
| [Image OSINT](docs/categories/image-osint/README.md) | Image or image URL | Image metadata, visual labels, OCR and possible reverse-image matches |
| [Email OSINT](docs/categories/email-osint/README.md) | Authorized email address | Mail-domain configuration, verification signals and permitted exposure notices |
| [Username OSINT](docs/categories/username-osint/README.md) | Public username/handle | Candidate public profiles and source links |
| [Social Media OSINT](docs/categories/social-media-osint/README.md) | Public profile or post URL | Permitted public profile and post information |
| [Website OSINT](docs/categories/website-osint/README.md) | Public URL or hostname | Headers, technologies, redirects, archive and reputation signals |
| [People OSINT](docs/categories/people-osint/README.md) | Narrow lawful public-record query | Limited public-record references; high-risk and restricted |
| [IP & Network OSINT](docs/categories/ip-network-osint/README.md) | Public IP address or ASN | Registration, ASN, approximate geolocation and reputation context |
| [Domain OSINT](docs/categories/domain-osint/README.md) | Domain name | Registration, DNS, certificate and optional reputation information |
| [Business OSINT](docs/categories/business-osint/README.md) | Company name or registration ID | Public registry profiles, filings and business records |
| [Location OSINT](docs/categories/location-osint/README.md) | Public place or authorized media | Geocoding, map features and embedded location metadata |
| [Document OSINT](docs/categories/document-osint/README.md) | Authorized document upload | Metadata, extracted text, hashes and optional scan results |
| [Wireless OSINT](docs/categories/wireless-osint/README.md) | Public wireless identifier or authorized dataset | Public wireless observations and vendor context |

## Investigation workflow

1. **Define the scope:** select a category and provide an appropriate target.
2. **Validate the input:** check that the target is correctly formatted and appropriate for the selected category.
3. **Select information sources:** use automatic selection for eligible sources or manual selection for specific permitted modules.
4. **Collect observations:** obtain information from authorized APIs, public datasets or safe local analysis.
5. **Normalize findings:** organize different provider responses into a consistent structure.
6. **Review context:** examine sources, timestamps, confidence notes, provider status and limitations.
7. **Export findings:** represent the collected results in a structured report.

A provider failure should not erase findings collected successfully from other sources. Partial results and provider status should be made clear.

## How to interpret findings

TraceSphere is intended to organize observations, not to make unsupported conclusions.

- A username match is a lead, not proof that two accounts belong to the same person.
- An IP reputation score is a provider signal, not proof of malicious activity.
- Geolocation may be approximate or outdated.
- A technology fingerprint may be incomplete or incorrect.
- A public-record match may refer to a different person or organization.
- A breach-exposure notice does not establish current account compromise.

Each finding should retain, where available:
- Finding type and observed value
- Provider or source name
- Source URL or reference
- Collection timestamp
- Confidence or quality note
- Limitations and relevant context

## Conceptual architecture

TraceSphere is described as a client interface connected to a backend investigation service. The backend is responsible for validating requests, applying policy and safety checks, coordinating eligible information sources, normalizing observations and preparing report data.

The detailed design is documented in:
- [Architecture](docs/architecture.md)
- [API design](docs/api-design.md)
- [Responsible use and security](docs/responsible-use.md)

## Technology concepts

| Area | Proposed technology | Role in the design |
|---|---|---|
| User interface | React + CSS | Investigation workspace and results presentation |
| Application/API layer | Node.js + Express | Request handling and investigation coordination |
| Input validation | Zod | Validate request and data structures |
| HTTP requests | Native `fetch` | Communicate with permitted provider APIs |
| Concurrency control | `p-limit` or equivalent | Limit simultaneous provider requests |
| IP address handling | `ipaddr.js` | Classify IP address ranges as part of layered validation |
| Report generation | PDFKit | Produce PDF representations of findings |
| Initial temporary storage | In-memory JavaScript data structures | Hold temporary investigation records |

These technologies describe the proposed design, not a claim that the application is implemented.

## Provider status terminology

| Status | Meaning |
|---|---|
| `planned` | A candidate source or integration is documented but not implemented. |
| `configured` | Required credentials or configuration have been supplied; health is not yet confirmed. |
| `available` | The integration has passed a real health or smoke check. |
| `disabled` | The source is unavailable, unauthorized or intentionally restricted. |
| `error` | An attempted operation failed; only a safe, sanitized reason should be shown. |

## Responsible use and security

TraceSphere is intended to use public or explicitly authorized information only. It must not be used for stalking, doxxing, harassment, unauthorized profiling, credential theft, account takeover, covert tracking or bypassing access controls.

Important safeguards include:
- Keep API credentials on the backend; never expose them in browser code, logs, URLs or exports.
- Validate URLs and prevent server-side requests to private, loopback, reserved or cloud-metadata destinations.
- Restrict upload types and sizes; treat uploaded files as untrusted and never execute them.
- Minimize personal data and apply short retention periods.
- Respect provider terms, rate limits, platform rules and applicable law.
- Clearly label approximate, stale, inferred and unverified information.

See [Responsible Use and Security](docs/responsible-use.md) for the full principles.

## Important disclaimer

TraceSphere is an investigation aid, not an attribution engine or a source of definitive judgments. A match, score, location, technology fingerprint or reputation label is not proof of identity, ownership, compromise or wrongdoing. Investigators must verify important findings against their original sources and consider the limitations of each source.
