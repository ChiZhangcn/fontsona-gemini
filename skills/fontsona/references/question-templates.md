# question-templates — the one question you may ask, in English and Chinese

Ask **once**, ask **one** thing, offer a default. Use the host's choice UI when it has one
(AskUserQuestion in Claude Code / Claude.ai). Candidates come from `resolve()` with
`status: "choose"`, already ranked; show at most five.

## Which preset

English:

> Which font preset should I use?
> 1 Corporate Clean (Simplified · default) · 2 Tech Launch (English) · 3 My brand (Simplified + Japanese)
> Reply with a number — if you don't, I'll go with 1.

中文：

> 用哪套字体方案？
> 1 商务简洁（简体 · 默认）· 2 Tech Launch（英文）· 3 我的品牌方案（简体 + 日文）
> 回复编号即可；不选我用第 1 套。

Line format: `{number} {name} ({scripts}{ · default})`. Scripts: Simplified / Traditional / Japanese /
Korean / Latin / Cyrillic / Arabic / Devanagari / Thai (中文：简体 / 繁體 / 日文 / 韩文 / 拉丁 / 西里尔 /
阿拉伯文 / 天城文 / 泰文). Add the candidate's `why` only when it
disambiguates ("English preset — Chinese will be filled automatically").

No answer → use `candidates[0]` and say so in the delivery note:
"Used preset 1 (Corporate Clean)." / 「用了第 1 套（商务简洁）。」

## Keep the brand's fonts

Once, with the finished output, when the user called the fonts of an output their brand's and they are
in no preset yet:

> Set in Playfair Display and Source Sans 3. Shall I save them as a preset, so you need not name them again?
> 用的是 Playfair Display 和 Source Sans 3。要不要存成一套方案？以后不用再说一遍。

Yes → `save_preset` with the families and weights of `scheme`. No, or no answer → nothing is saved.

## Simplified or Traditional

Only when the content's glyphs do not settle it:

> Is the Chinese Simplified or Traditional? (I'll assume Simplified.)
> 中文是简体还是繁体？（默认按简体。）

## Named font that fails `check`

Not a question — a statement with the fallback:

> Playfair Display has no Chinese glyphs, so Chinese headings keep Noto Sans SC from your preset.
> Playfair Display 没有中文字形，中文标题仍用你方案里的 Noto Sans SC。

## Things not to ask

- Which weight, which line height, which fallback family — Fontsona decided those.
- Whether to apply a risk's fix — report the risk and keep producing.
- Anything already in `get_profile` (primary language, scope, behaviour).
- Which preset, when `resolve` used the only one there is: say that it did.
