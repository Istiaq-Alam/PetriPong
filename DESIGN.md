# PetriPong design system

This file describes the interface that is actually in `index.html`. It is the
source of truth for any change to the page: if the code and this document
disagree, one of them is wrong.

It replaces the earlier brand-analysis document, which described a marketing
site we never built. The tokens are inherited from that analysis (dark canvas,
one green, one blue, Inter) and trimmed to what this experiment needs.

---

## 1. Principles

1. **One dark room.** A single dark theme. No light mode, no theme switch, no
   inverted variants.
2. **Two meanings, two colours.** Green is a hit. Blue is a miss. Nothing else
   in the interface may use those two hues for decoration.
3. **The data is the decoration.** Every pixel of colour means something: a
   neuron spiking, a synapse getting stronger, a return rate going up. There are
   no gradients, illustrations, badges or hero images.
4. **The reader drives.** Nothing is hidden behind a hover a keyboard cannot
   reach, and nothing moves the reading position on its own. The simulation can
   be paused, slowed, pinned and steered by hand.
5. **Quiet chrome.** Cards, hairline borders, one radius per kind of surface.
   The controls must never compete with the dish.
6. **Say it plainly.** Short sentences, no hype, no exclamation marks, no
   emoji anywhere.

---

## 2. Colour

| Token         | Value     | Used for                                              |
| ------------- | --------- | ----------------------------------------------------- |
| `--canvas`    | `#141415` | Page background, inset `kbd` caps                      |
| `--surface`   | `#2e3035` | Every card, the court floor, the button face           |
| `--surface-2` | `#35383e` | Hovered button, tooltip background                     |
| `--hairline`  | `#2d2f33` | 1px borders and the rules between card regions         |
| `--ink`       | `#f0f2f5` | Headings, body text, numbers, somas, paddle            |
| `--muted`     | `#9aa1b1` | Secondary copy, labels, captions, chart reference line |
| `--primary`   | `#00b24b` | **Calm beat** (a hit), primary action, learned axons   |
| `--secondary` | `#0075ff` | **Noise burst** (a miss), play action, selection, focus |
| `--on-primary`| `#ffffff` | Text on any filled green or blue control               |

Rules

- Green and blue are **semantic**. Never use `--primary` for a heading, an icon
  or a background *because it looks nice*. The only decorative licence either
  colour gets is the axon tint in the dish, which reads as "this synapse was
  grown by calm".
- No third accent and no red. There is no error state in this app; a miss is
  blue noise, not a failure.
- **Weight is ink alpha, not hue.** The synapse ledger and the weight ladder
  scale between 6% and 68% of `--ink`. A weak weight is a quiet cell, a strong
  weight is a bright one; never a warmer colour.
- Contrast: `--muted` on `--surface` is ≈5:1 and is the lightest text allowed on
  a card. Never place body copy on `--canvas` below `--ink`.
- Tinted surfaces (the closing note, hover states) are mixed with
  `color-mix()`, not hard-coded hexes.

---

## 3. Type

Inter, weights **600 and 800 only**, loaded from Google Fonts with
`system-ui` as the fallback. No italics, no letter-spacing tricks, no other
family.

| Role    | Size | Weight | Line height |
| ------- | ---- | ------ | ----------- |
| Display | 33px | 800    | 1.1         |
| Heading | 20px | 800    | 1.2         |
| Title   | 16px | 600    | 1.3         |
| Body    | 14px | 600    | 1.5         |
| Lead    | 16px | 600    | 1.55        |
| UI      | 13px | 600    | 1.5         |
| Caption | 12px | 600    | 1.3–1.5     |

- Emphasis inside a sentence is weight **800**, never colour.
- Numbers that change every frame (return rate, trials, best rally) are
  `font-variant-numeric: tabular-nums` so they do not jitter.
- Canvas labels drawn in the ledger and the ladder are `600 11px Inter` — the
  one place type is set inside a bitmap, so it is set once, at one size.
- At 640px and below the display size drops to 28px and the intro paragraph to
  15px; the rest of the scale holds.

---

