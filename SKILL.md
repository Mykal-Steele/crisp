---
name: crisp
description: Researched rules for web pages and app UI that look designed, not generated, and stay uncluttered. Use before designing, building, restyling or reviewing a website, landing page, app screen, dashboard or HTML artifact.
---

# Crisp

This file is the order of work. The rules behind it sit in `references/`, each built from usability research and working designers, with every source rated in [sources.md](references/sources.md):

- [usability.md](references/usability.md): layout, hierarchy, type, colour, navigation, showing information, controls, states, writing. Can people find, read and use it?
- [craft.md](references/craft.md): how designers make a page look designed: black and white first, colour ramps, depth, density, motion.
- [tells.md](references/tells.md): the defaults that make a page look generated, each with what to do instead.
- [inspiration.md](references/inspiration.md): galleries, typefaces, colour tools and companion skills.

Anthropic's own guide for Opus 5.5 says a general "avoid the AI look" just swaps one default look for another, and that naming the exact patterns works ([frontend design defaults](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5#frontend-design-defaults)). That's why tells.md names them.

The brief wins. If the brief or an existing design system fixes a colour, font or pattern, use it even when it's listed as a tell.

## Steps

1. **Read the subject.** On an existing product, screenshot it as it is first and note what already works; keep its patterns and design system unless the brief says otherwise. Write one sentence each for the product, the audience and the one job of the page. Collect the real content (names, numbers, copy). Where copy is missing, write specific copy that fits this subject. Facts are never invented: no made-up stats, quotes, logos or names. A section with no real content is left out. Done when the three sentences exist and nothing is lorem ipsum.

2. **Get references.** Ask the person for one to three sites or screenshots they like. If they have none, send them to a gallery in inspiration.md. Then propose 4 distinct directions, each as a background hex, an accent hex, a typeface and a one-line reason from the subject, and let them pick. If they said not to ask, or no one is there to answer, pick the one that fits the subject best and say why. When building from a reference, copy its structure section by section and match it, without "improving" it; take the colours and type from the subject. Done when one direction is chosen.

3. **Write the plan.** Read usability.md and craft.md first. Then, before any code, write the plan into `DESIGN.md` (or the stylesheet's tokens) so every later file follows one system instead of drifting:
   - a screen map: every screen and the one job it does. Anything that isn't that job goes to its own screen, or one clearly labelled step away (a tab, a fold, a details link).
   - 4 to 6 named colour roles (surface, raised surface, text, muted text, accent, danger), built as OKLCH ramps, with which pairs may sit together and how much of the page each covers
   - one or two typefaces with their roles, and a type scale from one ratio (1.2 for dense UI, 1.25 for most product UI, 1.333 for expressive pages)
   - a spacing scale on a 4px base, and a radius scale
   - one depth method for the whole page (borders, layered shadows from one light source, or tonal steps)
   - motion: durations, easing, and what never animates
   - an ASCII wireframe of the first screen, and the section order
   - the one element that carries the boldness, with everything around it kept quiet

   Done when every item is written.

4. **Run the swap test.** For each plan item ask: could another product in the same category use it unchanged? Is it in tells.md? Revise each item that fails and say what changed. Done when every item has passed or been revised.

5. **Build greys first.** Get spacing, sizes and grouping right in greys, then add colour where it means something. Every colour, font, radius and spacing value in the code is a named token (a CSS variable). A value the plan lacks goes into the plan first.

6. **Look at the result.** Screenshot every screen at the sizes people use (375px and 1440px unless the product targets one size) with the browser tool, or with headless Playwright when there's none (`npx playwright screenshot --full-page --viewport-size "1440, 900" URL out.png`). Open each image and look at it: reading the code isn't looking. For each screenshot:
   - compare it with the references, tells.md and the craft floor below;
   - count the jobs on the screen. More than one means clutter, so split it, even when each part looks tidy;
   - the squint test: blurred, the focal point and the groups stay clear;
   - the glance test: at a glance the first screen looks calm and like a familiar site of its kind (people judge looks and trust in under 50ms, see usability.md section 14);
   - the five-second test: a newcomer can say what the screen is and what to do first;
   - for each element, ask "would anyone miss it?" and remove the ones nobody would.

   Then click through every flow, since a good-looking screen proves nothing about whether it works. Fix every miss in one batch and look again. Done when a round finds nothing, or after three rounds with the report listing what remains. If no screenshot could be taken at all, say the page wasn't checked visually.

7. **Report.** List the screenshots checked, the tells and misses found and fixed, and anything left. If the result used a habit missing from tells.md, something you'd produce for any similar brief, name it and offer to add it. New model versions bring new defaults, so this list only stays useful if it grows.

## Craft floor

Check these in step 6, plus `web-interface-guidelines` and `emil-design-eng` if they're installed.

- Body text is 16px or larger, lines 65 to 75 characters. Contrast is 4.5:1 for body text and 3:1 for large text. Secondary text on a coloured surface takes a tint of that surface's hue, not plain grey.
- Headings use `text-wrap: balance`. Numbers that change or line up use `font-variant-numeric: tabular-nums`.
- Each screen has one focal point and one primary action. The other actions step down in a clear order (secondary quieter, Cancel or Back quietest). Count what asks for attention (bold runs, accent colour, borders, badges, a second filled button) and quiet all but one.
- Group with space first. Add a border or background only when space can't make the group clear.
- Dense, never thin: judge a screen by its value divided by the time and space it takes. Huge padding around one item per card wastes space just as clutter does.
- Waits get feedback: nothing under 1 second, a spinner or skeleton from about 2 to 10 seconds, a progress bar or step count with a rough time past 10 seconds.
- Every interactive element has hover, `:focus-visible`, active and disabled states. Every data view has loading, empty and error states.
- Interaction motion answers something the person did, eases out in under about 300ms, and respects `prefers-reduced-motion`. Keyboard and high-frequency actions get no animation.
- The layout holds at 375, 768, 1024 and 1440px with no sideways scroll. Touch targets are 44px or larger.
- UI text is in sentence case. An action keeps one name through its whole flow.
