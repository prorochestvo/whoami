---
name: project-cyrillic-font-constraint
description: whoami ships a Cyrillic (ru) locale, so any glyph-rendering export must embed a Unicode font — core/standard fonts and Latin-only assets silently break ru
metadata:
  type: project
---

whoami's production content is trilingual with a **Cyrillic `ru` locale**
(`content/ru.json`, e.g. `person.name` = "Сейльбек Скиндиров"). Any feature that
rasterizes or renders glyphs from that content — build-time PDF export, text baked into
OG/preview images, printed output — **must use a Unicode font that covers Cyrillic**.
PDF core/standard fonts (Helvetica/Arial/Times, WinAnsi/Standard encoding) contain **no
Cyrillic glyphs** and will render the ru CV as blanks or mojibake, and they do it
*silently* (no error). JetBrains Mono (the site's self-hosted brand font) covers
Latin+Cyrillic+Greek and is the natural embed choice.

**Why:** this killed the "use core Helvetica for max ATS compatibility" option in the CV
PDF plan ([[project-cv-pdf-export]]) — it would have broken the Russian CV. The
constraint is content-script × font-encoding reasoning, not visible in any single file.

**How to apply:** when planning any export/print/image-text feature, do not propose core
PDF fonts, Latin-only TTFs, or system-font assumptions. Require an embedded Unicode TTF
with Cyrillic coverage, and note that glyph coverage caps at the embedded font's
repertoire (a future CJK/Arabic locale needs a different or additional font). Verify by
rendering the real `ru` content, not just `en` — missing glyphs do not raise errors.
