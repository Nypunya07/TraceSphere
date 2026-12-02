# Image OSINT

## Overview
Image OSINT is one of TraceSphere's proposed investigation categories. It organizes relevant public-source observations into a single, source-attributed view. It is intended for lawful research, defensive security, education, self-audits and explicitly authorized investigations.

## Accepted input
An image file, image URL, or authorized reference image. Use only information that is public or that you are authorized to examine.

## Information this category may provide
Image metadata (EXIF/IPTC/XMP), camera/software fields, embedded timestamps or GPS data, visual labels, OCR text, landmark candidates and potential reverse-image matches.

## Candidate information sources
The following are candidate sources or tools described for this category. They are not a statement that an integration is currently implemented, enabled, free or available. Access, coverage, pricing, quotas and permitted use must be confirmed with each provider.

| Tool / API | What it does | Expected findings |
|---|---|---|
| **ExifTool** | Local metadata extraction | EXIF/IPTC/XMP fields, camera make/model when present, timestamps, software tags, GPS coordinates if embedded. |
| **Google Cloud Vision API** | Visual label and landmark analysis | Labels, detected objects, OCR text, landmark candidates; not identity confirmation. |
| **TinEye API** | Reverse-image matching where API access is granted | Potential matching image URLs, domains, and indexed appearance dates. |
| **Bing Visual Search or another licensed visual-search API** | Optional visual similarity search | Related visual matches and source pages, subject to API availability. |

## Understanding the results
Metadata may be absent, edited or inaccurate. Visual labels and similarity matches are not identity confirmation. Reverse-image services index only a portion of the web.

Each observation should be presented with its source/provider, source URL where available, collection time, observed value and relevant confidence or quality notes. Conflicting observations should remain visible rather than being silently resolved.

## Privacy and responsible use
Do not use facial analysis to identify private people. Remove sensitive GPS and personal metadata from previews or exports unless it is necessary and authorized.

Only collect the minimum information needed for the stated purpose. Respect provider terms, platform rules and applicable law. Do not bypass authentication, access controls or rate limits.
