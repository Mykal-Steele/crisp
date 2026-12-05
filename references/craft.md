# How to design a site that looks designed, not generated

[usability.md](usability.md) covers whether people can find, read and use things. This file covers the other half, where AI-made pages go wrong: they work, but they look like every other AI-made page. It's built from Anthropic's own notes on how Claude designs, plus working designers (Erik Kennedy, Steve Schoger and Adam Wathan, Rauno Freiberg, Emil Kowalski, Josh Comeau, Matthew Ström, the Linear and Stripe design teams, Ian Storm Taylor, iA, Dieter Rams). Sources are in [sources.md](sources.md).

## Why AI pages look generated

Anthropic says it plainly: without direction, the model samples the middle of its training data. That data is full of Tailwind examples, shadcn defaults, Vercel templates and startup landing pages, so the middle is a page that offends nobody and looks like everything. And a vague instruction like "make it look less AI" just moves to the next most likely look. The 2025 push for "distinctive" design (serif headlines, warm cream, one bold accent, atmosphere) is exactly the look Anthropic now lists as the new default to avoid. Even the old expert tricks went this way. Refactoring UI's 2018 tips "put icons in a coloured shape" and "add a coloured accent border" are now AI tells, because models learned them and applied them everywhere.

Three things follow:

1. **Taste can't come from the model alone.** It has to come from the subject, from real reference designs, and from the person's own picks.
2. **Adjectives don't work.** "Modern", "clean" and "premium" mean nothing to a model. Numbers, names and named bans do.
3. **A first draft can't be trusted.** Look at what you built, find which default you fell into, and name it so it doesn't happen again.

## The process

### 1. Start from the subject and real references

- Write down the subject, who it's for, and the one job the page does. Collect the real content first.
- Get real references before choosing a look: screenshots of sites the person likes, or real products in the same field. Supplying them before the prompt is the most consistent advice from people who get good results out of Claude Code. Copy a reference section by section, and match it instead of "improving" it.
- When there's no reference, offer a few clearly different directions taken from the subject's own world (its materials, printed matter, tools, places) and let the person pick. Never pick a look out of habit.

### 2. Black and white first

Lay out the page in greys only: spacing, sizes, alignment and grouping. Kennedy teaches this, and Linear's redesign was explored the same way with only black and white at different opacities. If the page doesn't work in grey, colour won't save it. Add colour last, one colour first, and only where it means something.

### 3. Write the system down before building

Put it in a DESIGN.md or in CSS variables before the first page. An agent styles one file at a time, and without a written system every page picks its own spacing and greys, so pages drift apart.

- **Colour roles:** surface, raised surface, text, muted text, accent, danger. Also say which pairs are allowed together.
- **Type:** a fixed type scale with line heights.
- **Spacing:** a spacing scale, plus the gaps used between sections.
- **Radii and shadows:** a radius scale and two or three shadow levels.
- **Motion:** durations, easing, and what never animates.
- **The rule:** every style maps to a token. If something needs a new value, add it to the system first.

### 4. Make each default a decision

Erik Kennedy's "king vs pawn" exercise: design the simplest element (one button) and question every default value. The font, size, padding, colour, radius and shadow each need a reason. Then do the same for the page. At each choice, ask whether you'd have made it for any similar brief. If yes, it's a default, and I change it or justify it.

### 5. Build, then look, and look again

Screenshot the page at the size people use. Compare it with the reference and with [tells.md](tells.md), list every difference, fix them, and repeat. It usually takes about three rounds, and round two often undoes round one's overcorrection. Whatever default you fell into goes on the tells list for next time. Anthropic's Opus 5.5 guide says this loop is what works: find the style the first result used, then name it.

## Craft that makes the difference

### Hierarchy

- **Colour and weight before size.** Use three text colours (a dark that isn't black, a grey, a lighter grey) and two weights (regular plus semibold or bold). No weights under 400 in UI text.
- **Up-pop and down-pop.** Only the page title gets every emphasis at once. Everything else balances a booster with a damper: a big number in a light weight and a softer colour, or a small label in bold.
- **One primary action per screen.** Secondary actions are outlined or low contrast. Tertiary actions look like links. A destructive action is big and red only when it is the primary action (in a confirm dialog).

### Space and density

- **Generous by default.** Raw HTML is cramped, and designed UI has far more space than feels natural to an engineer. Kennedy spaces menu items at twice the text height.
- **But never thin.** Ström's test: value to the user divided by the time and space the screen takes. Huge padding with one item per card wastes space just as clutter does. Group tightly, separate groups clearly, and show as much useful information as the job needs.
- **Fewer borders.** Separate with space, a slightly different background, or a soft shadow before adding a line.

### Colour

- **Build ramps, not picks.** To make a colour darker, lower its brightness and raise its saturation. Overlaying black only lowers brightness, which looks muddy. Shifting the hue changes how light a colour looks too.
- **Use a perceptual colour space.** Build ramps in OKLCH so every hue at the same step has the same weight and contrast. Stripe did this so that any two steps five apart always pass contrast.
- **No pure black, no dead greys.** Tint every grey with the hue of the page, and give darker greys more tint. On a coloured background, tint borders, shadows and muted text toward that hue. Grey text on a coloured surface looks wrong.

### Depth

- **One light source, from above.** Every shadow keeps the same offset ratio. Higher elements get a bigger offset, more blur and lower opacity.
- **Layered shadows.** Stack several soft shadows instead of one blurry one. Match the shadow's colour to the surface below instead of using transparent black.
- **Physical cues.** Raised things (buttons, cards) get a light top edge. Inset things (inputs, tracks) get the reverse.

### Type

- **Start from the text.** 95% of the web is text (iA), so typography is most of the design: the format, the grid, and the hierarchy of sizes.
- **Pick fonts by their shapes.** Choose a typeface whose shapes suit the subject, from a good source, and set it on a fixed scale.
- **Letter-space any uppercase text.** Better still, keep UI text in sentence case.

### Motion

- **Only to explain.** Use motion for a state change, for where something came from, or to show how something works.
- **Fast and interruptible.** Ease-out, under about 300 ms, and the user can interrupt it at any point.
- **Never on repeated actions.** Nothing triggered from the keyboard and nothing used hundreds of times a day gets animated. Rauno removed the motion from his own app's core actions within days, and Raycast and macOS context menus don't animate either.

### Details

- **Deliberate alignment.** Align every element to something on purpose, and nudge by 1px when the eye disagrees with the maths.
- **Consistent icons.** Icons should look drawn with the same pen as the text.
- **Nested radii.** An inner radius equals the outer radius minus the padding.
- **No dead ends.** Every screen offers a next step.
- **Design every state.** That means empty, sparse, dense and error.

## Tells

The full list of generated-page tells, with what to do instead, is in [tells.md](tells.md).

## The aesthetic-usability trap

People rate attractive designs as easier to use, and forgive small problems in them (Kurosu and Kashimura, 1995). That's a reason to care about looks. It's also why a good-looking screen isn't proof of anything. Click through every flow anyway.
