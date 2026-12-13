# other-connectors — another font server connected next to Fontsona

A user may connect a foundry's or a font manager's MCP server in the same host as Fontsona:
Monotype's Fonts connector, Monotype's Enterprise connector, Morisawa's web font server, Google's
Design MCP, a font manager on their computer. They do different jobs. One rule keeps them from
competing: **the user's preset or Brand Kit, read through `resolve`, decides the fonts of the
output. Another server may suggest a font or deliver one; it does not change the scheme.**

## Who does what

| Server (how you recognise it) | What it is for | What it does not give you |
|---|---|---|
| Monotype **Fonts** connector: one tool, `recommend_fonts` | Finding typefaces to license. Up to 10 recommendations for a brief, each with a link to MyFonts | Font files, CSS, or the right to use a font. A recommendation is not a font the user has |
| Monotype **Enterprise** connector (beta, selected Monotype Fonts customers) | A company's own Monotype Fonts library: it matches a draft's fonts to the library, checks them against the production list and returns CSS for its web font kits | Fonts outside that library, open-source fonts, companions for other scripts |
| Fontsona | The fonts the user uploaded, open-source fonts, saved presets and Brand Kits; the scheme for the languages and the medium as one CSS block; risk checks | A commercial library. A preset holds only fonts the user or their team uploaded or registered by name (rule 2) |

Another vendor's tool names and their number can change. Go by what the tool list shows, not by
this table.

## Rules

1. **A recommendation does not change the output.** Monotype publishes a skill that has the host
   call `recommend_fonts` on any creative brief, even one that never mentions fonts. Let it: show
   what it returns as suggestions of typefaces the user could license, and say that is what they
   are. The fonts of the page, deck or document still come from `resolve`. Never write a
   recommended family into the CSS, a `font-family` or a scheme because a tool listed it.
