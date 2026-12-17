# Task Breakdown

## Overview

Generate a downloadable, print/ATS-friendly A4 **CV PDF at build time**, one per built
locale, and link it from each rendered page. The PDF is a clean light document produced
directly from the structured `domain.Resume` with a pure-Go, CGO-free PDF library — it is
deliberately **not** a render of the dark terminal website. Because the generator runs in
CI on every push to `main` and on the monthly scheduled rebuild, "build-time" already means
"refreshed on every CV change." The work adds a new `internal/infrastructure/pdf` package
(the first real functional dependency in the module), wires a `WritePDF` step into the
existing per-locale build loop, exposes a download link in the template, and sets an edge
cache rule for the file. No server, no headless browser, no runtime generation.

### Library selection — `github.com/go-pdf/fpdf` (decided)

Weighed against the two other pure-Go candidates:

| Library | API level | Flowing text / auto page-break | Fonts | Licence | Dep weight | Fit for a variable-length CV |
|---|---|---|---|---|---|---|
| **`go-pdf/fpdf`** (chosen) | mid-level imperative | **`MultiCell` does word-wrap + automatic page breaks out of the box** | TTF/OTF via `AddUTF8FontFromBytes` (Unicode, incl. Cyrillic) | BSD-3-Clause | 1 module + inert pure-Go barcode tail (`boombuler/barcode`, `ruudk/golang-pdf417`) we never call | Best — the hardest part (wrapping prose + variable bullet lists paginating cleanly) is built in |
| `johnfercher/maroto/v2` | high-level declarative 12-col grid | grid rows auto-break | wraps a gofpdf backend | MIT | Heaviest — wraps fpdf **and** adds its own tree | Wrong abstraction: a fixed grid fights long wrapping paragraphs and variable-count bullets; overkill for one document |
| `signintech/gopdf` | low-level placement | **hand-rolled** wrap + pagination | TTF via `AddTTFFont` | MIT | Small tail (`gofpdi`) | Most code to write and maintain — we would re-implement pagination |

**Why fpdf:** our document is *flowing* (paragraphs and variable-length bullet lists across
2–3+ pages), not a fixed grid. `fpdf.MultiCell` gives word-wrap and automatic page breaks
directly, which is exactly the expensive part of a CV generator; it is the most documented of
the three (easiest for a junior to implement against); it is CGO-free and self-contained; and
`AddUTF8FontFromBytes` embeds a Unicode TTF, which the trilingual content **requires** (see
below). maroto's grid is the wrong shape for flowing prose and is the heaviest tree; gopdf
makes us hand-roll pagination. The one honest caveat: fpdf's module pulls a pure-Go barcode
tail we never use — the module count grows from 1 to ~3 (all pure-Go, CGO-free). This is
called out explicitly because the module currently has **zero** functional dependencies
(only `testify`). Even so, fpdf is the lightest of the three that avoids hand-written
pagination.

### The font decision is forced by i18n (not a free ATS choice)

`content/ru.json` is Cyrillic (`person.name` = "Сейльбек Скиндиров"). PDF **core fonts
(Helvetica/Arial-14) use WinAnsi/Standard encoding and contain no Cyrillic glyphs** — a
core-font PDF would render the Russian CV as blanks or mojibake. Therefore, the moment we
ship a per-locale PDF that includes `ru`, "core Helvetica for max ATS" is **off the table**:
we must embed a Unicode TTF with Cyrillic coverage. This ties Q1 (per-locale) and Q2 (font)
together and makes the recommendation unambiguous: **embed JetBrains Mono TTF (Regular +
Bold)** — it covers Latin + Cyrillic + Greek, is the site's brand, and keeps the PDF's text
layer fully selectable/extractable (so it stays ATS-parseable; monospace affects readability
and density, not machine parsing). Trade-off flagged in the Open Questions and Trade-offs
sections.

### Package placement (DDD layering)

PDF generation is an adapter to an external library that turns a `domain` aggregate into
bytes — structurally the same role as `internal/infrastructure/github` (adapter to an
external system producing a `domain` type). It therefore lives in
**`internal/infrastructure/pdf`**, depending on `domain` + fpdf only, and is consumed by the
application layer behind a small interface. Concretely:

