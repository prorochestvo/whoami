# Task Breakdown

## Overview

Concern B of the portfolio work, **separate from the CV-PDF export (plan `001-cv-pdf-build-time.md`)**.
Four related goals, all serving search/social presence rather than on-page UI:

1. **Host the avatar images** so they have stable public URLs. Move a chosen subset of the
   variants out of gitignored `tmp/avatar/` into `web/img/` (the generator's
   `site.Renderer.CopyAssets` mirrors `web/*` into `build/`, yielding
   `https://<site>/img/...`). **Hosting only — the avatar is not displayed anywhere on the
   site** (no hero, no header image).
2. **Complete the OpenGraph / Twitter link-preview metadata** in `templates/layout.html.tmpl`
   (`twitter:image`, `og:image:alt/width/height`, `og:site_name`, and per-locale `og:locale` +
   `og:locale:alternate`).
3. **Brand the favicon with the owner's face** (raster favicons + `apple-touch-icon` generated
   from the avatar), replacing the terminal-glyph `favicon.svg` — the explicit "so the link
   doesn't read as just another terminal page" ask.
4. **Emit schema.org `Person` structured data** (JSON-LD) so search engines tie the owner's
   identity and profile links together.

Nothing here runs at request time. Favicon/apple-touch-icon/avatar resizing is a **one-time,
local asset-prep step** (`sips` / ImageMagick, commit the PNGs); the Go generator only *copies*
`web/*`. The only Go changes are new view-model fields in `internal/dto/page.go` and new
`<head>` tags in `templates/layout.html.tmpl`. The existing branded OG card
(`web/img/og.png`, 1200×630) is **kept as-is**.

### Execution precondition — serialize after plan 001

Plan 001 (CV-PDF) is not yet implemented (under review). Both plans edit the **same Go files**:

| File | Plan 001 edit | Plan 002 edit | Conflict? |
|---|---|---|---|
| `internal/dto/page.go` | adds `PDFHref`, `PDFDownloadName` to `Page` + `NewPage` | adds `OGLocale`, `OGLocaleAlternates`, `OGImageAlt`, `OGImageWidth/Height`, `PersonLD` to `Page` + `NewPage` | **Yes** — same struct, same function body |
| `internal/dto/page_test.go` | adds `TestNewPage` subtests | adds `TestNewPage` subtests | **Yes** — same test function |
| `templates/*.tmpl` | `index.html.tmpl` (download link) | `layout.html.tmpl` (`<head>`) | No — different files |
| `web/_headers` | adds a PDF cache rule | **no change** (see Task 7) | No |

Therefore **concern B's implementation must land after plan 001 is merged, or be explicitly
rebased onto it.** Planning may overlap; implementation is serialized on `internal/dto/page.go`
and `internal/dto/page_test.go`. This is an execution precondition, not a design coupling — the
two features are otherwise independent.

## Assumptions

- **Avatar subset + layout** (Open Question 1, default): commit the transparent site set
  (`site-transparent-128/256/512.png`) plus the two platform JPGs (`linkedin-400.jpg`,
  `hh-500.jpg`) under `web/img/avatar/`. The files in `tmp/avatar/` are the owner-approved
  **glow-graded** versions (brighter, slightly warmer skin); the pre-grade originals are
  preserved in `tmp/avatar/_original/`. The byte-identical duplicate `avatar-transparent-512.png`
  has already been removed. The platform JPGs are hosted for URL stability only; they are
  **not** referenced by any HTML.
- **`sameAs` sources are already in the résumé data** and need no user input for GitHub /
  Telegram / LinkedIn: `en.json` and `ru.json` both carry `contacts[]` with
  `https://github.com/prorochestvo`, `https://t.me/prorochestvo`, and
  `https://www.linkedin.com/in/prorochestvo/`. The task's worry that LinkedIn might be missing is
  **resolved — LinkedIn is present.** Only **hh is absent** from every content file (Open
  Question 3) — see the flag below.
