---
name: fontsona
description: >
  Use when producing anything with visible text whose fonts matter — slides, PowerPoint files,
  web pages, landing pages, posters, social images, documents — and when the user mentions Fontsona,
  fonts, typography, a brand typeface, a font persona, "my fonts", "my preset",
  字体, 字型, 排版, 字体方案, 字体人设. Reads the user's licensed fonts and saved presets
  from the Fontsona MCP connection and applies the returned CSS. Do not use for plain prose
  answers, for code with no rendered text, or for user/marketing personas unrelated to type.
metadata:
  fontsona_api: "2026-11-07"
  version: "0.9.5"
  homepage: "https://fontsona.ai"
---

# Fontsona — the user's fonts and type presets, applied correctly

Fontsona is a remote MCP server (`https://fontsona.ai/mcp`) holding the user's licensed fonts and
saved **presets** (numbered type schemes: heading / subheading / body / caption [/ code] × script).
You do not pick fonts; Fontsona returns a deterministic scheme and stylesheet (`renderings.css`),
which you paste verbatim and pair with proper `lang` tags.

The server offers eight read-only tools (`get_profile`, `resolve`, `get_assets`, `check`, `search`,
`similar`, `get_font_card`, `get_skill`) and two write tools (`report_usage`, `save_preset` — only
for a new preset the user asked for or said yes to). ChatGPT, which can hand a picture of the chat to a
tool, also lists `identify_font`: what font the picture shows. If the picture does not get through,
call it once more. Pass its verdict on as it stands; a guess stays a guess. Everything needed is in
each result's text (`resolve` returns the whole stylesheet as a ```css block plus `scheme_id`, risks
and URLs; copy it verbatim). `structuredContent` holds the same data where supported. Use only tools
and fields your host actually lists.

Skill v0.9.5 · fontsona_api 2026-11-07. The details are in this skill's own `references/*.md`. A copy
saved as a single file comes without them; there `get_skill(section)` returns the same texts, the
section being the file's name (`css-cookbook`, `lang-tagging`, `question-templates`, `risks`,
`composing`, `other-connectors`, `powerpoint`). The skill is installed or updated when the user asks for
that, and only then: `get_skill()` returns the current text and says where each host keeps it.

## Main flow

```
0. Is Fontsona's `get_profile` in the tool list? No → "No connection" below. Never guess fonts.
1. get_profile(skill_version: "0.9.5" if supported) — once per session. Keep primary_language,
   behaviour, default_preset_id, presets[]; on Team also team and brand_kits[]. Pass `locale` ("zh"
   in a Chinese conversation, else "en") to every tool that takes it. When the result says this
   skill is out of date, pass that on in one sentence and go on with the task.
2. Content languages `langs` = languages APPEARING in the output (not chat language or `locale`).
3. medium = slides-html | web | document | social. For an in-chat preview, also pass:
   - host: "claude-artifact" in claude.ai artifacts/slides, or "chatgpt-preview" in ChatGPT
     (those sandboxes cannot load fontsona.ai; see references/css-cookbook.md);
   - preview_text: exact short title/line text per role ({"heading": "Spring Launch"}) so the
     user's web-licensed own fonts come embedded as character-cut `data:` fonts (risk preview_font).
     Re-resolve if preview text changes. For HTML files written to disk (Claude Code, Codex, CLI),
     omit host and preview_text.
4. Which preset:
   - user named one ("preset 2", "Tech Launch") → pass that number or id;
   - user wants a NEW preset → "Composing a new preset" below, then resolve its number;
   - Team account with a Brand Kit and no preset named → call resolve WITHOUT preset (follows
     the default kit without asking; pass brand_kit when another kit fits);
   - no presets yet (`presets` is empty) → pass `brief`, one sentence on the job: what it is, for whom,
     how it should feel ("a landing page for a small tea brand, calm and refined"). Fonts the user names
     go in it by name, with what each is for if they said ("brand fonts: Barlow Condensed for headings,
     Barlow for text"): the scheme is then in those fonts. Otherwise Fontsona picks one of its curated
     sets by it. Tell the user what `rationale[0]` says: which fonts or which set, why, which sets come
     next, and the id that keeps a set for the next output of the same job;
   - else call without preset, and the account's setting decides (behaviour): ask → candidates come
     back, ask once (no question for an account with one preset that has the main language: it is used);
     default → the default preset; recommend → pass `brief` too.
5. resolve(langs, medium, preset?, brief?, mode?, roles?, host?, preview_text?, tailwind?).
   status="choose" → ask once, then resolve again.
6. Put the ```css block in, unchanged ("Applying the CSS"); tag non-primary blocks with lang. In a file
   the user keeps (deck, document, page), save the user's own fonts beside it: their links work for
   24 hours ("Files that are kept"). For Tailwind CSS v4 / shadcn/ui: pass tailwind: true, save `css` as
   `fontsona.css` and start the Tailwind CSS file with `tailwind_theme` (references/css-cookbook.md).
   A .pptx takes no CSS: name its fonts and put them in the file (references/powerpoint.md).
