# Marvel Marathon: UI Information

This file is the definitive UI reference for the Marvel Marathon checklist (`index.html`). Update it whenever the interface, its behavior, or its requirements change.

## Product summary

A single page, backend free movie checklist for 51 films (13 X-Men films and 38 MCU films) listed in the exact order of the source table, leading into Avengers: Doomsday. Six films are mandatory. The marathon starts Saturday, Nov 28, 2026 at 4:00 PM. All state is stored locally in the browser.

## Not found page

`404.html` provides a standalone page for missing paths, using the same dark surfaces, rounded cards, typography and accent color as the checklist. It explains that the page does not exist and offers a Back home link. The link also supports the GitHub Pages project path. The hosting server must be configured to serve `404.html` for missing paths.

The app itself also has a built in not found view, so a bad link never falls back to a saved page. The rules below are applied on first load, on `hashchange`, on `popstate`, and on `pageshow`, so the view appears every time the address is read, not only once.

- Valid addresses are `/` or `/index.html` on any host, plus the GitHub Pages project root `/MCU-Checklist/` and `/MCU-Checklist/index.html`, and the local `index.html` file. Repeated slashes and dot segments are resolved first, so `/a/../index.html` counts as the index file, while `/index.html/` does not.
- Any other path shows the not found view. When such a path also carries a valid hash, the address bar is repaired to the real index path and that page opens, so a stray path can never trap the visitor.
- A missing hash (`/`) opens the last saved page and writes it back to the address bar. Any hash that is not `checklist`, `progress`, `data` or `legal` shows the not found view and is left untouched in the address bar, so the link stays shareable and reloading shows the same 404. Matching is case sensitive and percent decoding is applied once.
- The view shows an accent `404` pill, the heading Page not found, the explanation, the rejected address, and a Back home button. The nav has no active link, the title is `MM | Page not found`, scroll resets to the top, and the page is not stored as the saved page.
- A near miss such as `#progres`, `#Progress`, `#/data` or `#legal/` also shows the 404, with a short Did you mean link to the page that was almost requested. Typo matching never redirects on its own.
- The custom context menu offers Back to checklist and Retry this link inside the view.

## Page icon

The page icon is `favicon.svg`, the static MM mark from `mm-logo.svg` on a flat Marvel red rounded tile. The tile is `#ED1D24` with a white double M, flat with no gradient, shadow, glow, shine or animation, so it stays legible at tab size. It uses the same M path as `mm-logo.svg`, set on a square 64 viewBox so the wide brand tile fits the square tab icon. The filled checkmark badge is no longer the page icon. It remains the icon of the finished state, registered in the sprite as `i-checkmark-filled`.

## Design priorities

Highest priority, never broken:
- Rounded design. Every surface, control, container, menu, input, scrollbar thumb and bar has rounded corners. There are no square edges.
- No glass. Interface surfaces are solid and opaque, without translucency or blur. The logo's shine glow and the mandatory cards' bright white shimmer ring are contained frame effects, not glass UI surfaces.
- Nested cards. Groups of related information sit in one outer card and each separate piece of information sits in its own inner card that looks like a button.
- Matte surfaces. UI surfaces are flat and understated; glow stays local to the logo's frame shine and the mandatory cards' frame shimmer ring.

Second priority:
- Borders are avoided on standard cards. Mandatory cards carry a subtle white frame track for their bright white shimmer ring, and the only outlines are the keyboard focus outline and the temporary "show in checklist" target outline, both in the accent color.
- No hover effects on cards, rows, links or controls. The pointer cursor is the only feedback there. The one hover reveal is the brand: when the nav has at least `56rem` of available width and a real pointer is present, hovering the logo eases the "Marvel Marathon" wordmark out beside it. It is disabled when the nav is narrower and on touch screens.
- The brand wordmark uses the normal text color (`--text`). No saturated or decorative color is introduced by the reveal.
- Status colors are soft and muted: soft green for success and finished, soft red for errors and destructive actions.