- **`jobTitle` is localized** — `person.title` differs per locale (en: `Software Developer ·
  Full-Stack Engineer`, ru: `Разработчик ПО · Full-Stack инженер`). The JSON-LD `jobTitle` must
  come from the **loaded** locale's `Resume.Person.Title`, so it is correct per page.
- **schema.org `image`** uses the hosted `site-transparent-512.png` absolute URL (Open Question,
  minor). A solid-background square (`linkedin-400.jpg` / `hh-500.jpg`) is the alternative if a
  transparent avatar reads poorly in a search avatar circle — flagged, not blocking.
- **`og:image:width/height`** are the fixed dimensions of the committed `og.png` (1200×630) and
  are exposed as view-model fields (constants) so `page_test.go` can assert them and all
  `og:image:*` metadata stays co-located with `OGImage`.
- **`qa` locale** is the CI/testing placeholder (never production, per `cmd/whoami/main.go`); it
  has no OG-locale mapping. Handling is generic: a page with no mapping omits its own `og:locale`
  and is simply skipped as an *alternate* on other pages (Open Question 4).
- **CSP is unchanged.** The JSON-LD `<script type="application/ld+json">` is an inert **data
  block** the browser never executes, so `script-src 'self'` does not apply and no
  `'unsafe-inline'` is needed; same-origin `/img/*` icons are covered by `img-src 'self'`.
- **The generator, CI, and deploy need no new machinery** — pure asset copy + template/dto
  changes; no new Go dependency (contrast plan 001, which adds fpdf).

## Tasks

### Task 1: Prepare and commit the hosted avatar variants
- Description: One-time asset move (no Go code). Copy the owner-approved **glow-graded** subset
  from gitignored `tmp/avatar/` into a new `web/img/avatar/` directory and `git add` them so
  `CopyAssets` deploys them to `https://<site>/img/avatar/...`. Do **not** wire them into any
  template — hosting only.
  - Copy to `web/img/avatar/`: `site-transparent-128.png`, `site-transparent-256.png`,
    `site-transparent-512.png`, `linkedin-400.jpg`, `hh-500.jpg` (the glow-graded set; the
    pre-grade originals are kept in `tmp/avatar/_original/` if ever needed).
  - The byte-identical `avatar-transparent-512.png` has already been removed — nothing to dedup.
- Acceptance Criteria:
  - `web/img/avatar/` contains exactly the five files above; `git status` shows them tracked
    (they are under `web/`, not the gitignored `tmp/`).
  - Dimensions unchanged from source: 128², 256², 512² PNG; 400² and 500² JPG (spot-check
    `sips -g pixelWidth -g pixelHeight <file>`).
  - `make build` copies them into `build/img/avatar/` (verify the tree exists after a build).
  - No template references them yet (grep `templates/` and `web/css` for `avatar/` → none).
- Pitfalls & edge cases: `tmp/` is gitignored — a file left in `tmp/avatar/` will silently not
  deploy. Keep the `avatar/` subdirectory so the ~0.45 MB of images do not clutter `web/img/`
  root next to `og.png`/`favicon.svg`. These are binary assets in git — acceptable and small.
- Complexity: Easy

### Task 2: Generate face favicons + apple-touch-icon from the avatar (one-time asset prep)
- Description: One-time local raster generation (no Go code) from the tight-crop
  `site-transparent-512.png` head. Produce, commit to `web/img/`:
  - `favicon-16.png` (16×16), `favicon-32.png` (32×32), optionally `favicon-48.png` (48×48) —
    downscaled from the 512 source (more source detail → cleaner small icons). Transparent
    background is fine for tab favicons.
  - `apple-touch-icon.png` (180×180) — iOS composites this onto a home screen and does **not**
    honor transparency well; **flatten onto a solid background** (brand `#0b0e14` or white).
  - Commands (macOS `sips` is built-in; ImageMagick via `brew install imagemagick`):
    - `sips -Z 32 -o web/img/favicon-32.png web/img/avatar/site-transparent-512.png` (and 16, 48).
    - apple-touch-icon needs a flatten, so prefer ImageMagick:
      `magick web/img/avatar/site-transparent-512.png -resize 180x180 -background '#0b0e14' -flatten web/img/apple-touch-icon.png`.
  - **Visual-check gate + fallback (HONEST CAVEAT):** a detailed cartoon face at 16×16 is very
    likely to be mush. Open the generated 16/32 at 100% and judge legibility. Decision tree:
    - **If the 16/32 face reads:** ship the PNGs; **drop the terminal `favicon.svg`** reference
      in Task 4 (the terminal glyph contradicts the whole "not a terminal page" goal). Delete
      the old `web/img/favicon.svg` file, or repurpose it (next branch).
    - **If the face is mush at 16px:** fall back to a **simplified mark** — a monogram (`S`) or
      head silhouette derived from the avatar. A clean mark is SVG-friendly: author it as a
      **new** `web/img/favicon.svg` (face-derived, NOT the terminal chevron) for modern browsers
      and keep the 32-px PNG raster for legacy. In this branch, Task 4 keeps an SVG `<link>` but
      pointing at the new mark.