## 4. Space and shape

Spacing scale: `2 4 8 12 16 20 24 32` (`--s-1` … `--s-8`). Use the scale, never
an arbitrary pixel value.

Radii: `--r-md:8` (kbd, clear pin), `--r-lg:10` (buttons), `--r-xl:12`
(tooltip, note), `--r-card:16` (every card), `--r-full:999` (dots, meter
tracks, ladder bar tops are 3px).

Card anatomy, top to bottom: `card-head` → content → hairline → footer region.
Padding inside a card is `12px 20px` horizontally / vertically as the region
needs. Cards never nest more than one level.

---

## 5. Layout and breakpoints

- Page: max-width **1180px**, centred, page padding 16px (12px on phones),
  safe-area insets respected on all four sides. Safe-area padding lives on
  `body`, so no child has to know about notches.
- Stage: two columns, `minmax(0,1fr) 320px`. Left column holds the court, the
  controls and the shortcut line, right column holds the dish and the chart.
  Both columns are independent grids with a 12px gap.
- Ledger: one full-width card **below the stage**, not inside either column.
  A 64-column matrix needs the whole 1180px; inside the 848px column every cell
  would be narrower than the 2px gap it needs to stay readable.
- ≤900px: the stage collapses to one column; side cards cap at 420px and centre.
- ≤700px: the ledger card is **not rendered**. Below 700px a 64-column matrix
  and a 12-bar ladder scale their own labels to about 3px, which is texture
  pretending to be data; the pin still works on the dish, where the cell, its
  twelve axons and its six inputs are legible at 364px. Tapping the pinned cell
  again clears it, so no control is lost with the card.
- ≤640px: controls stack — play button full width, speed buttons split the row
  evenly, primary action full width; the clear-pin button grows to a 40px tap
  height.
- Nothing may scroll horizontally at 320px. `minmax(0, …)` on every grid track
  is what keeps long canvas cells from forcing overflow.

---

## 6. Components

**Buttons.** Min height 40px (44px on touch, `--tap`), min width 44px, radius
10px, 1px hairline, `--surface` face, `--ink` label at 14px/600.

- `.primary` — green face, white label. One per view (New culture).
- `.play` — blue face, white label. The pause/play transport.
- `[data-s]` — a segmented group; the active button gets `.on` and a blue face.
- `.clear` — the outlined "Clear pin" button in the ledger head: 32px tall on
  desktop, 40px on touch, transparent face, `--muted` label, `--surface-2` on
  hover. It is text, not an icon, and it only exists while a cell is pinned.
- Focus: 2px `--secondary` outline with 2px offset, on every control.

**Card.** `--surface`, 1px `--hairline`, radius 16, `overflow: hidden` so
canvases clip to the corners.

**Card head.** Title at 16px/600 in `--ink` on the left; on the right either a
small `--muted` statistic or a `.head-right` group (statistic + clear button).
One line, baseline aligned, never wraps to two.

**Chips and meters.** Readouts are plain text rows, not boxes: a `--muted`
label and an `--ink` 800 value. Meters are an 8px `--r-full` track at 10% ink
with an ink fill — motor output is neutral, because green and blue already mean
feedback.

**Tooltip.** Appears on pointer hover over the dish (and follows the keyboard
cursor), `--surface-2`, 12px copy, `--muted` keys and `--ink` values,
`pointer-events: none`, fades in over 120ms. It is positioned inside the card,
never over the page gutters, and it clears on `pointerleave` and on `Escape`.

**Synapse ledger.** One full-width card, rendered from 701px up: head, a
1180×160 canvas, a one-line caption, and — only while a cell is pinned — a
hairline, the pinned-neuron line and the 1180×120 ladder canvas.

- 64 columns (one per neuron) × 12 rows, split into two groups of six by a
  band that carries the second group's label: `push down` above, `push up`
  below. Labels sit at the left edge of each group, index ticks every 8 columns
  along the bottom.
