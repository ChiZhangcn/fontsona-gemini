---
name: fontsona
description: >
  Use when producing anything with visible text whose fonts matter — slides, web pages,
  landing pages, posters, social images, documents — and when the user mentions Fontsona,
  fonts, typography, a brand typeface, a font persona, "my fonts", "my preset",
  字体, 字型, 排版, 字体方案, 字体人设. Reads the user's licensed fonts and saved presets
  from the Fontsona MCP connection and applies the returned CSS. Do not use for plain prose
  answers, for code with no rendered text, or for user/marketing personas unrelated to type.
metadata:
  fontsona_api: "2026-11-07"
  version: "0.8.2"
  homepage: "https://fontsona.ai"
---

# Fontsona — the user's fonts and type presets, applied correctly

Fontsona is a remote MCP server (`https://fontsona.ai/mcp`). It holds the user's own licensed
fonts and their saved **presets** (numbered type schemes: heading / subheading / body / caption
[/ code] × script). You do not choose fonts; Fontsona returns a deterministic scheme and a
stylesheet (`renderings.css`), and you put it into the output and tag languages correctly.

The `fontsona` server offers eight read-only tools (`get_profile`, `resolve`,
`get_assets`, `check`, `search`, `similar`, `get_font_card`, `get_skill`) and two write tools
(`report_usage` and `save_preset`; `save_preset` is only for a new preset the user asked you to
compose — see "Composing a new preset"). Everything you need is in each result's text —
`resolve` returns the whole stylesheet as a ```css block, plus scheme_id, risks and URLs; copy
the block, do not retype styles from the family names. `structuredContent` carries the same
data for hosts that pass it through. Use only tools and fields your host actually lists.

Skill v0.8.2 · fontsona_api 2026-11-07. The `references/*.md` named below ship in the zip; if
this skill was saved as a single file, get the same text with `get_skill(section)` —
`css-cookbook`, `lang-tagging`, `question-templates`, `risks`, `composing`, `other-connectors`. To update the skill (or when the
user says "install" and this skill is already here), call `get_skill()`, compare, and propose
the returned SKILL.md verbatim (same text, same language) as a replacement for the skill named
`fontsona` whenever the two differ. That is for hosts with a save-as-skill card (Claude). A host
that writes files (Codex, Claude Code) saves the `get_skill()` text unchanged over this file
instead (`~/.agents/skills/fontsona/SKILL.md` or `~/.claude/skills/fontsona/SKILL.md`). In Gemini
CLI and Antigravity this skill comes inside the Fontsona extension or plugin: write no copy; update
the extension (`gemini extensions update fontsona`) or the plugin instead. The server also serves
this skill over MCP's Skills extension (`skill://fontsona/SKILL.md`): a host that loads skills that
way always has the current text and needs none of the above.

## Main flow

```
0. Is `get_profile` from Fontsona in the tool list? No → "No connection" below. Never guess fonts.
1. get_profile(skill_version: "0.8.2" if supported) — once per session. Keep
   primary_language, behaviour, default_preset_id, presets[]; on a team account also team and
   brand_kits[] (see "Team accounts and Brand Kits"). If its text says the skill is out of date,
   do as that line says (one sentence to the user, offer the update above); never stop for it.
   Reply in the language the user is chatting in, and pass `locale` ("zh" when the chat is in
   Chinese, otherwise "en") to every tool so risks[].text and rationale come back in that language.
2. Content languages `langs` = the languages that will APPEAR in the output (not the chat language,
   and not `locale`).
3. medium = slides-html | web | document | social. If the HTML will be rendered in an in-chat
   preview, also pass host: "claude-artifact" inside the claude.ai chat (HTML/React artifact, or
   a frontend-slides deck shown there), "chatgpt-preview" inside ChatGPT (a code block's Preview
   or an inline visualization). Those sandboxes do not load fontsona.ai (Claude artifacts
   load only Google Fonts and `data:` fonts; ChatGPT's preview also jsDelivr and a few other public
   CDNs), and resolve adapts the CSS (see css-cookbook). With host, also pass `preview_text`: each
   role → the exact text the preview shows in it, titles and short lines only
   (`{"heading": "Spring Launch", "subheading": "Ten new colours"}`). The user's own fonts whose
   web licence they confirmed then come in resolve's css cut to those characters and embedded
   (risk `preview_font`), so the titles show in the user's real fonts inside the preview. Text
   you change or add later shows a stand-in: call resolve again with the new text. An HTML file
   written to disk — Claude Code, Codex, the CLI — is not a preview: omit host and preview_text,
   the file loads Fontsona's CSS normally.
4. Which preset:
   - the user named one ("preset 2", "Tech Launch") → preset = that number or id;
   - the user wants a NEW preset ("make me a warm café preset") → "Composing a new preset" below,
     then come back here with its number;
   - a team account with a Brand Kit and no preset named → call resolve WITHOUT preset: it follows
     the team's default kit and does not ask (pass brand_kit when another kit fits the job);
   - else by behaviour: ask → call resolve WITHOUT preset, get candidates, ask once;
     default → call without preset (Fontsona uses the default); recommend → pass brief.
5. resolve(langs, medium, preset?, brief?, mode?, roles?, host?, preview_text?, tailwind?). status="choose" → ask, then call again.
6. Put the returned ```css block into the output verbatim (see "Applying the CSS"); tag every
   non-primary-language block with lang. A project built with Tailwind CSS v4 (shadcn/ui too): pass
   `tailwind: true` in step 5, save `css` as `fontsona.css` and start the CSS file that imports
   Tailwind with the returned `tailwind_theme` lines (css-cookbook, "Tailwind CSS v4 and shadcn/ui").
7. Relay risks: every `warn` as its own sentence (use risks[].text), `info` merged into one line.
   Team account with a kit: before delivering HTML, check(html=<the finished page>, scheme_id=<from resolve>, medium) and
   fix what fails (see "Team accounts and Brand Kits").
8. When the output is done: report_usage(scheme_id, host, output, applied=true). `host` = where you
   run (claude.ai / claude-code / claude-desktop / chatgpt / codex / gemini-cli / antigravity).
   `feedback` is the USER's reaction, only if they gave one — never rate the result yourself; omit
   it otherwise. Where the host asks the user to confirm this call and they decline, or the tool is
   not offered (some plans expose only the read tools), skip it without comment — the output is
   still done.
9. User changes fonts or says it looks wrong → do not swap fonts yourself; change the
   parameters (preset, mode) and resolve again.
```

## Content languages (`langs`)

- Go by the text that will be rendered. A user writing in Chinese who wants an English landing
  page → `["en"]`. A bilingual deck → `["zh-Hans", "en"]`, primary first.
- Mixed text: English terms, numbers and URLs inside Chinese paragraphs are *incidental* →
  still just `["zh-Hans"]` (Fontsona adds the Latin companion). Whole pages or sections in
  another language make it a second language (`parallel` mode).
- Order matters: the first language keeps the preset's size, weight and position; faces of the
  other scripts are matched to it — as big (`size-adjust`), as heavy (a weight whose strokes
  match) and centred on the same line (a baseline shift). The CSS does all three; the rationale
  shows them as `Size match · <family> ×1.14`, `Weight match · … 600→500`, `Baseline match · …
  down 0.03em`. Put the main language first.
- When a `Baseline match` line appears, wrap the other script's words inside those elements in a
  span with their language — `<h1>季度回顾 <span lang="en">Q3 Review</span></h1>` — the CSS moves
  only tagged runs. No such line (both scripts set in one font, or shifts too small) → no spans.
- Say Simplified or Traditional: `zh-Hans` / `zh-Hant`. If unsure, look at the glyphs or ask
  once. Japanese with kanji is `ja`, not Chinese; Korean with hanja is still `ko`.
- Supported: `zh-Hans`, `zh-Hant`, `ja`, `ko`, Latin-script languages, Cyrillic-script
  languages (`ru`, `uk`, `be`, `bg`, `sr`, `mk`, `kk`, `ky`, `mn`, `tg`…), Arabic-script
  `ar`, `fa`, `ur`, Devanagari-script `hi`, `mr`, `ne`, and Thai `th`. Anything else returns
  `invalid_lang` — tell the user and leave that language on the system stack.
- Cyrillic needs no preset of its own: Fontsona sets it in the preset's Latin font when that
  font has Cyrillic (the rationale says "the same font as the Latin"), and otherwise fills a
  companion for the Cyrillic letters only — relay that `companion_auto` risk. Tag the language
  exactly (`lang="bg"`, `lang="sr"`): Bulgarian and Serbian get their own letterforms from it.
  Serbian or Kazakh written in Latin letters is `sr-Latn`, `kk-Latn`.
- Arabic script (`ar`, `fa`, `ur`) runs right to left. On every block in it write both
  attributes — `<section lang="ar" dir="rtl">`, and `<html lang="ar" dir="rtl">` when it is the
  page's language — and tag Latin words inside it (`<span lang="en">`) only where the rationale
  asks. The stylesheet sets direction, a taller line-height and `letter-spacing: 0` for those
  languages; your own styles must not undo them: no letter-spacing or tracking (it breaks the
  joined letters), no `text-transform`, no italics — emphasise with weight or colour. Mirror the
  layout with logical properties (`margin-inline-start`, `text-align: start`), not left / right.
  A whole English sentence or a URL inside an Arabic paragraph goes in `<span lang="en"
  dir="ltr">`, or its full stop jumps to the wrong end. Keep one digit system per document
  (٠١٢٣ or 0123), the one the user's text uses. Urdu is set
  in Naskh here; say so if the user expects Nastaliq.
- Devanagari (`hi`, `mr`, `ne`) and Thai (`th`) have fonts of their own, like CJK and Arabic,
  and run left to right. Tag every block with its language (`<section lang="hi">`,
  `<p lang="th">`): the stylesheet gives those blocks a taller line-height (marks stack above
  and below the letters) and, for Devanagari, `letter-spacing: 0`. Do not undo them: no
  letter-spacing on Devanagari (it breaks the headline the letters hang from), no
  `text-transform`, no italics in either — emphasise with weight or colour. Thai has no spaces
  between words; `lang="th"` is what lets the browser break lines at word boundaries, so never
  insert spaces or `<br>` to force breaks and never justify Thai with letter-spacing. Keep the
  digits the user typed (०१२३ / ๐๑๒๓ or 0123).

## Medium

| Task | medium |
|---|---|
| frontend-slides, HTML presentations, slides in an artifact | `slides-html` |
| websites, landing pages, HTML artifacts, React/HTML components | `web` |
| long documents, reports, letters (HTML/Markdown → PDF) | `document` (add `roles` with `code` for technical docs) |
| posters, social images, banners generated from HTML/SVG | `social` |

Fontsona delivers CSS only. For a `.pptx` or `.docx` request, tell the user the family names from
`scheme` and that the viewing machine must have them installed; do not pretend to embed fonts.

## Choosing a preset and asking

- **Ask once, one question.** With `status="choose"`, list `candidates` (already ranked:
  presets whose primary script matches the content first, ≤ 5), e.g.

  > Which preset? 1 Corporate Clean (Simplified · default) · 2 Tech Launch (English) ·
  > 3 My brand (Simplified + Japanese). Reply with a number; otherwise I'll use 1.

  Use the host's choice UI (AskUserQuestion) when there is one. Wording in
  `references/question-templates.md` (`get_skill(section="question-templates")`).
- No answer and you must continue → use **`candidates[0]`** (the first candidate, not the
  account default) and say "used preset N" in the delivery note.
- "You pick" / "whatever works" → resolve with a one-sentence `brief` of the job; Fontsona
  picks a curated preset by intent and returns `preset.why`.
- The user names a font that is not in the preset ("use Playfair Display for headings") →
  `check(text, fonts)` first. Only `coverage_status: verified` confirms sample coverage.
  Report `estimated` as an estimate. For `unknown` or `missing`, relay unchecked or missing
  characters and keep a fallback. If usable, apply it for that role and say it is outside their preset,
  mention they can save it as a preset at fontsona.ai. Fails (`tofu`, `embed_restricted`) →
  explain and keep the preset's font for that script. **Never save it yourself** — `save_preset`
  is only for a preset the user asked you to compose, not for a font they named for one job.
- Never fill a scheme from memory. If Fontsona did not return a family, do not use it
  (except the system-stack fallback below).

## Composing a new preset (`references/composing.md`, `get_skill(section="composing")`)

Only when the user asks for a preset itself ("配一套咖啡馆的字体方案", "a brand set for my bakery").
Primary script from the user or `primary_language` → `search(query=mood words, script, role="heading")`
and `role="body"` (the user's own fonts first) → two clearly different variants (heading with
character + neutral readable body; weights only from the family's list) → show both with one
reason per line and ask which to save → `save_preset(name, primary, slots, brief=the user's words)`
→ relay its `risks` / `warnings` → `resolve(preset=<its number>)`. Only families that `search` /
`similar` / `check` returned; `font_not_found` / `scope_violation` mean nothing was saved;
`plan_limit` means the plan's presets are full (Free holds 3) — say so, never remove one.

## Similar fonts and plans

`similar(family, kind)` answers "what looks like X" (`kind: "similar"`), "an open-source stand-in
for X" (`"substitute"`) and "what goes with X in Japanese" (`"companion"`, with `script`).
Companions are on every plan. On the Free plan, look-alikes and substitutes are for an
open-source font or one of the user's own fonts, and list the closest 5; the result says how many
more the full ranking holds — pass that line on. Asked about a commercial family named without
its file, a Free account gets `plan_required`: relay the message once (it says what the plan
covers, that the font's file works on Free — uploaded on the Fonts page or measured on the site's
Similar Fonts page — and where the plans are) and stop there — do not retry, and do not fill the
gap with look-alikes from memory.

## A font's card

`get_font_card(family)` returns Fontsona's card for one family: the facts measured from its files
(weights as stated and as measured, x-height), its classification, mood words (0–3) and six voice
axes (−2…+2), the roles, media and smallest comfortable size it suits, best for / avoid for,
pairing advice, risks and issues. Open-source families have public cards; the user's own fonts and
their team's have cards that only this account sees (state `pending`: ask again later; `off` /
`none`: the user can ask for one in Fontsona). Use it to explain or check a choice in the user's
words ("its Bold measures as a Medium"), never to pick an output's fonts: those come from `resolve`.

If your host lacks `get_font_card`, try `search(query='"Inter"', script="Latn", scope="open")`
with the exact family in double quotes and the relevant script. Report only a public summary
returned for that family. Do not treat it as a full card or apply it to a private font.
If `check` lacks `han_script`, flag regional forms that remain ambiguous. If the task needs a
missing tool or field, suggest refreshing the tool list and starting a new chat.

## Other font connectors (`references/other-connectors.md`, `get_skill(section="other-connectors")`)

The user may have another font server connected next to Fontsona: Monotype's Fonts connector
(`recommend_fonts`), Monotype's Enterprise connector, another foundry's, a font manager's.

- **The preset or Brand Kit still decides the output's fonts.** What another server recommends is
  a typeface the user could license, not one they have: show it as a suggestion and say so; never
  write it into the CSS or a scheme because a tool listed it.
- The user asks to use such a font → `check(text, fonts)` first. Fontsona has it → the named-font
  rule above. `not_available` → it is not in their library: a font they bought is uploaded by the
  user at fontsona.ai/app/fonts, if the licence allows; a subscription font (Monotype Fonts, Adobe
  Fonts) cannot be uploaded anywhere, but the user can **register it by name** on that page, on
  any plan, on a computer where the font is installed (Chrome and Edge list the installed fonts;
  Safari and Firefox list them once Fontsona's helper runs: Fontsona Helper, the app that page
  offers for Mac and Windows, or `npx fontsona@latest connect` in a terminal; or the user chooses
  the font's files; or `npx fontsona scan --register "<family>"` in a terminal there; only a
  description is sent, the file stays on the computer),
  and then put it in a preset. In a team, the owner, an admin or a brand editor can register it
  once for everyone at fontsona.ai/app/team/fonts. You cannot register it for them. Until then
  keep the preset's font; `similar(family, kind="substitute")` looks for a measured open-source
  stand-in.
- **A font registered by name** (`resolve` risk `local_font`; `local: true` from `check`; the
  user's own or their team's): Fontsona holds its name, weights and character coverage, no file. The stylesheet names the
  family and has no `@font-face` for it. It shows where the font is installed and active (the
  user's own computer, a deck or document opened there); everywhere else the next family in the
  stack shows. Say that once at delivery. A page other people will open still needs the vendor's
  own CSS or embed code for that font.
- A vendor's server, or the user, gives you that vendor's CSS for the font → Fontsona's block
  first and whole, the vendor's code exactly as given in a `<link>` or `<style>` of its own, then
  in your own rules `h1 { font-family: "<its family>", var(--fs-heading); }`. Say that this font
  is delivered and vouched for by the vendor, not by Fontsona.
- Send another server only the brief or the family name, never the user's font list, presets or
  kit rules; never fetch, re-host or inline a vendor's font files.

## Applying the CSS

Put the ```css block from `resolve` verbatim into a `<style>` (or a `fonts.css` that you
`<link>`), **before** the output's own styles, with the `@import` lines first. Keep it as one
unbroken block — its header comment (it carries the scheme_id), `unicode-range`, `:lang()` rules
and all — do not merge its `:root` or element rules into your own sections or edit them; put
your overrides (line-height, colour…) after it. Never rebuild the stylesheet yourself from the
family names. Then use only the variables:

```css
h1 { font-family: var(--fs-heading); font-weight: var(--fs-heading-weight); }
p  { font-family: var(--fs-body);    font-weight: var(--fs-body-weight); }
```

A preset may have **its own roles** instead of the four classic ones — a poster's headline,
subtitle, quote, date line and fine print; a deck's cover title, slide titles and big numbers; a
package's product name, claim and price; an app's large title, button labels and numbers.
`get_profile` lists them with the preset, and `resolve`'s text lists them after its first line:
one class per role (`.fs-title`, `.fs-meta` …) that sets its font and weight and, outside web
pages, its size, line height, tracking and case. Give each piece of text its role's class, and set
`--fs-base` (the body size) on the poster, slide or screen container: a role's size is a multiple
of it. `--fs-heading`, `--fs-body` … and `h1`, `p` … still work: each follows the role that does
its job (a poster's `--fs-heading` is its headline). `resolve(roles=[…])` takes role ids, or kinds
(display, heading, subheading, body, caption, label, numeral, code).

```css
.poster { --fs-base: 28px; }   /* then <h1 class="fs-title">, <p class="fs-meta"> … */
```

Do not write family names into your own rules (the one exception is a font another vendor's CSS
delivers, see "Other font connectors"); keep `font-synthesis: none`; never set
`font-style: italic` on CJK text; never ask a user font for a weight above what `scheme`
gives. Host specifics (frontend-slides, Claude.ai artifacts, ChatGPT, Claude Code / Codex
projects, Tailwind CSS and shadcn/ui, PDF, SVG) in `references/css-cookbook.md` (`get_skill(section="css-cookbook")`).

## Tagging languages (critical for CJK)

The stylesheet maps fonts per language with `:lang()`: the same Han character must come from
the Japanese font in a `lang="ja"` block and from the Simplified font in `lang="zh-Hans"`.

- `<html lang="{primary language}">`.
- Every block in another language gets `lang`: `<section lang="en">`, `<p lang="ja">`.
  In slide decks, tag the slide container when a slide's language differs.
- Inline terms and brand names inside a sentence are not tagged; the stack order handles them.
  The one exception: a run in a non-Latin script inside a block of another language (Japanese
  words in a Chinese paragraph, Arabic, Hindi or Thai in an English one) gets `<span lang="ja">` — the
  stylesheet then gives it that script's font for the role it sits in (Arabic: add `dir="rtl"`).
- Details and anti-patterns: `references/lang-tagging.md` (`get_skill(section="lang-tagging")`).

## Team accounts and Brand Kits

For Team work only, if `resolve` returned no `brand_kit`, omit `scheme_id` from the technical
check and pass the original `medium`. When `get_profile` lists kits, the team has published its
type rules as one or more **Brand Kits** (name, aliases, `use_when`, version, `enforcement`:
strict / warn / open). The kit's enforcement level determines how a named preset is handled.

- **No preset named** → `resolve` follows the team's default kit: its scheme for the medium and,
  after the stylesheet, its text styles (`--fs-<role>-size`, `-line`, `-tracking`, `-case`, with
  the element rules that use them). Paste the whole block as usual; do not restate sizes the kit
  sets. Pass `brand_kit` (name, alias or id) when the user names another kit or its `use_when`
  fits the job better. The result says which kit and version it followed (`brand_kit`).
- **The user names a preset of their own** → read `brand_kit.preset_check`. An open kit skips
  this check (`not_checked`). A strict kit attempts corrections, a reminding kit flags exceptions.
  Relay each `off_brand` warning. For `unresolved`, get a manual decision before delivery.
  `matched` and `corrected` cover only preset fonts and weights, never the finished work.
- **The kit's rules for a family** come with the result. Check for weight exceptions and,
  where the rationale says a family takes no italics, do not set it in italics (emphasise with
  weight or colour, and set `em, i { font-style: normal }`); the kit's named fallbacks are already
  in the stacks — keep them. `fallback_used` (info) says where a fallback is what shows;
  `unlicensed_medium` (warn) says the team's licence record for a font leaves web use out — tell
  the user before the page goes anywhere public.
- **Before you deliver kit-based HTML** → `check(html=<the finished page>, scheme_id=<from resolve>, medium)`.
  Keep this ID on every recheck. If the version changed, resolve the same kit again by id, apply
  the update and audit again. Never retry without the ID. For a standalone audit with several
  kits, specify `brand_kit`. Report the kit, version and `audit.scope`. A partial, technical-only
  or empty check cannot establish brand compliance. The Type Audit
  answers eight checks (fonts, weights, italics, text styles, faked bold or italic, fallback
  order, missing characters, licences), each finding with a `fix` to write. Fix every finding of
  level `fail`, run it once more, then tell the user the score, what is left and what
  `unchecked` lists. Pass linked stylesheets' text in `css`; nothing of the page is stored.
- Never work around a kit: do not rename a font to pass the audit, and do not drop the kit's
  style block because a layout is easier without it — override after it, and say that you did.

## Risks

`warn` codes — `tofu`, `faux_bold`, `embed_restricted`, `local_font`, `scope_violation`, `companion_auto`,
`not_available`, `off_brand`, `unlicensed_medium`, `host_sandbox` (when the user's own fonts cannot load in an in-chat preview;
`preview_font`, an `info` code, then says which of them are embedded for the preview text) — each
gets one sentence at delivery (the `text` is already in the user's
language) plus what to do; `info` codes are merged into one line. Do not silently drop a
risk, and do not stop producing because of one. Per-code guidance: `references/risks.md`
(`get_skill(section="risks")`).

## Signed URLs and publishing

URLs for the user's own fonts expire in **24 hours** — fine for previews and one-off outputs.
When the output will be published or shared, say so: open-source `@import`s are permanent, but
after a day the user's own fonts show only where they are installed (the stylesheet names them
with `local()` first); elsewhere the next family in the stack takes over. To keep them on a
published page the user serves the files from their own site, if their licence covers web use:
`get_assets(preset=N)` returns fresh links to the files (on the command line,
`fontsona assets --preset N --out ./fonts` downloads them), and in the published copy the `url(…)`
of those `@font-face` rules — nothing else in the block — changes to where the copies are.
Fontsona itself serves a user's own fonts permanently only through a Web project (below): on a
paid plan, to a site the user registered, once they confirmed the font's web licence. Never inline
font files as base64 yourself: the only `data:` fonts in an output are the small cuts resolve's css
embeds for an in-chat preview (`preview_text`), pasted as they come.

**Web projects.** A user can register a site for a preset at fontsona.ai/app/webfonts and get one
stylesheet address that lasts. When `resolve(medium="web")` uses such a preset, its text ends with
a `Web project:` line naming the site and the address. Pasting the CSS block stays the default.
Link the address — `<link rel="stylesheet" href="…">` in `<head>`, **instead of** the CSS block,
never both, with the same `--fs-*` variables — only when the user says this page will go live on
that site, and only in the file that goes live (with `tailwind`, the line gives the address's Tailwind
version, linked in the root layout instead of `fontsona.css`). A draft, a chat preview (the sandbox cannot load
the address), another domain or a file opened locally keeps the CSS block; if the user has not
said where the page goes, do not guess. The address may serve another font in place of one of the
user's own (no web licence confirmed, a plan without it, or the font is still being prepared): when the
`Web project:` lines say the live site uses other fonts than the CSS, tell the user, in one
sentence, which ones. A line saying the project is served for other languages means: use the CSS.

## Worked examples

**A. Bilingual slides (Claude.ai, frontend-slides).** "Use my preset 2 for a 10-slide Q3
review, Chinese and English." → `get_profile` → `resolve(langs=["zh-Hans","en"],
medium="slides-html", preset=2)` → `mode=parallel` → `css` into the deck, Chinese slides
`lang="zh-Hans"`, English slides `lang="en"` → risk `companion_auto` (preset 2 is a Latin
preset; Chinese filled with Noto Sans SC) → say "Chinese uses Noto Sans SC, filled
automatically; add Simplified to the preset on fontsona.ai to fix it" → `report_usage`.

**B. Japanese product page with English terms (Claude Code or Codex).** "Make a Japanese landing page
with my preset." (behaviour=ask, 3 presets) → `resolve(langs=["ja"], medium="web")` →
`status="choose"` → ask once → user says 3 → `resolve(preset=3)` → write
`src/styles/fonts.css`, `<html lang="ja">`, English terms untagged → `report_usage(host="claude-code")`
(`"codex"` in Codex).

**C. Named font.** "Headings in Playfair Display." → `check(text=heading text,
fonts=[{family:"Playfair Display", weight:700}])` → estimated coverage → retain a fallback and say
"Playfair Display is outside your preset. Coverage is estimated, so I kept a fallback."
If the content has Chinese → `check` reports `tofu` → "Playfair has no Chinese; Chinese
headings keep {family} from your preset".

## No connection / errors

- No `fontsona` tools in the list → one sentence: "To use your font presets, connect Fontsona
  at fontsona.ai/app/connect (about a minute)." Then continue with the system stack —
  `system-ui, -apple-system, "PingFang SC", "Hiragino Sans", "Noto Sans CJK SC", sans-serif` —
  and say clearly that this output uses system fonts, not their preset.
- `not_authenticated` → the host will prompt to re-authorize; say so.
- `rate_limited` or a 5xx → retry once; then fall back as above. Never invent fonts.
- An account with no presets yet is not an error: `resolve` uses Fontsona's default curated preset
  for the content's script and says so in `rationale[0]` / `preset.why`. Relay that line once and
  point to fontsona.ai/app/presets to set up their own; with a `brief`, Fontsona recommends instead.
- `plan_limit` / `plan_required` → a limit of the user's plan, not a failure. Relay the message,
  point to fontsona.ai/pricing for the plans, and carry on with what the plan allows; never work
  around it.
- `insufficient_scope` on `save_preset` → the connection predates that scope: ask the user to
  disconnect and reconnect Fontsona once (or accept the host's reconnect prompt), then save.
- `save_preset` or `report_usage` missing from the tool list (a read-only connection) → say that
  saving needs fontsona.ai/app/presets, and carry on; everything else works.
