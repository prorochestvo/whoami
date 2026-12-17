---
name: project-cv-pdf-export
description: CV PDF export for whoami — pure-Go build-time generation, decided approach and plan pointer (plan 001)
metadata:
  type: project
---

whoami has a planned **build-time CV PDF export** feature: one clean light print/ATS
A4 PDF per locale, generated from `domain.Resume` and linked from each page. Plan:
`.agents/plans/completed/001-cv-pdf-build-time.md`.

Decided (do not re-litigate): pure-Go / CGO-free generation with **`github.com/go-pdf/fpdf`**
(chosen over maroto/v2 and gopdf because the CV is flowing prose + variable bullet lists
needing `MultiCell` auto-wrap/pagination); a headless-browser/chromedp render of the dark
site was explicitly rejected (Chromium in CI, non-deterministic, terrible printed CV).

**Why:** the owner wants an always-in-sync résumé PDF; the generator already runs in CI on
every push to main + monthly, so build-time = refreshed on every change.

**How to apply:** package placement is `internal/infrastructure/pdf` (external-lib adapter,
`domain`-only dep, mirrors `infrastructure/github`); it emits bytes, and the per-locale write
path stays in `site.Renderer`. Font choice is forced by [[project-cyrillic-font-constraint]]
(embed a Unicode TTF). fpdf is the module's first functional dependency (previously only
testify) — keep it isolated to that one package. If revisiting, check whether plan 001 has
shipped (then go.mod/code are authoritative) before assuming this is still pending.