- **`internal/infrastructure/pdf`** — `Renderer.Render(domain.Resume) ([]byte, error)`:
  pure "domain → PDF bytes", **no filesystem, no locale, no path logic**. Section headings
  are English constants mirroring the template's hardcoded `// experience` / `// projects`
  labels, so the already-localized `domain.Resume` carries all locale-varying content and
  the renderer needs no locale parameter. This is a *deep* module (tiny interface hiding the
  whole layout + font + library concern) and is testable purely on bytes.
- **`internal/application/site`** — defines the consumed interface `PDFRenderer` and gains
  `Renderer.WritePDF(locale string, r domain.Resume) error`, which calls the injected
  `PDFRenderer` for bytes and writes them to the per-locale path **reusing the existing
  `writeLocale` rule** (`en` → `build/cv.pdf`, others → `build/<lang>/cv.pdf`). The
  per-locale path decision keeps its single home in `site.Renderer` — it is **not**
  duplicated into the pdf package (no leaked decision).
- **`cmd/whoami`** — the composition root constructs `pdf.New()` and injects it into
  `site.NewRenderer(...)`.

This keeps the first functional dependency (fpdf) isolated to one infrastructure package,
keeps the application layer free of the vendor import, and keeps the `site.Builder` loop
ignorant of PDF generation (it just calls one more `renderer.WritePDF(...)` alongside
`renderer.Render` and `renderer.WriteLocaleJSON`).

## Assumptions

- **Per-locale PDFs** for every built locale (Q1 default), matching the trilingual site.
  `qa` is the CI/testing placeholder (never production, per `cmd/whoami/main.go`); the code
  path is locale-generic so it "just works" for whatever `WHOAMI_LOCALES` builds.
- **Embed JetBrains Mono TTF (Regular + Bold)** (Q2 recommendation), forced by the Cyrillic
  `ru` locale as argued above.
- **Résumé-only content** (Q4 default) — no GitHub stats in the PDF. Structurally enforced:
  `pdf.Render` takes only `domain.Resume`, not `domain.GitHubStats`.
- **On-disk name `cv.pdf`, per-locale path** (Q5): `build/cv.pdf` + `build/<lang>/cv.pdf`,
  mirroring `index.html`; the anchor's `download` attribute supplies a human save-name.
- **Signature image is out of MVP scope** (Q3) — deferred as a follow-up plan.
- The `tmp/fonts/*.ttf` files are **94/97-byte stubs, not usable fonts** — the engineer must
  obtain genuine JetBrains Mono OFL TTFs (Regular + Bold) from the official distribution.
- Font/PDF generation is a pure in-memory operation with **no external call** — a failure is
  a programming error, so it **fails the build loudly** (unlike the degradable GitHub fetch).
  This satisfies "no flaky external calls in the PDF path" and the repo's error discipline.
- Illustrative fpdf method names below (`AddUTF8FontFromBytes`, `MultiCell`, `SetCreationDate`,
  `Error()`) match the jung-kurt lineage; the engineer must pin the version and adjust to the
  actual signatures of the pinned release.

## Tasks

### Task 1: Add the `go-pdf/fpdf` dependency
- Description: Introduce the first functional dependency. `go get github.com/go-pdf/fpdf@<pin>`
  (pin an explicit released version, not a floating latest), then `go mod tidy`. Confirm the
  build stays pure Go / CGO-free and needs no system packages or browser in CI.
- Acceptance Criteria:
  - `go.mod` lists `github.com/go-pdf/fpdf` as a direct require at a pinned version; `go.sum`
    updated.
  - `CGO_ENABLED=0 go build ./...` and `make test` are green (no CGO, no new toolchain).
  - `go mod graph | grep -c '  '`-style check documented: record exactly which transitive
    modules fpdf adds; confirm all are pure-Go (expected tail: `boombuler/barcode`,
    `ruudk/golang-pdf417` — unused by us).
  - No change required to `.github/workflows/ci.yml` or `deploy.yml` (they already run
    `go test ./...` and `go run ./cmd/whoami`); confirm by reasoning, verified in Task 8.
