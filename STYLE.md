# Style Guide – *Unofficial Skyrim Library*

This document captures the house style and formatting conventions for the *Unofficial Skyrim Library* EPUB project so that both human editors and AI agents can produce consistent, EPUB 3.2/3.3–compliant XHTML books.

---

## 1. File Organization & Naming

- Book files live inside `e-book/OEBPS/<category>/` (e.g. `biographies/`, `fiction/`, `history/`, `instruction/`, `journals/`, `notes/`, `plays/`, `politics/`, `religion/`, `travel/`, `unobtainable/`, `creationclub/`).
- Filenames are **all lowercase**, alphanumeric only (no spaces, hyphens, underscores, or apostrophes), ending in `.xhtml` (e.g. `theblackartsontrial.xhtml`, `skyrimsrule.xhtml`).
- Multi-volume works are combined into **one XHTML file** with `id` anchors (`#vol1`, `#vol2`, `#book1`, etc.), except interactive branching books like *Kolb & the Dragon*.
- `toc.xhtml` and `metadata.json` are **intentionally separate**:
  - [e-book/OEBPS/toc.xhtml](e-book/OEBPS/toc.xhtml) is the curated, reader-facing Table of Contents (includes unlinked titles for planned books and compact inline volume links).
  - [e-book/metadata.json](e-book/metadata.json) holds all EPUB packaging metadata, spine order, and nested `nav.xhtml`/`toc.ncx` entries.

---

## 2. XHTML Skeleton

Every book file uses this exact EPUB 3 XHTML template:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:epub="http://www.idpf.org/2007/ops">
<head>
   <title>Book Title</title>
   <link rel="stylesheet" href="../styles/ebookbuild.css" type="text/css"/>
   <meta charset="utf-8"/>
</head>
<body>
   <h1 class="chapterheading">Book Title</h1>

   <h2 class="chapterheading">by Author Name</h2>

   <h3 class="chapterheading">Short editorial summary of the book</h3>

   <p class="noindent top"><img class="illuminated-letter" src="../images/illuminated_letters/t_letter.png" alt="T"/>he opening paragraph begins here…</p>
      <p>Subsequent paragraphs are standard indented paragraphs.</p>

</body>
</html>
```

### Headings & Structure
- `<h1 class="chapterheading">` — Book title (matches `<title>`, or full title with subtitle).
- `<h2 class="chapterheading">` — Author line (`by Author Name`); omit when anonymous/unknown.
- `<h3 class="chapterheading">` — Concise one-line italic editorial blurb (UESP-style description).
- `<h4 id="vol1" class="chapterheading">` — Volume / Book / Act headings inside multi-part works (e.g. `Volume I`, `Book 1`).
- `<h1 id="..." class="subheading">` or `<h2 id="..." class="subheading">` — Left-aligned section subheadings within a book.

### Paragraphs & Formatting Classes (`ebookbuild.css`)
- First paragraph of a book, volume, or section: `<p class="noindent top">`
- Following narrative paragraphs: `<p>` (indented `1em` with oldstyle text figures via CSS)
- Letters / salutations / non-indented lines: `<p class="noindent top">`, `<p class="noindent half-top">`, `<p class="noindent">`
- Block quotes & epigraphs: `<p class="noindent quote top">`, `<p class="quote">`, `<p class="quote right">` (or `p.quote-right`)
- Scene breaks: `<p class="scene-break">⁂</p>` (asterism `⁂`, never `***` or `* * *`)
- Illuminated initial letters: Most books open with `<img class="illuminated-letter" src="../images/illuminated_letters/<x>_letter.png" alt="<X>"/>` (lowercase filename `a_letter.png`–`z_letter.png`, uppercase `alt` letter) followed immediately by the rest of the first word.
- Special scripts: `.daedric` (Oblivion font), `.dragon` (Dragon script), and `.falmer` (Falmer font, if used).
- Plays: Character names in ALL CAPS (`CHARACTER: Dialogue…`) in `<p class="noindent">` (with `top` after stage directions); stage directions italicized in `<p class="noindent top"><i>…</i></p>` / `<p class="noindent"><i>…</i></p>`.
- Poetry & Songs: Stanzas separated with `top` on the first line (`<p class="noindent top">`) and `<p class="noindent">` (or `<br/>` within a stanza) for subsequent lines.

---

## 3. Typography & Editorial Rules

- **Curly quotes & apostrophes:** Always use typographic curly double quotes (`“` `”`), curly single quotes (`‘` `’`), and curly apostrophes (`’`). Never leave straight `"` or `'` in body text.
- **Dashes:**
  - **En dashes for paragraph text:** Spaced en dash (` – `) for parenthetical/interrupting dashes in prose and dialogue; unspaced en dash (`–`) for numeric/date ranges (`4E 172–173`). Replace double hyphens (`--`) and spaced hyphens (` - `).
  - **Em dashes for quotations:** Use em dash (`—`) for epigraph, quote, and letter attributions (e.g., `—Nai Tyrol-Llar`, `— Habd`).
- **Ellipses:** Use the single ellipsis character (`…`), not three separate periods (`...`).
- **Superscripted ordinals:** Format numeric ordinals with `<sup>`, e.g., `1<sup>st</sup>`, `2<sup>nd</sup>`, `3<sup>rd</sup>`, `30<sup>th</sup>`.
- **Typos & `[sic]`:** Books are curated for comfortable reading rather than verbatim wiki transcription. Remove `[sic]` annotations and fix clear spelling/grammar typos from the game text while preserving intentional character dialect.
- **Book titles in prose:** Italicize referenced book titles (`<i>Nords of Skyrim</i>`).

---

## 4. Build & Verification

From the `e-book/` directory:

```bash
python3 ebookbuild.py && java -jar epubcheck.jar SkyrimLibraryUnofficial.epub 2>&1 | tee epublog.md
```

Every commit touching book files should compile cleanly with **0 fatals / 0 errors / 0 warnings** from `epubcheck.jar` and **0 lint warnings** from `ebookbuild.py`.