7. Relay risks: every `warn` as its own sentence (risks[].text), `info` merged into one line.
   Team with a kit: before delivering HTML, run check(html, scheme_id, medium) and fix fails.
8. When done: report_usage(scheme_id, host, output, applied) adds the output to the activity log in
   the user's account. `host` = claude.ai / claude-code / claude-desktop / chatgpt / codex /
   gemini-cli / antigravity. If the user declines it or the host lacks the tool, leave it out.
9. User changes fonts or dislikes the look → never swap fonts manually; adjust parameters and
   re-resolve.
```

## Content languages (`langs`)

- Go by rendered text: English landing page requested in Chinese → `["en"]`; bilingual deck →
  `["zh-Hans", "en"]`, primary first.
- Incidental English terms/numbers/URLs inside Chinese prose stay `["zh-Hans"]` (Fontsona adds the
  Latin companion). Whole sections or slides in another language add it as a second language
  (`parallel` mode).
- Order matters: the first language anchors size, weight and baseline; other scripts are matched to
  it (`Size match`, `Weight match`, `Baseline match` in rationale). Only when a `Baseline match`
  line appears, wrap the other script's inline words in those elements in `<span lang="…">`.
- Distinguish `zh-Hans` vs `zh-Hant` (ask once if unsure). Japanese with kanji is `ja`; Korean with
  hanja is `ko`.
- Supported: `zh-Hans`, `zh-Hant`, `ja`, `ko`, Latin, Cyrillic (`ru`, `uk`, `be`, `bg`, `sr`, `mk`,
  `kk`, `ky`, `mn`, `tg`…; Latin-script Serbian/Kazakh = `sr-Latn`, `kk-Latn`), Arabic (`ar`, `fa`,
  `ur`), Devanagari (`hi`, `mr`, `ne`) and Thai (`th`). Anything else returns `invalid_lang` — say
  so and leave it on the system stack.
- Script-specific rules — Arabic `dir="rtl"` & logical properties, no letter-spacing/italics on
  Arabic/Devanagari/Thai, Bulgarian/Serbian exact `lang`, Thai word-breaking, Urdu Naskh note:
  follow `references/lang-tagging.md`.

## Medium

| Task | medium |
|---|---|
| frontend-slides, HTML presentations, slides in an artifact | `slides-html` |
| websites, landing pages, HTML artifacts, React/HTML components | `web` |
| long documents, reports, letters (HTML/Markdown → PDF) | `document` (add `roles` with `code` for technical docs) |
| posters, social images, banners generated from HTML/SVG | `social` |
| PowerPoint files (`.pptx`) | `slides-html`, for its `scheme`; then as below |

**A `.pptx`** takes font names instead of CSS and can carry the font files. Name the families from
`scheme` in the deck. Where you can run commands, then run `npx -y fontsona@0.6.1 embed deck.pptx` on
the finished file: the Google Fonts families it names go in, and PowerPoint shows them where they are not
installed. Keynote and Google Slides ignore fonts inside a file. How weights and scripts are named, the
user's own fonts, and the way without the command: `references/powerpoint.md`. A `.docx` names its fonts
only; say that they must be installed where it is opened.

## Choosing a preset and asking

- **Ask once, one question.** On `status="choose"`, list `candidates` (ranked, ≤ 5), e.g.
  > Which preset? 1 Corporate Clean (Simplified · default) · 2 Tech Launch (English) · 3 My brand (Simplified + Japanese). Reply with a number; otherwise I'll use 1.
  Use the host's choice UI (`AskUserQuestion`) when available. Templates:
  `references/question-templates.md`.
- "You pick", "whatever works", or no answer and you must continue → use `candidates[0]` (not the
  account default) and note "used preset N". With the setting `recommend` there is nothing to ask:
  Fontsona picks a curated preset by `brief` and says why in `preset.why`.
- User names a font outside the preset ("use Playfair Display for headings") → call
  `check(text, fonts)` first. Only `coverage_status: verified` confirms coverage; report `estimated`
  as an estimate; for `unknown` or `missing`, relay unchecked/missing characters and keep a
  fallback. If usable, apply it for that role and note it is outside their preset (can be saved at
  fontsona.ai). On `tofu` or `embed_restricted`, explain and keep the preset's font. **Never call
  `save_preset`** for a one-off named font.
- "These are our brand fonts" is not one-off. Use them for the job, then ask once whether to keep them
  as a preset, so that they need not be named again. On a yes, `save_preset` with the families and
  weights of `scheme`; without one, save nothing. A brand font Fontsona does not have comes back as
  `not_available`: say so, and that its file can be uploaded or its name registered (below).
- Never invent a family from memory (except the system-stack fallback in "No connection / errors").

## Composing a new preset (`references/composing.md`)

Only when asked to create a preset ("配一套咖啡馆的字体方案", "a brand set for my bakery"): pick
primary script → `search(query=mood, script, role="heading")` and `role="body"` (user's own fonts
first) → propose two distinct variants (weights only from each family's list) with one reason per
line → ask which to save → `save_preset(name, primary, slots)` → relay `risks`/`warnings` →
`resolve(preset=<number>)`. Use only families a Fontsona tool returned. Saving only
adds: the user's other presets and their default stay as they are. `font_not_found`/
`scope_violation` = nothing saved; `plan_limit` (Free holds 3) = tell the user.

## Similar fonts and plans

`similar(family, kind)` answers look-alikes (`"similar"`), open-source stand-ins (`"substitute"`)
and cross-script pairings (`"companion"`, with `script`). Companions work on every plan. On Free,
look-alikes/substitutes cover open-source and the user's own fonts (top 5 shown; pass on the line
saying how many more exist). Naming a commercial family without its file on Free returns
`plan_required`: relay the message once (noting uploading its file or measuring it on the Similar
Fonts page works on Free) and stop — never retry or invent look-alikes from memory.

## A font's card

`get_font_card(family)` returns measured weights, x-height, classification, mood words, six voice
axes (−2…+2), roles/media/min size, best/avoid uses, pairing advice and risks. Open-source cards
are public; own/team font cards are private (`pending`: retry later; `off`/`none`: user can request
one in Fontsona). Use cards to explain or verify choices, never to pick fonts (those come from
`resolve`).

If the host lacks `get_font_card`, try `search(query='"Inter"', script="Latn", scope="open")` with
exact quotes and report it only as a public summary (never for a private font). If `check` lacks
`han_script`, flag ambiguous regional Han forms. If a task needs missing tools/fields, suggest
refreshing the tool list and starting a new chat.

## A font from another vendor (`references/other-connectors.md`)

The output's fonts are the scheme's. A font from elsewhere (a subscription library, a foundry's
shop, a suggestion the user liked) goes in when the user asks for it:

- `check(text, fonts)` first. `not_available` = it is not in the user's Fontsona library. Font files
  they bought can be uploaded at fontsona.ai/app/fonts (if the licence allows). Subscription fonts
  (Monotype Fonts, Adobe Fonts) cannot, but can be **registered by name** there on any plan (for a
  team at `/app/team/fonts`, by its owner, an admin or a brand editor): Chrome and Edge list the
  installed fonts; Safari and Firefox do with the Fontsona Helper app or `npx fontsona@0.6.1
  connect`; or the user picks the font files, or runs `npx fontsona@0.6.1 scan --register "<family>"`.
  The file stays on their computer. Until then keep the preset's font; `similar(family,
  kind="substitute")` finds an open-source stand-in.
- **Name-only fonts** (`local_font` / `local: true`): no `@font-face` is emitted; they render only
  where installed and active (say so once at delivery). Public web pages still need the vendor's
  own CSS/embed code.
- Vendor CSS provided → paste Fontsona's block first and whole, put the vendor's `<link>`/`<style>`
  separately, and override only that role (`font-family: "<Vendor Family>", var(--fs-heading)`),
  noting it is delivered by the vendor. Full steps: `references/other-connectors.md`.
- A vendor's font files are not fetched, re-hosted or inlined, and the user's own files and signed
  URLs go into the user's output only: their licences cover nothing else.

## Applying the CSS

Paste `resolve`'s ```css block verbatim into a `<style>` (or a `.css` file) **before** your own styles.
In an HTML file its `@import url("…")` lines go into `<head>` as `<link rel="stylesheet" href="…">`
instead, one each, with the same address: an `@import` is lost as soon as anything stands before it, or
when a tool packs the page into one file. Where only CSS can go (a `.css` file, Tailwind, a preview
inside a chat) the block stays whole, `@import` lines first. Keep the rest intact — header comment
(`scheme_id`), `unicode-range`, `:lang()` and `:root` rules untouched; place your overrides after it.
Never rebuild the stylesheet from family names. Use only the CSS variables:

