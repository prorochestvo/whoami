---
name: project-avatar-seo
description: whoami concern B — host avatar, complete OG/Twitter meta, face favicon, schema.org Person JSON-LD (plan 002); hh URL is the one blocking user input
metadata:
  type: project
---

whoami has a planned **concern B**: host the avatar for stable URLs, complete the
OG/Twitter link-preview meta, replace the terminal favicon with the owner's face, and
emit schema.org `Person` JSON-LD. Plan: `.agents/plans/completed/002-hosted-avatar-and-seo.md`. Separate
from the CV-PDF work ([[project-cv-pdf-export]], plan 001) — no shared design, but both
edit `internal/dto/page.go` + `page_test.go`, so **002's implementation serializes after
001 merges** (or rebases onto it).

Decided (do not re-litigate): avatar is **host-only**, never displayed on the page; keep
`web/img/og.png` as-is; favicons/apple-touch-icon are a **one-time sips/ImageMagick asset-
prep** step (commit PNGs), NOT a Go build-time step — the generator only copies `web/*`.
JSON-LD is built in Go with `json.Marshal` (default HTML-escaping neutralizes a
`</script>` payload) and emitted as `template.HTML` — the one justified bypass, on
first-party already-escaped bytes.

**Why:** the owner wants the search/social preview to read as a person, "not just another
terminal page."

**How to apply:** `sameAs` is derived from résumé `contacts[]` (URLs with http/https), so
GitHub + Telegram + **LinkedIn are already in the data** (en/ru) — no user input. The **one
blocking unknown is the hh profile URL** (an `hh-500.jpg` avatar exists but no hh URL is in
any content file); to include it, add an `hh` contact to en.json + ru.json (data-only, no Go
change). Verify against current code/plan state before assuming this is still pending —
if plan 002 has shipped, the repo is authoritative.