- Acceptance Criteria:
  - `web/img/favicon-16.png`, `favicon-32.png` (and optional `-48`), `web/img/apple-touch-icon.png`
    exist, tracked, at the exact pixel sizes named.
  - `apple-touch-icon.png` has a **non-transparent** background (open it and confirm; iOS would
    otherwise render black corners).
  - A recorded verdict on the visual-check gate: "face legible at 16px → SVG dropped" **or**
    "mush → fallback mark authored, SVG kept as `<face-mark>`." The chosen branch drives Task 4.
  - `make build` copies all generated icons into `build/img/`.
- Pitfalls & edge cases: generating 16/32 from the 128 source instead of the 512 yields muddier
  icons — use the 512. Do not leave the terminal `favicon.svg` referenced "just in case" — that
  reintroduces exactly the terminal look this feature removes. Keep the favicon **filenames
  stable** after this lands (they are cached `immutable`, see Task 7) — a later face change needs
  a filename bump.
- Complexity: Medium (mechanical, but the legibility judgment + fallback is a real decision)

### Task 3: Add SEO/JSON-LD view-model fields to `internal/dto/page.go`
- Description: Extend the `Page` struct and `NewPage` with the new metadata, keeping **all
  locale mapping and URL assembly in the dto layer** (the template stays logic-free, matching how
  `Alternates`/`CanonicalURL` are already computed). Add:
  - `OGLocale string` — this page's OG locale (`en`→`en_US`, `ru`→`ru_RU`), `""` if unmapped.
  - `OGLocaleAlternates []string` — the OG locales of the **other** built, mapped locales.
  - `OGImageAlt string` — alt text for the OG card, = `Person.Name + " — " + Person.Title`
    (locale-correct, describes what the card shows).
  - `OGImageWidth int`, `OGImageHeight int` — `1200` / `630` (named package consts
    `ogImageWidth`/`ogImageHeight` so the magic numbers have a single home; they describe the
    committed `og.png`).
  - `PersonLD template.HTML` — the complete, injection-safe `<script type="application/ld+json">`
    block built in **Task 4**; declared here as the field it populates.
  - Helpers (same package): `ogLocale(lang) string` over a package-level
    `map[string]string{"en":"en_US","ru":"ru_RU"}`; `ogLocaleAlternates(current, all)` iterating
    `allLocales`, skipping `current` and unmapped codes; `profileURLs(contacts)` collecting
    `c.URL` for contacts whose URL begins `http://` or `https://` (this yields GitHub + Telegram +
    LinkedIn from the current data and **excludes** the `mailto:` Email and the URL-less Location).
  - `twitter:image` reuses the existing `.OGImage` (no new field). `og:site_name` uses
    `.Resume.Person.Name` directly in the template (no new field).