Additional rules:
- CSS shadows are disabled globally with `box-shadow: none !important` and `text-shadow: none !important`; only the logo and mandatory card shimmer rings use an SVG blur glow on their frame shine.
- No gradients in the interface (apart from the finished row status text treatment and the logo's internal sheen).
- No em dashes in any text.
- No all caps text, no uppercase transforms, no letter spacing tricks.
- No numbered card or section labels. Films are not numbered on screen. Their order is the order of the list. The Legal document is the sole exception, with numbered sections and subsections used only to structure the terms.
- Interface icons are filled inline SVG symbols from a sprite at the top of the body. Universe marks are the supplied inline red Marvel SVG and the X-Men logo asset, shown larger than text-sized icons. No Unicode symbols, no emoji, no outlined icons. The Legal document is text only and contains no icons.
- The guide reuses clones of the real search field, filter controls, film rows, watch-status controls, mandatory shimmer frame, and progress card. p5.js animates those DOM components directly; it does not draw substitute illustrations or a canvas. The guide copy remains regular HTML text, and the p5 animation loop is disabled when `prefers-reduced-motion: reduce` is active.
- Everything is strictly 2D.

## Color tokens

| Token | Value | Use |
| --- | --- | --- |
| `--bg` | `#000000` | Page background (pure black only) |
| `--g1` | `#2a2a2a` | Outer information group, nav bar |
| `--g2` | `#1c1c1c` | Inner information card, darker than its parent |
| `--g3` | `#333333` | Idle button surface inside a card |
| `--sep` | `#343434` | Separator line |
| `--text` | `#ececec` | Main text |
| `--muted` | `#9b9b9b` | Secondary text |
| `--accent` | `#f29b9d` | The single accent, soft pastel Marvel red |
| `--accent-deep` | `#d47a7c` | Back wave layer |
| `--accent-ink` | `#4a1a1b` | Text on accent surfaces |
| `--accent-bg` | `#3a1a1b` | Watching pill background |
| `--ok` / `--ok-bg` | `#9fd0aa` / `#1f2e24` | Success and finished |
| `--bad` / `--bad-bg` | `#e3a8a8` / `#352424` | Errors and reset |

The app UI palette is gray, black, white and one accent. Green and red are reserved for meaningful status states. The MM brand mark is separate: a Marvel red (`#ED1D24`) tile with white letters and one contained SVG shine that runs around its border. The accent is a pastel variant of the Marvel red.

## Typography and sizing

- Typeface: Instrument Sans (weights 400, 500, 600) from Google Fonts with system fallbacks.
- Root size is `20.8px` (130 percent of 16px), scaling with a `clamp(16px, 4.7vw, 19px)` below 580px wide so narrow phones down to 320px still fit. Everything is sized in `rem`; no CSS zoom is used.
- Page title 1.9rem, group title 1.05rem, body 0.88 to 1rem, small text 0.7 to 0.8rem.
- Weights stay at 500 and 600. Nothing is bold for drama.
- Controls are at least 2.4rem tall. Inputs and buttons are 3rem tall. Status buttons are 2.9rem circles.

## Layout

- The app is a full height column: floating nav bar on top, a scroll container (`#scroller`) below it. The nav never overlaps content because content scrolls inside its own container.
- Content width is capped at 56rem and centered.
- The nav is a fully rounded pill, `.8rem` from the window edges, with the brand on the left and four page links on the right. The brand is `mm-logo.svg` alone, a Marvel-red rounded tile with a white double-M mark, shown at 2rem tall. It stays about `2.5rem` wide, so the logo alone leaves the pill uncluttered. One red-and-white shine runs quickly around the rounded frame in a ShineBorder-style loop: a soft red aura carries a bright white core, and the track hugs the tile border so the whole shine stays visible. Inside the tile one slow, matte white shimmer band passes across the red, clipped to the rounded tile and held back to a low opacity so it reads as a soft sheen rather than glass. Nothing orbits the mark and no highlight sweeps across the letters. The `#still` asset variant and reduced-motion setting show the static mark.
- The wordmark is hidden at rest on every width. When the nav has at least `56rem` of available width and a real pointer is present, hovering or focusing the logo eases "Marvel Marathon" out beside it in about `0.26s`, with a short offset that settles as it lands. It stays out for as long as the pointer or focus remains and only retracts on hover out or focus out, so it never times out on its own. At narrower nav widths, the wordmark stays hidden even on hover. Because there are four page links, the collapse points follow the nav's own width: below `33rem` inactive nav links shrink to icon-only circles, and below `24rem` the active link is icon only too, so the logo and links always fit. Separately, at 580px and below film rows drop the leading tile and text status label. All nav links retain accessible names.

## Pages

Navigation uses hash routes, each with its own content only. The last page and its scroll position are saved.

- `#checklist`: heading, a Guide group, and the Films group.
- `#progress`: Overview, Completion, Mandatory films, Achievements.
- `#data`: Saved on this device, Manage.
- `#legal`: Terms of Use and Legal Notice, eight numbered sections.

### Checklist page

Guide group: a collapsible Quick guide bar, closed by default to save space. Opening it reveals six tutorial cards, navigated with previous/next buttons or labeled dots. Each card pairs concise instructions with exact DOM clones of the real search field and film rows, filter controls, status-bearing film row, mandatory row and shimmer ring, progress card, or context menu. The context-menu sample is populated by the same menu renderer as the live right-click menu. p5.js animates these app components rather than drawing visual approximations. The card changes from side-by-side to stacked based on its available container width, with tighter spacing on narrow devices. The animation respects reduced-motion preferences; the explanatory copy is HTML text.

Films group: a search input, two segmented filters (All, Mandatory, Optional and Both plus icon-only Marvel and X-Men filters), a Hide finished toggle, a full width separator, then the film list. The count line shows "Showing X of 51". An empty message appears if nothing matches. X-Men logo attribution is linked to Wikimedia Commons below the list.

Each film row is an inner card (`--g2`) with:
- A leading rounded tile showing the film's real poster cover: a square-cropped image from `posters/NN.jpg` (200px wide JPEG, one file per film in list order). The star icon for mandatory films and film icon for optional ones remain underneath as a fallback if the poster cannot load.
- Title, then the year, the Marvel wordmark or X-Men logo, and a Mandatory or Optional pill. A finish date appears after the pills once finished.
- A text status label (hidden on small screens).
- The status button.

### Mandatory film appearance

The six mandatory films are Avengers: Endgame, Doctor Strange in the Multiverse of Madness, Deadpool & Wolverine, Captain America: Brave New World, Thunderbolts*, and The Fantastic Four: First Steps.

They stand out through an accent-colored frame around the poster tile (the accent tile background shows as a border since the poster is inset), the accent Mandatory pill, and a continuous ShineBorder-style bright white (`#FFFFFF`) SVG shimmer ring around the rounded border of each mandatory card (both on checklist film rows and on the mandatory film cards on the Progress page). Just like the brand logo's frame shine, a subtle white track hugs the card border while a layered bright white glow and hot white core chase smoothly around the perimeter. When `prefers-reduced-motion: reduce` is active, the moving shine is hidden and only the quiet white frame edge remains.

### Status button

A 2.9rem circle that cycles on each press: not started, watching, finished, then back to not started. Every button is independent.
- Not started: blank circle on `--g3`.
- Watching: dark red circle with two flat wave layers (`#f29b9d` front and `#d47a7c` back) moving horizontally in opposite directions at 2.6s and 4.2s. The waves are clipped to the circle.
- Finished: accent circle with a white checkmark. The check draws in from left to right, hops up once, settles back down, and stays still.

Finishing sets a timestamp. Moving back to another state removes it.

### Progress page

- Overview: four stat cards (Finished, Watching, Not started, Complete).
- Completion: four cards, each with a label, a count, and a rounded bar. Bars never snap. A requestAnimationFrame loop eases each bar toward its target with an exponential approach, so speed is proportional to the remaining distance. Larger changes move faster and smaller changes move slower.
- Mandatory films: six cards with the title, year, universe and a status pill.
- Achievements: two cards (Mandatory films and Entire list). The tile turns to the accent when earned. An earned card gets a slow breathing accent glow, a white highlight that sweeps across it in about 3.8 seconds, and a gently rocking trophy icon. The moment a card is earned it plays one bounce and the tile pops into place; selecting an earned card replays that bounce and its message. Unearned cards stay inert.

### Data page

- Saved on this device: films finished, last saved time, storage used.
- Manage: Export (downloads a JSON backup), Import (reads a JSON backup, validates the shape, shows a soft red message when invalid), Reset (opens a custom confirmation card).

### Legal page

A formal legal document titled Terms of Use and Legal Notice, presented as a single rounded outer card (`--g1`) with continuous text, not as outer groups and inner cards. Nothing here changes progress or is stored; the only control is one outbound credit link. The page contains no icons, illustrations, emojis, or decorative elements. Numbered sections and subsections are used only for this document structure and do not affect film or card numbering elsewhere.

- Document head: title, last updated date, and a preamble stating that use of the website constitutes agreement to the terms.
- 1. Project Ownership and Creator: Elijah Shepherd is identified as the sole creator and developer, the original work is described, and no ownership is transferred by use.
- 2. Fan-Made Project and Non-Affiliation: the website is stated to be unofficial and fan-made, independently created for personal movie-watching tracking in preparation for Avengers: Doomsday, and not affiliated with, endorsed by, sponsored by, or associated with Marvel, Fox, Disney, or their subsidiaries and affiliates.
- 3. Permitted Use: access for tracking movie-watching progress, personal and non-commercial use only, with a limited, non-exclusive, non-transferable, revocable permission that grants no license to the source code or intellectual property.
- 4. Prohibited Activities: unauthorized code injection or modification, copying or redistributing source code, claiming ownership or authorship, presenting original components as one's own work, unauthorized modification, reverse engineering, or redistribution, and unauthorized commercial use, with an express statement that permission to use grants no ownership, licensing, or redistribution rights.
- 5. Copyright and Intellectual Property: copyright notice for Elijah Shepherd covering original source code, design, layout, and implementation, with Marvel-related names, characters, films, logos, and trademarks remaining the property of their respective holders and shown only for identification and fan-tracking purposes. The Marvel trademark and X-Men logo credits are retained, including the Wikimedia Commons public domain file link.
- 6. Disclaimer of Liability and Limitation of Liability: the website is provided as is, with no guarantee of uninterrupted availability, accuracy, or suitability, and the creator is not responsible for damages arising from use or inability to use.
- 7. Changes to These Terms: the creator may update, modify, or replace the terms at any time, changes take effect on publication, and continued use constitutes acceptance.
- 8. General Provisions: acceptable use, user data and local storage, third-party services and network requests, no waiver, severability, interpretation, reservation of rights, and entire terms. Local storage, Export and Reset control, and the named external hosts for the typeface, p5.js, Tailwind, and the X-Men logo are retained from the previous notice, with progress never part of those requests.

Typography follows the standard scale: document title 1.35rem, section headings 1.05rem, subsection headings 0.92rem, body 0.88rem with 1.65 line height, all in Instrument Sans at weights 400 and 600, with no borders, shadows, gradients, or hover effects. The in-document link inherits the text color with a muted underline, and the page title follows the same `MM | Legal` pattern as the other secondary pages.

## Celebrations

These run automatically when the condition becomes true by changing a status.
- All six mandatory films finished: a white screen flash, an expanding shockwave ring, a confetti cannon burst from both sides, a short confetti rain, and a centered card with a short congratulatory message and a Continue button. A second ring and a fountain of confetti from the bottom center follow about a second later.
- All 51 films finished: first a large Dr. Doom face built from green 0s and 1s rises from the bottom of the screen in 1.5 seconds. The digits are drawn from a procedurally built mask: a domed hood, a rounded face plate, angled eye slits, a nose slot, a vented mouth with grill bars, brow rivets and a chin vent. Brightness is a green ladder from deep green at the edges to pale mint in the middle, and a handful of digits flicker brighter while the face holds. After about 750 ms the face detonates: every digit flies outward as a particle, a green core burst and three expanding rings of white and red confetti follow, two shockwave rings expand and the screen flashes white. Only then does the confetti phase begin: a fountain from the bottom center, repeated side cannons, continuous rain, circle bursts and two large center bursts for about 14 seconds. A larger centered card fades in with a congratulatory message and four nested stat cards that fade in one after another. A More confetti button adds more bursts, a ring and another flash.
- If the final click completes both conditions at once, only the larger celebration plays. The finale is queued so that a smaller celebration starting moments earlier cannot cancel it.
- Each selected replay runs the whole sequence again from the start, including the Dr. Doom face for the larger celebration.
- Confetti colors are white and many shades of red, from near-white through pale pinks to deep crimson. The Dr. Doom face and its firework are the only green in the celebrations.
- Under `prefers-reduced-motion: reduce` the larger celebration skips the Doom face, the shockwaves and the flash, and goes straight to the confetti with the card visible.
- The celebration cards are solid, rounded, have no backdrop, and can be closed with the close button, the footer button, or Escape.

## Animation inventory

Animation is kept to the minimum required by the product. The animations are:
- The mandatory card bright white shimmer ring around the rounded card frame (checklist mandatory rows in 2.8s and progress mandatory cards in 2.4s), hidden when `prefers-reduced-motion: reduce` is active.
- The watching wave.
- The finished check drawing in and settling when a film becomes finished.
- Progress bar easing.
- Confetti.
- A short fade and rise when a celebration or confirmation card appears.
- Staggered fade of the four stat cards in the large celebration.
- The earned achievement card's breathing accent glow, white sweep and rocking trophy icon, plus the one-shot bounce and tile pop when a card is earned or replayed.
- The Dr. Doom binary face rising, holding with flickering digits, and exploding into a firework before the confetti.
- Expanding shockwave rings and the white screen flash in the celebrations.
- The brand logo's fast ShineBorder-style red-and-white frame highlight, a lap in about 2.2 seconds, with no orbiting elements.
- The brand logo's slow matte white shimmer inside the tile, a pass in about 5.4 seconds.
- The brand reveal: on pointer hover or keyboard focus "Marvel Marathon" eases out beside the logo in about 0.26 seconds and retracts in about 0.2 seconds when the pointer or focus leaves.
- The brand reveal is not a particle effect. The `prefers-reduced-motion` setting disables its transition, so the word appears without motion.
- The guide's p5.js loop animates clones of the actual search input, filter selection, status cycle, mandatory shimmer row, and progress bar. It does not draw substitute UI. The loop stops under `prefers-reduced-motion: reduce`; guide text and component examples remain visible.

The logo's frame shine and inner shimmer are the only continuous decorative motion outside the guide. The wordmark reveal is the only hover animation in the app.

## Controls

All controls are custom styled. The only native element used is a hidden file input that opens the system file chooser for Import.
- Search input: 3rem tall, `--g2` surface, filled search icon, accent focus outline.
- Segmented control: a rounded `--g2` track with rounded options. The active option uses the accent.
- Toggle: a pill track with a round knob. On uses the accent track.
- Buttons: 3rem tall, 1rem radius. Primary uses the accent, danger uses soft red, default uses `--g3`.

## Custom context menu

The browser menu is always disabled. A custom menu opens at the cursor, is clamped inside the window, and closes on outside press, scroll, resize, blur, or Escape. It is solid `#363636`, rounded, and each item is a rounded `#202020` button with a filled icon.

Items depend on the target:
- Film row: the two states other than the current one.
- Mandatory card on the progress page: Show in checklist plus the two other states.
- Search input: Clear search when it has text, otherwise Leave.
- Filter option: Apply this filter.
- Hide finished toggle: Show or Hide finished films.
- Nav link or brand: Open that page.
- Achievement card: See the message again when earned, otherwise Leave.
- Export, Import, Reset cards: the matching action.
- Celebration cards: Close. Confirmation card: Cancel.
- Anything else: exactly one option, Leave.

Leave calls `window.close()`. Browsers only allow this for tabs opened by script, so when the tab stays open a soft red message explains that it could not be closed from the page.

## Interaction restrictions

- Text selection is disabled with `user-select: none`, `selectstart`, `selectionchange`, `copy`, `cut`, and `dragstart` handling. The search input is the only exception, because typing needs it.
- F12, Ctrl or Cmd with Shift and I, J, C, K or M, Cmd with Option and I, J, C or U, and Ctrl or Cmd with U are intercepted. Ctrl or Cmd with A is blocked outside the input.
- Right click is always intercepted for the custom menu.

These are deterrents only. They are not a security boundary. A determined user can still open developer tools, inspect the page, run code, or edit local storage through the browser. This app holds no sensitive data. Any application that does must enforce validation, authorization and sanitization on a server.

## Local storage

Key: `marvel-marathon-data-v2`. It holds:
- `states`: an array of 51 values (0, 1, 2) in list order.
- `times`: finish timestamps by film index.
- `savedAt`: time of the last save.
- `prefs`: current page, type filter, universe filter, search text, hide finished flag, and a scroll position for each page.

Data is validated on load and on import. The old key `marvel-marathon-v1` is migrated once if present. Saving happens on every state, filter, route, and (debounced) scroll change.

## Accessibility

- Status buttons carry an aria-label with the film and its current state.
- The toggle uses `role="switch"` and `aria-checked`.
- Achievement cards are focusable and respond to Enter and Space.
- A visible 2px accent focus outline appears for keyboard focus.
- The active nav link has `aria-current="page"`.
