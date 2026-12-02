# Wireless OSINT

## Overview
Wireless OSINT is one of TraceSphere's proposed investigation categories. It organizes relevant public-source observations into a single, source-attributed view. It is intended for lawful research, defensive security, education, self-audits and explicitly authorized investigations.

## Accepted input
A publicly documented wireless identifier or an authorized dataset. Use only information that is public or that you are authorized to examine.

## Information this category may provide
Publicly contributed SSID/BSSID observations, approximate observation locations, encryption labels, observation dates, MAC vendor-prefix information and relevant public regulatory records.

## Candidate information sources
The following are candidate sources or tools described for this category. They are not a statement that an integration is currently implemented, enabled, free or available. Access, coverage, pricing, quotas and permitted use must be confirmed with each provider.

| Tool / API | What it does | Expected findings |
|---|---|---|
| **WiGLE API** | Search its contributed wireless-network database | SSID/BSSID observations, approximate coordinates, encryption labels and observation dates subject to API access. |
| **Manufacturer/OUI database (IEEE registry or maintained dataset)** | Resolve MAC address vendor prefix | Possible manufacturer associated with an OUI; randomized MACs and reassignment limit confidence. |
| **Public regulatory datasets (where applicable)** | Look up licensed public radio/site records | Publicly registered station/site details and frequencies where jurisdiction publishes them. |
| **User-supplied capture parser (future, restricted)** | Parse authorized wireless survey exports | Observed SSIDs/BSSIDs, channel, signal and security mode from user-owned captures. |

## Understanding the results
Community-contributed observations may be stale or imprecise. MAC randomization and reassignment reduce vendor attribution confidence. A recorded access point does not prove current presence.

Each observation should be presented with its source/provider, source URL where available, collection time, observed value and relevant confidence or quality notes. Conflicting observations should remain visible rather than being silently resolved.

## Privacy and responsible use
No deauthentication, packet interception, credential capture, private-network wardriving or attempts to join networks. Use only authorized survey datasets and follow provider terms.

Only collect the minimum information needed for the stated purpose. Respect provider terms, platform rules and applicable law. Do not bypass authentication, access controls or rate limits.
