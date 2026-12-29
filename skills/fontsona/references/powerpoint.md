# powerpoint — a .pptx in the scheme's fonts, with the fonts inside

A `.pptx` takes font names, not CSS, and it can hold the font files as well. PowerPoint then shows them
on a computer that does not have them: seen in the app on a Mac with files made by the command below, and
in a browser with files from Google Slides, whose fonts are packed the same way (December 2026); not tried
on Windows or on a phone. Keynote ignores fonts inside a file. So does Google Slides, but it has most Google
Fonts families itself and finds them by name. For readers who use either, a PDF is safe.
A `.docx` takes names only: its fonts must be installed where it is opened.

There are two steps: name the fonts while building the deck, then put them in when its text is final.

## 1. Name the fonts

Call `resolve(langs, medium: "slides-html")`, without `host` and `preview_text` (those are for HTML in a
chat). Its CSS is not used, so the risk `link_expires`, which is about the links in it, does not apply.
The font and weight of every role and script are in `scheme[role][script]`, and in the text as lines like
`heading · Latin: Cormorant Garamond 600`.

- **Weight.** PowerPoint knows Regular and Bold. 400 is the family's plain name, 700 the same name with
  bold on. Any other weight is a family of its own, with bold off: `Cormorant Garamond SemiBold`. The
  words: Thin 100, ExtraLight 200, Light 300, Medium 500, SemiBold 600, ExtraBold 800, Black 900.
- **Script.** Text names a font per script: `<a:latin>` for Latin, Greek and Cyrillic, `<a:ea>` for
  Chinese, Japanese and Korean, `<a:cs>` for Arabic, Devanagari and Thai. PptxGenJS's `fontFace` writes
  all three. python-pptx's `font.name`, PptxGenJS's `theme` and its charts leave some out, and in some
  programs the Chinese then shows in another font; the command in step 2 puts that right.
- **Two scripts in one line** are two runs, each with its own font and weight, however short one is:
  `春茶` in a run set in Mulish shows in some other font.
- **Size.** A line `Size match · Cormorant Garamond ×1.15` (`size_adjust`) is a factor for the size of
  that font's text wherever it stands: 46 pt where Chinese in the same role has 40 pt.
- **Leave out** a `Baseline match`: in a `.pptx` an offset makes the run a superscript or subscript,
  which is also drawn smaller. Leave out bold and italic where the family has none, and italics in
  Chinese, Japanese and Korean always: PowerPoint would fake them.

## 2. Put the fonts in

```bash
npx -y fontsona@0.6.1 embed deck.pptx     # writes deck-embedded.pptx
```

It needs Node.js 20 or later with npm, and no account. The deck stays on the computer; only the Google
Fonts families it names are fetched, from npm. It is the last step: after any edit, run it again, on
whichever of the two files was edited. It leaves that file as it is and prints the name of the one it writes.

- **The user's own font** goes in with `--font <file.ttf or folder>`, and only when its licence allows
  embedding in a file that is passed on: ask the user once if that is not known. For a font uploaded to
  Fontsona, `get_assets(scheme_id, format: "ttf")` gives the file's address (24 hours); one registered by
  name has no file there.
- Chinese, Japanese and Korean fonts are cut to the characters in the deck, because a whole one is 5 to
  20 MB a weight. If others will write new text in the deck: `--full`.
- **Its notes** name what to put right in the deck first: letters set in a font that does not have them,
  a bold or an italic the family lacks. Change the deck and run the command again.
- **At delivery** say which fonts are inside, which are there by name only and why, and that Keynote does
  not show the ones inside.

If npm cannot be reached here, deliver the deck with its fonts named, say that they are not inside, and
give the user the command: it takes seconds on their own computer, and puts in what the deck names.

A picture or PDF made here with LibreOffice shows other fonts, and other line breaks, until the families
are installed here (version 24.2 ignores the ones inside, 26.2 shows them). Their `.ttf` files are in
`npm pack @expo-google-fonts/<family-in-kebab-case>`; copy them to `~/.fonts`.

## 3. The same without the command

Where the command cannot run but the font files are at hand, a short script does it:

1. A `.pptx` is a zip. Each font face is one part, `ppt/fonts/fontN.fntdata`.
   - `[Content_Types].xml` gets `<Default Extension="fntdata" ContentType="application/x-fontdata"/>`.
   - `ppt/_rels/presentation.xml.rels` gets a relationship to each part, of type
     `http://schemas.openxmlformats.org/officeDocument/2006/relationships/font`.
   - `ppt/presentation.xml` gets `embedTrueTypeFonts="1" saveSubsetFonts="1"` on `<p:presentation>` and,
     right after `<p:notesSz>`, one `<p:embeddedFont>` per name, with the styles there are:
     `<p:embeddedFontLst><p:embeddedFont><p:font typeface="NAME"/><p:regular r:id="…"/><p:bold r:id="…"/><p:italic r:id="…"/><p:boldItalic r:id="…"/></p:embeddedFont>…</p:embeddedFontLst>`.
     The elements already there keep their order: PowerPoint refuses some decks in which they were moved.
2. A `.fntdata` is not a `.ttf`: a `.ttf` under that name is ignored. It is Embedded OpenType, a header in
   front of the font, with values read from the font as it goes in (so cut it first). Little-endian: uint32
   size of the whole part, uint32 size of the font, uint32 0x00020002, uint32 0, 10 bytes PANOSE, uint8 1,
   uint8 1 if italic (fsSelection bit 0) else 0, uint32 usWeightClass, uint16 fsType, uint16 0x504C,
   4 × uint32 ulUnicodeRange1 to 4, 2 × uint32 ulCodePageRange1 to 2 (all from OS/2), uint32
   checkSumAdjustment (from head), 4 × uint32 0, uint16 0; then name IDs 1, 2, 5 and 4, each as a uint16
   length in bytes, the text in UTF-16LE and a uint16 0; then uint16 0, uint32 0x50475342, uint32 0,
   uint16 0, uint16 0, uint32 0, uint32 0; then the font itself. A font stored so is not packed: the
   PowerPoint app shows it, but in a browser PowerPoint did not show most of them.
3. `typeface` is the font's own family name (name ID 1) and the name the text uses, letter for letter.
   Only static TrueType fonts work: no variable font, `.otf`, `.ttc`, `.woff` or `.woff2`. A font whose
   OS/2 fsType is 2 forbids embedding: leave it out and say so.
4. Cut Chinese, Japanese and Korean fonts to the deck's characters first (fontTools' subsetter), keep the
   others whole. Chinese, Japanese and Korean text needs the name in `<a:ea>`, right after `<a:latin>`.
   PowerPoint on a Mac misses some rules of a font put in this way: 「——」 may break in the middle, and in
   vertical text 「」 may stay horizontal and 。 turn into 、. The command in step 2 allows for that.

Then read the file back: every name in the list is used in the slides, every relationship leads to a part,
and each part's first uint32 is its own length. At delivery say the same as in step 2, and that PowerPoint
in a browser may show other fonts.
