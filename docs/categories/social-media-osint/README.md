# Social Media OSINT

## Overview
Social Media OSINT is one of TraceSphere's proposed investigation categories. It organizes relevant public-source observations into a single, source-attributed view. It is intended for lawful research, defensive security, education, self-audits and explicitly authorized investigations.

## Accepted input
A public profile URL, public handle, or public post URL. Use only information that is public or that you are authorized to examine.

## Information this category may provide
Public profile or channel fields, public posts, publication timestamps, engagement counts and source URLs within each platform's permitted API scope.

## Candidate information sources
The following are candidate sources or tools described for this category. They are not a statement that an integration is currently implemented, enabled, free or available. Access, coverage, pricing, quotas and permitted use must be confirmed with each provider.

| Tool / API | What it does | Expected findings |
|---|---|---|
| **Official platform APIs (e.g. YouTube Data API, Reddit API, Mastodon API)** | Retrieve permitted public content and metadata | Public profile/channel details, public posts, timestamps, engagement counts, and source URLs within scopes. |
| **Meta Graph API** | Access eligible Facebook/Instagram assets with granted permissions | Only data permitted by the app review, account roles, and granted scopes. |
| **X API** | Optional public post/user lookup | Public post/profile fields allowed by the active plan and endpoint access. |
| **Licensed social-listening provider (optional)** | Cross-platform public-content discovery | Provider-indexed mentions and trends with source links and coverage limitations. |

## Understanding the results
Platform APIs expose different fields and historical coverage. Deleted, private or restricted content is not available through authorized public access. Engagement metrics can change.

Each observation should be presented with its source/provider, source URL where available, collection time, observed value and relevant confidence or quality notes. Conflicting observations should remain visible rather than being silently resolved.

## Privacy and responsible use
No access to private messages, login-protected content or covert monitoring. Do not bypass platform controls or scrape where prohibited.

Only collect the minimum information needed for the stated purpose. Respect provider terms, platform rules and applicable law. Do not bypass authentication, access controls or rate limits.
