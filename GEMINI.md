# Fontsona

This extension connects you to Fontsona (https://fontsona.ai): the user's licensed fonts and saved type presets, through the MCP server `fontsona`.

- When you make anything with visible text whose fonts matter (web pages, slides, posters, documents, UI), or the user mentions fonts, typography, a type preset, a brand typeface, 字体 or 字体方案: activate the `fontsona` skill and follow it. Fontsona chooses the fonts and returns the CSS; do not pick fonts yourself.
- If the `fontsona` tools are not available, or a call says sign-in is needed, ask the user to run `/mcp auth fontsona` and approve on the page that opens (a Fontsona account is free). Until then, say that Fontsona is not connected rather than guessing fonts.
- In `report_usage`, `host` is `gemini-cli`.
