# Username OSINT

## Overview
Username OSINT is one of TraceSphere's proposed investigation categories. It organizes relevant public-source observations into a single, source-attributed view. It is intended for lawful research, defensive security, education, self-audits and explicitly authorized investigations.

## Accepted input
A public username or handle. Use only information that is public or that you are authorized to examine.

## Information this category may provide
Potential public account matches, profile URLs, public profile fields and publicly visible posts or repositories where platform rules permit.

## Candidate information sources
The following are candidate sources or tools described for this category. They are not a statement that an integration is currently implemented, enabled, free or available. Access, coverage, pricing, quotas and permitted use must be confirmed with each provider.

| Tool / API | What it does | Expected findings |
|---|---|---|
| **GitHub REST API** | Search public GitHub users and repositories | Account URL, public profile fields, public repository names, creation date where exposed. |
| **Reddit API** | Search public Reddit accounts/content within API rules | Public profile metadata and public posts/comments where permitted. |
| **Mastodon public API** | Check a supplied instance for a public account | Public profile fields and account URL on that instance. |
| **Sherlock (optional local adapter)** | Candidate username presence checks | Possible profile URLs across supported sites; false positives expected and must be verified. |

## Understanding the results
Username reuse is common. Similar handles or matching profile images do not prove that accounts belong to the same person. Automated presence checks can produce false positives.

Each observation should be presented with its source/provider, source URL where available, collection time, observed value and relevant confidence or quality notes. Conflicting observations should remain visible rather than being silently resolved.

## Privacy and responsible use
No password guessing, account takeover, private-profile access or mass scraping. Treat each match as an unverified lead.

Only collect the minimum information needed for the stated purpose. Respect provider terms, platform rules and applicable law. Do not bypass authentication, access controls or rate limits.
