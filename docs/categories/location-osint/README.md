# Location OSINT

## Overview
Location OSINT is one of TraceSphere's proposed investigation categories. It organizes relevant public-source observations into a single, source-attributed view. It is intended for lawful research, defensive security, education, self-audits and explicitly authorized investigations.

## Accepted input
A public place/address or authorized image/document containing location data. Use only information that is public or that you are authorized to examine.

## Information this category may provide
Candidate place matches, geographic hierarchy, map features, coordinates and location metadata embedded in authorized media.

## Candidate information sources
The following are candidate sources or tools described for this category. They are not a statement that an integration is currently implemented, enabled, free or available. Access, coverage, pricing, quotas and permitted use must be confirmed with each provider.

| Tool / API | What it does | Expected findings |
|---|---|---|
| **OpenStreetMap Nominatim** | Geocode/reverse-geocode addresses | Candidate place/address, coordinates and OSM reference; obey rate limits and attribution. |
| **GeoNames API** | Place-name and geographic hierarchy lookup | Place candidates, country/admin divisions, population where supplied. |
| **ExifTool** | Extract embedded geolocation from user-provided media | GPS latitude/longitude, altitude, capture timestamp if present. |
| **Overpass API** | Query selected public OSM features | Nearby mapped amenities, roads and named features within bounded query areas. |
| **MapLibre + OpenStreetMap tiles** | Display results on a map | Visual pins and source attribution; tile policy and caching rules apply. |

## Understanding the results
Geocoding may return multiple candidate places. Coordinates may be missing, spoofed, stale or imprecise. Map coverage and feature completeness vary by region.

Each observation should be presented with its source/provider, source URL where available, collection time, observed value and relevant confidence or quality notes. Conflicting observations should remain visible rather than being silently resolved.

## Privacy and responsible use
No live tracking, stalking or locating a person through private data. Display coordinate precision and uncertainty clearly.

Only collect the minimum information needed for the stated purpose. Respect provider terms, platform rules and applicable law. Do not bypass authentication, access controls or rate limits.
