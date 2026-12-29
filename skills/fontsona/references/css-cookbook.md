# css-cookbook — putting `renderings.css` into each kind of output

`resolve()` returns `css` with six numbered sections: `@import` of Fontsona's hosted
stylesheet (and, for families Fontsona does not host yet, Google Fonts), inline `@font-face`
for the user's own fonts (signed URLs, 24 h), `:root` variables, minimal element rules,
`:lang()` mappings, and a medium rule. The rules below keep those working.

## Always

1. Paste `css` **verbatim** into a `<style>` (or a `.css` file), **before** your own styles — as one
   unbroken block, header comment (scheme_id), `unicode-range` and `:lang()` rules included; do not fold
   its `:root` or element rules into your own sections or edit them, override after it instead.
   **In an HTML file, write its `@import` lines as links in `<head>`**, above that `<style>`, one each and
   with the same address:
   ```html
   <link rel="stylesheet" href="https://fontsona.ai/f/css?family=Inter:wght@400;700&display=swap">
   <style>/* the rest of css, then your own styles */</style>
   ```
   An `@import` must be the first statement of its sheet: a `<style>` that starts with your reset and
   then `@import` silently drops it. Tools that pack a page into one file often take the fonts of a
   `<link>` along and lose those of an `@import` (measured with one of them, 2026-12-25: all four fonts
   with `<link>`, none with `@import`). In a `.css` file, a Tailwind project and the previews inside a
   chat the lines stay `@import`, first.
2. Use the variables, never family names:
   `--fs-heading` / `--fs-heading-weight`, `--fs-subheading[-weight]`, `--fs-body[-weight]`,
   `--fs-caption[-weight]`, `--fs-code` (when `roles` included `code`), `--fs-leading-cjk`,
   `--fs-leading-latin`, `--fs-latin-size` (parallel mode only).
3. Keep `font-synthesis: none` (the medium rule). Faux bold / italic is what Fontsona exists to prevent.
4. Weights: only the ones in `scheme`. Do not write `font-weight: 900` on a family whose scheme weight is 700.
5. No `font-style: italic` on CJK text; for Latin-only italics check `check()` first (its `italic` field says whether the family has one).
6. Line height: CJK body text `line-height: var(--fs-leading-cjk)` (1.75, 1.8 in parallel mode);
   Latin body `var(--fs-leading-latin)` (1.5); `h1` 1.2 and `h2`, `h3` 1.3, each 0.1 more in Chinese,
   Japanese and Korean. The stylesheet sets these by `lang`, so tag a heading in another language
   than the page's, and leave `line-height` out of your own heading rules: one there would hold for
   every language.
   A scheme with Chinese or Japanese also sets `text-autospace: normal` and
   `text-spacing-trim: trim-start` on the page (a narrow gap where CJK meets Latin letters or digits,
   and no blank half-em before an opening bracket at the start of a line): leave them in. Browsers
   without these properties ignore them.
