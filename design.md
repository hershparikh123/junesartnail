# June's Art Nail — Design System

The visual and interaction language of the June's Art Nail studio site. This is
the source of truth for the brand: extend the site by composing these tokens and
patterns rather than inventing new ones.

**Personality:** calm, warm, unhurried, and dressed for Christmas. One
continuous winter sky, one pale low sun, snow falling behind everything, strings
of lights, and a holly-and-pine palette. Almost all separation is done with hairlines and space rather than
boxes or background slabs. Nothing shouts; nothing moves fast.

---

## 1. The organising idea: one winter day, one scroll

The whole page shares a **single fixed canvas** (one sky) instead of a run of
separately decorated sections. A single scroll-progress value (0 → 1) drives
the **sky's** two gradient stops (`--sky-a`, `--sky-b`) and the **sun's**
position and colour along an arc. The top of the page is a bright snowy
morning; by the bottom it is a soft lilac dusk, and the footer is the snowy
night.

Arc: `x = 8 + p*84` (%), `y = 82 − sin(π·p)*66` (vh).

---

## 2. Brand foundations

| | |
|---|---|
| **Name** | June's Art Nail |
| **Location** | 441 Passaic Ave, Lodi, NJ 07644 |
| **Phone** | (973) 778-4494 · `tel:+19737784494` |
| **Services** | Manicures · Pedicures · Waxing |
| **Hours** | Mon–Fri 9:30 AM–7:00 PM · Sat 9:30 AM–6:00 PM · Sun closed |
| **Parking** | Own lot, plus street parking |
| **Descriptor** | "Full Service" |
| **Signature offer** | Free 10-minute massage with every Wednesday pedicure *(an add-on to pedicures — massage is not sold as a standalone service)* |
| **Voice** | Plain and warm — how the salon actually talks. Say the thing directly ("Prices depend on length, shape, and design"), not literarily ("the polish sets, the shoulders drop"). No marketing voice, no metaphor for its own sake. |

Section headings are plain statements — *What we do*, *Some of our recent work*,
*Come see us*. Because the headings now say what the section is, the repeated
uppercase eyebrow above each one was removed; only the hero keeps one.

---

## 3. Color

### The canvas

A winter sky that cools to dusk as you scroll. Every stop stays high-luminance
(see §7). Keyframes live in the `DAY` array in the script:

| p | Sky top | Sky bottom | Moment |
|---|---|---|---|
| 0.00 | `rgb(244,246,247)` | `rgb(236,241,244)` | snowy morning |
| 0.40 | `rgb(240,244,247)` | `rgb(230,237,243)` | midday frost |
| 0.75 | `rgb(238,238,244)` | `rgb(229,228,239)` | afternoon |
| 1.00 | `rgb(236,232,240)` | `rgb(226,220,234)` | lilac dusk |

The footer is `--night #0B1622`: a deep winter navy.

### The holiday palette

| Token | Hex | Text-safe partner | |
|---|---|---|---|
| `--holly` | `#C0322A` | `--holly-ink #A12720` | the signature (accent) |
| `--pine` | `#2E6B4A` | `--pine-ink #1F5139` | evergreen |
| `--gold` | `#C9962B` | `--gold-ink #7A5712` | tinsel, ribbon |
| `--berry` | `#8E1F2F` | `--berry-ink #7C1B29` | deep red |
| `--frost` | `#A9C2D3` | — | snow on the light sky |
| `--tinsel` | `#F3D58F` | — | type on the night footer |

**Small text uses the `-ink` value; graphics use the plain one.**

### Neutrals & roles

| Token | Hex | Role |
|---|---|---|
| `--ink` | `#16231D` | primary text (pine-black) |
| `--ink-soft` | `#2F3D36` | secondary text |
| `--muted` | `#45524B` | tertiary text, deliberately dark (see §7) |
| `--line` | `rgba(16,34,28,.13)` | hairlines, the main separator |
| `--accent` | = `--holly` | large type, graphic marks |
| `--accent-deep` | = `--holly-ink` | interactive: fills, links, focus |

Shadows are tinted toward pine (`rgba(16,34,28,…)`).

**Categorical coding** (services and menu cards):
Manicures → holly · Pedicures → gold · Gel & sets → berry · Waxing → pine.

### Usage rules

- The canvas is the sky; sections are **transparent** by default. Separation is a
  `1px var(--line)` rule, occasionally a translucent warm surface, never a
  coloured slab.
- `--accent-deep` signals interactivity: button fills, the phone link, focus
  rings, the progress bar.
- White text needs `--accent-deep` (8.19:1), never `--accent`.

---

## 4. Typography