- Pitfalls & edge cases: floating `@latest` breaks reproducible CI — pin it. `make clean`
  runs `go mod tidy`, so the require must be genuinely used (it will be after Task 3) or tidy
  strips it; land Task 1 together with at least a referencing stub if committing incrementally.
- Complexity: Easy

### Task 2: Vendor and embed the JetBrains Mono TTFs (+ OFL licence)
- Description: Add real font assets to the new package so they can be `//go:embed`-ed
  (`go:embed` cannot reach outside the package directory, and `web/fonts/*.woff2` are both
  outside and the wrong format — fpdf needs TTF/OTF). Place under
  `internal/infrastructure/pdf/fonts/`: `JetBrainsMono-Regular.ttf`, `JetBrainsMono-Bold.ttf`,
  and `OFL.txt` (the SIL Open Font License 1.1 text — OFL requires the licence accompany the
  embedded font). Source the TTFs from the official JetBrains Mono release; **do not copy the
  94/97-byte stubs in `tmp/fonts/`** — they are placeholders, and `tmp/` is gitignored.
- Acceptance Criteria:
  - `internal/infrastructure/pdf/fonts/JetBrainsMono-Regular.ttf` and `-Bold.ttf` are real
    TTFs (each on the order of ~100–200 KB), committed (not under a gitignored path).
  - `internal/infrastructure/pdf/fonts/OFL.txt` present.
  - A trivial `//go:embed` of both files compiles (verified by Task 3).
- Pitfalls & edge cases: committing ~0.3–0.5 MB of binary into the repo — acceptable and
  called out in Risks. Glyph coverage is the embedded font's repertoire only (Latin, Cyrillic,
  Greek): a future CJK/Arabic locale would show missing glyphs — out of scope while prod
  locales are `en`/`ru`. fpdf embeds only the used-glyph subset into each output PDF, so the
  generated files stay small even though the committed TTF is full.
- Complexity: Easy

### Task 3: Implement `internal/infrastructure/pdf` — `Render(domain.Resume) ([]byte, error)`
- Description: Create the deep, pure PDF module. Constructor `pdf.New() *Renderer` (mirroring
  `github.NewClient`); method `Render(r domain.Resume) ([]byte, error)` builds a single-column
  A4 document from the resume and returns the bytes. Layout mirrors the site's information
  order and the user's prior reference (`tmp/gen_resume_pdfs.py`): header (name, title,
  location/tagline), then `about`, `experience` (role @ company, period · location ·
  arrangement, summary, bullet highlights, stack line), `projects`, `education`, `skills`,
  `languages`, `contacts`. English section headings (constants), matching the template's
  hardcoded labels. Register the embedded fonts with `AddUTF8FontFromBytes` so Cyrillic renders.
  Set a **fixed** creation/modification date for reproducible bytes.
- Acceptance Criteria:
  - Package doc comment (`// Package pdf ...`); exported identifiers documented per godoc.
  - `Render` returns bytes beginning with the `%PDF-` magic and containing the `%%EOF`
    trailer, non-empty (lower bound, e.g. > 3 KB with an embedded subset).
  - Rendering the **real `ru` resume** (Cyrillic) returns no error and produces a valid PDF —
    exercises the UTF-8 font path.
  - fpdf's deferred error state is checked: `Render` returns a wrapped non-nil error if
    `pdf.Error()` is set (fpdf accumulates errors internally rather than per-call).
  - Output is deterministic across runs for identical input (fixed creation date; no
    `time.Now()` in the document).
  - Tests (`pdf_test.go`, `TestRenderer_Render` with subtests): valid header/trailer; size
    lower bound; en and ru both render without error. Plus a **white-box** subtest that calls
    an unexported `build(r) (*fpdf.Fpdf, error)` seam, disables compression
    (`SetCompression(false)`), writes to a buffer, and asserts the person's name and a known
    heading (e.g. `Experience`) appear in the content stream. Keep the compression toggle in
    the `_test.go` seam only — do not add it to the public API.
- Pitfalls & edge cases: fpdf errors are deferred — a wrong font style or bad call silently
  sets internal state; check `pdf.Error()` before returning. `AddUTF8FontFromBytes` may be
  absent in some releases — fall back to writing the embedded bytes to a temp file and
  `AddUTF8Font` if so. No italic TTF on hand — only map `""` (regular) and `"B"` (bold)
  styles; never request `"I"`. Long single tokens (URLs in contacts/repos) can overflow a
  `MultiCell` line — verify wrapping on the real data. Empty optional slices (a project with
  no highlights, `""` project URL) must render cleanly (the real data has both).
