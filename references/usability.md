# How to design and write a website

Rules for any site or app screen, taken from NN/g's usability research, GOV.UK's design system and writing guide, the design systems of IBM (Carbon), GitHub (Primer) and Atlassian, web.dev, Refactoring UI, Every Layout, Butterick's Practical Typography, Laws of UX, and boot.dev's course. [sources.md](sources.md) lists every source and how far to trust it.

The one idea under all of it: people don't read a page, they scan it for the thing they came for, and they leave when it costs too much to find. Every rule below lowers that cost.

## 1. Before any design

1. Write down who the page is for, the one job they came to do, and what they'll do next. "When you write for everyone, you write for no one." If you can't name the one job, the page isn't ready to design.
2. Collect the real content first: real names, numbers, text, images. Design around it. A layout made for lorem ipsum breaks on real text.
3. Rank the content. Decide the single most important thing on the page, then the next two or three. Everything else is secondary or goes on another page. The visual hierarchy only shows this ranking, so it can't be fixed later with styling.
4. Cut. For every element ask what the page loses without it. "Every extra unit of information competes with the relevant units of information and diminishes their relative visibility" (NN/g). Do less, but don't cut what people need: a minimal page that hides the controls fails just as badly.
5. Use the patterns people already know. They spend most of their time on other sites and expect yours to work the same (Jakob's law). Save originality for the content and the look, never for navigation, forms or buttons.
6. Keep choices few where speed matters. Decision time grows with the number of options (Hick's law), so cut options, split long tasks into steps, and mark the recommended choice. Some complexity can't be removed, only moved (Tesler's law): the product should carry it, not the person.
7. Chunk. People hold only a few things in mind at once, so break content into small, clearly separate groups: short paragraphs, lists, grouped long strings (phone numbers, keys), and a summary on long sections.

## 2. Layout

- Start from one column in the right reading order. Wider screens rearrange that order, they don't invent a new one.
- Cap the content width. Body text lines stay between 45 and 75 characters (about 66 is ideal). Set this with `max-inline-size` in `ch` or `rem` on every text element by default, so no paragraph can ever get too wide. GOV.UK uses a two-thirds column for this; Primer caps pages at 1280px.
- Pick a page type that fits the job:
  - a single column for reading;
  - a main column plus a narrow side column for supporting details (metadata, related links);
  - a split page with a left list or navigation that scrolls on its own, for list-and-detail screens and settings;
  - a narrow centred card (about 320 to 480px) for sign-in, a single question, or a long wait.
- Put things where people look for them: logo and home link top left, main navigation top or left, search top, the page title and its main action at the top of the content, the least important links in the footer.
- Put controls and help next to the thing they act on. People get tunnel vision on the task area and miss anything off to the side.
- Group with space before anything else. Related things sit close together; groups have clearly more space between them. A heading sits closer to the text below it than to the section above. Add a border or background only when space alone can't make the group clear, because every box adds clutter.
- More space around an element makes it more important. Crowded items get skimmed past.
- Don't zigzag text and images just for rhythm. Align them so the eye can run down one side.
- Don't fill space for the sake of it. An image, card or section has to earn its place with information.

## 3. Hierarchy and the squint test

- Each screen has one focal point and one primary action. If everything stands out, nothing does.
- Make hierarchy with three tools, in this order of preference: size, weight and contrast, then position, then colour.
- At most about three text sizes doing real work on one screen, and about three levels of contrast (strong, normal, quiet).
- Never lower contrast so far that text gets hard to read just to make it "secondary". Make it smaller or move it instead.
- Squint test: blur the screenshot by 5 to 20px. The most important thing and the main groups should still be obvious. Test with real content, because a strong photo can steal the focus.

## 4. Type

- Body text first, because there's more of it than anything else: size, then line height, then line length, then the font.
- Body text at 16px or more (GOV.UK uses 19px). Line height about 1.4 to 1.6 for body text, tighter (1.1 to 1.25) for big headings. Unitless line height.
- Build every size from a fixed scale (one ratio, about 1.2 to 1.333) and never invent a size outside it. GOV.UK's scale: 19 body, 24, 36, 48 headings, 16 small.
- Two typefaces at most. Two or three weights (regular, semibold, maybe bold). Semibold for headings, never for long text.
- Bold or italic as little as possible, and never both. No underline except on links. No all-caps text, no `text-transform: uppercase`. Sentence case for headings, buttons, labels and navigation.
- Space between paragraphs or a first-line indent, never both. Left-aligned text; centre only a short line or two.
- Numbers as digits ("3 lessons", not "three lessons"). Digits catch the scanning eye because they mean facts. `tabular-nums` when numbers line up or change.
- Every web font slows the page. Load only the weights you use.

## 5. Colour

- Almost all of a UI is grey. Build 8 to 10 shades of a slightly tinted grey (no pure black or white), one primary colour, and a few state colours (red for errors and destructive actions, green for success, amber for warnings). Give each 5 to 10 fixed shades up front; don't make new ones on the fly.
- About 60% dominant (the background), 30% secondary (surfaces, text), 10% accent.
- Each colour has one meaning, everywhere. If the accent means "you can act on this", nothing static gets the accent. If red means error, red never decorates.
- Colour never carries meaning alone. Pair it with text, an icon, weight or position.
- Contrast at least 4.5:1 for body text, 3:1 for large text and for the edges of controls.
- Colour has no order, so never use it for "how much". Use length or position for quantities.
- Light mode reads better in research (dark text on light was better for every age, and the gap grows as text gets smaller). On a dark design, make up for it: larger body text, generous line height, and clearly high contrast.

## 6. Navigation and wayfinding

- Show the main navigation on desktop. Don't hide it behind a hamburger: out of sight is out of mind.
- A few top-level items fit a top bar. Many items go in a left vertical list, least important at the bottom. Don't cram a long list into a top bar with tiny text, and don't show the same menu in both places.
- Always answer "where am I?": highlight the current item, give every page a clear title, and add breadcrumbs on sites more than two levels deep (start at Home, end with the current page as plain text).
- Labels use the words your users use, specific and plain. No made-up names, no internal jargon, no "Resources" or "Solutions".
- Submenus open on click, not hover, and show a caret. No cascading menus three levels deep.
- No gimmicks. People are impressed by navigation that simply works.

## 7. Showing information

Pick the form from what the content is:

| Content | Use |
| --- | --- |
| Steps in order | A numbered list, or one step per screen for a long task |
| Similar items people compare | A table (name in the first column, columns ordered by importance) |
| Similar items people browse | A vertical list. Cards only for a mixed set of different kinds of things |
| Items without order | A bulleted list with parallel, similar-length items |
| A long page people dip into | Clear headings and a short summary at the top; accordions only if people need just one or two sections |
| A few groups people never need side by side | Tabs, with short labels |
| Quantities | A bar chart (sorted) or line chart. No pies, donuts, gauges or 3D |
| An explanation | Paragraphs |

- Progressive disclosure: show what most people need, and put the rest one obvious, well-labelled step away. More than two levels of hiding usually fails. Never hide something people need to finish the task.
- Don't put important content in a carousel, a tooltip, or a closed accordion.
- A card is a short, linked summary of one thing. It isn't a box to put any content in. No cards inside cards.
- Tables: frozen header, light row lines or stripes, row highlight on hover, filters that show when they're on, and edits that don't cover the other rows.
- Images earn their place by carrying information: the product, real people, a diagram. People ignore decorative and stock images, and anything that looks like an ad (boxed, coloured, animated, in a side rail). Important content must not look like a promo.
- Icons need a visible text label. Only home, search and print are close to universal. If you can't think of an icon in 5 seconds, the idea doesn't have one.

## 8. Controls

- Links go somewhere, buttons do something. Don't style one as the other.
- Links look like links: a colour clearly different from the text, underlined inside body text, the same everywhere. Nothing that isn't a link gets that colour or underline.
- One filled primary button per screen. Secondary actions are quieter (outline or plain text), and the safe choice (Cancel, Back) is the quietest. Destructive actions get the danger style and, if they can't be undone, a confirmation.
- Button labels say what happens, as a verb and a noun: "Save draft", "Run code", "Delete module". Short standard words (Done, Close, Cancel) are fine. Never "Submit", "OK", "Learn more" or "Click here".
- Buttons look pressable. Nothing else looks like a button (a heading on a coloured background reads as one).
- Targets big enough and spaced apart (Fitts's law). Make the whole unit clickable: the image, title and text of an item together.
- Modals only for things that need an answer before going on, or to stop a costly mistake. Never for news, tips or promotions. Prefer an inline panel.
- Forms: one column, labels above fields, placeholder text never used as a label, field widths that match the answer, radio buttons instead of a dropdown for 2 or 3 options, required or optional marked, no reset button. One question per page for long or branching forms.

## 9. Feedback and states

- Respond to every action. Under 0.1 seconds feels instant. Under 1 second keeps the flow and needs nothing extra. 2 to 10 seconds needs a spinner or skeleton. Over 10 seconds needs a progress bar or step count, a rough time estimate, and a way to stop.
- Every view that shows data has a loading, an empty and an error state. An empty state says what will appear and how to make it appear, with a link to do it.
- Error messages sit next to the problem, say what's wrong in plain words and how to fix it, keep what the person typed, and never blame them ("invalid", "illegal"). Don't flag errors while someone is still typing.
- Match the message to its type: an indicator (badge, bold unread item) sits next to its item; validation sits next to its field; a notification for a system event appears where it'll be seen and stays until it's dealt with if it needs action.
- Show progress toward a goal. People speed up as they get close (goal gradient), and they judge the whole experience by its best or worst moment and its end (peak-end rule), so make the finish clear and good.

## 10. Motion

- Motion explains something: feedback on an action, a change of state, where something came from or went. Motion that grabs attention for no reason hijacks it.
- Small feedback about 100ms, most transitions 150 to 300ms, never past about 400ms. 500ms feels like a drag. Ease out for things arriving.
- Respect `prefers-reduced-motion`. No autoplaying carousels, no bouncing, no counting-up numbers.

## 11. Spacing and consistency

- One spacing scale on a 4 or 8px base (for example 4, 8, 12, 16, 24, 32, 48, 64, 96) and nothing off it. Small steps inside components, big steps between sections.
- Parents space their children (a stack with a gap); components don't carry their own outer margins.
- Write the rules as tokens (CSS variables) and global defaults, so the right thing happens without anyone remembering it.
- The same thing looks and works the same everywhere: one name per action through the whole flow, the same place for the same control on every screen, the same style for every link.
- For small choices nobody can prove either way (OK before Cancel or after), follow the platform convention. Inconsistency costs more than any tiny gain.

## 12. Writing

- Write for scanning. Measured by NN/g: concise text was 58% more usable, scannable layout 47%, plain objective wording 27%, and all three together 124%.
- Most important first, at every level (inverted pyramid): the main point in the first paragraph, the key sentence first in each paragraph, the information-carrying words first in each heading, link and list item. People see about the first two words of each line in a list.
- Headings say what's in the section and make sense on their own, out of context. No "Introduction" or "Overview". No puns or clever titles.
- Plain words that your readers use: "buy" not "purchase", "help" not "assist", "about" not "approximately". Experts prefer plain language too. Explain a needed technical term the first time it appears.
- Sentences of about 15 to 20 words, split anything past 25. Paragraphs of 5 sentences at most, one idea each.
- Active voice. Talk to one person as "you". Contractions are fine.
- Cut marketese and adjectives that sound like spin ("powerful", "seamless", "world-class"). They cost credibility.
- No humour in errors, waits or failures.
- Lists only for real lists: items of similar length and the same grammatical form, numbered only when order matters.
- Link text says where it goes and makes sense alone. The same text never points to two places. Put links where they're needed, not in a pile at the end.
- Page titles 65 characters or less, unique, front-loaded. Summaries about 160 characters.
- Use digits, relative dates ("3 days ago") unless an exact date matters, and emoji rarely if ever.
- Have someone else read it. Read it aloud yourself: if it sounds like a manual, rewrite it.

## 13. Check before calling it done

1. Squint test on a real screenshot at the size people use.
2. Five-second test: someone who's never seen it can say what the page is and what to do first.
3. Count the things shouting for attention (filled buttons, accent colour, bold, badges, borders). Quiet all but one.
4. Every text line under 75 characters; every size, colour and space from the scales.
5. Click through every flow and read every piece of UI text as a first-time visitor. Check loading, empty and error states.
6. For each element ask: if it disappeared, would anyone miss it? Remove the ones nobody would.

## 14. How people judge a page before they read it

- The first impression forms in 17 to 50 milliseconds, before anyone reads a word. In Google's study of 119 real sites, pages low in visual complexity and close to what people expect a site of that kind to look like were rated most beautiful. High complexity lowered the rating even on a familiar layout (Tuch et al., 2012). So the first screen wins on calm and familiar structure, and the distinct look comes from type, colour and content, not from an unusual layout.
- Looks decide trust. In Stanford's study of 2,684 people judging real sites, the design look was the factor mentioned most, in 46.1% of comments, ahead of the information itself (Fogg et al., 2002). A page that looks careless or generic loses credibility before its content is read.
- The one thing that differs is the one remembered (the isolation, or Von Restorff, effect). That's why a screen gets one focal point: when three things are highlighted, none of them stands out.
- People remember the first and last items of a list best (serial position effect). Put the most important navigation items and options at the ends, and the least important in the middle.