| Token | Stack | Use |
|---|---|---|
| `--serif` | **Young Serif**, Georgia, serif | display headings, service names, the address, the ticker |
| `--sans` | **Instrument Sans**, Arial, sans-serif | body, UI, labels |
| `--logo` | **Fraunces** italic | the wordmark only, matching the business card |
| `--hand` | **Homemade Apple** | handwritten notes, captions, the signature |

Young Serif replaced Fraunces as the display face. A hairline Fraunces set light,
tracked tight, with an italic accent word, is the default look of AI-generated
pages; Young Serif is a sturdy one-weight serif with the feel of an old shop sign
or a vintage holiday card. Because it has **one weight and no italic**, emphasis
is carried by colour (and the painted stroke), never by a synthesized slant or
bold. It is heavy and wide, so display sizes sit smaller and track looser than a
hairline serif would (`-.012em` to `-.018em`, never tighter).

| Role | Spec |
|---|---|
| Hero `h1` | `clamp(2.5rem, 6.2vw, 5.1rem)`, line-height 1.08, `-.018em` |
| Promo `h2` | `clamp(2.2rem, 4.4vw, 3.7rem)` |
| Section `h2.title` | `clamp(2rem, 4.2vw, 3.3rem)`, line-height 1.1, `-.012em` |
| Body | `16.75px`, `line-height:1.78` |
| Label / meta | `9.5–11px`, `.22–.34em` tracking, uppercase, 700 |

**Numerals:** body prose uses `oldstyle-nums proportional-nums`, which sit on the
baseline like book type. Anything columnar — `.hours`, `.facts`, `.voucher dd`,
`.legal` — reverts to `lining-nums tabular-nums` so figures align.

| Role | Spec |
|---|---|
| Hero `h1` | `clamp(3rem, 8vw, 6rem)`, serif 330, `letter-spacing:-.025em` |
| Promo `h2` | `clamp(2.6rem, 5.6vw, 4.6rem)`, serif 340 |
| Section `h2.title` | `clamp(2rem, 4.6vw, 3.5rem)`, serif 380 |
| Body | `16.5px`, `line-height:1.72` |
| Label / meta | `9.5–11px`, `.22–.34em` tracking, uppercase, 700 |

`text-wrap: balance` on headings, `pretty` on long prose.

---

## 5. Spacing & layout

- **Container** `.wrap` — `max-width:1180px`, `padding:0 6vw`.
- **Section rhythm** — `clamp(5rem, 10vw, 8.5rem)` vertical.
- **Radii** — cards/pieces `4px`, buttons `2px`. The sun is the only round form.
- **Grids** — menu 4→2 (≤980)→1 (≤540); gallery/studio/visit
  2→1 (≤720–820); services 4-col→stacked (≤820).

---

## 6. Components

| Component | Notes |
|---|---|
| **Sky** `.sky` | Fixed, `z-index:-2`, full-viewport gradient of `--sky-a`/`--sky-b`. |
| **Sun** `.sun` | Fixed, `z-index:-1`, `clamp(76px,9vw,140px)`. A pale low autumn sun: a plain disc plus one faint amber halo. No rays, no corona, no pulse. |
| **Button** `.btn` | Uppercase 12px, `2px` radius. Primary (`.gold`) is solid `--accent-deep` with white text, wiping to ink on hover. Secondary (`.line`/`.bone`/`.ghostbone`) is an ink outline that fills on hover. |
| **Nav** | Fixed, ink-on-sky throughout (no light/dark inversion). Frosts to `rgba(255,255,255,.62)` + blur once scrolled. 2px accent progress bar. |
| **Service row** `.svc` | Editorial list; hover washes `--accent-wash`, indents, grows a colored left bar (`--a`). |
| **Menu card** `.mcard` | Hairline compartment with a 4px colored top bar (`--mc`). |
| **Gallery piece** `.piece` | White hairline mat, slight tilt that rights on hover, image scales `1.04`. |
| **Voucher** `.voucher` | Translucent white panel with a blur — the Wednesday offer's anchor. |
| **Hours** | A `.glass` panel. **`.glass` supplies no padding of its own** — the list must provide it (`.3rem clamp(1.15rem,2.2vw,1.6rem)`) or rows sit flush against the panel edge. |
| **Footer** | `--night`. The first cold night; the story's full stop. |
| **Botanicals** `.botanical` | Self-drawing holly wreath, holly sprig and gold-foil doodles (§6b). |
| **Snow** `.snow` | A slow background snowfall (§6b). |

### 6b. Botanicals and snow

**Botanicals** `.botanical`: a holly wreath in the intro gutter, a holly sprig
in the visit gutter, and a gold-foil star and snowflake on the Wednesday card.
Stems and rings use the painted-stroke idiom: **every path carries
`pathLength="100"`**, so one `stroke-dasharray:100` draws them all, and
`.d2–.d5` stagger the parts. Holly leaves (`#holly`) and berries (`.lf.berry`)
are filled shapes that unfold after the stem.