- Complexity: Hard
- Code Example:
  ```go
  //go:embed fonts/JetBrainsMono-Regular.ttf
  var fontRegular []byte
  //go:embed fonts/JetBrainsMono-Bold.ttf
  var fontBold []byte

  const fontFamily = "JBMono"

  // fixedEpoch keeps output bytes reproducible across rebuilds (fpdf otherwise
  // stamps time.Now into the document, which would churn the deployed file).
  var fixedEpoch = time.Date(2000, 1, 1, 0, 0, 0, 0, time.UTC)

  func (Renderer) Render(r domain.Resume) ([]byte, error) {
      p, err := build(r)
      if err != nil {
          return nil, err
      }
      var buf bytes.Buffer
      if err := p.Output(&buf); err != nil {
          return nil, fmt.Errorf("pdf: output: %w", err)
      }
      return buf.Bytes(), nil
  }

  func build(r domain.Resume) (*fpdf.Fpdf, error) {
      p := fpdf.New("P", "mm", "A4", "")
      p.SetCreationDate(fixedEpoch)
      p.SetModificationDate(fixedEpoch)
      p.AddUTF8FontFromBytes(fontFamily, "", fontRegular)
      p.AddUTF8FontFromBytes(fontFamily, "B", fontBold)
      p.SetMargins(18, 16, 18)
      p.SetAutoPageBreak(true, 16)
      p.AddPage()
      // ... header, then per-section MultiCell(0, h, text, "", "L", false) ...
      if p.Error() != nil { // fpdf accumulates errors; surface them
          return nil, fmt.Errorf("pdf: build: %w", p.Error())
      }
      return p, nil
  }
  ```

### Task 4: Wire PDF generation into the build loop
- Description: In `internal/application/site`, define the consumed interface and thread it
  through the renderer, not the builder (fewer call sites; the builder stays ignorant of PDF
  generation, symmetric with the existing `WriteLocaleJSON`/`Render` output methods).
  - Add `type PDFRenderer interface { Render(domain.Resume) ([]byte, error) }` in `site`.
  - Change `NewRenderer(templatesDir, webDir, outDir string)` →
    `NewRenderer(templatesDir, webDir, outDir string, pdf PDFRenderer)`; store it on `Renderer`.
  - Add `Renderer.WritePDF(locale string, r domain.Resume) error`: call `r.pdf.Render(...)`,
    then write bytes to the per-locale path reusing the `writeLocale` locale→dir rule
    (`en` → `outDir/cv.pdf`, others → `outDir/<lang>/cv.pdf`). Wrap generate vs write errors
    distinctly.
  - In `Builder.Build`, inside the locale loop after `WriteLocaleJSON`, call
    `renderer.WritePDF(locale, resume)`; a failure returns `build: write pdf for locale %s: %w`
    (fails the whole build, matching the existing per-locale failure policy).
  - Update `cmd/whoami/main.go`: `renderer, err := site.NewRenderer("templates", "web", "build", pdf.New())`.
  - Update test call sites for the new `NewRenderer` signature: `builder_test.go`
    (`newTestRenderer`) and `integration_test.go` (`buildIntegration`). The builder unit tests
    inject a **fake** `PDFRenderer` returning fixed bytes; add
    `var _ site.PDFRenderer = (*fakePDF)(nil)`.
- Acceptance Criteria:
  - `Builder.Build` writes `build/cv.pdf` for `en` and `build/<lang>/cv.pdf` for every other
    built locale; no `build/en/` directory is created (matches HTML convention).
  - New `builder_test.go` subtest: with a fake `PDFRenderer` returning a sentinel, `cv.pdf`
    lands at the correct per-locale path with the sentinel bytes; multi-locale run produces one
    file per locale.
  - New `renderer_test.go` (or extend existing test file) `TestRenderer_WritePDF`: bytes land
    at `outDir/cv.pdf` (en) and `outDir/<lang>/cv.pdf` (non-en); a generator error is wrapped
    and surfaced.
  - The `pdf.New()` value satisfies `site.PDFRenderer` — enforced at the `main.go` wiring call
    site (compile error otherwise); no explicit assertion needed in the pdf package (which must
    **not** import `site` — that would invert the layer direction).
  - `make test` green.