- Cell height 6px with a 2px gutter; cell width is `1180/64 - 1.2`.
- **Each column is normalised to its own strongest synapse**
  (`alpha = .06 + .62 × k^1.6`, `k = w / max(w)` in that column). Without that,
  one loud neuron flattens the other 63 into black and the matrix looks empty
  for the first few hundred trials. The caption says so in words.
- Hover paints a 9% ink wash on the column and rewrites the caption with the
  neuron's strongest axon; click pins that neuron. The pinned column keeps a
  1.4px ink box even while another column is hovered.

**Weight ladder.** Twelve bars for the pinned neuron: the first six push the
paddle down, the last six push it up, 44px wide with a 10px gap and a 40px
group gap.

- Bars are **absolute**, scaled to the 0.6 weight cap, not to the cell's own
  maximum: a short bar means a small weight, and two neurons can be compared by
  eye. A hairline at cap height labelled `0.6 cap` keeps short bars honest.
- Bar alpha ramps `.28 → .9` with weight; the tallest bar in the cell is the
  only one with a printed value.
- The line above the bars names the neuron, whether it is excitatory or
  inhibitory, and the tallest weight with its direction.

**Pinned neuron in the dish.** Clicking a soma (18px hit radius) pins it: a
double ring marks the soma, all twelve of its axons are drawn instead of only
the strongest, the six cells that feed it get a thin ring, and everything
unrelated fades to 18% opacity. Pinning is a reading aid, not a mode: the
simulation keeps running underneath.

**Note callout.** Left 2px `--secondary` border, `color-mix()` blue wash, radius
on the right corners only. Reserved for the one "straight answer" paragraph.

**Legend dots.** 9px `--r-full` circles in `--primary`, `--secondary` and
`--ink` with a muted label. They are the only key to the colour language, so
they sit directly under the intro paragraph.

---

## 7. Canvas rules

Five canvases are drawn by hand and are subject to stricter rules than the DOM:
`#g` court (`600×360`), `#d` dish (`320×310`), `#c` chart (`320×128`), `#h`
ledger (`1180×160`), `#lad` ladder (`1180×120`).

- **Colour comes from the tokens.** The drawing code reads
  `getPropertyValue('--primary')` etc. and never hard-codes a hex, so the tokens
  above stay the only palette. The `--calm / --noise / --spk / --card` aliases
  exist because the simulation reads colours through those names.
- **Fit to the box, not to a fixed bitmap.** Each canvas is resized to
  `clientWidth × devicePixelRatio` and the context is scaled, so the drawing
  code works in logical units and stays sharp at any width and on retina
  screens. Re-fit on `resize`, and repaint the ledger and the ladder inside the
  resize handler so a resize never leaves them blank for a frame.
- **Semantics carry over.** A soma is `--ink`; during a calm beat the whole dish
  turns `--primary`; during a noise burst it turns `--secondary`. Axons are
  `--primary` with alpha and width proportional to learned weight, so learning
  is visible without any label.
- **Spikes travel.** When a cell's firing counter goes up, one pulse runs along
  its strongest axon as a four-dot trail with a fade at both ends, 90ms apart,
  the whole trip about a fifth of a second. Pulses are read from the cell's own
  firing counter rather than sampled per frame, so they are not skipped at
  60× speed, and they are capped at 90 so a burst cannot turn the dish into
  confetti.
- Canvas elements carry `role="img"` and a sentence-long `aria-label` describing
  what the picture shows. Anything a sighted user can only learn by hovering is
  repeated in the text readouts.

---

## 8. Motion

- Interface transitions: 150ms ease on background and border, 120ms on tooltip
  opacity, 120ms linear on meter width. Nothing longer.
- The court is the only thing allowed to animate continuously; the dish and the
  chart are redrawn per frame but never tween. Pulses are the one exception:
  they are motion that carries a number (this cell fired, this strongly).
- **A new culture grows in.** On load and on New culture, cells appear one
  every 7ms with a 420ms smoothstep fade-and-grow, and the motor pool and dish
  rim follow 260ms later. The dish is empty for a quarter of a second and full
  after about 1.2s: it reads as a culture being seeded, and it gives the eye
  one thing to watch while the first trials run.
