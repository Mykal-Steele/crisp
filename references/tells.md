# Tells

A tell is a default that makes a page look generated: something you'd produce for any similar brief. This list is Anthropic's latest one for Claude plus habits caught in real builds. Each entry names the tell and what to do in its place. Any of them is fine when the brief or an existing design system asks for it, never by habit.

Each entry names a default and what to do in its place.

## Whole looks

- Cream or off-white background (near #F4F1EA) with serif display type and a terracotta accent (near #D97757).
- Near-black background with one acid-green, vermilion, or neon accent.
- Newspaper layout with hairline rules, zero radius, and dense columns.
- Purple, indigo, or violet gradients (Tailwind indigo-500 #6366F1, violet-500 #8B5CF6) on white or dark.
- Terminal look with monospace everywhere, dot grids, scanlines, and corner brackets.
- Glass cards with backdrop blur, colored glows, aurora blobs, and floating orbs.
- Dark mode by default with mid-grey body text that barely passes contrast.

Instead, take the palette and mood from the subject's own world: its materials, places, objects, and printed matter. Choose light or dark from where and when the audience uses the page.

## Type

- Inter, Roboto, Open Sans, Lato, Poppins, Montserrat, or system fonts as the display face. Space Grotesk, Geist, DM Sans, Fraunces, Playfair Display, Instrument Serif, IBM Plex, or JetBrains Mono picked by habit. Instead, find a face whose shape or history fits the subject, and name it in the plan with the reason. A neutral sans is fine for body text in dense app UI.
- One italic, bold, or colored word inside a headline. Instead, set the whole headline in one style.
- An ALL-CAPS tracked label above every heading. Instead, let the heading stand alone, and add a label only when it carries information the heading lacks.
- Monospace for small labels and metadata. Instead, use the body face, and keep mono for code and for figures that align in columns.
- Gradient text. Instead, use a solid color.
- Weak steps such as weight 400 against 600, or sizes 1.5x apart. Instead, make each step of the scale visible at a glance.

## Layout

- Centered hero with a pill badge above the headline and two buttons below. Instead, open with the most characteristic thing in the subject (the product itself, an image, a live demo, or a strong headline), aligned as the plan says.
- Hero or banner made of a big number, a small label, and a row of stats. Instead, use it only when the numbers are real and are the point of the page.
- Three equal cards (icon, heading, two lines), and every section built as heading, blurb, card grid. Instead, give each section the form its content needs: a table, a list, prose, a comparison, an image, a timeline. Use each layout form once per page.
- 01 / 02 / 03 markers on content that has no order. Instead, number only real steps.
- Three pricing tiers with a lifted middle card and a "Most popular" ribbon. Instead, show the tiers the product has, with equal weight.
- The same vertical padding on every section. Instead, keep related things tight and put clear space between groups.
- Every section built as the same big H2 over one block. Instead, size headings by how much the section matters, and let some sections open without one.
- Browser windows, phone frames, or dashboards drawn from divs. Instead, use a real screenshot, a real component, or nothing.

## Components

- shadcn/ui components and Lucide icons left exactly as they ship. Instead, restyle them from the plan's tokens, or use plain HTML.
- One radius and one soft grey shadow on every card, button, input, and image. Instead, size the radius by element, set a nested radius to inner radius plus padding, and keep to the plan's depth method.
- Cards inside cards. Instead, flatten to one level.
- A colored stripe on the left or top edge of a card. Instead, separate with spacing, weight, or a full border.
- An icon inside a tinted rounded square, or emoji and Unicode glyphs as icons. Instead, use one icon set at one stroke weight, and only where an icon helps someone find something.
- Pill buttons, gradient buttons, and an arrow at the end of link and button text. Instead, shape buttons from the radius scale and let the label say the action.
- Metadata joined with middle dots, labels built as a word, a dash, and a fragment, and decorative status dots. Instead, write metadata as plain text in a clear order.

## Motion

- Fade and slide up on every section, hover lift on every card, bounce or elastic easing, and numbers that count up. Instead, allow one authored moment per page (500 to 800ms), and keep all other motion as an answer to something the user did.

## Copy and content

- Headlines such as "Build faster. Ship smarter." or "Transform your workflow", and the words elevate, seamless, unlock, empower, supercharge, effortless. Instead, say what the product does in the words its users use.
- Invented stats (99.99%), testimonials, "Trusted by" logo rows, and names such as John Doe, Sarah Johnson, or Acme. Instead, use real content from the brief, and leave the section out when there is none.
- Buttons that say "Learn more", "Get started", or "Submit". Instead, say what happens: "Save changes", "Book a table".
- A stock photo under a dark overlay, or abstract gradient art. Instead, show the actual subject or use no image.