- Pitfalls & edge cases: the `NewRenderer` signature change touches 3 call sites — miss one and
  it fails to compile (mechanical, but enumerate them). Do **not** put PDF generation on the
  `Builder` (would add the interface to ~8 `NewBuilder` call sites and leak generation into the
  build orchestration). Do **not** let `infrastructure/pdf` import `application/site` for a
  `var _` assertion — layer inversion; rely on the wiring call site.
- Complexity: Medium

### Task 5: Add `PDFHref` and `PDFDownloadName` to the page view model
- Description: In `internal/dto/page.go`, add `PDFHref string` and `PDFDownloadName string` to
  `Page`, populated in `NewPage`. `PDFHref` is root-relative (matching how the template
  references `/css`, `/img` assets and avoiding prod/preview domain coupling): `en` → `/cv.pdf`,
  others → `/<lang>/cv.pdf`. `PDFDownloadName` is an ASCII slug of `r.Person.Name`
  (keep ASCII word chars, collapse whitespace to single hyphens) suffixed `-CV` and, for
  non-`en`, `-<lang>`, then `.pdf`; if the slug is empty (e.g. the Cyrillic `ru` name strips to
  nothing), fall back to `CV-<lang>.pdf`. This is independent of the fpdf work and can proceed
  in parallel.
- Acceptance Criteria:
  - `NewPage` sets `PDFHref` = `/cv.pdf` for `en`, `/ru/cv.pdf` for `ru`, `/qa/cv.pdf` for `qa`.
  - `PDFDownloadName` = `Seilbek-Skindirov-CV.pdf` for the `en` resume; a deterministic
    ASCII-safe value (e.g. `CV-ru.pdf`) for the Cyrillic `ru` resume.
  - `page_test.go` subtests assert both fields for `en` and a non-`en` locale.
- Pitfalls & edge cases: do not emit a non-ASCII `download` filename (cross-platform save
  issues) — hence the ASCII-strip-with-fallback. A prettier transliterated Russian filename is
  a flagged follow-up (add a `downloadName` field to the content JSON, or a transliteration
  map), not MVP.
- Complexity: Easy

### Task 6: Add the "Download CV (PDF)" link to the template
- Description: In `templates/index.html.tmpl`, add a semantic, accessible, no-JS download link
  using `.PDFHref` and `.PDFDownloadName`. Place it in the `#whoami` block (near the facts) or
  the header titlebar — a plain anchor that works with JavaScript disabled. Optionally add a
  small style in `web/css/style.css`. English label (consistent with the template's
  English-constant section headings and the site's established pattern of English structural
  labels across all locales).
- Acceptance Criteria:
  - Rendered `build/index.html` (and `build/ru/index.html`) contain a working anchor, e.g.
    `<a class="download-cv" href="/cv.pdf" download="Seilbek-Skindirov-CV.pdf" type="application/pdf">Download CV (PDF)</a>` (href/name vary per locale).
  - The link has discernible text and is reachable/usable with JS disabled (progressive
    enhancement: it is a real `<a href>`, not a JS handler).
  - No `template.HTML` / auto-escaping bypass introduced; all fields flow through
    `html/template` escaping.
  - `make build` produces the link in output; a focused check (grep on built HTML, or a small
    renderer test using the real template) confirms presence.
- Pitfalls & edge cases: keep it inside `<main>`/`<header>` semantics with a real heading
  context; do not rely on `main.js` to inject it (must survive no-JS). The `download` attribute
  value comes pre-escaped from the view model. If the label should be localized later, that is a
  flagged follow-up (the site currently uses English structural labels for all locales).
- Complexity: Easy

### Task 7: Add an edge cache rule for the PDF in `web/_headers`
- Description: The CV lives at stable URLs (`/cv.pdf`, `/<lang>/cv.pdf`) whose **content
  changes** on rebuild, so it must **not** inherit an `immutable`, one-year cache (that would
  serve stale CVs to people who bookmarked/shared the link). Add a modest, revalidating rule.
  No CSP change is required: linking/navigating to a same-origin PDF is a top-level
  navigation/download, not a fetch or embed governed by `default-src 'self'` (only `<embed>`/
  `<object>` would need `object-src`).