**Snow** `.snow`: a fixed layer at `z-index:-1`. JS builds 30 flakes (16 on
phones): soft dots, with every fifth a turning six-armed crystal (`#flake`).
Frost-blue on the light sky, white in the hero. Transform-only animation;
with reduced motion the layer is never built and is `display:none`.

Two rules keep them from becoming clutter:

1. **They live in gutters, never over copy.** Below ~1240px there is no gutter,
   so `.b-intro` and `.b-visit` are `display:none`.
2. **They are armed by `.motion-ok`, not `.anim-ready`** (see §8). Unarmed,
   they render fully drawn, which is the correct fallback.

---

## 7. The legibility contract

The page is **dark ink on a permanently light sky**. That is a structural
decision, not a stylistic one: it means text contrast cannot break as the sun
moves, which was the failure mode of the earlier dark treatment.

Three rules keep it true:

1. **Every sky stop stays high-luminance.** The sky never darkens toward the
   text; it only shifts hue.
2. **The sun stays pale.** A saturated peach disc drops muted body text over it
   to ~3.2:1. Pale tints of the brand peach hold it at **6.21:1** at the worst
   point of the day. If the sun is ever re-saturated, this breaks.
3. **`--muted` is deliberately dark** (`#414A55`, not a light gray) so that even
   tertiary copy survives passing over the sun.

Measured worst cases across the whole scroll (all AA-passing):

| Pair | Worst |
|---|---|
| `--muted` on deepest sky | 6.1:1 |
| `--holly-ink` (accent text) on deepest sky | 5.5:1 |
| `--gold-ink` on deepest sky | 4.9:1 |
| `--holly` (large display type only) on deepest sky | 4.2:1 |
| white on `--accent-deep` fill | 7.4:1 |
| cream type on the holly ticker band | 5.3:1 |

Decorative layers are `aria-hidden`, `pointer-events:none`, and painted at
negative z-index beneath all content. Snowflakes stay small and at most 0.6
opacity so text they drift behind stays legible.

**Re-measure after any color change.** Both regressions found so far (a 4.17:1
note, a 2.44:1 paragraph over the sun) were caught by measuring, not by eye.

---

## 8. Motion

| Token | Curve | Use |
|---|---|---|
| `--ease-lux` | `cubic-bezier(.16,1,.3,1)` | the house curve (expo-out) |
| `--ease` | `cubic-bezier(.22,.7,.25,1)` | legacy / gentle |
| `--ease-inout` | `cubic-bezier(.62,.03,.21,1)` | symmetric moves |

Durations follow the 100/300/500 rule: **~90–120ms** for press feedback (under
the ~80ms perception threshold it reads as instant/mechanical), 300–500ms for
state changes, 500–1100ms for entrances. **Exits run ~75% of enter.** No bounce,
no elastic — nothing overshoots.

- **The day** — sky and sun update from one rAF-coalesced scroll handler: a
  single `scrollY` read per frame, then batched writes.
- **Section titles** — a **mask wipe**, not another fade-up: the words rise from
  behind their own baseline inside an `overflow:hidden` wrapper. Fade-and-rise on
  every section is the saturated default and reads as generic; this is the one
  signature reveal. The wrapper carries `padding-bottom:.16em` with matching
  negative margin so the clip never cuts descenders, and it uses **no gradient
  mask** — a static one would permanently fade the top of every heading.
- **Interaction layer** — every control has hover *and* press. The button wipe
  runs 520ms in / 260ms out with a separate 90ms press; cards lift on
  `--lift-1→2→3`; the nav rule wipes in from the left and out to the right.
- **Service rows** indent via `transform` on the children, **never animated
  padding** — padding drives layout and reflows the list on every hover. The
  title leads the rest by 0.3rem; that differential is what reads as considered.
- **Painted stroke / botanicals** — self-drawing SVG, the brand's hand mark.

### The motion gate (`.motion-ok`)

Anything animated by a **pure CSS transition** hides its start state behind
`.motion-ok`, and JS sets that class *only while `document.visibilityState` is
`"visible"`*.

CSS transitions do not advance in a hidden, backgrounded, or prerendered tab.
Gating on "script loaded" alone strands those elements in their start state
permanently — botanicals invisible, section headings displaced 105% and clipped
out of view. Both were caught by measuring the frozen state, not by eye.

Unarmed, everything renders in its final state. **Any new CSS-transition reveal
must sit behind `.motion-ok`.**

### The settle watchdog (anime.js content)

anime.js entrances animate `opacity:[0,1]`, so a stalled animation leaves content
at 0. The `settle` pass at 2.5s restores every registered end state.