- Pinned cells do not tween in or out; the dimming is a per-frame alpha, so the
  dish never flickers through an intermediate layout.
- `prefers-reduced-motion: reduce` removes scroll smoothing, button transitions,
  tooltip fades, meter easing **and** the regrow stagger — the culture is simply
  there.
- No parallax, no scroll-triggered reveals, no entrance animations.

---

## 9. Sound

Off by default, behind the `Sound` checkbox and the `M` key. It never
autoplays, it never has its own volume slider, and it is never the only way to
read a state.

- **beat** — a 118Hz sine, 20ms attack, 420ms decay, peak gain 0.09. One per
  hit.
- **burst** — band-passed noise at 850Hz, Q 0.8, 10ms attack, 340ms decay, peak
  gain 0.07. One per miss.
- **tick** — a 1400Hz triangle, 50ms, peak gain 0.014, fired when spikes are
  spawned and throttled to one every 150ms. Quiet by design: the dish can fire
  dozens of cells in a frame and a per-spike sound would be a machine gun.
- Sound is triggered on trial boundaries, not per frame, and the audio context
  is only created after the reader turns it on.

---

## 10. Accessibility

- Target sizes: 24×24 minimum for anything pointer-operable (the checkbox is
  24px), 44×44 on touch, `--tap` handles this. The clear-pin button is 32px on
  desktop and 40px on touch.
- Zoom is never blocked: the viewport meta allows scaling and `text-size-adjust`
  is left alone.
- Every control is a real `<button>`, `<input>` or `<label>`; the speed group uses
  `aria-pressed` and `role="group"` with an `aria-labelledby` label.
- Keyboard: `Space` play/pause, `1` `2` `3` speed, `P` plasticity, `M` sound,
  `R` new culture, `Escape` clear the pin. Shortcuts are ignored while a form
  control has focus, and listed in the caption under the controls.
- The dish canvas is focusable (`tabindex="0"`). Arrow keys walk the culture,
  `Enter` or `Space` pins the cell under the cursor, `Escape` clears it — the
  whole inspect-and-pin path is reachable without a pointer. The ledger and the
  ladder are the same data in another shape, so they stay pointer-only; they
  are also absent below 700px, where the dish carries the pin alone and the
  cell's own `aria-label` explains that a second tap clears it.
- State is never colour-only: the state chip spells out *playing*, *paused*,
  *calm beat* or *noise burst*, the legend names each colour, and the pinned
  neuron is named in text above its ladder.
- No `aria-live` on the readouts — they change every frame and would flood a
  screen reader. Numbers are read on demand instead.
- Steering requires a pointer, so the paddle is described in the court's
  `aria-label`; nothing about the model depends on the reader taking the wheel.

---

## 11. Voice

Imperative or descriptive, present tense, 8–20 words per sentence. Say what the
culture does, not what the page does: "a hit opens 40 steps of synchronized
calm", not "click to see the cool AI". Numbers are given in the words a reader
can check against the screen (64 neurons, 10 channels, 6 motor cells per
direction, 12 outgoing weights).

Banned: emoji, exclamation marks, "revolutionary", "AI-powered", "simply",
"just", "obviously", and any claim that this models real neurons — it does not,
and the closing note says so.

---

## 12. Before you ship

- [ ] No colour outside the token table; green and blue mean hit and miss only,
      weight is ink alpha.
- [ ] Inter, weights 600/800, from the type scale.
- [ ] Every card uses `--r-card`, `--surface`, `--hairline`.
- [ ] No horizontal scroll at 320, 390, 768, 1440.
- [ ] Focus ring visible on every control; keyboard path complete, including
      pin and unpin on the dish.
- [ ] All five canvases re-fit on resize, stay sharp, and repaint immediately
      after a resize.
- [ ] The ledger still reads at 64 columns: column-normalised, caption says so.
- [ ] Sound off on load, and one sound per trial at most.
- [ ] No emoji, no light mode, no third accent.
- [ ] `// CORE` in `index.html` untouched — it is the experiment, not the UI.