- Acceptance Criteria:
  - `web/_headers` has a rule matching the PDF paths (e.g. `/cv.pdf` and `/*/cv.pdf`, or
    `/*.pdf`) with `Cache-Control: public, max-age=3600, must-revalidate` (or `no-cache`) —
    explicitly **not** `immutable`.
  - The existing `immutable` rules for `/fonts/*`, `/css/*`, etc. are unchanged and do not
    match the PDF path.
  - CSP line is unchanged; a note records that no CSP change is needed and why.
  - `_headers` is copied into `build/` by `CopyAssets` (verify the rule appears in
    `build/_headers` after `make build`).
- Pitfalls & edge cases: Cloudflare Pages sets `Content-Type: application/pdf` by extension —
  no explicit type needed. Avoid a global `Content-Disposition: attachment` (it would force
  download on direct navigation and cannot vary the filename per locale); the anchor's
  `download` attribute handles the save-name instead.
- Complexity: Easy

### Task 8: Integration test + CI/gate verification
- Description: Extend `internal/application/site/integration_test.go` to exercise the **real**
  path end-to-end (real `resumerepo` + real `pdf.New()`), and confirm the standard gates stay
  green with no new CI machinery.
- Acceptance Criteria:
  - `buildIntegration` injects a real `pdf.New()`; after a single-locale build, `build/cv.pdf`
    exists, is non-empty, and starts with `%PDF-`.
  - After a multi-locale build (`en` + `qa`), `build/cv.pdf` and `build/qa/cv.pdf` both exist
    and are valid PDFs; no `build/en/` directory.
  - `make test` and `make build` are green locally.
  - Confirm `.github/workflows/ci.yml` (`go test`, `go run ./cmd/whoami`) and `deploy.yml`
    (`go run ./cmd/whoami` → `wrangler pages deploy build`) require **no edits**: no system
    packages, no browser, pure-Go build. Document this confirmation.
- Pitfalls & edge cases: the integration test's real build embeds fonts and processes real
  Cyrillic content — a font/encoding regression surfaces here. Do not assert byte-for-byte
  golden output (embedded-font subset + library version make that brittle); assert structural
  validity (`%PDF-`, non-empty, correct paths) per the strategy above.
- Complexity: Medium

## Execution Order

1. **Task 1** — add the dependency (blocks the pdf package).
2. **Task 2** — vendor + embed fonts (blocks Task 3).
3. **Task 3** — implement `internal/infrastructure/pdf.Render` (needs 1, 2).
4. **Task 4** — wire `PDFRenderer` / `WritePDF` into the build loop (needs 3).
5. **Task 6** — template download link (needs 5).
6. **Task 8** — integration test + gate verification (needs 4, 6, 7).

Parallelizable:
- **Task 5** (dto fields) depends on nothing new — run it in parallel with Tasks 2–4.
- **Task 7** (`_headers`) is independent — run it any time before Task 8.

## Risks

- **First functional dependency + its barcode tail.** fpdf pulls pure-Go transitive modules
  we never call (`boombuler/barcode`, `ruudk/golang-pdf417`). Mitigation: pin the version,
  record the exact tree from `go mod graph`, confirm all pure-Go/CGO-free. The dependency is
  isolated to one infrastructure package.
- **Cyrillic rendering regressions.** If the wrong font/style is registered, `ru` silently
  renders boxes rather than erroring (fpdf does not fault on missing glyphs). Mitigation: the
  white-box test asserts the name/heading appear in the (decompressed) content stream, and the
  integration test builds the real `ru` resume.
- **Multi-page layout on real data.** The CV is substantial (8 experience entries, 7 projects);
  a monospace font is denser and may push page count up, and long URL tokens can overflow a
  cell. Mitigation: verify wrapping and pagination against the real `en`/`ru` content during
  Task 3; `MultiCell` + `SetAutoPageBreak` handle flow.