- Acceptance Criteria:
  - `page_test.go` subtests (extend `TestNewPage`):
    - en page (locales en, ru, qa): `OGLocale == "en_US"`; `OGLocaleAlternates == ["ru_RU"]`
      (qa skipped as unmapped).
    - ru page: `OGLocale == "ru_RU"`; `OGLocaleAlternates == ["en_US"]`.
    - qa page: `OGLocale == ""`; `OGLocaleAlternates == ["en_US","ru_RU"]`.
    - `OGImageWidth == 1200`, `OGImageHeight == 630`.
    - `OGImageAlt == Person.Name + " — " + Person.Title`.
    - `profileURLs` over a fixture with a `mailto:` contact, a URL-less contact, and two
      `https://` contacts returns exactly the two `https://` URLs, in order.
  - Existing `TestNewPage` subtests (which use a `"de"` locale and a contact-less résumé) still
    pass unchanged — unmapped `"de"` yields `OGLocale == ""` and does not panic; empty contacts
    yield an empty `sameAs`.
  - `make test` green.
- Pitfalls & edge cases: `OGLocaleAlternates` must **exclude the current locale** and skip
  unmapped codes (so a `qa`/`de` build does not emit an invalid `og:locale:alternate`). `sameAs`
  is derived **per loaded locale**, so a locale that omits a profile contact gets a smaller
  `sameAs` (qa lacks LinkedIn — acceptable, it is test-only); en/ru are in parity. Do **not**
  hardcode the profile URLs — derive from `Contacts` so adding hh later is a data-only change.
- Complexity: Medium

### Task 4: Build the injection-safe schema.org Person JSON-LD (the sharp one)
- Description: This is the correctness/security-critical task. Build the `Person` object in Go,
  marshal with `encoding/json`, and emit it as a ready-made `<script>` block so **no résumé
  string can break out of the script element.** Add to the dto package a helper
  `buildPersonLD(name, jobTitle, url, image string, sameAs []string) (template.HTML, error)`
  and call it from `NewPage`, computing `image = siteURL + "img/avatar/site-transparent-512.png"`
  and `url = canonical`, `sameAs = profileURLs(r.Contacts)`.
  - **Safety recipe (two independent guards):**
    1. `json.Marshal` (crucially **not** a `json.Encoder` with `SetEscapeHTML(false)`) escapes
       `<`, `>`, `&` to `<`, `>`, `&` and also `U+2028/U+2029`. A literal
       `</script>` or `<!--` inside any value therefore becomes `</script>` /
       `<!--`, which **cannot** terminate or comment-inject the script element.
    2. The `<script type="application/ld+json">` … `</script>` wrapper is a **static string
       literal**, never assembled from résumé data.
  - The result is returned as `template.HTML` so `html/template` emits it verbatim. This bypass is
    justified and does **not** violate the project's "no `template.HTML` on external data" rule:
    the payload is **first-party** résumé data that has **already been HTML-escaped by
    `json.Marshal`** — it is not raw external input. Document this rationale in a comment on the
    helper.
  - **Error handling:** for a struct of `string`/`[]string`, `json.Marshal` cannot fail
    (invalid UTF-8 is replaced, not errored). `NewPage` swallows the (impossible) error by leaving
    `PersonLD` empty and letting the template omit the block — schema.org is a progressive
    enhancement whose absence must never fail the build. Document why the error degrades rather
    than propagates. (Strict propagation would require changing `NewPage` to return `(Page,
    error)` and touching every call site for an error that cannot occur — rejected as churn.)
- Acceptance Criteria:
  - `buildPersonLD` emits `<script type="application/ld+json">{…}</script>` with a JSON object
    whose fields are `@context: "https://schema.org"`, `@type: "Person"`, `name`, `jobTitle`,
    `url`, `image`, and `sameAs` (omitted when empty via `omitempty`).
  - **Valid-JSON test:** strip the wrapper, `json.Unmarshal` the inner text into a map, assert the
    fields above are present and correct.
  - **Hostile-string test (the load-bearing one):** call `buildPersonLD` with
    `name = "Seilbek </script><script>alert(1)</script>"`; assert the rendered string
    (a) does **not** contain the literal `</script><script>alert`, (b) **does** contain
    `</script>`, and (c) the inner JSON still `Unmarshal`s and round-trips `name` back
    to the exact hostile literal (proving correct escaping, not corruption).
  - `NewPage` populates `PersonLD` for the real en and ru résumés; the ru block carries the
    Cyrillic name and localized `jobTitle` and parses cleanly.
  - `make test` green.
