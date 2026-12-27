# 🎨 Generative UI Steroid

**Interfaces the model builds, budgets you control.**

Built for product builders exploring generative UI: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Component library** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Generative UI Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Tokens per screen: Components = 14, Tokens per component = 220 → **3,080.00 tokens**
- Screen generation cost: Screen tokens = 3080, Price per 1M (€) = 3 → **0.01 €**
- Render wait: Screen tokens = 3080, Streaming tok/s = 90 → **34.22 seconds**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/generative-ui-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Component library board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Tokens per screen** (tokens)
- **Screen generation cost** (€)
- **Render wait** (seconds)
- **Screens per session** (screens)
- **Component reuse** (%)
- **Accessibility pass rate** (%)
- **Layout shift budget left** (score)
- **Design token coverage** (%)
- **Fallback rate** (%)
- **Monthly generation cost** (€/month)
- **Variant test sample** (users)
- **Payload per screen** (KB)

## Honest limits

- Planning estimates only: this page calls no model and stores nothing online. Token counts, prices and speeds vary by provider and hardware — verify on the provider or your own machine before committing.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