- **Repo size.** ~0.3–0.5 MB of committed TTF. Accepted; optional future optimization is a
  Latin+Cyrillic subset of the TTF (drops unused scripts) — not MVP.
- **Stale-CV caching.** An `immutable` cache on a mutable-content stable URL would serve old
  CVs. Mitigated by Task 7's revalidating rule.

## Trade-offs

- **fpdf over maroto/v2 and gopdf** — chose fpdf because the document is flowing prose +
  variable bullet lists needing automatic wrap and pagination, which `MultiCell` provides
  directly; maroto's grid is the wrong abstraction and the heaviest dep tree, and gopdf would
  force hand-rolled pagination. Accepted cost: fpdf's inert pure-Go barcode transitive tail.
- **Embedded JetBrains Mono TTF over core Helvetica** — chose the embedded Unicode TTF because
  core PDF fonts cannot render the `ru` locale's Cyrillic at all; Helvetica-core is only viable
  for an English-only PDF, which contradicts the trilingual site. Accepted cost: monospace is
  denser and less conventional for a printed CV than a proportional face (text remains fully
  selectable, so ATS parsing is unaffected). If maximal print readability is later preferred
  over brand, swap the embedded asset for a proportional Unicode TTF with Cyrillic (e.g. the Go
  fonts `golang.org/x/image/font/gofont`, or DejaVu Sans) — a **one-file change** to the
  embedded font, since the renderer hides the font decision.
- **Renderer holds the `PDFRenderer` over the Builder holding it** — chose to inject into
  `site.Renderer` (via `NewRenderer`) so the build loop just calls one more `renderer.WritePDF`
  (symmetric with `WriteLocaleJSON`/`Render`), touching 3 call sites instead of ~8 `NewBuilder`
  sites, and keeping generation hidden behind the output sink. Cost: `site.Renderer` gains one
  injected collaborator (previously constructed from directories only).
- **pdf package emits bytes, not files (locale-agnostic)** — chose to keep the per-locale path
  rule in its single existing home (`site.Renderer.writeLocale`) rather than teaching the pdf
  package about output paths. Cost: one extra hop (generate bytes → hand to renderer to write)
  in exchange for no leaked path decision and a pure, byte-testable module.
- **PDF fails the build vs degrades** — unlike the GitHub fetch, PDF generation has no external
  call, so a failure is a bug, not an outage; it fails the build loudly (matching the existing
  per-locale failure policy) rather than degrading. This is the correct reading of "the build
  must never break": break loudly on a real defect, never flake on a network path (there is
  none here).

## Open Questions (resolved defaults / flagged)

1. **Per-locale vs English-only** — RESOLVED (default): per-locale for every built locale,
   matching the trilingual site. This is what forces the embedded-Unicode-font decision.
2. **Font: JetBrains Mono TTF vs core Helvetica** — RESOLVED (recommendation): embed JetBrains
   Mono TTF (Regular + Bold). Core Helvetica is eliminated by the Cyrillic `ru` locale. On-brand
   and ATS-safe (selectable text); the readability/density trade-off is flagged, and swapping to
   a proportional Unicode TTF later is a one-file change.
3. **Signature image** — FLAGGED, deferred: OUT of MVP. Any assets would live under gitignored
   `logs/` (unavailable in CI) and a raster signature slightly hurts ATS (non-text). Follow-up
   plan if wanted.
4. **GitHub stats in the PDF** — RESOLVED (default): résumé-only. Stats are a live-site gimmick,
   not CV content; enforced by `Render` taking only `domain.Resume`.
5. **Filename / location** — RESOLVED (default): on-disk `build/cv.pdf` + `build/<lang>/cv.pdf`
   (mirrors `index.html`), URLs `/cv.pdf` and `/<lang>/cv.pdf`; the anchor's `download` attribute
   supplies a human name (`Seilbek-Skindirov-CV.pdf`, ASCII, locale-suffixed for non-en). A
   nicer transliterated Russian filename is a flagged follow-up.

**For the user to confirm or override:** the two recommendations most worth an explicit nod are
Q2 (monospace JetBrains Mono vs a proportional face — brand vs print readability) and Q5's
download-filename behavior for the Cyrillic `ru` locale (ASCII fallback `CV-ru.pdf` vs a
transliterated name). Everything else follows the defaults above.
