# Dependency review

The application accepts CSV and text-based PDF statements. Scanned images and TIFF uploads are unsupported. PDF parsing uses `pdfplumber` text extraction, without rendering pages or evaluating image expressions.

## Temporary audit exception: CVE-2026-137940

Reviewed 25 December 2026. Pillow 13.0.0 is pulled in by `pdfplumber`. The [Pillow maintainer advisory](https://github.com/python-pillow/Pillow/security/advisories/GHSA-rr9w-vmjp-9cg9) describes a crash when an application explicitly performs particular `ImageMath` integer divide/modulo operations on image pixels. Finio does not import or use `ImageMath`, and it does not accept TIFF statements.

The advisory identifies Pillow 13.1.0 as the patched version, but the package index currently offers 13.0.0. CI excludes this one advisory while retaining all other dependency checks. A regression check rejects `ImageMath` usage in application source so this exception cannot silently outlive its applicability.

Revisit this exception by 15 January 2027, or sooner when Pillow 13.1.0 becomes available. Upgrade the lockfile and remove the exception. Any future image processing, OCR or ImageMath work requires a fresh review; this exception does not establish the safety of those features.
