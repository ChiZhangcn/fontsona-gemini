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
[fontsona.ai/docs](https://fontsona.ai/docs/). You can also inspect the server's ten tools and
health status on [Glama](https://glama.ai/mcp/connectors/ai.fontsona/fontsona) (`ai.fontsona/fontsona`
in the official MCP Registry).

## On the website

- [Preset gallery and Copy AI prompt](https://fontsona.ai/presets/) — curated multi-script type presets you can preview, download, or copy as a prompt into any AI tool
- [Font Tools](https://fontsona.ai/tools/) — see what each one gives, and use them with a free account: [identify a font](https://fontsona.ai/tools/identify-font/) from a screenshot, [find the fonts a website uses](https://fontsona.ai/tools/website-font-finder/), [similar fonts](https://fontsona.ai/tools/similar-fonts/), the [Font Advisor](https://fontsona.ai/tools/font-advisor/), [font pairing](https://fontsona.ai/tools/font-pairing/), the [kerning checker](https://fontsona.ai/tools/kerning-checker/) and the [Font Designer](https://fontsona.ai/tools/create-a-font/)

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

- [Custom fonts in Gemini and Microsoft Copilot](https://fontsona.ai/guides/gemini-copilot-fonts/)
- [Which fonts do ChatGPT, Claude and Gemini pick by default? We counted 108 generations](https://fontsona.ai/guides/ai-default-fonts/)
- [Font MCP servers compared: Canva, Monotype, Morisawa, Google, RightFont and Fontsona](https://fontsona.ai/guides/font-mcp-servers-compared/)

More type guides: [fontsona.ai/guides](https://fontsona.ai/guides/).

[Privacy Policy](https://fontsona.ai/privacy/) · [Terms](https://fontsona.ai/terms/)
