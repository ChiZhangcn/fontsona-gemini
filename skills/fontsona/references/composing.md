# composing — when the user wants a NEW preset

Trigger: the user asks for a preset itself, not for one output — "make me a warm café preset",
"配一套像 Apple 发布会那种的字体方案", "a brand set for my bakery". This is the one place you pick
fonts — and you still pick only from what Fontsona returns. `save_preset` writes the new preset to
the user's account; it needs the `presets:write` scope (re-authorize if it is missing).

## Steps

1. **Primary script**: the user said it → use it; otherwise `get_profile().primary_language`
   (zh-Hans → Hans, zh-Hant → Hant, ja → Jpan, ko → Kore, ar / fa / ur → Arab, hi / mr / ne →
   Deva, th → Thai, anything in Latin or Cyrillic letters → Latn — Cyrillic has no slot of its
   own; `resolve()` sets it in the preset's Latin fonts, or fills a companion).
2. **Read the brief**: mood words (warm / sharp / bookish / techy…), industry or occasion, medium,
   whether a `code` role is needed.
3. **Search twice**, heading and body: `search(query=<mood words>, script=<primary>, role="heading")`
   and `…role="body"`. Add `category` for a third search when the brief implies one ("a serif").
   The user's own fonts (`src: "user"`) come first in the results — they paid for them; prefer them.
   If the recognised moods have no tag data (the summary says so), rank by category and familiarity.
4. **Compose two variants** (a third only if asked), clearly different — e.g. "safe" vs "with
   character":
   - a heading with character wants a neutral body; the body is always a readable text face
     (sans or text serif), never a display face;
   - weights: heading 700, subheading 500, body 400, caption 400 — but only weights the family
     has (`weights` in the result); a user font with one static weight is saved at that weight;
   - other scripts: `similar(family=<heading>, kind="companion", script=<other>)` when the user
     needs them now; otherwise give only the primary script (+ Latin) and let `resolve()` fill
     companions automatically.
5. **Show both** as a short table — role × script, family and weight, one reason per line — and
   ask which one to save (this second question is allowed: it creates the user's asset). Offer a
   name; the user's words make the best names.
6. **Save**: `save_preset(name, primary, slots, tone?)`. It only adds a preset. Which one is the
   account's default does not change, except that an account's first preset becomes its default;
   the user changes the default at fontsona.ai/app/presets. It returns the saved `preset` (with
   its number), `risks` and `warnings`: relay every `warn` as one sentence, merge `info`, mention
   weight snaps from `warnings`.
7. **Use it**: back to the main flow — `resolve(langs, medium, preset=<number>)` for whatever
   the user is making.

## Hard rules

- Only family names that a Fontsona tool returned in this conversation. Never a name from memory,
  however famous. Unknown names come back as `font_not_found` and nothing is saved.
- `scope_violation`: the team's font scope forbids that family (open-source under licensed only, or
  the user's or the team's own font under open-source only; only a team sets one). Say so: the team's
  owner or an admin changes it at fontsona.ai/app/team.
- `plan_limit`: the plan's presets are full (Free holds 3). Say so and point to
  fontsona.ai/app/presets to remove one, or to fontsona.ai/pricing for the plans. No tool here
  deletes a preset.
- `plan_required` from `similar`: on the Free plan, look-alikes and substitutes are for
  open-source fonts and the user's own fonts (the closest 5), not for a commercial font named
  without its file. Relay the message and compose from `search` results instead;
  `kind="companion"` is on every plan, so step 4 is not affected.
- Two variants, one question, one save. Do not run a long design dialogue in the chat — the
  website's compose (fontsona.ai/app/presets) is for iterating.
- A font the user named for *one* job ("use Playfair for these headings") is **not** a new preset:
  `check` it and use it for that output; say they can save it on fontsona.ai.
- Fonts the user calls their brand's ("our brand fonts are …") need no variants: use them, ask once
  whether to keep them as a preset, and on a yes save those.

## Example

> "给我做一套温暖一点、适合咖啡馆的中文方案。"
> `search("温暖 手作 咖啡馆", Hans, heading)`, `search(…, body)` →
> **稳妥**: heading Noto Sans SC 700 · body Noto Sans SC 400 · Latin Nunito 700 / 400
> **有个性**: heading Ma Shan Zheng 400 · body Noto Sans SC 400 · Latin Caveat 700 (heading) / Nunito 400
> "Which one? Reply 1 or 2." → 2 →
> `save_preset(name="咖啡馆 · 温暖", primary="Hans", slots={heading:{Hans:{Ma Shan Zheng,400},Latn:{Caveat,700}}, body:{Hans:{Noto Sans SC,400},Latn:{Nunito,400}}})`
> → "Saved as preset 3 … ⚠ Ma Shan Zheng has one weight (400); headings cannot be bolder." → `resolve(preset=3)`.