- Pitfalls & edge cases: do **not** build the JSON by string-concatenating template fields or with
  a `text/template` — that reopens the injection hole. Do **not** switch to
  `json.NewEncoder(...).SetEscapeHTML(false)` for "prettier" output — that removes guard #1. Keep
  `image`/`url` **absolute** (schema.org requires it). `sameAs` with `omitempty` drops cleanly when
  a résumé has no profile contacts.
- Complexity: Hard
- Code Example:
  ```go
  // buildPersonLD renders a schema.org Person as a ready-to-emit ld+json script.
  // Injection safety rests on two facts: (1) json.Marshal escapes '<','>','&' to
  // <,>,&, so no value can emit a literal "</script>"; (2) the
  // <script> wrapper is a static literal, never built from data. The result is
  // template.HTML because the payload is first-party data already HTML-escaped by
  // json.Marshal — not raw external input — so this is not a "bypass on external data".
  func buildPersonLD(name, jobTitle, url, image string, sameAs []string) (template.HTML, error) {
      doc := struct {
          Context  string   `json:"@context"`
          Type     string   `json:"@type"`
          Name     string   `json:"name"`
          JobTitle string   `json:"jobTitle"`
          URL      string   `json:"url"`
          Image    string   `json:"image"`
          SameAs   []string `json:"sameAs,omitempty"`
      }{
          Context: "https://schema.org", Type: "Person",
          Name: name, JobTitle: jobTitle, URL: url, Image: image, SameAs: sameAs,
      }
      b, err := json.Marshal(doc) // default escapeHTML=true — the guard
      if err != nil {
          return "", err
      }
      return template.HTML(`<script type="application/ld+json">` + string(b) + `</script>`), nil
  }
  ```

### Task 5: Wire the new `<head>` metadata into `templates/layout.html.tmpl`
- Description: Add the OG/Twitter/icon/JSON-LD tags to the `<head>` (currently ~lines 15–29).
  All values come from the Task 3/4 fields — no logic in the template.
  - After the existing `og:image`: `<meta property="og:image:alt" content="{{ .OGImageAlt }}">`,
    `<meta property="og:image:width" content="{{ .OGImageWidth }}">`,
    `<meta property="og:image:height" content="{{ .OGImageHeight }}">`,
    `<meta property="og:site_name" content="{{ .Resume.Person.Name }}">`.
  - After `twitter:description`: `<meta name="twitter:image" content="{{ .OGImage }}">`.
  - OG locale (omit when empty; range the alternates):
    ```
    {{- with .OGLocale }}
    <meta property="og:locale" content="{{ . }}">
    {{- end }}
    {{- range .OGLocaleAlternates }}
    <meta property="og:locale:alternate" content="{{ . }}">
    {{- end }}
    ```
  - Replace the terminal `<link rel="icon" href="/img/favicon.svg" ...>` per the Task 2 verdict:
    ```
    <link rel="icon" href="/img/favicon-32.png" sizes="32x32" type="image/png">
    <link rel="icon" href="/img/favicon-16.png" sizes="16x16" type="image/png">
    <link rel="apple-touch-icon" href="/img/apple-touch-icon.png">
    ```
    If Task 2 took the fallback branch, add first:
    `<link rel="icon" href="/img/favicon.svg" type="image/svg+xml">` (the new face-mark SVG).
  - Before `</head>`, emit the JSON-LD: `{{- with .PersonLD }}{{ . }}{{- end }}`.
- Acceptance Criteria:
  - A render test (extend `internal/application/site/integration_test.go`, or a focused renderer
    test executing the `layout` template with a real `dto.Page`) asserts the built HTML contains:
    `og:image:alt`, `og:image:width" content="1200"`, `og:image:height" content="630"`,
    `og:site_name`, `twitter:image` (= the og.png URL), `og:locale" content="en_US"` on the en
    page, at least one `og:locale:alternate`, the three icon `<link>`s, and one
    `<script type="application/ld+json">` block.
  - The built `build/index.html` no longer references the terminal `favicon.svg` (unless the
    Task 2 fallback intentionally kept a face-mark SVG).
  - No `template.HTML` appears anywhere except the Task 4 `PersonLD` (grep the template + dto).
  - Content stays fully readable with JS disabled (these are static `<head>` tags; no JS
    dependency introduced).
  - `make build` green; the built `ru` page carries `og:locale" content="ru_RU"` and the
    Cyrillic-name JSON-LD.
