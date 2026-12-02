# Document OSINT

## Overview
Document OSINT is one of TraceSphere's proposed investigation categories. It organizes relevant public-source observations into a single, source-attributed view. It is intended for lawful research, defensive security, education, self-audits and explicitly authorized investigations.

## Accepted input
A document the user owns or is authorized to analyze. Use only information that is public or that you are authorized to examine.

## Information this category may provide
Document metadata, authoring-software details, timestamps, embedded properties, extracted text, cryptographic hashes and (where separately authorized) malware-analysis results.

## Candidate information sources
The following are candidate sources or tools described for this category. They are not a statement that an integration is currently implemented, enabled, free or available. Access, coverage, pricing, quotas and permitted use must be confirmed with each provider.

| Tool / API | What it does | Expected findings |
|---|---|---|
| **ExifTool** | Read document metadata | Author/creator fields, software, timestamps, GPS where present, embedded metadata. |
| **Apache Tika** | Detect file type and extract text/metadata | MIME type, document properties and text content from supported formats. |
| **Node.js crypto** | Calculate file hashes | SHA-256 (and optionally SHA-1/MD5 for compatibility) for file identification; hashes do not prove safety. |
| **ClamAV (optional local service)** | Malware scanning of uploaded files | Detection names or clean/no-detection status; false positives/negatives possible. |
| **PDF.js / mammoth (format-specific optional parsers)** | Safe preview/text extraction | Page text or DOCX text for display; never execute macros or embedded content. |

## Understanding the results
Metadata can be missing, altered or misleading. A hash identifies file content but does not establish who created it or whether it is malicious. Extracted text may omit formatting or embedded content.

Each observation should be presented with its source/provider, source URL where available, collection time, observed value and relevant confidence or quality notes. Conflicting observations should remain visible rather than being silently resolved.

## Privacy and responsible use
Treat uploaded files as untrusted. Do not execute files, macros or scripts. Keep uploads temporary and protect sensitive document contents.

Only collect the minimum information needed for the stated purpose. Respect provider terms, platform rules and applicable law. Do not bypass authentication, access controls or rate limits.