2. **The user asks to use one of those fonts** ("set the headline in Avenir Next") →
   `check(text, fonts=[{family, weight}])` first, as for any named font.
   - Fontsona has it (the user uploaded it, or it is open-source) → the named-font rule in SKILL.md.
   - Fontsona has it **by name** (`local: true` in the result, risk `local_font`): the user, or
     someone who adds fonts for their team, registered it from a computer and Fontsona holds its
     name, weights and character coverage, no file. In a preset, `resolve` names the family in the role's stack and writes no
     `@font-face` for it. It shows where the font is installed and active: the user's own
     computer, a deck or document opened there. Everywhere else the next family in the stack
     shows. Say so once at delivery, and never look for the file to embed, convert or inline it.
     On a page other people will open it needs the vendor's code: rule 3.
   - `not_available` → it is not in the user's Fontsona library. What happens next depends on how
     the user holds the font:

     | The user… | Then |
     |---|---|
     | has not licensed it | It needs a licence first; the recommendation's link goes to the shop. Keep the preset's font. Offer `similar(family, kind="substitute")` for an open-source stand-in (the plan rule in SKILL.md applies; `font_not_found` means Fontsona has not measured that family: say so, and name no look-alike from memory). |
     | bought it and has the font files | They upload the files at fontsona.ai/app/fonts, if their licence allows it, and add the font to a preset. You cannot upload for them. Until then keep the preset's font. |
     | has it in a subscription library (Monotype Fonts, Adobe Fonts, Morisawa Fonts) | Those files cannot be uploaded to Fontsona or anywhere else. The user can **register the font by name** at fontsona.ai/app/fonts, on any plan, on a computer where it is installed and active (Chrome and Edge list the installed fonts; Safari and Firefox list them once Fontsona's helper runs: Fontsona Helper, the app that page offers for Mac and Windows, or `npx fontsona@latest connect` in a terminal; or the user chooses its font files; or `npx fontsona scan --register "<family>"` in a terminal there; only its name, weights and character coverage are sent, the file stays there), and add it to a preset. In a team, the owner, an admin or a brand editor can register it at fontsona.ai/app/team/fonts instead, for every member's presets and the Brand Kits. You cannot register it for them. It then shows on computers that have it; a web page other people open still gets it only through that vendor's own CSS or embed code (rule 3). |

   - No delivery from the vendor → on a web page keep the preset's font and say why: a family name
     alone shows only on computers where that font is installed. In a `.pptx` or `.docx` the family
     can be named, as for any font that must be installed on the viewing machine.
3. **A vendor's server, or the user, gives you that vendor's CSS or embed code for the font.**
   - Call `resolve` as usual and paste Fontsona's block first and whole.
   - The preset already holds that font by name (`local_font`) and the vendor's CSS declares the
     same family name → add the vendor's code as below and nothing else: the stack already names
     the family. The vendor's CSS declares another name → the override below, with that name.
   - Add the vendor's code exactly as given, in an element of its own: its `<link>` in `<head>`,
     or its `@import` or `@font-face` rules in a separate `<style>`. Never put it inside
     Fontsona's block. Do not download the files it points to, do not rewrite its `@font-face`
     rules, do not inline them as base64.
   - In your own rules, after Fontsona's block, put the vendor's family in front of that role's
     variable:

     ```css
     h1, h2 { font-family: "Avenir Next", var(--fs-heading); }
     ```

     Write the family name exactly as the vendor's CSS declares it. This is the one case where a
     family name goes into your own rules. The variable stays in the stack, so other scripts and
     the fallback keep working. Leave other roles alone. Keep the role's weight variable unless
     the vendor's data says the font has no such weight; then use one it lists.
   - Tell the user, one sentence each: that font is delivered and vouched for by the vendor, not
     by Fontsona, which did not check its characters, weights or licence (`not_available` from
     `check` is expected for it, not an error); sizes and weights of other scripts were matched to
     the preset's own font, so next to this one the match is approximate; an in-chat preview may
     not load a vendor's stylesheet (a Claude artifact loads fonts only from Google Fonts), so
     there the font may show only once the file is opened outside the chat.
4. **Team accounts: the Brand Kit still decides.** When a vendor's font is not in the kit, the
   Type Audit reports it `off_brand`. Do not rename or hide it; say the kit's owner or an admin can
   add it. Pass the vendor's CSS text to `check(html, css, scheme_id)` when auditing the kit-based result.
5. **Send another server only what its tool needs:** the brief, or the family name. Not the
   user's Fontsona font list, licence records, presets or Brand Kit rules, unless the user asks
   you to. What you send is handled under that vendor's terms, not Fontsona's.
6. **Font files stay where they are.** Never fetch a vendor's font files to upload, re-host,
   convert or inline them, and never pass Fontsona's signed font URLs or the user's files to
   another server's tool.
7. **Open-source fonts, pairing and presets are Fontsona's part.** Another server's description of
   a Google font is fine to quote; the scheme and the CSS still come from `resolve`, which hosts
   those families and matches the other scripts to them.
8. **A font manager's server on the user's computer** (it lists installed fonts and turns them on)
   helps after `resolve`, when a deck or document needs the scheme's families installed, or the
   scheme has a font registered by name (`local_font`) that must be active to show: ask it to
   turn on those families by name. It does not choose the fonts.

## Example

"Landing page for our skincare launch, English." Both connectors are on.

1. The host calls `recommend_fonts` and gets ten commercial families.
2. You: `get_profile` → `resolve(langs=["en"], medium="web")` → build the page in the preset's
   fonts → "The page uses your preset 2 (Fraunces and Inter). Monotype's connector also suggested
   a few typefaces you could license for this launch: …".
3. User: "Use Avenir Next for the headline, we have it in Monotype Fonts." →
   `check(text="…", fonts=[{family:"Avenir Next", weight:700}])` → `not_available`.
   - The Enterprise connector is connected and returns CSS for it → rule 3.
   - It is not → "Avenir Next is a subscription font: its files can't be uploaded to Fontsona.
     You can register it by name at fontsona.ai/app/fonts, on the computer where it is installed
     (Chrome lists it; Safari and Firefox list it once Fontsona's helper runs, or you choose its
     font files; the files stay on your computer) and add it to your preset; your own computer then shows it. On the published page
     it also needs Monotype's web font code for your site; until then the headline stays in
     Fraunces. I can look for an open-source face close to Avenir Next if that helps."
4. Later the user has registered Avenir Next by name and put it in preset 2's heading →
   `resolve` returns `--fs-heading: "Avenir Next", …` with no `@font-face` for it and the risk
   `local_font`. Build as usual and say: "The headline is set in Avenir Next, which is on your
   computer only: you will see it there, and visitors without the font see the next family in the
   stack until Monotype's web font code is added to the page."