- Pitfalls & edge cases: keep `html/template` auto-escaping on every attribute value (all fields
  flow through it; only `PersonLD` is pre-built). Put `og:locale:alternate` tags **after**
  `og:locale` (convention). Do not duplicate the now-removed terminal-favicon link.
- Complexity: Easy

### Task 6: Decide whether the client locale switcher rewrites `og:locale` (flag, likely no-op)
- Description: `web/js/main.js` `swapPage` already rewrites `canonical` + `og:url` on a
  client-side locale swap (~lines 112–117). The new `og:locale` (and the `PersonLD` block) become
  **stale** after a JS swap. Decide and record whether to also rewrite them.
  - **Recommendation: do nothing (flag only).** Crawlers and preview bots read the **server-
    rendered per-locale HTML** (each locale is its own URL with correct `og:locale` + JSON-LD);
    they do not execute the switcher. The stale state exists only in a live human's DOM after a
    manual swap and is invisible to SEO/social consumers. Rewriting it is cosmetic.
- Acceptance Criteria:
  - A one-line decision recorded in this plan / the PR: "not rewritten — crawlers read
    server-rendered per-locale pages; low priority."
  - If the team nonetheless wants parity, the minimal change is documented: in `swapPage`, after
    the `og:url` rewrite, set `og:locale` from a small `{en:"en_US",ru:"ru_RU"}` map and either
    re-fetch or omit the JSON-LD (it carries the localized `jobTitle`). **Not implemented in this
    plan.**
- Pitfalls & edge cases: if implemented later, keep the JS map in sync with the Go
  `ogLocaleByLang` map — two sources of the same truth (a reason to prefer *not* implementing it).
- Complexity: Easy

### Task 7: Verify caching + CSP for the new image and JSON-LD assets (`web/_headers`) — decision, likely no change
- Description: Confirm the new assets are correctly served; **decide the cache rule** and record
  why. `web/_headers` already sets `/img/* → Cache-Control: public, max-age=31536000, immutable`,
  which already covers `og.png`.
  - **Decision: inherit the existing `/img/* immutable` rule — no `_headers` change.** The new
    favicons, apple-touch-icon, and avatars are content-stable by filename (like the fonts/css the
    repo already caches `immutable`). This keeps `_headers` untouched and, deliberately, **avoids
    any textual conflict with plan 001's PDF cache rule.**
  - **Filename-bump discipline** (record it): because icons are `immutable`, a future face change
    must ship under a **new filename** with a matching template update — the same versioning
    discipline the repo already uses for `/css`, `/js`, `/fonts` (and the `?v=` query on CSS/JS).
  - **CSP verification (no change needed), with rationale:**
    - Icons/avatars are same-origin `/img/*` → covered by `img-src 'self'`.
    - The inline `<script type="application/ld+json">` is a **non-executed data block**; CSP
      `script-src` governs *execution*, so it does **not** block ld+json and **no**
      `'unsafe-inline'` is required. Confirm empirically: load the built page and check the
      browser console shows **no CSP violation** for the JSON-LD.
