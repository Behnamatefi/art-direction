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

## Visual elements to choose

- [ ] **1. Safety-orange accent.** Test Brass Hands' warmer orange as a variant using accessible dark and light tokens and the existing accent budget.
- [ ] **2. Display and metadata pairing.** Pair a large, tight sans-serif statement with compact mono labels using the guide's fonts and script rules.
- [ ] **3. Split brief.** Put project context beside a form or useful content, with an optional slim rail for details. Stack in reading order on small screens.
- [ ] **4. Report metadata.** Use ruled rows for actual project role, scope, status, or date. Keep labels in the project's own language.
- [ ] **5. Project evidence strip.** Display selected repository names or authorized project marks. Wrap the list on small screens, with optional, user-started movement on an editorial page.
- [ ] **6. Square action frame.** Use a solid action surface, thin outline, and optional corner ticks to make one primary action easy to recognize.

The visual choices above are pending selection. Use solid background surfaces throughout. Grain, scanlines, dot grids, and decorative texture overlays are out of scope. Use original artwork and the user's project material.

## Motion observed and adapted

| Reference behavior | v2.0 application |
|---|---|
| The case-study control changes state and opens a ruled menu directly below its trigger. Enter opened the menu and Escape closed it with focus on the trigger. Its trigger computed to a 120ms background and color transition. | Keep keyboard and reduced-motion activation immediate. For pointer and touch, use a 120ms neutral color response and a trigger-anchored reveal over 160ms with opacity, up to 4px of movement, and `cubic-bezier(0.23, 1, 0.32, 1)`. Keep focus distinct from selected state. |
| Focusing a contact field changes its border to orange and places the caret without moving the layout. | Use an immediate, high-contrast field outline and caret with stable geometry. Use the guide's neutral focus token in both themes. |
| Client marks drift continuously across the header. The inspected track used a linear loop of about 34 seconds. | Present a static project list first. If option 5 is selected and the context benefits, allow user-started, pausable horizontal travel. Use the wrapped list for reduced motion and keyboard navigation. |

The 120ms trigger transition and ticker duration are observations. The menu animation timing in the guide is a v2.0 design choice. Form submission was outside the observation.
