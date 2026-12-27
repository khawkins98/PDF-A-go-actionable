# PDF-A-go-actionable

A free, client-side PDF accessibility checker. Drop a PDF, get a report that tells you what's wrong and how to fix it. No uploads, no accounts, no cost.

> **Not a PDF/UA conformance validator.** PDF/UA has 300+ rules. This tool covers the ~13 checks that affect whether someone can use your PDF with a screen reader. For full conformance testing, use [PAC](https://pac.pdf-accessibility.org/) or [veraPDF](https://verapdf.org/). See [LICENSE](LICENSE) for warranty terms.

## Background

Checking PDF accessibility shouldn't require a $240/year Adobe subscription or a Windows-only desktop tool. Most organizations producing PDFs -- government agencies, NGOs, universities -- need to check accessibility before publication, but the options have tradeoffs:

- **Adobe Acrobat Pro** -- thorough but expensive ($240/year) and proprietary
- **PAC (PDF Accessibility Checker)** -- free and thorough, but Windows-only
- **axesCheck** -- web-based, but uploads files to a third party
- **PDFcheck** -- client-side, but limited to basic metadata checks

PDF-A-go-actionable runs in the browser and processes everything locally. Your PDFs never leave your machine.

Full PDF/UA has 300+ rules. A lot of them are technical metadata requirements that don't change whether someone can read your document. This tool covers the ~13 checks that accessibility professionals rely on most: Is it tagged? Do images have alt text? Are headings in order? Can a screen reader follow the reading sequence? Do fonts support text extraction? Getting these right goes a long way.

## What It Checks

The tool covers the checks that accessibility professionals rely on most:

**Automated checks:**
- Document title, language, and security permissions
- Tagged PDF with structure tree
- Image alt text coverage
- Heading hierarchy (H1 > H2 > H3, no skips; generic /H supported)
- Table header cells and scope
- List structure (L > LI > Lbl + LBody)
- Font Unicode mapping (ToUnicode CMap coverage; standard 14 fonts exempt)
- Font embedding (including CIDFont composites via DescendantFonts)
- Bookmark/outline presence
- Form field labeling (including nested fields via /Kids traversal)
- Link text quality (with recursive child text extraction)
- Tab order configuration
- BCP-47 language tag validation (document-level and per-element)

**Visual tools:**
- PDF Preview panel with page navigation and zoom (50%-300% + fit-to-width)
- Reading order visualization -- numbered badges with connecting lines showing content stream order
- Structure tree to preview linking -- click a tree node to highlight its MCID regions on the rendered page

**Report dashboard:**
- At-a-glance verdict: PASS / PASS WITH WARNINGS / FAIL
- Findings grouped by severity: fails, warnings, manual review, passed, not applicable
- Page numbers in finding details where available
- Remediation hints inline on fail/warning findings
- Clear error messages for non-PDF files, encrypted PDFs, and corrupt files

**Flagged for manual review:**
- Color contrast (WCAG 1.4.3)
- Reading order (with interactive structure tree explorer and visual reading order overlay to help)
- Screen reader testing (with tool recommendations)

## Related Projects

PDF-A-go-actionable is part of a family of client-side PDF tools:

- **[PDF-A-go-go](https://github.com/khawkins98/PDF-A-go-go)** -- a lightweight, embeddable PDF viewer for web pages. Built on PDF.js (pdfjs-dist). PDF-A-go-go was the first project; building a showcase PDF for it revealed font embedding bloat, which led to creating PDF-A-go-slim. Both projects run entirely in the browser with no framework, but use different PDF libraries (PDF.js for rendering vs. pdf-lib for structural access).

- **[PDF-A-go-slim](https://github.com/khawkins98/PDF-A-go-slim)** -- a browser-based PDF optimizer that reduces file size. Built on pdf-lib and fflate. PDF-A-go-actionable shares its tech stack and reuses several utility modules from PDF-A-go-slim (stream decoding, content stream parsing, structure tree traversal, accessibility detection). PDF-A-go-slim's `docs/learnings.md` also informed this project's design.

**PDF-A-go-go** renders PDFs, **PDF-A-go-slim** optimizes them, **PDF-A-go-actionable** validates their accessibility.

## Visual Design

The UI borrows from NeXTSTEP: dark charcoal title bars, a slate gray workspace, square corners, and 3D beveled edges. Windows minimize to compact square tiles at the bottom of the screen. It looks more like a 1990s workstation than a web app, and that's intentional.

Built on [WinBox](https://github.com/nextapps-de/winbox) with CSS overrides for the NeXTSTEP look. Multiple results windows can be opened, dragged, minimized, tiled, and cascaded.

## Development

Use Node.js 26 (`nvm use`) and Yarn Classic 1.22.22. Run `yarn install --frozen-lockfile` and `yarn dev` to start the app. To reproduce the Pages checks, run `SKIP_NETWORK_TESTS=true yarn test` and `yarn build`. Run `yarn test` to include remote PDF fixtures.

### Conventions

- **TDD** --tests are written before implementation
- **[Conventional Commits](https://www.conventionalcommits.org/)** --all commit messages use prefixes like `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`

### Advanced Menu --Test PDFs

The **Advanced** menu in the menu bar provides one-click loading of curated test PDFs covering known pass/fail scenarios for each audit category (metadata, structure, headings, images, tables, lists, fonts, security, edge cases). Useful for verifying audit behavior against known-good and known-bad documents.

Test PDFs are sourced from:
- **[veraPDF PDF/UA-1 test corpus](https://github.com/veraPDF/veraPDF-corpus)** --atomic pass/fail files for specific PDF/UA clauses
- **[PDF Association "Techniques for Accessible PDF"](https://github.com/pdf-association/techniques-for-accessible-pdf)** --real-world scenario files
- **[OpenPreserve "Cabinet of Horrors"](https://github.com/openpreserve/format-corpus)** --edge cases (encryption, corruption, missing fonts)

All files are fetched via `cdn.jsdelivr.net` at runtime (CORS-friendly, no local fixtures needed).

## Scope

This tool checks about 13 things -- the ones that determine whether a PDF works with assistive technology. Every finding includes what's wrong and how to fix it, with steps for specific authoring tools (InDesign, Word, Acrobat).

It runs entirely in the browser. No server, no uploads, no accounts. It does not edit or repair PDFs -- use your authoring tool or Acrobat for fixes. It does not attempt full PDF/UA conformance (300+ rules); for that, use PAC or veraPDF.

## Status

V1.3.1. See [CHANGELOG.md](CHANGELOG.md) for release history.

## Acknowledgments

This project builds on the work of many others:

**Libraries (bundled in production build):**
- **[pdf-lib](https://github.com/Hopding/pdf-lib)** by Andrew Dillon (MIT) -- low-level PDF object access that makes client-side PDF analysis possible
- **[fflate](https://github.com/101arrowz/fflate)** by 101arrowz (MIT) -- fast compression/decompression for PDF stream decoding
- **[pdfjs-dist](https://github.com/nicolo-ribaudo/pdfjs-dist)** ([PDF.js](https://mozilla.github.io/pdf.js/)) by Mozilla (Apache-2.0) -- PDF page rendering for the PDF Preview panel
- **[WinBox](https://github.com/nextapps-de/winbox)** by Nextapps GmbH (Apache-2.0) -- lightweight window manager for the floating panel system

**Sibling projects:**
- **[PDF-A-go-slim](https://github.com/khawkins98/PDF-A-go-slim)** (MIT) -- sibling project whose utility modules (stream decoding, content stream parsing, unicode mapping, accessibility detection) are reused by this tool's PDF engine
- **[PDF-A-go-go](https://github.com/khawkins98/PDF-A-go-go)** (MIT) -- the first project in this family; building it revealed the PDF accessibility problems this tool checks for

**Reference tools and standards:**
- **[PAC (PDF Accessibility Checker)](https://pac.pdf-accessibility.org/)** by the PDF/UA Foundation -- the most thorough free PDF/UA conformance validator; use alongside this tool when full standard compliance is needed
- **[veraPDF](https://verapdf.org/)** -- open-source PDF/A and PDF/UA validator. The [veraPDF PDF/UA-1 test corpus](https://github.com/veraPDF/veraPDF-corpus) (CC BY 4.0 / GPLv3+) provides atomic pass/fail test files used in the Advanced menu
- **[PDF Association](https://pdfa.org/)** -- the ["Techniques for Accessible PDF"](https://github.com/pdf-association/techniques-for-accessible-pdf) repository (CC BY 4.0) provides real-world accessible/inaccessible PDF examples used in the Advanced menu
- **[Open Preservation Foundation](https://openpreservation.org/)** -- the ["Cabinet of Horrors" format corpus](https://github.com/openpreserve/format-corpus) (CC0 1.0) provides edge-case test PDFs (encryption, corruption, font embedding) used in the Advanced menu
- **WCAG**, **PDF/UA (ISO 14289)**, and the **Matterhorn Protocol** -- the standards that define what accessible PDFs look like

**Dev tooling:**
- **[Vite](https://vite.dev/)** (MIT) -- build tool
- **[Vitest](https://vitest.dev/)** (MIT) -- test framework
- **[happy-dom](https://github.com/nicolo-ribaudo/happy-dom)** (MIT) -- DOM implementation for UI tests

## License

[MIT](LICENSE)
