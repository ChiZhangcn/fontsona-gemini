# lang-tagging — mixed-script content and the `lang` attribute

Why it matters: Chinese, Japanese and Korean share Han codepoints. `骨`, `直`, `海`, `角` look
different in a Simplified Chinese font, a Traditional font and a Japanese font. Browsers pick
the font from the CSS stack, not from the language — unless the stylesheet maps fonts per
language with `:lang()`, which Fontsona's `renderings.css` does (section 5). That mapping only
works when the markup says which language each block is in.

## Rules

1. **Document root**: `<html lang="zh-Hans">` (the primary content language, the first entry of `langs`).
2. **Blocks in another language get `lang`** — the whole block, not every word:
   - `<section lang="en">…</section>` (an English slide or section in a Chinese deck)
   - `<p lang="ja">…</p>` (a Japanese paragraph)
   - `<td lang="ko">…</td>`, `<li lang="zh-Hant">…</li>`
   The value must match what was passed in `langs` (`zh-Hans`, `zh-Hant`, `ja`, `ko`, `en`, …);
   `:lang(ja)` also matches `ja-JP`. Any element works — the text may sit directly in the tagged
   `<td>`, `<blockquote>` or `<div>`, and blocks nest (a Chinese paragraph inside a Japanese section).
3. **Inline Latin terms are not tagged**: "我们用 Figma 做原型" keeps one `lang`. The Latin-first stack
   already gives "Figma" the Latin font. Tagging every inline word is noise and breaks line breaking.
   **A non-Latin run inside a block of another language is tagged**: Japanese words in a Chinese
   paragraph, Chinese or Arabic in an English one — `这款<span lang="ja">書体</span>很清晰`,
   `the word <span lang="ar" dir="rtl">الخط</span> means…`. A stack holds one font per script
   system, so without the tag the run takes the block's font (or a system font); with it, the
   stylesheet gives the run that language's font for the role it sits in (title, body, caption).
4. **Slide decks**: when a slide is in a different language, tag the slide container
   (`<section class="slide" lang="en">`). Mixed slides: tag the block that differs.
5. **Headings**: a heading in another language is a block → tag it (`<h2 lang="en">`). Its line height
   follows the tag as well as its font.
6. **Numbers and punctuation** take the language of the surrounding block; no tags.

## Examples

Chinese deck with an English summary slide:

```html
<html lang="zh-Hans">
  <section class="slide"><h1>季度业务回顾</h1><p>本季度营收同比增长 24%。</p></section>
  <section class="slide" lang="en"><h1>Executive summary</h1><p>Revenue grew 24% YoY.</p></section>
</html>
```

Japanese page quoting a Chinese source:

```html
<html lang="ja">
  <p>今四半期の売上は前年同期比で増加しました。</p>
  <blockquote lang="zh-Hans">本季度营收同比增长 24%。</blockquote>
</html>
```

## Anti-patterns

- No `lang` at all on a trilingual deck → every Han character comes from the primary script's font.
- `lang="zh"` when the content is Traditional → `:lang(zh-Hant)` does not match; use `zh-Hant`.
- `lang="jp"` → not a language tag (it is `ja`).
- `<span lang="en">` around every English word → noise; use the block.
- Japanese or Korean words dropped into a Chinese paragraph untagged → they are drawn with the Chinese font's shapes.
- Tagging `lang` on the `<body>` only, with `<html>` left untagged → root rules miss the primary language.

## Script-specific rules (Cyrillic, Arabic, Devanagari, Thai)

- **Cyrillic (`ru`, `uk`, `be`, `bg`, `sr`, `mk`, `kk`, `ky`, `mn`, `tg`…):** needs no preset of its own. Fontsona uses the preset's Latin font when it covers Cyrillic (rationale says "the same font as the Latin"), and otherwise fills a companion for Cyrillic letters only — relay that `companion_auto` risk. Tag the exact language (`lang="bg"`, `lang="sr"`): Bulgarian and Serbian get localized letterforms from it. Serbian or Kazakh written in Latin letters is `sr-Latn`, `kk-Latn`.
- **Arabic script (`ar`, `fa`, `ur`):** runs right to left. Put both attributes on every block (`<section lang="ar" dir="rtl">`, `<html lang="ar" dir="rtl">` when primary) and tag inline Latin words (`<span lang="en">`) only where the rationale asks. The stylesheet sets direction, a taller line-height and `letter-spacing: 0`; never undo them — no letter-spacing/tracking (breaks joined letters), no `text-transform`, no italics (emphasise with weight or colour). Mirror layouts with logical properties (`margin-inline-start`, `text-align: start`), not left/right. Wrap a whole English sentence or URL inside an Arabic paragraph in `<span lang="en" dir="ltr">` so punctuation stays at the right end. Keep one digit system per document (٠١٢٣ or 0123), matching the user's text. Urdu is set in Naskh here; say so if the user expects Nastaliq.
- **Devanagari (`hi`, `mr`, `ne`) and Thai (`th`):** have dedicated fonts and run left to right. Tag every block (`<section lang="hi">`, `<p lang="th">`): the stylesheet sets a taller line-height for stacked marks and, for Devanagari, `letter-spacing: 0`. Never undo them — no letter-spacing on Devanagari (breaks the shirorekha headline), no `text-transform`, no italics in either (emphasise with weight or colour). Thai has no spaces between words: `lang="th"` lets the browser break lines at word boundaries, so never insert spaces or `<br>` to force breaks and never justify Thai with letter-spacing. Keep the user's digits (०१२३ / ๐๑๒๓ or 0123).
