# css-cookbook — putting `renderings.css` into each kind of output

`resolve()` returns `css` with six numbered sections: `@import` of Fontsona's hosted
stylesheet (and, for families Fontsona does not host yet, Google Fonts), inline `@font-face`
for the user's own fonts (signed URLs, 24 h), `:root` variables, minimal element rules,
`:lang()` mappings, and a medium rule. The rules below keep those working.

## Always

1. Paste `css` **verbatim** into a `<style>` (or a `fonts.css` you `<link>`), **before** your own
   styles — as one unbroken block, header comment (scheme_id), `unicode-range` and `:lang()` rules
   included; do not fold its `:root` or element rules into your own sections or edit them, override
   after it instead. `@import` must be the first statements of the stylesheet it sits in — a `<style>`
   that starts with your reset and then `@import` silently drops the import.
2. Use the variables, never family names:
   `--fs-heading` / `--fs-heading-weight`, `--fs-subheading[-weight]`, `--fs-body[-weight]`,
   `--fs-caption[-weight]`, `--fs-code` (when `roles` included `code`), `--fs-leading-cjk`,
   `--fs-leading-latin`, `--fs-latin-size` (parallel mode only).
3. Keep `font-synthesis: none` (the medium rule). Faux bold / italic is what Fontsona exists to prevent.
4. Weights: only the ones in `scheme`. Do not write `font-weight: 900` on a family whose scheme weight is 700.
5. No `font-style: italic` on CJK text; for Latin-only italics check `check()` first (its `italic` field says whether the family has one).
6. Line height: CJK body text `line-height: var(--fs-leading-cjk)` (1.75, 1.8 in parallel mode);
   Latin body `var(--fs-leading-latin)` (1.5); headings 1.2.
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
- Rendered inside the claude.ai chat as an artifact → `host: "claude-artifact"` (see below). Written to disk (Claude Code, Codex, the CLI) or hosted by the user → omit `host`; the file loads `/f/css` and the signed URLs normally.
- Put `css` into the deck's global stylesheet (first thing in it).
- Point the theme tokens at the variables: heading font → `var(--fs-heading)`, body font → `var(--fs-body)`.
- Each slide container gets `lang` when its language differs from `<html lang>`.
- Titles `line-height: 1.2`; body `var(--fs-leading-cjk)` for CJK decks.
- `.slide { font-synthesis: none }` is already in the CSS.

### Claude.ai artifact (HTML, React, frontend-slides rendered in the claude.ai chat)
- Applies only to the in-chat preview. The same deck or page written to a file in Claude Code / Codex, or opened
  from disk, has no sandbox — do not pass `host` there.
- **Call `resolve` with `host: "claude-artifact"`.** The artifact sandbox only loads stylesheets from
  `fonts.googleapis.com` and fonts from `fonts.gstatic.com` or `data:` URIs — everything else is blocked
  silently, including Fontsona's `/f/css` and the signed URLs of the user's own fonts. With that `host`,
  `resolve` imports every open-source family from Google Fonts and keeps the user's fonts as `local()` +
  signed URL (the URL is ignored in the preview and loads once the HTML is opened outside Claude), and
  returns a `host_sandbox` risk you must relay. Do not add Google imports by hand; do not inline fonts as base64.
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
- For the copy the user will save or deploy, call `resolve` again without `host`.
- `report_usage(host="chatgpt")`. ChatGPT may ask the user to confirm it (it records something);
  if they decline, move on.

### Claude Code / Codex / website projects
- No `host` here: files on disk load `/f/css` and the signed URLs normally.
- Write `css` to `src/styles/fonts.css` (or the project's global stylesheet) and import it at the entry point, before the rest.
- Next.js / Vite / Astro all accept `@import url()` in CSS. Do not wrap Fontsona's families in `next/font` (it would try to self-host them and break the slices).
- Tailwind: `theme.extend.fontFamily = { heading: "var(--fs-heading)", body: "var(--fs-body)", code: "var(--fs-code)" }` → `font-heading`, `font-body`, `font-code`.
- **A site registered as a Web project** (`resolve`'s text ends with `Web project: … registered for example.com at https://fontsona.ai/k/….css`) and the user says this code deploys to that site: skip `fonts.css` and put `<link rel="stylesheet" href="https://fontsona.ai/k/….css">` in the document `<head>` (Next.js: the root layout; Astro: the base layout; plain HTML: every page) — instead of the CSS block, never both. The variables are the same, so the Tailwind mapping above does not change. The fonts load on that domain and on `localhost`; on any other domain the address answers with fallback fonts only. Any other destination, or none stated: keep the CSS block.

### Document → PDF (`medium: "document"`)
- `css` + the page rules you need (`@page { margin: 2cm }` is included).
- A user font delivered `name_only` (embedding restricted) must be installed on the machine that renders the PDF; otherwise it falls back. Tell the user which one.
- Built with python-docx / python-pptx instead of HTML: set runs of the first language at the role size and the other script's runs at role size × that slot's `size_adjust` (when present), in that slot's `weight`, and — when it has `baseline_shift` — with that run's baseline offset: python-pptx `run.font._rPr.set("baseline", str(round(shift * 100000)))` (−0.07 → "-7000"); python-docx `w:position` in half-points (`round(shift * size_pt * 2)`).

### Poster / social image (HTML screenshot or SVG)
- Wait for fonts before capturing: `await document.fonts.ready`.
- SVG: inline `css` in a `<style>` inside the SVG; put `lang` on `<text>` elements (or on `<g>` groups).

## Anti-patterns (each one has broken real outputs)

- Writing `font-family: "Noto Sans SC"` in your own rules → ignores the Latin-first stack and the `:lang()` mapping.
- Forgetting `lang` on a Japanese section inside a Chinese deck → kanji rendered with the Simplified font.
- `@import` after other rules → ignored by browsers; the deck shows system fonts.
- `font-style: italic` on Chinese → synthesized slanting.
- `font-weight: 900` with a user font that only has 400 → synthesized bold (`font-synthesis: none` turns it into *no* bold instead; either way, wrong).
- Base64-inlining a user font → huge HTML and a licence problem.
