# Email OSINT

## Overview
Email OSINT is one of TraceSphere's proposed investigation categories. It organizes relevant public-source observations into a single, source-attributed view. It is intended for lawful research, defensive security, education, self-audits and explicitly authorized investigations.

## Accepted input
An email address the user owns or is authorized to investigate. Use only information that is public or that you are authorized to examine.

## Information this category may provide
Email syntax and domain context, mail-server configuration, SPF/DKIM/DMARC signals, publicly documented verification indicators and provider-authorized breach-exposure notices.

## Candidate information sources
The following are candidate sources or tools described for this category. They are not a statement that an integration is currently implemented, enabled, free or available. Access, coverage, pricing, quotas and permitted use must be confirmed with each provider.

| Tool / API | What it does | Expected findings |
|---|---|---|
| **Hunter.io API** | Domain search and email verification | Publicly indexed business email patterns, source references, verification status, and confidence. |
| **Have I Been Pwned API** | Authorized breach-exposure lookup | Breach names and dates associated with an address where provider policy permits; never retrieve passwords. |
| **DNS-over-HTTPS / DNS resolver** | Check domain mail configuration | MX, SPF, DKIM selector presence when queried, and DMARC policy records. |
| **Gravatar public profile endpoint (optional)** | Check public profile association | Public avatar/profile presence only; treat matches as weak signals. |

## Understanding the results
An address being deliverable or appearing in an exposure notice does not prove account ownership or current compromise. Provider coverage and verification methods vary.

Each observation should be presented with its source/provider, source URL where available, collection time, observed value and relevant confidence or quality notes. Conflicting observations should remain visible rather than being silently resolved.

## Privacy and responsible use
Never attempt mailbox login, password reset, phishing, credential stuffing or mailbox access. Exposure checks must not reveal passwords or secret credentials.

Only collect the minimum information needed for the stated purpose. Respect provider terms, platform rules and applicable law. Do not bypass authentication, access controls or rate limits.
