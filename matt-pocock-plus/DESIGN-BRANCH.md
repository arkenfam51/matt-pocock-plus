# The design branch

Every row is a decision. Rows in a later group depend on the earlier ones, so they reach the frontier later. Ask in concrete terms (a value, a named example, a picture), always with a recommended answer that "yes" accepts.

Combine rows that one answer settles. State low-stakes rows as assumptions the user can object to, so that questions go to what changes the result.

## Group 1: foundations

| Row | What to settle |
| --- | --- |
| Users and setting | Who uses each screen, how often, their age and computer habits, where they sit or stand |
| Devices | Main device, smallest supported screen, what must also work on a phone |
| Impression | Three or so adjectives, and what it must not feel like |
| References | Example images, apps they like or dislike, and what exactly they like in each |
| Identity | Product name, logo, existing brand colours; whether customers may put in their own |
| Language and modes | Interface language, formal or casual wording, light, dark or both |

## Group 2: structure

| Row | What to settle |
| --- | --- |
| Navigation | Side menu, top menu, bottom bar, or search-first; what each role sees |
| Home screen | What each role needs first after signing in |
| Layout | Grid and columns, maximum content width, what is fixed while scrolling, how it changes on small screens |
| Density | Roomy or compact, for forms and for tables separately |
| Key flows | Steps for the most frequent task and for the riskiest one: confirm, review, undo |

## Group 3: look

| Row | What to settle |
| --- | --- |
| Colour | Primary, background, surface, text, muted text, border; success, warning, error, info; where the primary colour is reserved for |
| Typeface | Family for headings, body and numbers; licence and how it loads; digits of equal width for columns of numbers |
| Type size | Size, weight and line height for page title, section title, body, label, small text, table |
| Shape | Corner radius per element, border thickness, button and input shape |
| Spacing | Base unit and scale; margin around the page, padding inside cards, gap between fields and between groups |
| Effects | Shadow, gradient, transparency, blur; what raised surfaces mean |
| Motion | What moves, how long, and the reduced-motion version |
| Icons and images | Icon set and style, whether icons carry labels, photos or illustrations |

## Group 4: components and behaviour

| Row | What to settle |
| --- | --- |
| Buttons | Primary, secondary, destructive; one primary per screen or more |
| Forms | Label position, required fields, when and where errors appear, wording of errors |
| Tables and lists | Alignment, sorting, paging, row actions, what happens on a phone |
| Feedback | Toast, inline message or page; dialogs and when they are justified |
| States | Empty, loading, error, success, no permission |
| Formats | Money, dates, times, long names, negative amounts |
| Charts | Whether any are needed, and which question each one answers |
| Output | Printed receipts, PDF, exported files: size and identity |
| Accessibility | See the floor below; anything stricter the users need |

## The floor

Hold every recommendation, and every value taken from a reference image, to [WCAG 2.2](https://www.w3.org/TR/WCAG22/) level AA. When a user's choice falls below it, show the nearest value that passes and let them choose.

- Text contrast 4.5:1, or 3:1 for large text (24px, or 18.66px bold).
- Contrast 3:1 for input borders, icons and other parts needed to recognise a control.
- Meaning is carried by text or shape as well as colour.
- Click and touch targets are at least 24 by 24 CSS px. Recommend 44 for touch.
- Text enlarges to 200% and content reflows at 320 CSS px wide without loss.
- Keyboard focus is visible.

Compute contrast ratios with a script. Never estimate them.