- Acceptance Criteria:
  - `web/_headers` is unchanged; a note in the PR records the inherit-immutable decision, the
    filename-bump discipline, and the CSP reasoning above.
  - After `make build`, `build/_headers` still carries the existing `/img/*` immutable rule and
    the new icons/avatars live under `build/img/`.
  - Manual confirmation (during Task 2's visual check or a local `make run`) that the built page
    logs no CSP violation for the JSON-LD block and the favicon loads.
- Pitfalls & edge cases: do **not** add a shorter-TTL carve-out for icons — it complicates
  `_headers` for assets that change ~never and diverges from the repo's established
  `/img/* immutable` policy (which already governs `og.png`). If a face is ever re-cut, bump the
  filename instead.
- Complexity: Easy

### Task 8: Flag hh (and confirm the LinkedIn resolution) as required user input
- Description: Close Open Question 3 explicitly. **LinkedIn is resolved** — its URL is already in
  `en.json`/`ru.json` contacts, so `sameAs` picks it up with no user action. **hh is missing** —
  no `hh.ru`/`hh.kz` URL exists in any content file, though an `hh-500.jpg` avatar exists (implying
  a profile). Because `sameAs` is **derived from `contacts[]`**, the clean fix is data-only.
- Acceptance Criteria (decision, not code):
  - Recorded flag: "**hh profile URL is required user input.** To list it in `sameAs`, add a
    `{"label":"hh","value":"…","url":"https://…"}` contact to **each** production locale
    (`en.json`, `ru.json`) — this also surfaces it as an on-page contact (it is a public profile,
    so that is acceptable). No Go change is needed; `profileURLs` picks it up automatically."
  - If the owner wants hh in `sameAs` **without** showing it as a page contact, that is a
    different requirement (a dedicated non-contact profiles list) and a **separate** follow-up —
    flagged, out of scope here.
  - Cross-locale note recorded: keep the profile contacts in parity across `en`/`ru` so every
    page's `sameAs` matches (they are today; `qa` is test-only and may differ).
- Pitfalls & edge cases: none code-side; this task is a gate that surfaces the one true unknown so
  the engineer does not invent an hh URL.
- Complexity: Easy

## Execution Order

**Precondition:** plan 001 is merged (or plan 002's `internal/dto/page.go` + `page_test.go` edits
are rebased onto it) — see the Overview table.

1. **Task 8** — resolve/flag hh + LinkedIn first (surfaces the only user-input unknown before code).
2. **Task 1** — commit hosted avatars (independent; blocks Task 2, which resizes from them).
3. **Task 2** — generate favicons/apple-touch-icon + run the visual-check gate (needs Task 1; its
   verdict drives Task 5's favicon `<link>`s).
4. **Task 3** — dto SEO/locale fields (independent Go work; can run in parallel with Tasks 1–2).
5. **Task 4** — JSON-LD builder + tests (needs Task 3's `PersonLD` field and `profileURLs`).
6. **Task 5** — wire `<head>` tags (needs Tasks 2, 3, 4).
7. **Task 7** — `_headers`/CSP verification (after assets exist; before final gate).
8. **Task 6** — record the switcher decision (any time; no code).

Parallelizable: Tasks **3→4** (Go) run independently of Tasks **1→2** (assets); Task **8** is a
gate that should come first; Task **6** is a paper decision.

## Risks

- **16×16 face illegibility.** A detailed cartoon head almost certainly turns to mush at favicon
  size. Mitigation: Task 2's explicit visual-check gate + simplified-mark fallback; the whole
  favicon change is reversible (drop the PNG links, restore an SVG mark).
- **JSON-LD script-context injection.** The headline correctness risk. Mitigated by Task 4's
  two-guard recipe (`json.Marshal` HTML-escaping + static wrapper) and the hostile-string test
  that proves a `</script>` payload cannot break out.
- **Reviewer false-positive on "inline script under `script-src 'self'`."** A reviewer may flag
  the ld+json block as a CSP violation. Pre-empted by Task 7's documented rationale (data block,
  not executed) + the empirical console check.
- **Stale-icon caching.** `immutable` on `/img/*` means a future face change won't reach cached
  clients without a filename bump. Accepted and documented (Task 7); matches the repo's existing
  font/css policy and the just-added `og.png`.
- **Cross-locale `sameAs` drift.** Because `sameAs` derives per loaded locale, a locale missing a
  profile contact yields a different `sameAs`. en/ru are in parity today; `qa` (test-only) differs
  harmlessly. Flagged in Task 8.
- **Merge conflict with plan 001** on `internal/dto/page.go` / `page_test.go`. Mitigated by the
  serialization precondition; `web/_headers` is deliberately left unchanged here to avoid a second
  conflict point.

## Trade-offs

- **`sameAs` derived from `contacts[]` (decision: chose derive over hardcode) because** it needs no
  code change to add hh later (data-only), stays in parity with the on-page contacts, and keeps
  profile URLs in their single existing home. Cost: `sameAs` varies if a locale omits a contact
  (acceptable; `qa` only).
- **JSON-LD via `json.Marshal` + `template.HTML` (chose over building JSON in the template)
  because** marshaling in Go with default HTML-escaping is the only injection-safe way to emit a
  script-context data block; assembling JSON from template fields would reopen the `</script>`
  break-out. Cost: one justified, documented `template.HTML` on first-party, already-escaped bytes.
- **Degrade-on-marshal-error over propagate (chose degrade) because** the input is a struct of
  strings that cannot make `json.Marshal` fail, and JSON-LD is a progressive enhancement — omitting
  it must never fail the build. Cost: an (impossible) error is swallowed with a documented reason,
  avoiding a `(Page, error)` signature change across all call sites.
- **`og:image:width/height` as dto constants over template literals (chose fields) because** it
  co-locates all `og:image:*` metadata with `OGImage`, makes them assertable in `page_test.go`,
  and names the magic numbers once. Cost: two constant fields on `Page`.
- **Favicon PNGs, drop the terminal SVG (chose raster face over keeping the glyph) because** the
  explicit goal is "not a terminal page"; the avatar source is raster, so a face SVG is only
  reachable via the fallback simplified-mark branch. Cost: PNG favicons are fixed-resolution;
  mitigated by shipping 16/32(/48) + a 180 apple-touch-icon.
- **Inherit `/img/* immutable`, no `_headers` change (chose reuse over a new carve-out) because**
  icons/avatars change ~never, the repo already caches `/img/*` (incl. `og.png`) immutable, and it
  avoids a textual conflict with plan 001. Cost: a future face change needs a filename bump +
  template update (documented discipline).
- **No client-switcher `og:locale` rewrite (chose flag over implement) because** crawlers read the
  server-rendered per-locale pages, not the JS-swapped DOM, so the stale state is SEO-invisible.
  Cost: a live human's DOM shows a stale `og:locale`/JSON-LD after a manual swap — cosmetic.

## Open Questions (resolved defaults / flagged)

1. **Avatar subset + naming** — RESOLVED (default): `web/img/avatar/` with the transparent site
   set (128/256/512) + `linkedin-400.jpg` + `hh-500.jpg`; drop the byte-identical
   `avatar-transparent-512.png` (md5-confirmed dup).
2. **Favicon fallback if 16px is unreadable** — RESOLVED (process): generate, eyeball at 100%,
   fall back to a simplified monogram/silhouette mark; **drop the terminal `favicon.svg`** either
   way (the fallback branch may reintroduce an SVG with a *new* face-mark, not the terminal glyph).
3. **`sameAs` profile URLs** — PARTIALLY RESOLVED: **GitHub, Telegram, and LinkedIn are already in
   the content data** (no user input needed). **hh is absent everywhere → the exact hh profile URL
   is REQUIRED USER INPUT** (add it as an `hh` contact in `en.json` + `ru.json`, or confirm hh
   should be omitted). See Task 8.
4. **`qa` OG-locale handling** — RESOLVED (default): `qa` has no mapping → its own `og:locale` is
   omitted and it is skipped as an *alternate* on other pages; it still lists the real locales as
   its own alternates. Generic, no `qa`-specific code.
5. **schema.org `image` variant** — RESOLVED (default, minor): `site-transparent-512.png`
   (on-brand, largest square). Switch to a white-bg square (`linkedin-400.jpg`/`hh-500.jpg`) if a
   transparent avatar reads poorly in a search avatar circle — flagged, non-blocking.

### Required user input before/at implementation

- **The exact hh profile URL** (e.g. `https://hh.ru/resume/…` or `https://…hh.kz/…`), or an
  explicit "omit hh from `sameAs`." This is the **only** blocking unknown — everything else has a
  safe default. (LinkedIn is **not** blocked; it is already in the data.)