7. Sizes across scripts: the first language in `langs` is set at the size you write; a slot of
   another script may carry `size_adjust` (e.g. 1.14 for EB Garamond next to Chinese, or 0.90 for
   Noto Serif SC inside English text) so it looks as big. The CSS already applies it with
   `size-adjust` — do not scale those runs again in HTML. Outputs that do not read the CSS
   (PowerPoint, Word, canvas, an image model's text layer) multiply those runs' font size by
   `size_adjust` themselves — the text result shows the same factor as a rationale line
   (`Size match · EB Garamond ×1.14`). So put the main language first in `langs`.
8. Weight across scripts: a slot may carry `weight_from` — its face was moved to the weight whose
   strokes look as heavy as the first language's (`Weight match · Inter 500→400`). The CSS already
   serves that file at the role's `--fs-<role>-weight`; keep using the variable, never the number.
   Office and canvas outputs use the slot's `weight` (the matched one) for those runs.
9. Baseline across scripts: a slot may carry `baseline_shift` (em, + = up), e.g. −0.07 for Anton
   inside a Chinese poster title, so the Latin caps centre on the ideographs. CSS cannot shift one
   font's baseline, so the stylesheet moves runs tagged with their language: inside those elements
   write `<span lang="en">…</span>` around Latin words in CJK text (or `<span lang="zh-Hans">` around
   CJK words in Latin text). Untagged runs stay on the shared baseline — fine for body text, where
   shifts are below 0.02 em and none is emitted.
10. Right-to-left (Arabic, Persian, Urdu): the stylesheet carries `:lang(ar){direction:rtl;letter-spacing:0}`,
    a line-height for those blocks (`--fs-leading-arab`) and taller title line-heights; you supply
    `dir="rtl"` with `lang` on the blocks, and logical properties in your own layout CSS. Lists,
    quotes and tables mirror on their own once `dir` is set. Keep numbers and Latin product names
    as typed — the browser's bidi algorithm places them. For slides, set `dir="rtl"` on each
    Arabic slide, not on the deck.
11. Devanagari and Thai: left to right, on the Latin baseline, with line-heights of their own —
    `--fs-leading-deva` (1.75) and `--fs-leading-thai` (1.8) for running text and taller title
    line-heights, applied to `p:lang(hi)`, `h1:lang(th)`… when the page's first language is another
    script, and as the page's `--fs-leading` when it is theirs. Devanagari also gets
    `:lang(hi){letter-spacing:0}`. Do not set a fixed `height` or `overflow:hidden` on lines of
    either script: vowel signs and tone marks above the letters are the first thing to be clipped.

## By host / output

### frontend-slides (HTML presentation)
- Rendered inside the claude.ai chat as an artifact → `host: "claude-artifact"` (see below). Written to disk (Claude Code, Codex, the CLI) or hosted by the user → omit `host`.
- A deck is shown days after it is made, and the links to the user's own fonts work for 24 hours: save those fonts in a folder beside the deck and put their paths in `css` (SKILL.md, "Files that are kept"). Measured on a six-page deck (2026-12-24): a day later all 916 characters set in the brand's font had fallen back.
- frontend-slides keeps the fonts of the template that is chosen. The scheme's fonts take their place from the start: in all three style previews, and in the final deck.
- Put `css` first in the deck's `<style>`, its `@import` lines as `<link>`s in `<head>`.
- Point the theme tokens at the variables: heading font → `var(--fs-heading)`, body font → `var(--fs-body)`.
- Each slide container gets `lang` when its language differs from `<html lang>`.
- Titles `line-height: 1.2`, 1.3 in Chinese, Japanese and Korean; body `var(--fs-leading-cjk)` for CJK decks.
- `.slide { font-synthesis: none }` is already in the CSS.

### Claude.ai artifact (HTML, React, frontend-slides rendered in the claude.ai chat)
- Applies only to the in-chat preview. The same deck or page written to a file in Claude Code / Codex, or opened
  from disk, has no sandbox — do not pass `host` there.
- **Call `resolve` with `host: "claude-artifact"`.** The artifact sandbox loads stylesheets and fonts from
  Google Fonts and from a few public CDNs (jsDelivr's npm packages, cdnjs, unpkg), and `data:` fonts;
  everything else is blocked silently, including Fontsona's `/f/css` and the signed URLs of the user's own
  fonts (measured 2026-12-25). With that `host`, `resolve` imports every open-source family Google serves
  from Google Fonts; a family only Fontsona hosts comes from jsDelivr when Fontsource publishes it (about
  40 families, Pretendard and LXGW WenKai among them) and otherwise shows as a Google stand-in; the user's
  own fonts stay `local()` + signed URL (the URL is ignored in the preview and loads once the HTML is
  opened outside Claude). It returns a `host_sandbox` risk you must relay. Do not add font imports by hand;
  do not inline fonts as base64.
- **Also pass `preview_text`**: role → the exact text the artifact shows in that role, titles and short
  lines only (`{"heading": "Spring Launch", "subheading": "Ten new colours"}`; a preset with roles of its
  own takes its role ids). Each of the user's fonts whose web licence they confirmed on Fontsona then comes
  in `css` cut to those characters and embedded as a `data:` font (a few KB; risk `preview_font`), so the
  titles show in the user's real fonts inside the artifact. Paste that block as it is, base64 included.
  Characters outside the text you passed show the stand-in: when you change a title or add one, call
  `resolve` again with the new text. Body copy is too long to embed; leave it out.
- `<style>` in `<head>`, `css` first (so its `@import` is first), then the artifact's styles.
- React artifact: one global `<style>{css}</style>` at the root (or `index.css` with `css` on top).
- The same HTML saved to disk or deployed anywhere else has no such limit — then call `resolve` again
  without `host` to get the self-hosted stylesheet.

### ChatGPT (a code block's Preview, an inline visualization)
- Applies only to HTML shown inside the chat. A file Codex writes to disk, or one the user downloads and
  opens in a browser, has no sandbox — do not pass `host` there.
- **Call `resolve` with `host: "chatgpt-preview"`.** ChatGPT's preview sandbox (`*.web-sandbox.oaiusercontent.com`)
  loads stylesheets and fonts from Google Fonts and from a few public CDNs (jsDelivr, cdnjs, unpkg,
  Bunny Fonts), and blocks Fontsona's `/f/css` and Adobe Fonts (measured 2026-11-20). With that `host`,
  `resolve` imports every open-source family Google serves from Google Fonts; a family only Fontsona
  hosts comes from jsDelivr when Fontsource publishes it (about 40 families, Pretendard and LXGW WenKai
  among them) and otherwise shows as a Google stand-in; the user's own fonts stay `local()` + signed URL.
  It returns a `host_sandbox` risk you must relay. Do not add font imports by hand; do not inline fonts
  as base64.
- **Also pass `preview_text`** (role → the exact text the preview shows in it, titles and short lines):
  the user's fonts whose web licence they confirmed come embedded for those characters, as in a Claude
  artifact above (`data:` fonts load in ChatGPT's preview too, measured 2026-11-20).
- For the copy the user will save or deploy, call `resolve` again without `host`.
- `report_usage(host="chatgpt")`. ChatGPT may ask the user to confirm it (it records something);
  if they decline, move on.

### Claude Code / Codex / website projects
- No `host` here: files on disk load `/f/css`, and the signed URLs of the user's own fonts for 24 hours. What stays in the project has those fonts saved in it (only files with `self_host: true`; SKILL.md, "Files that are kept"): `public/fonts/` or beside the stylesheet, as the project does it.
- Write `css` to `src/styles/fonts.css` (or the project's global stylesheet) and import it at the entry point, before the rest.
- Vite accepts `@import url()` in CSS (and Astro, which builds with Vite). Next.js 16 builds with Turbopack, which silently drops an `@import` whose address holds a comma, and Fontsona's does when a family has italics (`ital,wght@0,400;…`): in a Next.js project write each comma of that `@import` address as `%2C` (the same address to the server; measured with Next.js 16.5.1, 2026-12-08). Do not wrap Fontsona's families in `next/font` (it would try to self-host them and break the slices).
- A project with Tailwind CSS (shadcn/ui included): see the next section instead.
- **A site registered as a Web project** (`resolve`'s text ends with `Web project: … registered for example.com at https://fontsona.ai/k/….css`) and the user says this code deploys to that site: skip `fonts.css` and put `<link rel="stylesheet" href="https://fontsona.ai/k/….css">` in the document `<head>` (Next.js: the root layout; Astro: the base layout; plain HTML: every page) — instead of the CSS block, never both. The variables are the same, so nothing else changes. The fonts load on that domain and on `localhost`; on any other domain the address answers with fallback fonts only. Any other destination, or none stated: keep the CSS block.

### Tailwind CSS v4 and shadcn/ui (Next.js, React)
- A project whose CSS imports Tailwind CSS v4 (`@import "tailwindcss";`, as a shadcn/ui project on
  Tailwind v4 does): call `resolve` with `tailwind: true`, no `host`. `css` then keeps its rules in
  `@layer fontsona`, after Tailwind's base styles (Preflight) and before its utilities, and
  `tailwind_theme` holds the lines for the CSS file that imports Tailwind.
- Save `css` verbatim as `fontsona.css` beside that file (Next.js App Router: `app/fontsona.css` next to
  `app/globals.css`) and start that file with `tailwind_theme`, for example:
  ```css
  @layer properties, theme, base, fontsona, components, utilities;
  @import "./fontsona.css";
  @import "tailwindcss";

  @theme inline {
    --font-sans: var(--fs-body);
    --font-mono: var(--fs-code);
    --font-heading: var(--fs-heading);
    --font-subheading: var(--fs-subheading);
    --font-body: var(--fs-body);
    --font-caption: var(--fs-caption);
    --font-code: var(--fs-code);
  }
  ```
  The layer order is the file's very first line: without it, or below the imports, Fontsona's rules
  either beat every utility class or lose the headings' weights to Preflight. Keep `@theme inline`:
  a plain `@theme` reads the variables once at `:root`, so a Japanese block in a Chinese page would
  get the Chinese fonts. The `@import` addresses in `css` already write their commas as `%2C` (Next.js
  16's Turbopack drops an `@import` whose address holds a comma): keep them so.
- shadcn/ui: its `globals.css` already has an `@theme inline` block. Replace only its `--font-*` lines
  with these, put the layer order line above everything and `@import "./fontsona.css";` above
  `@import "tailwindcss";`, and leave the rest (colours, radius) alone.
- Classes: `font-sans` is the body text (Tailwind's default family, so the whole page), then
  `font-heading`, `font-subheading`, `font-caption`, `font-mono` / `font-code`. A preset with roles of its
  own adds `font-<role id>` (`font-role-<id>` when the id is one of Tailwind's own names: `bold`,
  `light`, `mono` …) and keeps its `.fs-<role>` classes. A Tailwind class sets the family only;
  Fontsona's rules give `h1`, `h2`, `p`, `code` … their weight and line height, and a utility on the same
  element (`font-light`, `leading-10`, `text-6xl`) wins over them. A role's weight on another element:
  `font-(--fs-heading-weight)`.
- `<html lang>` = the page's first language, and `lang` on blocks in other languages, as everywhere.
  Remove `next/font` for these roles (a new Next.js app loads Geist with it: the import, the constants
  and the classes on `<body>`); it would set the families instead.
- A Web project: with `tailwind`, `resolve`'s `Web project:` line gives the address's Tailwind version
  (`…/k/<id>.css?tailwind`). When the project deploys to that site, link it in the root layout's
  `<head>` instead of `fontsona.css` (drop the file and its import; keep the layer order line and
  `@theme inline`). The self-host package from fontsona.ai (Web Fonts, or a preset's Download menu)
  holds `fonts/fonts-tailwind.css` for the same use: `<link rel="stylesheet" href="/fonts/fonts-tailwind.css">`.
  The Web Fonts page (`/app/webfonts/#code`) writes all of this out for a preset.
- Tailwind CSS v3 (a `tailwind.config.js` and `@tailwind base;`): no `tailwind` flag. v3 has no cascade
  layers of its own, so load the plain `css` after Tailwind's CSS (before it, Preflight resets the
  headings' weights) and map the same names in `tailwind.config.js` → `theme.extend.fontFamily`:
  `{ sans: "var(--fs-body)", heading: "var(--fs-heading)", mono: "var(--fs-code)" }` → `font-heading` ….

### Document → PDF (`medium: "document"`)
- `css` + the page rules you need (`@page { margin: 2cm }` is included).
- The PDF carries its fonts for good. The HTML it is made from loses the user's own fonts after 24 hours unless they are saved beside it (SKILL.md, "Files that are kept").
- A user font delivered `name_only` (embedding restricted) must be installed on the machine that renders the PDF; otherwise it falls back. Tell the user which one.
- Built with python-docx instead of HTML: set runs of the first language at the role size and the other script's runs at role size × that slot's `size_adjust` (when present), in that slot's `weight`, and — when it has `baseline_shift` — with `w:position` in half-points (`round(shift * size_pt * 2)`).

### PowerPoint file (`.pptx`)
- No CSS: the fonts are named on the text and then put into the file. `references/powerpoint.md`.

### Poster / social image (HTML screenshot or SVG)
- Wait for fonts before capturing: `await document.fonts.ready`.
- SVG: inline `css` in a `<style>` inside the SVG; put `lang` on `<text>` elements (or on `<g>` groups).

## Anti-patterns (each one has broken real outputs)

- Writing `font-family: "Noto Sans SC"` in your own rules → ignores the Latin-first stack and the `:lang()` mapping.
- Forgetting `lang` on a Japanese section inside a Chinese deck → kanji rendered with the Simplified font.
- `@import` after other rules → ignored by browsers; the deck shows system fonts. A `<link>` in `<head>` cannot fail this way.
- A deck or page saved with the signed links to the user's own fonts → right today, another font tomorrow.
- `font-style: italic` on Chinese → synthesized slanting.
- `font-weight: 900` with a user font that only has 400 → synthesized bold (`font-synthesis: none` turns it into *no* bold instead; either way, wrong).
- Base64-inlining a user font → huge HTML and a licence problem.
