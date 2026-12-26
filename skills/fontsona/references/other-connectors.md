# other-connectors — a font that comes from another vendor

The user has, or wants, a font that is not in their Fontsona library: from a subscription (Monotype
Fonts, Adobe Fonts, Morisawa Fonts), from a foundry's shop, or named in a suggestion they liked.
Fontsona does not sell, fetch or license such fonts. This page says what it can do with one.

## Rules

1. **The output's fonts are the scheme's until the user asks for another.** A typeface that was only
   suggested is not yet a font the user has; what its licence costs and covers is on the vendor's page.
2. **The user asks to use such a font** ("set the headline in Avenir Next") →
   `check(text, fonts=[{family, weight}])` first, as for any named font.
   - Fontsona has it (the user uploaded it, or it is open-source) → the named-font rule in SKILL.md.
   - Fontsona has it **by name** (`local: true` in the result, risk `local_font`): the user, or
     someone who adds fonts for their team, registered it from a computer and Fontsona holds its
     name, weights and character coverage, no file. In a preset, `resolve` names the family in the
     role's stack and writes no `@font-face` for it. It shows where the font is installed and
     active: the user's own computer, a deck or document opened there. Everywhere else the next
     family in the stack shows. Say so once at delivery, and never look for the file to embed,
     convert or inline it. On a page other people will open it needs the vendor's code: rule 3.
   - `not_available` → it is not in the user's Fontsona library. What happens next depends on how
     the user holds the font:

     | The user… | Then |
     |---|---|
     | has not licensed it | It needs a licence first. Keep the preset's font. Offer `similar(family, kind="substitute")` for an open-source stand-in (the plan rule in SKILL.md applies; `font_not_found` means Fontsona has not measured that family: say so, and name no look-alike from memory). |
     | bought it and has the font files | They upload the files at fontsona.ai/app/fonts, if their licence allows it, and add the font to a preset. You cannot upload for them. Until then keep the preset's font. |
     | has it in a subscription library | Those files cannot be uploaded to Fontsona or anywhere else. The user can **register the font by name** at fontsona.ai/app/fonts, on any plan, on a computer where it is installed and active (Chrome and Edge list the installed fonts; Safari and Firefox list them once Fontsona's helper runs: Fontsona Helper, the app that page offers for Mac and Windows, or `npx fontsona@0.6.1 connect` in a terminal; or the user chooses its font files; or `npx fontsona@0.6.1 scan --register "<family>"` in a terminal there; only its name, weights and character coverage are sent, the file stays there), and add it to a preset. In a team, the owner, an admin or a brand editor can register it at fontsona.ai/app/team/fonts instead, for every member's presets and the Brand Kits. You cannot register it for them. It then shows on computers that have it; a web page other people open still gets it only through that vendor's own CSS or embed code (rule 3). |

   - No delivery from the vendor → on a web page keep the preset's font and say why: a family name
     alone shows only on computers where that font is installed. In a `.docx` the family can be named
     in the same way. A `.pptx` can also carry it, when the user has the `.ttf` and a licence that
     allows embedding (`references/powerpoint.md`).
3. **The user has the vendor's CSS or embed code for the font**, from the vendor's site or from a
   tool of the vendor's that they use.
   - Call `resolve` as usual and paste Fontsona's block first and whole.
   - The preset already holds that font by name (`local_font`) and the vendor's CSS declares the
     same family name → add the vendor's code as below and nothing else: the stack already names
     the family. The vendor's CSS declares another name → the override below, with that name.
   - Add the vendor's code exactly as given, in an element of its own: its `<link>` in `<head>`,
     or its `@import` or `@font-face` rules in a separate `<style>`, outside Fontsona's block. Do
     not download the files it points to, do not rewrite its `@font-face` rules, do not inline
     them as base64.
   - In your own rules, after Fontsona's block, put the vendor's family in front of that role's
     variable:

     ```css
     h1, h2 { font-family: "Avenir Next", var(--fs-heading); }
     ```

     Write the family name exactly as the vendor's CSS declares it. This is the one case where a
     family name goes into your own rules. The variable stays in the stack, so other scripts and
     the fallback keep working. Leave other roles alone. Keep the role's weight variable unless
     the font has no such weight; then use one it has.
   - Tell the user, one sentence each: that font is delivered and vouched for by the vendor, not
     by Fontsona, which did not check its characters, weights or licence (`not_available` from
     `check` is expected for it, not an error); sizes and weights of other scripts were matched to
     the preset's own font, so next to this one the match is approximate; an in-chat preview may
     not load a vendor's stylesheet (Claude artifacts and ChatGPT's preview both block Adobe Fonts),
     so there the font may show only once the file is opened outside the chat.
4. **Team accounts: the Brand Kit still decides.** When a vendor's font is not in the kit, the
   Type Audit reports it `off_brand`. Do not rename or hide it; say the kit's owner or an admin can
   add it. Pass the vendor's CSS text to `check(html, css, scheme_id)` when auditing the kit-based result.
5. **Font files stay where they are.** A vendor's font files are not fetched to upload, re-host,
   convert or inline them. The user's own files and Fontsona's signed font URLs go into the user's
   output and nowhere else: the licences behind them cover nothing else.
6. **Documents need the scheme's families installed** on the computer that opens them, and so does a
   `.pptx` without its fonts inside (`references/powerpoint.md`). A font registered by name
   (`local_font`) must be active there to show. The user installs a family, or turns it on in their
   font manager; name the families they need.

## Example

"Landing page for our skincare launch, English."

1. `get_profile` → `resolve(langs=["en"], medium="web")` → the page is built in the preset's fonts:
   "The page uses your preset 2 (Fraunces and Inter)."
2. User: "Use Avenir Next for the headline, we have it in Monotype Fonts." →
   `check(text="…", fonts=[{family:"Avenir Next", weight:700}])` → `not_available`.
   - The user has Monotype's web font code for it → rule 3.
   - They do not → "Avenir Next is a subscription font: its files can't be uploaded to Fontsona.
     You can register it by name at fontsona.ai/app/fonts, on the computer where it is installed
     (Chrome lists it; Safari and Firefox list it once Fontsona's helper runs, or you choose its
     font files; the files stay on your computer) and add it to your preset; your own computer then
     shows it. On the published page it also needs Monotype's web font code for your site; until
     then the headline stays in Fraunces. I can look for an open-source face close to Avenir Next
     if that helps."
3. Later the user has registered Avenir Next by name and put it in preset 2's heading →
   `resolve` returns `--fs-heading: "Avenir Next", …` with no `@font-face` for it and the risk
   `local_font`. Build as usual and say: "The headline is set in Avenir Next, which is on your
   computer only: you will see it there, and visitors without the font see the next family in the
   stack until Monotype's web font code is added to the page."
