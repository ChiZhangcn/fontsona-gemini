# Fontsona for Gemini CLI and Antigravity

Your licensed fonts and saved type presets, applied correctly in the pages, slides and documents
your agent makes. [Fontsona](https://fontsona.ai) gives the agent a deterministic font scheme,
ready-to-paste CSS, signed links to your own font files, and risk checks before you ship (missing
glyphs, faux bold, fonts whose licence forbids embedding). Chinese, Japanese, Korean and Latin
text each get their own font, matched in size, weight and baseline.

This repository is both the Fontsona extension for Gemini CLI and the Fontsona plugin for Google
Antigravity: the Fontsona MCP server (`https://fontsona.ai/mcp`) plus the Fontsona skill, which
tells the agent how to use it. You need a Fontsona account; the free plan is enough.

## Gemini CLI

```sh
gemini extensions install https://github.com/ChiZhangcn/fontsona-gemini
```

Start Gemini CLI, run `/mcp auth fontsona` and approve on the page that opens. Then try:
“Make a one-page landing page for a tea brand, in Chinese and English. Use fonts from Fontsona.”

Update with `gemini extensions update fontsona`, remove with `gemini extensions uninstall fontsona`.

## Antigravity

With the Antigravity CLI:

```sh
agy plugin install https://github.com/ChiZhangcn/fontsona-gemini
```

The plugin then shows in the Antigravity app as well (Plugins → Installed). Without the
CLI, unzip [fontsona-gemini.zip](https://fontsona.ai/skill/fontsona-gemini.zip) into
`~/.gemini/config/plugins/`, so that `~/.gemini/config/plugins/fontsona/plugin.json` exists.

When the Fontsona sign-in page opens, sign in and approve. If Antigravity asks for a code, paste
the one the page shows into **Enter authorization code** (Plugins → Installed → MCP Servers)
and click **Submit**. If it still says Unauthorized after you approved, authenticate once more.

If you added the Fontsona server by itself before (Plugins → Installed → MCP Servers), delete it so
the tools are not there twice.

## Any other MCP client

[![Fontsona MCP connector](https://glama.ai/mcp/connectors/ai.fontsona/fontsona/badges/score.svg)](https://glama.ai/mcp/connectors/ai.fontsona/fontsona)

The server alone works in any client that speaks MCP over HTTP with OAuth:
`https://fontsona.ai/mcp`. Steps for Claude, ChatGPT, Codex and others are at
[fontsona.ai/docs](https://fontsona.ai/docs/). You can also inspect the server's tools and
health status on [Glama](https://glama.ai/mcp/connectors/ai.fontsona/fontsona) (`ai.fontsona/fontsona`
in the official MCP Registry).

## Questions people ask

### Can Gemini CLI or Antigravity use my own brand fonts?

Yes, with this extension. Upload the fonts you hold a licence for at fontsona.ai, or register a font
by name where its licence forbids uploading, and save them as a preset. “Use preset 2” then gives
the agent the CSS and, where a font may be embedded, links to its files that work for 24 hours.
Claude, Claude Code, ChatGPT and Codex read the same presets through the same server.

### Does it work in the Gemini app, or in Google Docs and Slides?

No, it is for Gemini CLI and Antigravity. In Docs, Slides and the app's canvas Gemini can use a font
only if it is on Google Fonts. [Custom fonts in Gemini and Microsoft
Copilot](https://fontsona.ai/guides/gemini-copilot-fonts/) says what you can do there.

### Is there a tool that gives a coding agent font pairings?

Say what the page is for. If you have no preset yet, Fontsona picks one of 123 ready-made sets: fonts
and weights for headings, body text, captions and code that go together. A preset of your own can
also carry a type scale, line heights and letter-spacing. You can [look through the
sets](https://fontsona.ai/presets/) first, without an account.

### Why does the agent keep choosing the same fonts?

With no font named, a model picks one out of habit. In our count of November 2026 Inter was on 18 of
the 36 pages Gemini made, 12 of ChatGPT's 34 and 7 of Claude's 33: [which fonts ChatGPT, Claude and
Gemini pick by default](https://fontsona.ai/guides/ai-default-fonts/), with [the data on
GitHub](https://github.com/ChiZhangcn/ai-default-fonts). Here are [19 fonts close to
Inter](https://fontsona.ai/guides/font-instead-of-inter/) that neither the tools nor the popular
design skills keep choosing.

### How do I keep the same fonts in Gemini CLI, Claude Code and Codex without a server?

Put the WOFF2 files in the project, load them in one stylesheet, and name that stylesheet in
`GEMINI.md`, `CLAUDE.md` or `AGENTS.md`, whichever your tool reads. We tried five ways to place a
font file, and one of them lost the font although the build succeeded: [brand fonts in coding
agents](https://fontsona.ai/guides/brand-fonts-coding-agents/).

## On the website

- [Preset gallery and Copy AI prompt](https://fontsona.ai/presets/) — curated multi-script type presets you can preview, download, or copy as a prompt into any AI tool
- [Font Tools](https://fontsona.ai/tools/) — see what each one gives, and use them with a free account: [identify a font](https://fontsona.ai/tools/identify-font/) from a screenshot, [find the fonts a website uses](https://fontsona.ai/tools/website-font-finder/), [similar fonts](https://fontsona.ai/tools/similar-fonts/), the [Font Advisor](https://fontsona.ai/tools/font-advisor/), [font pairing](https://fontsona.ai/tools/font-pairing/), a [checkup of one font](https://fontsona.ai/tools/font-checkup/) and the [Font Designer](https://fontsona.ai/tools/create-a-font/)

## What is in here

- `gemini-extension.json`, `GEMINI.md`: the Gemini CLI extension
- `plugin.json`, `mcp_config.json`: the Antigravity plugin
- `skills/fontsona/`: the Fontsona skill, shared by both
- `assets/logo.svg`

This repository is generated. Every hour `.github/workflows/sync.yml` copies
[fontsona-gemini.zip](https://fontsona.ai/skill/fontsona-gemini.zip) from fontsona.ai and commits
it when it changed, so pull requests here would be overwritten. Please write to
hello@fontsona.ai instead.

## Guides

- [Font MCP servers compared: Canva, Monotype, Morisawa, Google, RightFont and Fontsona](https://fontsona.ai/guides/font-mcp-servers-compared/)
- [Russian headings that fall back to another font](https://fontsona.ai/guides/russian-headings-fallback/): which of the fonts AI tools like have no Russian letters
- [One character, five drawings](https://fontsona.ai/guides/han-unification/): why Japanese text on a page can show Chinese shapes
- [When the type in something an AI made looks wrong](https://fontsona.ai/guides/ai-font-looks-wrong/): a font that never loaded, faux bold, missing characters

More type guides: [fontsona.ai/guides](https://fontsona.ai/guides/).

[Privacy Policy](https://fontsona.ai/privacy/) · [Terms](https://fontsona.ai/terms/)
