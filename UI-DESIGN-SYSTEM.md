# UI Design System

This is a reusable, product-neutral description of the current SchoolOS visual design. It covers the interface, visual assets, and interaction states so another product can use the same look while replacing the name, content, and illustrations.

## Visual direction

The interface feels warm, editorial, and approachable. It pairs a restrained purple identity with paper-like light surfaces, large serif headings, tidy sans-serif controls, rounded corners, and custom illustrations. Purple should be the leading color in every graphic. Use secondary pastels only as small supporting details.

## Color palette

| Token | Hex | Use |
| --- | --- | --- |
| Plum | `#2D2048` | Main text, dark surfaces, illustration outlines |
| Brand violet | `#713BD0` | Brand accents, links, charts, small highlights |
| Primary button | `#7441D2` | Filled primary actions |
| Primary button border | `#6230BF` | Primary action outline |
| Primary hover | `#5D2BB9` | Hover state for primary actions |
| Deep violet | `#4B2E82` | Dark action surfaces |
| Kicker purple | `#6841AA` | Eyebrows, section labels, small headings |
| Lavender | `#D9C6FF` | Selected navigation, icon tiles, soft emphasis |
| Pale lavender | `#EEE4FF` | Highlight backgrounds, selected rows, toast surfaces |
| Page wash | `#F7F4FC` | General page background |
| Soft page surface | `#FBF9FF` | Headers and authentication background |
| Paper | `#FFFFFF` | Cards, forms, and modal surfaces |
| Muted text | `#625573` | Supporting copy and metadata |
| Border | `#DDD5EC` | Card and panel outlines |

The illustration set also has mint `#8DD6CA`, teal `#439E9C`, peach `#FFBE99`, gold `#FFD477`, pink `#F4A9C4`, and blue `#A9B9EB`. For reuse, keep the artwork purple-first: build the main objects from plum, violet, lilac, and pale lavender, and reserve these extra colors for tiny highlights. For a strictly purple graphic, replace each extra color with a lighter or darker lavender value. Status colors in tables and badges can still use green, amber, and red when they convey state.

### Background treatments

- Keep most pages on a very light lavender wash rather than pure gray.
- Use white cards against the wash, with a thin lavender border and a faint shadow.
- Use soft violet gradients in hero areas and illustration panels. Gradients should fade into the page color and stay subtle behind text.
- Place a sparse purple dot pattern and low-opacity paper grain behind selected artwork panels. Keep the texture behind the illustration and below the text contrast level.
- Use a deep plum or violet gradient for persistent navigation and other high-contrast dark surfaces.

## Typography

| Role | Typeface | Treatment |
| --- | --- | --- |
| Display headings | EB Garamond | Regular weight, close line height, slightly tight letter spacing |
| Body and controls | Figtree | Regular through semibold; use bold sparingly for emphasis |
| Eyebrows and section labels | Figtree | 12 px, semibold, uppercase, about `0.12em` letter spacing |

Use EB Garamond for page titles, hero statements, card titles, and modal titles. Scale large headings fluidly with the viewport; a desktop hero can reach roughly 90 px and reduce to about 44–60 px on narrow screens. Use Figtree for paragraphs, navigation, forms, tables, buttons, labels, and numbers. Body copy is generally 15–18 px with a line height near 1.45. Use tabular numerals for totals, dates, and metrics.

## Shape, spacing, and elevation

- Use generous whitespace and clear gaps between sections. Typical card padding is 20–24 px; page content uses about 32 px on desktop and 14–16 px on a phone.
- Use 12 px corners for inputs and compact controls, 14 px for buttons, 18–24 px for cards, and 26–36 px for large feature panels.
- Use pill shapes for navigation containers, small status tags, and count badges.
- Prefer 1 px lavender borders over heavy shadows. Card shadows should be soft and barely visible.
- Keep decorative outlines consistent and deliberate. Avoid mixing sharp square surfaces into the rounded card system without a clear reason.

## Buttons and controls

### Primary button

- Violet fill `#7441D2`, white label, 1 px darker-violet border `#6230BF`.
- 14 px radius, semibold label, about 46–50 px tall, with 10–12 px vertical and 18–21 px horizontal padding.
- Hover to `#5D2BB9`; keep the label white. Disabled controls reduce opacity and show a disabled cursor.
- Landing-page calls to action may use a full pill radius while retaining the same colors.

### Secondary button

- White fill, purple-tinted border `#C8B9E3`, dark-violet label `#462975`, and a 14 px radius.
- Hover with a pale lavender fill such as `#EEE6FF`.

### Dark button

- Deep violet fill `#4B2E82` with white text. Use on light backgrounds when a stronger secondary action is needed.

### Text and icon actions

- Use purple or plum text with a simple underline on hover for text links.
- Icon-only actions sit in a bordered white or dark-plum square with rounded corners. Give each icon-only control an accessible name.
- Use a consistent outline icon family, with 18–20 px icons and simple stroke shapes.

### Inputs and focus

- White fill, plum text, 1 px lavender border `#CFC3E4`, 12 px radius, minimum height about 46 px, and 10 px by 14 px padding.
- Use muted purple placeholder text. Keep labels above inputs and leave a small, even gap between label and field.
- On focus, show a clear violet outline with a small offset. Keep keyboard focus visible on every interactive control.