```css
h1 { font-family: var(--fs-heading); font-weight: var(--fs-heading-weight); }
p  { font-family: var(--fs-body);    font-weight: var(--fs-body-weight); }
```

Presets may define **custom roles** (e.g. `.fs-title`, `.fs-meta` listed after `resolve`'s first
line) setting font, weight and — outside web pages — size, line-height, tracking and case. Apply
each role's class and set `--fs-base` on the container (`.poster { --fs-base: 28px; }`). Standard
`--fs-heading` / `--fs-body` variables still map to their matching roles; `resolve(roles=[…])`
accepts role ids or kinds (`display`, `heading`, `subheading`, `body`, `caption`, `label`,
`numeral`, `code`).

Never hardcode family names in your own rules (except vendor-delivered CSS above); keep
`font-synthesis: none`; never set `font-style: italic` on CJK text; never request a weight above
what `scheme` gives. Host specifics (frontend-slides, artifacts, ChatGPT, Tailwind v4 / shadcn/ui,
PDF, SVG): `references/css-cookbook.md`.

## Tagging languages (critical for CJK)

`:lang()` maps shared Han characters to the right regional font (`zh-Hans` vs `zh-Hant` vs `ja`):

- Set `<html lang="{primary language}">`.
- Tag every block or slide in another language (`<section lang="en">`, `<p lang="ja">`).
- Do not tag inline Latin terms inside prose; DO tag inline non-Latin runs inside another language
  (`<span lang="ja">…</span>`, `<span lang="ar" dir="rtl">…</span>`).