**A running WAAPI animation outranks inline styles.** anime.js v4 is built on the
Web Animations API, so `utils.set()` — which writes inline styles — *cannot*
rescue an animation that started and then froze. Measured: inline style read
`opacity: 1` while the computed value stayed `0`. The watchdog was silently
ineffective for the whole page body.

`settle` therefore calls `finishAnims()` **before** `utils.set()`, explicitly
finishing stalled animations. Animations with `iterations === Infinity` (ticker,
gloss sweep) are skipped — `.finish()` throws on them and they are ambient, not
content-revealing.

**Two invariants for anyone adding an entrance:**

1. Every element the CSS hides must appear in the animation targets *and* in the
   watchdog's end state. The hero eyebrow was hidden by `.fade-up` but missing
   from the timeline, so it rendered at opacity 0 on every load.
2. Any new `settle.push` must `finishAnims(toEls(targets))` before setting styles.

`prefers-reduced-motion` is honored throughout: `anim-ready` and `motion-ok` are
both withheld, and CSS forces `.reveal`, `.fade-up` and `.w` visible.

---

## 9. Extending the system

1. New section → `<section>` + `.wrap`, transparent background, separated by a
   `--line` rule. Don't add a background slab.
2. New color only if it maps to a real category — add it as a `:root` token
   **with an `-ink` partner** if it will ever carry small text.
3. Any new decorative layer goes behind content and must not darken the sky.
4. Re-run the contrast table in §7 before shipping a color change.
5. The restraint is the brand: one sky, one sun, one season, hairlines, and space.


---

## 10. The holiday layer (Christmas)

The season runs the page as a string of winter scenes. The CSS sits in one block
at the end of the stylesheet (`HOLIDAY — the Christmas layer`), so the season
can be lifted out afterwards. The fall harvest layer it replaced is in git
history (commit `93514c6`).

| Piece | What it is |
|---|---|
| **Hero night** `.hero-sky` | Navy `#060E18` → `#1D3A55` with a faint warm glow at the horizon, breathing stars and a pale winter `.moon`. Type turns cream (`--cream #F6F1E6`), the accent becomes `--glow #F2C66D`, and the nav gets `.on-dark` while it is over the hero. |
| **Hero snow** `.hero-snow` | A second, denser snowfall inside the hero (48, or 26 on phones), white with a soft glow. |
| **Lights** `.lights[data-lights]` | Strings of bulbs that trim the hero top and the footer. JS draws a swagged wire to the strip's real width with three bulbs per swag; each bulb glows and twinkles on its own clock (still lit, not twinkling, with reduced motion). |
| **Handwritten note** `.hand-note` | "'tis the season" in `--hand` (Homemade Apple), `aria-hidden`, pinned to the headline. |
| **Snowbank** `.snowbank` | Two snowy hills, a lit Christmas tree with a star and twinkling bulbs, presents under it, and a snowman family. |
| **Snowman** `#snowman` | One symbol; `--scarf` and `--band` recolour the scarf and hatband. Appears in the hero and on the footer step. |
| **Presents** `#gift` | One symbol; `--gb` is the paper, `--gr` the ribbon. Under the tree, beside the services heading and in the footer. |
| **Holly band** `.ticker` | Solid `--holly` with cream type (5.2:1) and a candy-cane stripe along its top edge. |
| **Holiday card** `.promo-in` | The Wednesday special on a pine-green card (`--card #173A2A`) in a gold foil frame with an inner gold hairline, a red bow on the top edge, and self-drawing foil doodles (`.botanical.foil`). |
| **Gift tag** `.voucher` | Cream paper with a thin red inner rule and candy-cane tape. It uses the `rotate` property rather than `transform`, so anime.js entrances compose with it. |
| **Plaid** `.services` | A red-and-green two-axis plaid at ~6% over warm paper. |
| **Menu cards** `.mcard` | Cards at slight alternating angles, taped up with a candy stripe in each category colour. |
| **Gallery** `.piece` | Tartan tape on top, caption in the handwritten face. |
| **Cocoa** `.cocoa` | A red mug with marshmallows beside "Plan your visit"; steam rises (static with reduced motion). |
| **Holiday-card hours** `.hours` | Cream card with a double green-and-red inner border, today's row circled in red pencil, and a holly sprig on the corner. |
| **Candy cane** `.progress` | The scroll progress bar is a red-and-white candy stripe, hidden at the top of the page. |
| **Footer** | A snowdrift scalloped along its top edge, a string of lights, and a snowman with presents on the step. |

Legibility: cream on the hero night is well above 10:1, cream on the pine card
is above 10:1, dark ink on the `--glow` button is above 9:1. Decorations in the
hero sit on the snowbank, clear of the copy at every width.
