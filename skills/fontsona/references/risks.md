# risks — what each code means and what to tell the user

`resolve()` and `check()` return `risks[]` with `level`, `code`, `text` (already in the user's
language), and often `family` / `role` / `script`. Rules: every **warn** is its own sentence at
delivery, with the fix; **info** codes are merged into one line ("Also: …"). Never drop a risk;
never stop producing because of one; never "fix" a risk by picking a different font yourself.

| code | level | meaning | say / do |
|---|---|---|---|
| `tofu` | warn | A font cannot show that script (or covers too little of it); boxes would appear. | Keep the preset's font for that script (Fontsona already did if it could). Name the font and the script. |
| `faux_bold` | warn | The role asks for a weight the font does not have; browsers would synthesize bold — and `font-synthesis: none` stops even that. | Say the heaviest real weight; suggest the user add a bold file or a bolder family to the preset. |
| `embed_restricted` | warn | fsType forbids embedding; the font is delivered by name only. | "{family} is embedding-restricted: on the web it falls back to the next family in the stack; it shows correctly where the font is installed." For PDFs: the rendering machine must have it installed. |
| `local_font` | warn | The font was registered by name from a computer, by the user or for their team (a subscription font, or one whose file must stay on the computer): Fontsona holds no file. The stylesheet names the family and has no `@font-face` for it. | "{family} is on your computer only: it shows where it is installed and active, and {next family} shows everywhere else." For a page other people will open: add the vendor's own web font code (`references/other-connectors.md`, rule 3) or use a font Fontsona can serve. Decks and documents: the machine that opens them needs the font. Never look for the file to embed it. |
| `scope_violation` | warn | Team account: the team's font scope is *licensed only* but no font of the user's or the team's covers this script; an open-source font was kept. | "Your team's font scope is licensed-only, but no font of yours or the team's covers {script}; this output uses {family}. Add one to the team's fonts, or ask the team's owner or an admin to set the scope to licensed + open-source on fontsona.ai/app/team." |
| `companion_auto` | warn | The preset (or, without one, the brief) has no font for this script; Fontsona filled it with a companion by structure. | "{family} was filled in automatically for {script}; to make it permanent, add {script} to the preset on fontsona.ai." |
| `off_brand` | warn | A font or weight falls outside the team's Brand Kit. Strict enforcement can still leave exceptions when a script or an approved file is unavailable. | Say what was corrected. For any unresolved choice, ask for manual review before delivery. A kit owner or admin can allow exceptions. |
| `unlicensed_medium` | warn | Team account, web page: the team's licence record for this font does not list web use. | "The team's licence record for {family} leaves web use out — fine for a draft; before this is published, have the team confirm the licence or use the kit's fallback." |
| `not_available` | warn | For documents: a name-only font; or a font named in `check` or in `brief` that Fontsona could not find at all. | Documents: install locally or choose another. `check` and `brief`: the name is neither the user's nor in the open-source library — ask for the exact name, pass on how to add the font (it is in the text) or fall back to the scheme's font. |
| `link_expires` | warn | The stylesheet loads the user's own fonts from signed links that work for 24 hours. A deck, document or page opened later shows another font, and nothing on it says so. | Where you can save files: do it, then say it is done ("{family}'s files are in `fonts/` beside the deck; keep them together") in place of the warning. How: SKILL.md, "Files that are kept". Where you cannot: pass the sentence on, with the time the links end (`expires_at`). Not for a `.pptx`, which takes no stylesheet. |
| `license_scope` | info | User font not yet marked as web-licensed. | One clause: "web licence not confirmed for {family} (tick it on the Fonts page)". |
| `weight_nearest` | info | Requested weight unavailable; nearest used. | Mention the weight actually used. |
| `scope_substituted` | info | Team account: a font was swapped to respect the team's font scope (licensed ↔ open-source). | "{from} → {to} because your team's font scope is {scope}." |
| `fallback_used` | info | Team account: a font cannot load where the output runs (a chat preview, a font shown by name only, a site it is not served to) and the Brand Kit names a fallback, which is what shows. | One clause: "{family} shows as {fallback} here, as the kit says." |
| `off_scale` | (Type Audit) | Reported when auditing a finished page with `check(html, scheme_id)`: an element's size, line height, letter-spacing or case differs from the kit's text styles. | Write the finding's `fix`, then run the audit again. |
| `weight_gap` | info | Heading and body weights differ by < 200 in the same family. | Mention it; the user can change the preset. |
| `latin_companion_weak` | info | CJK-only content, no Latin slot: digits and English use the CJK font's own Latin. | Mention it; fine for most decks. |
| `large_file` | info | A user font over 300 KB without subsetting on a web output. | Mention load time; Web projects slice and host uploaded fonts automatically on paid plans. |
| `lang_bare_zh` | info | `langs` had plain `zh`; treated as Simplified. | Say which was assumed. |
| `faux_italic` / `small_size` / `vertical_unsupported` / `tnum_missing` | info | `faux_italic` is returned by `check` / Type Audit; the others are reserved for triggers not yet active in `resolve`. | Relay the text if one appears. |

## Phrasing

Lead with the font and the script, then the consequence, then the fix. Keep each to one line:

> ⚠ HYKaiTi is embedding-restricted — on the web it falls back to Noto Serif SC; install it locally to see it.
> ⚠ Launch deck has no Simplified Chinese slot — Chinese uses Noto Sans SC, filled automatically; add Simplified to the preset to make it permanent.
> ⚠ Acme Sans loads from links that end tomorrow at 15:20 — open the deck before then, or save it as a PDF, which keeps the font.
> Also: web licence not confirmed for HYQiHei; Inter has no 450, 500 used.

## `host_sandbox` (info, or warn when the user's own fonts are involved)
Returned when `resolve` was called with `host: "claude-artifact"` or `host: "chatgpt-preview"`. Those
in-chat preview sandboxes cannot load `fontsona.ai`, only Google Fonts and a few public CDNs
(jsDelivr's npm packages among them), so the CSS imports open-source families from those instead of
Fontsona, and the user's own fonts render in the preview only if installed on the viewer's machine,
unless `preview_text` got them embedded (`preview_font`, below): the risk then no longer names them.
Say it in one sentence: "Inside Claude (or ChatGPT) the output loads its open-source fonts from a
public CDN; your {family} shows once you download the HTML and open it outside the chat app within 24
hours (or have it installed locally)." After that its link has ended: `get_assets(scheme_id)` signs it
again. Do not work around it with base64 fonts or hand-written CDN imports.

## `preview_font` (info)
Only with `host` and `preview_text`. Either the user's font is embedded in the stylesheet, cut to the
characters of the text you passed (the titles show in it inside the preview; other text shows a stand-in
there), or it was left out because its web licence is not confirmed: say where to confirm it (the
Fonts page at fontsona.ai; for a team's font, the licence record must list web use). Merge it into the
info line: "Your {family} is embedded for the titles; the rest of the text shows a stand-in in the
preview." When the rationale says a cut was too large or could not be made in time, pass shorter text,
or call `resolve` again a minute later with the same `preview_text`.
