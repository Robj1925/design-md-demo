# Tom's Tiki Drinks: a DESIGN.md follow-along demo

This is the exact folder from my video on Google's DESIGN.md standard. You can run every step yourself in about two minutes.

DESIGN.md is Google's open format for describing a design system in one file: your colors, fonts, spacing, and component rules as tokens, plus the reasoning behind them in plain English. AI agents (Claude Code, Cursor, Codex, Google Antigravity) read it before they build, so they stop guessing what your brand looks like. This demo uses Google's own example brand, a tiki bar called Tom's Tiki Drinks.

## What's in here

- `DESIGN.md` : the finished design system. Lints clean.
- `DESIGN.before.md` : the same file with one deliberate bug. The accent button uses white text on a gold background, which fails WCAG contrast.
- `package.json` : pins Google's official CLI (`@google/design.md`) so every command below just works.

## Setup (one time)

You need Node.js installed. Then:

```
npm install
```

## The demo, step by step

**1. Catch the bug.** Validate the broken file against Google's spec:

```
npx @google/design.md lint DESIGN.before.md
```

The linter flags it: white on gold has a contrast ratio of 2.01 to 1, below the WCAG AA minimum of 4.5 to 1. An accessibility bug you would never catch by eye.

**2. Verify the fix.** The corrected file points the button's text at the primary ink instead of white:

```
npx @google/design.md lint DESIGN.md
```

Zero warnings.

**3. Prove what changed:**

```
npx @google/design.md diff DESIGN.before.md DESIGN.md
```

One component modified (`button-accent`), warnings drop from one to zero.

**4. Turn it into real code:**

```
npx @google/design.md export --format css-tailwind DESIGN.md
```

Every color, font, and spacing value exported as Tailwind v4 `@theme` tokens, ready to paste into a project.

## The hands-free way (any AI agent)

Open this folder in Google Antigravity, Claude Code, or Cursor and give the agent these two prompts:

1. "Add a call-to-action button (button-cta) to the Components section of DESIGN.md, using white text on the gold accent background."
2. "Run `npx @google/design.md lint DESIGN.md` and fix anything it flags."

The agent runs the same linter, sees the contrast warning, and corrects the color on its own. It catches and fixes its own accessibility bug, and you never touch the terminal.

## Links

- The DESIGN.md spec and CLI: https://github.com/google-labs-code/design.md
- Google Stitch (generates DESIGN.md files): https://stitch.withgoogle.com
- Free community where I help you build with AI, one on one: https://www.skool.com/ai-academy-with-robby-6849/about

Built by [Robby J (Code With Robby)](https://www.youtube.com/@Code-With-Robby). Note: the DESIGN.md spec is version alpha and still moving. Treat it as a strong workflow pattern, not a replacement for designers or accessibility review.

## License

MIT. Use it, change it, ship with it.