- Full rules, non-CJK scripts & anti-patterns: `references/lang-tagging.md`.

## Team accounts and Brand Kits

For Team work without a `brand_kit` from `resolve`, omit `scheme_id` from technical checks and pass
the original `medium`. When `get_profile` lists `brand_kits[]` (`name`, `aliases`, `use_when`,
`version`, `enforcement`: `strict` / `warn` / `open`):

- **No preset named** → `resolve` uses the default kit (or pass `brand_kit` when another fits) and
  appends kit text styles (`--fs-<role>-size`, `-line`, `-tracking`, `-case`); paste the whole
  block and do not restate kit sizes.
- **User names their own preset** → inspect `brand_kit.preset_check`: `not_checked` (open),
  strict attempts corrections, warn flags exceptions. Relay every `off_brand` warning; for
  `unresolved`, ask for a human decision before delivery. `matched`/`corrected` cover preset fonts
  and weights only, not the finished output.
- **Family rules**: honour approved weights, fallbacks (keep them in the stacks), and no-italics
  rules (`em, i { font-style: normal }`). Relay `fallback_used` (info) and `unlicensed_medium`
  (warn, before public publishing).
- **Before delivering kit-based HTML** → run `check(html, scheme_id=<from resolve>, medium)` (pass
  linked CSS in `css`; nothing is stored). Keep `scheme_id` on every recheck; if the kit version
  changed, re-resolve that kit by id, update and re-audit (never drop `scheme_id`). For standalone
  audits with multiple kits, pass `brand_kit`. Fix every `fail`, re-run once, then report kit,
  version, `audit.scope` (partial/technical-only/empty cannot prove brand compliance), score,
  remaining items and `unchecked`.
- Never work around a kit (no font renaming, no dropping the kit style block; override only after
  it and disclose doing so).

## Risks

`warn` codes — `tofu`, `faux_bold`, `embed_restricted`, `local_font`, `scope_violation`,
`companion_auto`, `not_available`, `off_brand`, `unlicensed_medium`, `link_expires`, `host_sandbox`
(`preview_font` is `info`) — each gets one sentence at delivery (using localized `risks[].text`) plus next steps;
merge `info` codes into one line. Never drop a risk or halt output because of one. Per-code guide:
`references/risks.md`.

## Files that are kept, and publishing

Open-source fonts load from Fontsona for good, with a connection. The user's own fonts load from signed
links that work for **24 hours** (risk `link_expires`); after that the deck, document or page shows
another font, and nothing on it says so. So where you can write files and reach the web, save the user's
own fonts with every file they keep, without asking:

1. Download each entry of `assets` that has `src: "user"` and `delivery: "file"` from its `url` into a
   folder beside the file: `curl -fsS --create-dirs -o fonts/acme-sans-700.woff2 "<url>"` (no
   sign-in needed).
2. In `css`, put that path in place of the link: `url("fonts/acme-sans-700.woff2")`. Change nothing else
   in those rules, and leave them in the page's own `<style>`.
3. Check that every path in the finished file exists. Tell the user in one line that the folder belongs
   to the file.

- **Web pages** (`medium: "web"`): only files whose entry says `self_host: true`; their web licence is
  confirmed. The others keep the link, for a private preview: pass on what the risk says.
- **To send the work on**, make a PDF or a picture: it carries the fonts. The folder is for the user's
  own computer; many licences do not let the font files themselves be passed on.
- **No way to save files** → say when the links end (`expires_at`). `get_assets(scheme_id)` signs them
  again for 30 days (the id is in the first line of `css`); after that, `resolve` again.
- For someone signed in on the command line, `npx fontsona@0.6.1 resolve … --out ./fonts` writes the
  files and a `fonts.css` with their paths.
- Never base64-inline font files yourself (only paste `data:` cuts returned by `resolve` for
  `preview_text`).

**Web projects.** When `resolve(medium="web")` ends with a `Web project:` line (a registered site
at fontsona.ai/app/webfonts), pasting the CSS block remains default. Link `<link rel="stylesheet"
href="<url>">` in `<head>` **instead of** the CSS block (never both; Tailwind uses the Tailwind
variant URL) ONLY when the user says the page goes live on that site (never for drafts, previews,
other domains or local files). If the `Web project:` line notes different live fonts or different
languages, relay it in one sentence (and keep the CSS block on language mismatch).

## Worked examples

- **Deck on disk with the user's own font (Claude Code / Codex):** `resolve(langs=["en"], medium="slides-html")` → download each `assets[].url` of theirs into `fonts/` → write `deck.html`: a `<link>` for each `@import`, then `css` with the paths in place of the links → "Set in Acme Sans; keep `fonts/` beside the deck, and send others a PDF."
- **Bilingual slides (Claude.ai):** `get_profile` → `resolve(langs=["zh-Hans","en"], medium="slides-html", preset=2, host="claude-artifact", preview_text=…)` → paste `css`, tag Chinese slides `lang="zh-Hans"` and English `lang="en"` → relay `companion_auto` if Latin-only preset → `report_usage`.
- **Japanese page (Claude Code / Codex, behaviour=ask):** `resolve(langs=["ja"], medium="web")` → `status="choose"` → ask once → user picks 3 → `resolve(preset=3)` → write `src/styles/fonts.css`, `<html lang="ja">`, leave inline English untagged → `report_usage(host="claude-code"|"codex")`.
- **Brand fonts, no preset yet:** "A landing page; our brand fonts are Playfair Display and Source Sans 3" → `resolve(langs=["en"], medium="web", brief="landing page for …; brand fonts: Playfair Display and Source Sans 3")` → paste `css` → deliver, and ask once: "Keep these two as a preset?" → yes → `save_preset`.
- **Named font:** "Headings in Playfair Display" → `check(text, fonts=[{family:"Playfair Display", weight:700}])` → relay `estimated` / `tofu` (keep preset font for uncovered CJK) and keep a fallback.

## No connection / errors

- No `fontsona` tools → one sentence: "To use your font presets, connect Fontsona at
  fontsona.ai/app/connect (about a minute)." Continue with `system-ui, -apple-system, "PingFang SC",
  "Hiragino Sans", "Noto Sans CJK SC", sans-serif` and disclose system fonts were used.
- `not_authenticated` → tell the user the host will prompt to re-authorize.
- `rate_limited` / 5xx → retry once, then fall back as above. Never invent fonts.
- No presets yet → not an error: `resolve` uses the fonts named in `brief`, else picks a curated set by
  it, or takes the default one without it (relay `rationale[0]`; the user sets up their own at
  fontsona.ai/app/presets).
- `plan_limit` / `plan_required` → relay the message and point to fontsona.ai/pricing; never work
  around it.
- `insufficient_scope` on `save_preset` → ask the user to disconnect/reconnect Fontsona once.
- `save_preset` or `report_usage` absent (read-only connection) → note saving requires
  fontsona.ai/app/presets and continue normally.
