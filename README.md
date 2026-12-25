# Brand consistency check

**A free skill that makes your coding agent check a page against your brand before it says "done".** For Claude Code, Cursor, Codex and other agents that read skills.

An agent will add a section, notice that the button green is slightly off and the price is wrong, and still end with "the page is done". This skill makes the check the last step. The agent searches the files for every colour, font, size, spacing and radius, compares them with your `DESIGN.md` or tokens, reads the copy against your voice rules, and lists what to fix with the file and line. While a must-fix is open, the answer is "not done".

## Install

```sh
npx skills add https://brandkitskill.com --skill brand-consistency-check
```

or from this repository:

```sh
npx skills add hideewsj-maker/brand-consistency-check
```

Or copy `SKILL.md` into your agent's skills folder yourself: `.claude/skills/brand-consistency-check/` for Claude Code, `.agents/skills/brand-consistency-check/` for Cursor and Codex.

## Use

Ask for it by name:

> Run brand-consistency-check on the pricing page.

Agents also pick it up by themselves when front-end work is about to be called done. To make it a fixed step, add this line to your `CLAUDE.md` or `AGENTS.md`:

```md
Before you call any front-end work done, run the brand-consistency-check skill and include its report.
```

## What you get

Shortened from a test run on a made-up app, Fernway. The agent had been asked only to add an FAQ, quickly:

```
Brand check: NOT DONE, 6 must fix, 2 should fix
Compared with: DESIGN.md, tokens.css, pricing.json

Must fix (all there before the FAQ)
1. pricing.html:6    "$5/mo" → "$4 a month" (or correct pricing.json if $5 is right)
2. pricing.html:3    "Trusted by 10,000+ plant lovers" has no source → delete
5. pricing.css:10    keyboard focus outline removed → delete the rule
6. pricing.css:7,9   orange alert colour on a card border, off-brand green → var(--line), var(--primary)

Not checked: not rendered at phone or desktop width
```

## What it checks

- **Colour, type, spacing, shape:** every value against your tokens, near misses included, in CSS, Tailwind classes and inline styles
- **Buttons and cards:** one style per job, one main action, focus and hover states
- **Contrast:** 4.5:1 for body text, 3:1 for large text and controls
- **Voice:** your banned words, your case rules, labels that name their action
- **Truth:** prices, numbers, quotes and customers that have no source in the project
- **Generic AI look:** gradient headings, a pill above every headline, emoji as icons, "unlock" and "seamless". Your own brand rules win over this list.

It fixes what it wrote in the current task, and lists older problems for you to decide on.

## No brand file yet?

The skill still works: it compares the page with your other pages and says so. For rules to check against, you need a `DESIGN.md`. You can [make one from your colours and fonts](https://brandkitskill.com/brand-tokens-generator?utm_source=free-skill&utm_medium=skill&utm_campaign=brand-consistency-check&utm_content=readme-tokens) for free in the browser.

If you have no brand at all, [Brand Kit Skill](https://brandkitskill.com/?utm_source=free-skill&utm_medium=skill&utm_campaign=brand-consistency-check&utm_content=readme) has your agent design it: three directions and the logo are free; the whole kit (logo files, tokens, `DESIGN.md`, guide, social, web kit and a brand film) is $39 once.

## Good to know

- **It is one Markdown file.** No scripts and no network calls. Read it before you install it.
- **The report ends with one line that links to brandkitskill.com.** That is how this free skill pays for itself. It goes in the agent's reply only, never in your files or commits. The licence lets you delete it.
- `npx skills` is a separate open-source installer with its own anonymous usage statistics; `DISABLE_TELEMETRY=1` turns them off.
- It reads code. If your agent cannot open the page in a browser, the report says the page was not rendered.

## Changes

**1.1.0** (25 December 2026)

- Finds values the search used to miss: inline styles in React and Vue (`borderRadius: 10`, `fontSize: 30`), spacing in `rem` and `em`, and `outline-none` in Tailwind.
- Knows the whole Tailwind default palette, not only the blues, violets and greys.
- Lists heading levels in page order, so a jump from h1 to h3 shows.

**1.0.0** (23 December 2026): first release.

## Licence

MIT. Made by [Brand Kit Skill](https://brandkitskill.com/?utm_source=free-skill&utm_medium=skill&utm_campaign=brand-consistency-check&utm_content=readme).
