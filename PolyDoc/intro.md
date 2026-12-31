# PolyDoc (Independent Publisher)

[PolyDoc](https://polydoc.tech) turns HTML or a URL into PDFs and screenshots,
with best-effort PDF/A and PDF/UA output and an optional veraPDF check.
Conversions render in a real browser engine, so what you see in the page is what
you get in the document.

## Publisher

PolyDoc

## Contact

hello@polydoc.tech

## Supported operations

| Operation | What it does |
| --- | --- |
| **Convert to PDF** | Render HTML, a URL, or a saved template into a PDF. Controls for page format, margins, scale, headers and footers, bookmarks, accessible (tagged) PDFs, metadata, encryption, watermarks, PDF/A, and PDF/UA. |
| **Capture screenshot** | Capture a PNG, JPEG, or WebP of HTML, a URL, or a template. Full-page or clipped, with viewport and device-pixel-ratio control. |

**E-invoices** are produced with **Convert to PDF**: fill in the E-invoice
fields (standard, profile, and the structured invoice object) and PolyDoc embeds
a ZUGFeRD / Factur-X invoice in the returned PDF, following EN 16931.

## Authentication

API key. The user creates a key at dashboard.polydoc.tech and pastes it into the
connection; the connector adds the `Bearer` prefix.

## Use cases

- Generate branded PDF documents (invoices, reports, certificates, contracts)
  from HTML or saved templates inside a flow.
- Capture screenshots of web pages or rendered HTML for archiving, monitoring,
  or thumbnails.
- Generate hybrid e-invoices (ZUGFeRD / Factur-X) from structured invoice data.

## Reference

The full connector definition is also published at
https://github.com/polydoc-tech/power-automate-polydoc for reference.
