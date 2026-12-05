# crisp

A Claude Code skill for building web pages and app screens that look designed rather than AI-generated, and that don't pile five jobs onto one screen.

The name stands for clear, researched, intentional, specific and plain.

## Why it exists

Ask a model for a website and you get the middle of its training data: a centred hero with a badge, three feature cards, a purple gradient, "Get started" buttons. Telling it to "avoid the AI look" doesn't help much, because it just moves to the next most likely look. Anthropic's own prompting guide for Opus 5.5 says the same thing and recommends naming the exact patterns to avoid. This skill does that, and adds the process working designers use: start from the subject and real reference sites, work in greys before colour, write the design system down, then screenshot the result and check it against the list.

## What's inside

- `SKILL.md`: the steps Claude follows, from reading the brief to the final visual check, plus a minimum quality bar.
- `references/usability.md`: rules for layout, hierarchy, type, colour, navigation, data, controls, states and writing, mostly from usability research (NN/g, GOV.UK, IBM Carbon, GitHub Primer, Refactoring UI and others).
- `references/craft.md`: how practitioners make a page look designed (Erik Kennedy, Steve Schoger and Adam Wathan, Rauno Freiberg, Emil Kowalski, Josh Comeau, Matthew Ström, the Linear and Stripe teams).
- `references/tells.md`: the habits that give away a generated page, each with what to do instead.
- `references/inspiration.md`: galleries, typefaces and colour tools for finding references.
- `references/sources.md`: about 100 sources, each rated as research-backed evidence or expert practice.

Claude loads `SKILL.md` when you ask for design work, and reads the reference files only at the steps that need them.

## Install

Clone it into your skills folder:

```bash
git clone https://github.com/Mykal-Steele/crisp ~/.claude/skills/crisp
```

Or copy this folder to `~/.claude/skills/crisp` (or `.claude/skills/crisp` inside a project). Claude Code picks it up on the next session.

These skills work well next to it, and the steps use them when they're installed:

- `web-interface-guidelines` from [vercel-labs/web-interface-guidelines](https://github.com/vercel-labs/web-interface-guidelines): accessibility and interaction rules.
- `emil-design-eng` and `break-ui` from [emilkowalski/skills](https://github.com/emilkowalski/skills): polish, motion, and stress-testing components with worst-case data.

## Using it

Ask for any page or screen as usual ("build a landing page for my bakery", "redesign this dashboard"). Expect Claude to ask for one to three sites you like before it picks a look. It works far better with a real reference than with adjectives like "modern" or "clean".

## Credits

The rules summarise and link the original work, listed in `references/sources.md`. Read the originals for the reasoning and the evidence.
