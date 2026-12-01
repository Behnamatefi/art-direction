# Art Direction v2.0

## What the references contribute

Brass Hands gives a contact form the hierarchy of an industrial operations brief. A large, tightly spaced sans-serif headline leads a split layout. Compact uppercase monospace labels identify the navigation, fields, and report details. Square outlines and hairlines separate the work. Safety orange marks actions and changes in state. The live desktop page used Artific Bold for the main statement, Construct Mono for labels, and orange values including `#FF6200` on the case-study control and `#FF7235` in the form. These are observations of the reference. [Brass Hands contact](https://brasshands.com/contact)

Behnam's GitHub profile foregrounds his name, role, and projects. Its pinned work gives a more specific vocabulary for this branch: product builders' resources, a learning roadmap, art direction, and a model router. The avatar, rounded repository cards, blue links, and green contribution cells belong to GitHub's presentation. The profile's project names, descriptions, and links provide the content structure for an original treatment. [Behnam Atefi on GitHub](https://github.com/Behnamatefi/)

| Area | Brass Hands contact | Behnam's GitHub profile | v2.0 candidate |
|---|---|---|---|
| Hierarchy | Oversized opening statement and compact report details | Name and role beside pinned projects | Clear product-builder statement with a small project metadata block |
| Color | Charcoal, pale type, safety-orange interaction states | Neutral GitHub shell with blue links and green activity | Flat charcoal and warm paper with restrained safety-orange actions |
| Structure | Split brief and form with a narrow contextual rail | Profile rail beside a card grid | Intro beside useful content, with work in labelled, ruled rows |
| Evidence | Moving strip of client marks | Named and linked pinned repositories | Strip or index of selected work with links and readable labels |
| Interaction | Anchored case-study disclosure and clear field focus | Standard navigation and repository links | Square, trigger-aligned project disclosure and immediate field feedback |

## Adopted patterns

All 22 patterns are available in the skill. Apply the ones that fit the task. The numbers match the visual reference sheet. Use the paired safety-orange tokens below when adopting the warm palette. Keep backgrounds solid in every theme and use original artwork or authorized project material.

| Accent role | Dark | Light |
|---|---|---|
| `--accent`, `--accent-text` | `#FF702D` | `#B83D10` |
| `--accent-ink` | `#0B0B0C` | `#FFFFFF` |

### Identity and layout

- [x] **1. Safety-orange accent.** Use the warmer variant with the paired dark and light tokens and the existing accent budget.
- [x] **2. Display and metadata pairing.** Pair a large, tight sans-serif statement with compact mono labels using the guide's fonts and script rules.
- [x] **3. Split brief.** Put project context beside a form or useful content, with an optional slim rail for details. Stack in reading order on small screens.
- [x] **4. Report metadata.** Use ruled rows for actual project role, scope, status, or date. Keep labels in the project's own language.
- [x] **5. Project evidence strip.** Display selected repository names or authorized project marks in a ruled strip that wraps on small screens.
- [x] **6. Square action frame.** Use a solid action surface, thin outline, and optional corner ticks to make one primary action easy to recognize.
- [x] **7. Masthead with useful context.** Align identity, navigation, one primary action, and a factual status or location on one grid. Fold secondary details into the mobile menu.

### Work and editorial pages

- [x] **8. Media-led work index.** Alternate full-width lead frames with paired work samples. Give each project an identifiable caption and a direct link.
- [x] **9. Case-study image sequence.** Show an identity or concept in context, then alternate system details and real applications to explain how it works.
- [x] **10. User-operated project film.** Give an explanatory video a still preview, visible playback controls, and a caption or transcript where needed.
- [x] **11. Ruled specifications.** Turn dense role or project requirements into paired labels and values. Align with columns and hairlines.
- [x] **12. Compact footer signature.** Finish with an owner, a short credit, and one relevant next link.

### Store and utility patterns

- [x] **13. Numbered release groups.** Group related projects or products by release, date, and meaningful status.
- [x] **14. Real status labels.** Put short text labels on work or products when availability or status affects the user's decision.
- [x] **15. Product detail layout.** Pair a large image with nearby options and an action. Group longer specifications and shipping information below.
- [x] **16. Grouped FAQ disclosures.** Use topic headings and square expandable rows with an obvious open state.
- [x] **17. Keyboard-friendly command menu.** Use a short action list with visible selection and standard keyboard navigation.
- [x] **18. Inline status readout.** Give a form or utility a text status beside the action, with accessible feedback for meaningful changes.
- [x] **19. Focused utility embed.** Frame a scheduler or comparable tool with a short introduction and a direct fallback link.

### Motion and direct manipulation

- [x] **20. Optional evidence-strip playback.** Add user-started, pausable horizontal travel to pattern 5 when the strip serves an editorial purpose. Keep a wrapped list available.
- [x] **21. Named swatches and live preview.** Group controls by the part they change. Show the selected value explicitly and update one preview immediately.
- [x] **22. User-controlled rotation.** Let people inspect an original object from different angles. Offer keyboard-accessible views and a static image alternative.

Use semantic controls with visible keyboard focus in each pattern. When motion is used, honor reduced motion and provide a still or static view for print. Keep playback paused by default and pause on focus or pointer entry. Swatches and view controls update one shared preview state and expose the current selection in text.

## Pages reviewed

| Pages | What informed the choices |
|---|---|
| [Home](https://brasshands.com/) · [Case Studies](https://brasshands.com/case-studies) · [Contact](https://brasshands.com/contact) | Shared navigation and evidence strip, full and paired portfolio frames, split contact brief, and square fields. |
| [Arcfront](https://brasshands.com/case-study/arcfront) · [Particle](https://brasshands.com/case-study/particle) · [Ultra](https://brasshands.com/case-study/ultra) | Media and video frames with identity studies and applications, such as apparel, guidelines, or interface screens. |
| [Longwall](https://brasshands.com/case-study/longwall) · [MTS](https://brasshands.com/case-study/mts) | Image sequences spanning physical applications, visual system details, presentation layouts, and merchandise. |
| [Brand Designer](https://brasshands.com/jobs/designer) · [Senior Web Designer](https://brasshands.com/jobs/senior-web-designer) · [Motion Designer](https://brasshands.com/jobs/motion-designer) | Structured role briefs and specifications with a clear application action and form. |
| [Cyclops](https://brasshands.com/cyclops) · [Booking](https://brasshands.com/bookwithkyle) · [Legacy Home](https://brasshands.com/old-home) | Named color controls and a drag-to-rotate cue, an embedded scheduler, and a personal identity masthead with location and status. |
| [Store](https://store.brasshands.com/) · [Product detail](https://store.brasshands.com/products/s-i-t-shirt) · [Store FAQ](https://store.brasshands.com/faq) | Numbered releases, stock indicators, side-by-side product details, and topic-grouped support content. |
| [Portal sign-in](https://portal.brasshands.com/login) | Compact menu with keyboard hints, email entry, and an inline status readout. Arrow Down moved focus to the next action. Review covered the public sign-in screen. |

Several studio routes served page structure before a Framer module failed in the browser. The checklist uses their published content and available static views. Playback and configurator motion on affected routes remain unverified.

## Motion observed and adapted

| Reference behavior | v2.0 application |
|---|---|
| The case-study control changes state and opens a ruled menu directly below its trigger. Enter opened the menu and Escape closed it with focus on the trigger. Its trigger computed to a 120ms background and color transition. | Keep keyboard and reduced-motion activation immediate. For pointer and touch, use a 120ms neutral color response and a trigger-anchored reveal over 160ms with opacity, up to 4px of movement, and `cubic-bezier(0.23, 1, 0.32, 1)`. Keep focus distinct from selected state. |
| Focusing a contact field changes its border to orange and places the caret without moving the layout. | Use an immediate, high-contrast field outline and caret with stable geometry. Use the guide's neutral focus token in both themes. |
| Client marks drift continuously across the header. The inspected track used a linear loop of about 34 seconds. | Present a static project list first. Pattern 20 adds user-started, pausable horizontal travel to that list. Use the wrapped list for reduced motion and keyboard navigation. |
| The public portal moved focus to the next action with Arrow Down. | Offer visible focus and immediate movement through a compact action menu. |
| The Cyclops page exposes named body, print, and accent swatches and a drag-to-rotate cue. | Patterns 21 and 22 adapt the exposed controls. Use explicit selection, keyboard equivalents, and a static preview for reduced motion. |

The 120ms trigger transition and ticker duration are observations. The menu animation timing in the guide is a v2.0 design choice. Form submission was outside the observation.