## Graphics and illustration style

Use custom vector illustrations as the signature visual element. Each illustration should explain the nearby section at a glance and feel like part of one family.

- Draw in SVG or another crisp vector format. The current scenes use a `640 × 380` view box and scale proportionally.
- Use an ink-purple outline close to `#33264F`, around 2.5 px, with rounded caps and joins.
- Build scenes from simple layered shapes: a main object or character, a few contextual objects, and one grounding shape or soft shadow.
- Keep geometry slightly organic and hand-drawn. Gentle rotations and imperfect curves add warmth; avoid photorealistic detail.
- Use purple values for the largest surfaces and key objects. Use pale lavender as the light fill, medium violet for the focal object, and plum for outlines and shadow.
- Add depth with small areas of diagonal hatch and fine stipple. Keep these textures inside selected shapes rather than over the whole drawing.
- Add small sparks, dots, or other simple decorative marks only when they help balance the composition.
- Put artwork on pale lavender or softly tinted panels with rounded corners. Avoid dark or busy backgrounds behind the drawings.
- Reuse a consistent illustration vocabulary across the landing page, authentication pages, dashboard, module headers, empty states, and small card art.

### Purple-only illustration mapping

If a scene needs another color for separation, use this purple substitute map:

| Existing accent role | Purple substitute |
| --- | --- |
| Mint / teal | Light lavender `#D9C6FF` |
| Peach / pink | Pale lilac `#EEE4FF` |
| Gold | Mid violet `#8B5BD8` |
| Blue | Cool lavender `#C7B8F2` |

Keep faces and small paper-like details light so dark outlines remain legible. Don’t give every object the same violet value; use light, mid, and dark purple values to preserve depth while staying monochrome.

## Iconography, data, and feedback

- Use a consistent outline icon set rather than mixing emoji, filled icons, and several icon styles.
- Metric cards pair a small icon tile with a large display number, a short label, and optional muted helper text.
- Tables use a pale lavender header, thin separators, aligned numeric columns, and a pale violet hover row.
- Status badges are small rounded pills with concise labels. Use a soft tint and readable foreground; color must not be the only way to identify a state.
- Alerts and notices use a lightly tinted surface, a thin border, a small icon, and short readable text.
- Modals use a dark translucent backdrop, white surface, rounded corners, clear title, and an obvious close control.
- Empty states use a compact contextual illustration, one clear heading, a short explanation, and one optional action.

## Page patterns

### Public or marketing pages

- Center content in a max-width container around 1,240 px, with consistent side gutters.
- Use a compact pill-shaped navigation bar with a brand mark, a small number of links, and one primary action.
- Build the hero with a large editorial heading, short supporting copy, clear actions, and a large illustration beside it.
- Use illustrated feature cards with the image area above the text area. Give cards a white surface, lavender border, and 24 px corners.

### Authentication pages

- On desktop, use a two-column composition: a branded story and illustration panel at left, and a centered form at right.
- Keep the form readable and narrow. Use full-width primary submit buttons and a quiet text link for the alternate action.
- On mobile, move the brand and a short illustration above the form; stack fields into one column.

### Product workspace

- Use a persistent dark-plum sidebar, light content canvas, and slim sticky top bar.
- Keep navigation grouped, with a pale lavender selected state and a small count badge where useful.
- Use a generous page intro panel with the title and subtitle at left, contextual art at right, and actions below the copy.
- Place a dark or softly tinted hero above a responsive grid of metrics and panels. Keep module panels white and visually quiet.

## Responsive behavior

Use these breakpoints as the starting point and adjust only when content needs it:

| Width | Behavior |
| --- | --- |
| At or below 1,100 px | Reduce workspace sidebar width and content padding. |
| At or below 1,023 px | Replace the persistent sidebar with a menu button and slide-out drawer; reduce multi-column feature grids. |
| At or below 800 px | Stack hero and feature layouts, hide desktop navigation links, switch authentication to the mobile layout, and use two columns for metrics where space permits. |
| At or below 500 px | Use single-column content grids, compact page gutters and top bars, shorten artwork panels, and keep actions easy to tap. |

Let type and hero spacing scale fluidly between breakpoints. Preserve the same order of information on mobile: heading, supporting copy, main action, then illustration or supporting panels as appropriate.

## Motion and accessibility

- Keep transitions short and calm, generally around 140–220 ms. Use a slight fade or small upward movement when a panel appears; avoid decorative motion that competes with content.
- Respect reduced-motion preferences by removing transitions and animations.
- Maintain visible keyboard focus, readable contrast, descriptive labels for icon-only buttons, and semantic heading order.
- Keep touch targets around 40 px or larger and leave enough spacing to prevent accidental taps.
- Do not rely on color alone for active, warning, success, or error states.

## Reusing this design in another product

Keep the palette, typography, control shapes, panel hierarchy, illustration language, and responsive layout. Replace the logo, product name, labels, and section-specific scenes. Make the new product’s illustrations purple-first and reuse the same outlines, shading, texture, and framing so the interface still feels like the same design system.

The specification is UI-only: it describes how screens and visual elements look and respond, without prescribing product features or business rules.
