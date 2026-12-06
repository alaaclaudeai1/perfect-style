# Art style rulebook

This file holds the **rendering rules** of the Starbristle Method: how its lines, brush strokes, line weights, colours and shading behave. They are written so they apply to **any new character, pose or illustration**, not to any one drawing.

It was started on 2026-12-06 from the rulebook in the [odd-style](https://github.com/alaaclaudeai1/odd-style) repo. New rules are written here.

How it fits with the other files:

| File | Holds |
|---|---|
| `ART-STYLE.md` (this file) | **How the style looks:** linework, brush, line weight, palette, shading, colour treatment. |
| `sources/linework-spec.md` | The owner's brush-ink spec, verbatim: the source for sections 1–3. |
| `references/<aspect>/` | The study references, logged in section 8. |
| odd-style: [`STYLE.md`](https://github.com/alaaclaudeai1/odd-style/blob/main/STYLE.md) | **How things are built:** proportions, placement, construction, perspective, the measured eye designs, engine numbers. |
| odd-style: [`tools/brush.py`](https://github.com/alaaclaudeai1/odd-style/blob/main/tools/brush.py) | The brush engine that draws these rules. |

**When a rule here means the engine must change** (`tools/brush.py` or a feature renderer in odd-style), list it under "Engine follow-ups" in section 10 and tell the owner. The engine lives in odd-style; it isn't copied here.

---

## Study, don't reproduce (owner rule, 2026-12-06)

The owner sends reference images to show **aspects of the style**: facial expressions, perspective, mouths, hands, eyes and more. These are **study references**.

- **Study them to extract the visual rules underneath.** Never draw, trace, redraw, or measure-and-rebuild the faces, eyes, mouths, hands, poses or characters they show.
- **New work is constructed from the rules** (and the construction guides in odd-style's `tools/`), never from a reference image.
- If a finished drawing looks like a specific reference design, it has been copied: redo it from the rules.
- **Respect artists' notices.** If an image says not to reupload it or not to use it for AI training, don't save it to the repo. Record only general observations in your own words, and note it in the reference log.

**What gets recorded and what doesn't:**

| Recorded here (rules) | Left out (designs) |
|---|---|
| How a line starts, swells and ends | Any specific character, outfit or prop |
| Weight ratios between line types | A particular face, hairstyle or silhouette |
| Palette ranges, value and saturation limits | Exact poses or compositions from a reference |
| How shadows are shaped and how many tones they use | Marks unique to one design (scars, symbols, accessories) |
| How eyes, mouths and hands are rendered and simplified | The specific eye, mouth or hand a reference shows |

**Not the same as the eye designs of 2026-12-01.** Those five images were *design* references that the owner asked to follow closely (odd-style [`STYLE.md`](https://github.com/alaaclaudeai1/odd-style/blob/main/STYLE.md) section 2). Study references are the opposite: rules only. If it's unclear which kind a new image is, ask the owner.

---

## How a reference is studied

1. **Log it** in the reference log (section 8): file, the aspect the owner says it shows, any artist notice. Save it as `references/<aspect>/S##_<short-name>.<ext>` (unless a notice forbids it).
2. **Read it whole at 1×** for the overall impression: how dark, how busy, how soft.
3. **Zoom in 4–8×** on long lines, line ends, joins, shadow edges and colour transitions.
4. **Answer the study questions** for every section it touches (each section below lists them). Measure where possible:
   - line widths as a fraction of head height (or as a ratio to the main silhouette line);
   - colours as hex, plus CIELAB lightness (L\*) and chroma;
   - the number of tone steps in a shadow, and whether their edges are hard or soft.
5. **Write the answer as a rule** in the format below.
6. **Compare with the rules already here.** Confirm, refine, or record a conflict. Never silently override an owner rule or correction: ask.
7. **If the engine needs to change**, add it to the engine follow-ups (section 10) and tell the owner.

**Rule format.** Every rule states:

- **the behaviour, not the instance:** "interior lines are thinner than the silhouette", never "draw it like reference S03";
- **a buildable value** where one exists: a width ratio, hex codes, a number of tone steps, an opacity;
- **its evidence:** reference IDs from the log (section 8);
- **its status:**
  - **owner**: an owner instruction, spec or correction. Binding.
  - **confirmed**: shown by 3 or more references.
  - **tentative**: shown by 1–2 references. Use it, but watch for counter-evidence.
  - **open**: a question still waiting for references.
- **When references disagree,** record both and the condition that separates them (close-up vs full body, calm vs extreme emotion, light vs shadow side).

---

## 1. Linework: line character

| Rule | Value | Evidence | Status |
|---|---|---|---|
| Every line is a **bundle of bristle strands**, never one vector stroke, and never a smooth variable-width stroke with clean edges | see section 2 | O1 | owner |
| **Blunt start, long taper.** The pen lands fairly blunt and lifts in a long flick. Never taper both ends equally | entry: first 5–8%, 55% → 100% width. Exit: last 22–35%, smoothstep down to ~8% | O1 | owner |
| **Gentle swell** in the body of a stroke: fattest in the middle or where the form turns | pressure keyframes like 0.7 → 1.1 → 0.8 | O1 | owner |
| **Closed shapes are 3–5 separate pen strokes**, never one perfect loop. The joins overlap slightly and show small bumps and weight changes | overlap 2–4 px on a 380 px canvas; one stroke may end heavy and the next carry on thinner | O1, S05, S07 | owner |
| **Single confident passes:** silhouettes and features are each drawn once, never with sketchy repeats or doubled contours | | S01, S03–S10 | confirmed |
| **Close-up exception:** a large upper lid is built from several thin parallel strokes that follow its arc, instead of one heavy band | strokes taper at both ends | S02 | tentative (close-ups only) |
| **Stroke direction puts the heavy end where the form is heaviest** (pen-down = heavy end) | e.g. head side: start at the neck join, flick off at the top | O1 | owner |
| **Sharp corners are their own short straight strokes**, so they don't round off | straight sampling, no spline | O1 | owner |
| **Open contours:** the line stops where one form meets another | jaw stops at the neck; no line where the ear meets the head; the wrist line fades out instead of closing | O1, H2 | owner |
| **Overlaps:** the nearer form's line runs on; the farther form's line stops at it | | H1, H2, T1 | confirmed |
| **Interior lines only where something folds or overlaps,** short and open-ended, each tapering out as a flick | | H1, H2 | tentative (seen on hands; assumed for the whole figure) |
| **Hand tremor, not noise:** smooth low-frequency wobble; no per-vertex jitter | 0.5–0.7 px (0.1–0.15 on tiny strokes); 0.18 px per bristle | O1 | owner |
| **Hand habits are not mirrored.** The artist's hand moves the same way on both sides of a face | blush strokes go lower-left → upper-right on both cheeks; the lash flicks and the eye crease sit toward the viewer's left on both eyes | O1, S03, S04, S06 | confirmed |
| **Ears on the base heads cross the head line:** the ear is a loose oval drawn over the head outline, which keeps running through it, and both lines stay. This conflicts with O1 (no line where the ear meets the head) and with the full-body sheets, where the head line stops at the ear | | S01, S03–S07 vs O1, S10 | open: O1 applies until the owner decides (section 10) |
| **Line boil in animation:** lines wobble as if each drawing were retraced by hand. Every part gets a new bristle seed every 2 frames (on twos), even while it holds still, and on every frame where it changes. Replaces "the same seed while it holds" | drift peaks at 0.75% of the head radius (min 0.4 px; owner asked for slightly weaker than the first 1%), in a few gentle bends along the line; odd-style `render(boil=0)` gives still holds | owner request 2026-12-06 | owner |

**Study questions for new references:** Are lines confident single passes or sketchy repeats? Where do lines break or stop short? Do contours close? How long are the tapers? Are there doubled lines, hatching or speed lines? Do lines differ between skin, hair and clothing?

---

## 2. Brush strokes and texture

| Rule | Value | Evidence | Status |
|---|---|---|---|
| **Bristle count** scales with width | N ≈ 2.6 × nominal width, minimum 3; bristle width ≈ width / (N−1) × 1.25, min 0.65 px | O1 | owner |
| **A solid ink core** always runs the full length; outer bristles start late, end early and lift off | on a ~4.5 px line, 3 of ~11 bristles run full length; outer bristles cover ~50% | O1 | owner |
| **Dryness by role:** drier for long outlines and the light side, wetter for small details | 0.3–0.4 tiny details · 0.5–0.6 general lines · 0.9–1.0 long outlines, light side | O1 | owner |
| **Texture is streaks along the line,** never speckle, splatter or noise across it | thin white streaks inside the line, ragged edges, dry broken tails | O1 | owner |
| **What the study references show instead:** a pencil-like grain, fine speckle inside the stroke with slightly soft edges. Recorded so the difference is known; the owner rule above applies | | S03, S08 (at 3×) | open (section 10) |
| **Tips collapse to a single thread** where the bristles run out of width | ~1 px | O1 | owner |
| **Fills are flat**, with no outline and no wobble, under the ink | | O1 | owner |
| **Soft tone is brushed, not airbrushed:** a few wide, dry, translucent swipes over a flat base shape, with visible directional streaks | 9–13 px wide, 20+ bristles, opacity ~0.5, dry ~0.9. Blush: a soft-edged flat oval (L\* ≈ 90) with 3–5 diagonal strokes inside, about 3 L\* darker | O1, S01, S03, S04, S06, S08 | owner |
| **Tone shapes sit loosely on the ink:** grey bands (lid band, lower-lid band, eye-white shadow) overshoot or sit slightly off their lines instead of being clipped to them | offset up to about one line width; a band may run past a line's end | S02, S05, S06, S07 | confirmed |
| **Pure vector:** paths only | no filters, blur, dasharray, turbulence or raster textures | O1 | owner |

**Study questions:** What brush does the line suggest (dry bristle, ink pen, pencil, marker)? Is there texture inside fills, or only in lines? Are tone edges brushed, soft or hard? Is there paper grain?

---

## 3. Line weight hierarchy

Weights are **ratios to the main silhouette line (= 1.0)**. On the reference head, 1.0 ≈ **1.25% of head height** (4.5 px on a 380 px canvas with a 358 px head). To scale, multiply widths by `canvas_width / 380`.

The study references confirm this scale. The silhouette measures 1.2–1.5% of head height on the front heads (S03, S04: 11–14 px on a ~920 px head), 0.9–1.8% on turned heads (S01, S08) and 1.3–1.9% on the full-body sheets (S10: 2–3 px on a ~155 px head).

| Role | Ratio | On the 380 px reference | Status |
|---|---|---|---|
| Lash line: the **heaviest interior line** and the face's darkest accent | 1.1 | ~5.0 px | owner (O1); the darkest mark on every study face, S01–S08 |
| Main silhouette, sides and shadow side | 1.0 (peaks ~1.2) | 4.4–4.6 (peaks ~5.5) | owner (O1) |
| Lower contours: jaw, neck, ear outline | 0.8 | 3.5–3.6 | owner (O1); S03 jaw at the centre ≈ 0.75 |
| Bottom of the neck (a lower edge, so heavier) | ~1.1 | | tentative (S03, S04: 13–14 px against a 9 px jaw) |
| Eye outline: top / bottom | 0.8 / 0.6 | 3.7 / 2.7 | owner (O1) |
| Light-side silhouette (top of the head): **thinnest and most broken outline** | 0.7 | ~3.1 | owner (O1) |
| Secondary interior: inner ear, brow top | 0.6 | 2.7–2.8 | owner (O1); S03 brow ≈ 0.65 |
| Flick marks (lash ticks), brow underside | 0.45–0.5 | 2.0–2.3 | owner (O1) |
| Hairlines: crease, highlight outline | 0.3 | 1.4–1.5, in a light tint | owner (O1) |
| Hand silhouette (a small form) | 0.3–0.5 (interior-detail weight), heavier on the underside | | tentative (H1, H2) |

**Rules for where weight goes:**

- **By position:** thicker on the shadow side and on the outer and lower sides of a form; thinner and drier on the light-facing top. (owner, O1)
- **By stroke:** heavy at pen-down, thin at pen-lift. (owner, O1)
- **By size:** small forms (hands, facial features) take lighter outlines than the head and body silhouette. (tentative, O1, H1, H2)
- **By angle:** a line thins as its form turns edge-on; a far eye's lash thins to 35% so a sliver eye never reads as a heavy slash. (owner-approved convention, T1, odd-style `STYLE.md` section 4)
- **By feature scale:** enlarging a feature thickens its lines only half as much as it lengthens them (odd-style `eyes.EYE_SCALE`). Weight follows the role and the canvas, not the feature's size. (owner, E1)
- **By value as well as width:** the face's marks get lighter as they get less important. Measured core L\* on S03: lash line ≈ 23 → pupil ≈ 26 → brow ≈ 36 → mouth ≈ 42 → crease ≈ 45 → lower lid ≈ 59 → inner-ear line ≈ 70. (tentative, S03; matches the soft-line rule in section 4)
- **No depth weighting:** a near, foreshortened form keeps the same line width as the far forms. (tentative, S09: 2–3 px on the oversized near legs and on the far head alike)
- **At full-body scale, lines are nearly uniform** (2–3 px) and mid-grey, and the eyes are the darkest marks. (tentative, S09, S10)

**Study questions:** Is the silhouette heavier than interior lines in every reference? Is there extra weight where forms overlap, or in cast-shadow areas? Do hair strands and clothing folds sit at their own weight level?

---

## 4. Colour palette

**Current evidence:** the owner's linework reference (O1) is greyscale, and so are all ten study references S01–S10 (no measurable colour). The colour rules so far are owner rules (O2). Hue and saturation ranges are **open** until colour references arrive.

| Rule | Value | Evidence | Status |
|---|---|---|---|
| **Every character has its own palette card** (odd-style keeps them in `characters/<name>.md`), with every line and fill colour by role | roles: main line, soft line, skin line, hair line, skin, hair, shadow, iris, blush, clothing | O2 | owner |
| **Line colour is the darkest tone of the character's palette,** fully opaque. Never black | e.g. dark brown for warm brown hair, deep plum for pink and purple, deep navy or slate for cool blue | O2 | owner |
| **Soft detail lines** are a lighter tint of the same hue, and may be semi-transparent | crease, inner ear, brow underside, light-side contours, hairlines, hand fold lines | O2, H2 | owner |
| **Lines lean toward the area they outline,** inside one colour family | warmer on skin, toward the hair colour on hair, toward the clothing's dark shade on clothing | O2 | owner |
| **No pure black** anywhere | darkest allowed in greyscale: `#1b1b1b`. The study references' darkest ink sits at L\* 12–28 | O1, S01–S08 | owner |
| **Blush suits the skin** | warm pink or peach on warm skin, cool rose on cool skin | O2 | owner |
| **Highlights** may be warm- or cool-tinted white to suit the palette | | O2 | owner |
| **Three value bands with gaps between them** (greyscale reference, CIELAB L\*) | ink 10–24 · fine detail greys 46–64 · fills and paper 81–100. Nothing sits in 24–46 or 64–81. **The eyes are the exception:** iris and lid tones fill the mid-range (L\* 35–87) | O1 (measured from the neutral template); exception S02–S07 | tentative for lines and skin |
| **High-key image:** the fills are light and the darkness lives in the lines | all greyscale fills at L\* ≥ 80 outside the eyes; the skin is paper white, and blush is the only skin tone (L\* ≈ 87–90) | O1, S01, S03–S08, S10 | confirmed in greyscale; open for coloured work (dark hair or clothing may break it) |

**Neutral template (greyscale).** For construction sheets and the bare base only, never a character's palette. Each value is a tone role that a palette card recolours. (O1)

| Role | Colour |
|---|---|
| Paper, skin, neck, star highlight | `#ffffff` |
| Main ink | `#1b1b1b` |
| Soft ink: head top, eye bottom, brow bottom | `#2c2c2c`, `#2a2a2a`, `#3a3a3a` |
| Mouth | `#222222` |
| Ear inner line | `#333333` |
| Star outline | `#6c6c6c` |
| Hairline (crease) | `#7c7c7c` |
| Eye glint | `#9a9a9a` |
| Iris | `#c8c8c8` |
| Blush swipes | `#d4d4d4` |
| Brow fill | `#d9d9d9` |
| Ear fill | `#e4e4e4` |
| Blush base | `#ededed` |

**Study questions:** What hues do skin, hair, eyes and clothing use? How saturated (chroma) are they, and is there a ceiling? How many colours does one character use? Is there a fixed contrast between line and fill? Do whites lean warm or cool?

---

## 5. Shading and lighting

| Rule | Value | Evidence | Status |
|---|---|---|---|
| **Light comes from above:** top and light-facing edges get the thinnest, driest lines | | O1 | tentative |
| **A shadow hugs the edge that casts it** and fades away from it in soft steps, darkest at the line | 2 steps under the upper lid on the white (S03: L\* ≈ 44 at the lash line, then ≈ 82–89); 3 steps in the lid shadows; a soft band inside overlapping fingers | E1, E2, H1, H2, S02–S07 | confirmed |
| **Skin shading is soft-edged,** never a hard cel shape. In Starbristle it is built from low-opacity brushed swipes, not blur or filters. **Exception: the iris**, which uses flat, hard-edged tone bands (section 7, Eyes) | blush, hand blush, soft shadows: `ink.swipe` | O1, H1, H2, H3, S01–S08 | confirmed |
| **No form shading on skin:** the head's volume is shown by line alone. Tone appears only in the eyes, on the lids and as blush | | S01, S03–S08, S10 | confirmed |
| **Blush accents:** cheeks under and outside the eyes; on hands, the fingertips, knuckles and palm centre | low-opacity swipe in the blush colour | O1, H1, H2, H3 | confirmed |
| **No white highlight dots in eyes.** Light is a small soft lighter area at the top middle of the iris plus a lighter lower iris and a pupil ring | highlights are light-grey lifts, never paper white: L\* 59–73 against an iris of L\* 35–48 | E1, owner correction 2026-11-30, S01–S08 | owner |
| **Every shading value is a named tone role,** so a palette card recolours it without redrawing | odd-style `eyes.TONES_NEUTRAL` | O2 | owner |

**Study questions:** Is body, hair and clothing shading cel (hard-edged), soft, or none? How many tone steps? Where do shadow shapes sit (under the hair, under the chin, inside sleeves)? Is there a rim light or reflected light? Do shadows shift hue (cooler, more saturated) or only darken? How is hair shine drawn? Do characters cast shadows on the ground?

---

## 6. Overall colour treatment

| Rule | Value | Evidence | Status |
|---|---|---|---|
| **One colour family per character:** lines and fills read as one palette | | O2 | owner |
| **Only colour changes between characters.** The brush geometry never does | bristles, taper, dry breaks, wobble, weights, stroke order | O2 | owner |
| **Opacity goes on the whole stroke,** not on each bristle, so bristles don't stack into darker streaks | `ink.stroke(..., opacity=...)` | O2 | owner |
| **Crossing strokes darken like layered ink.** Where that looks muddy over a dark line, use a solid lighter tint instead | | O2 | owner |
| **Main outlines must still read** against the fills and the background | | O2 | owner |
| **The eyes are the value focal point:** they hold the darkest fills and the most tone steps; everything else is line on near-white | | S01–S08, S10 | confirmed (greyscale) |

**Study questions:** Is the overall temperature warm, cool or neutral? Is there a colour grade or overall tint? How are backgrounds treated compared with characters (lighter, less saturated, unlined)? Do characters have an outer glow, a white border or nothing?

---

## 7. The style on specific features

Construction (where features go, their shapes, their 3D build) is in odd-style [`STYLE.md`](https://github.com/alaaclaudeai1/odd-style/blob/main/STYLE.md). This section holds only **how the style renders them**. Each list ends with what to look for in the owner's references.

### Faces and expressions

- Features are small, sit low on the head and **never touch the head outline**. (owner, O1, T1)
- Expression is carried by numbers on the lids, brows and (later) mouth, so it can be in-betweened. (owner, `eyes.EyeExpr`)
- **Calm expressions change shapes, not rendering:** how much the upper lid covers the iris and how the brows sit change, while line weights, values and tone rules stay the same. (tentative, S03–S07)
- **Ears:** the inner ear is a thin, light C-curve (L\* ≈ 70) that doesn't touch the outer line. Whether the head line runs through the ear is open (section 1). (confirmed, S01, S03–S08)
- **Study:** which lines carry strong emotion; whether extra marks appear (sweat drops, tension lines, anime symbols) and at what weight; whether line weight or colour shifts with intensity.

### Eyes

- The lash line is the heaviest interior line (1.1). The lower lid is lighter (0.6) or broken into tiny lashes. (owner, O1, E1)
- Shading follows section 5: two-step shadow under the upper lid, lid shadows on every eye, no white dots, a clear pupil. (owner, E1, E2)
- **Lash line:** a heavy band and the darkest mark on the face. At the outer corner it turns down in a separate, angular stroke toward the lower lid. (confirmed, S01, S03, S04, S06)
- **Lash flicks:** 2–4 separate, curved, tapered flicks leave the lash line, clustered at one end (toward the viewer's left on both eyes: a hand habit, section 1). (confirmed, S03, S04, S06, S07)
- **Lid band and crease:** a grey band (L\* ≈ 60–80) lies on the lid between the lash line and a thin, light crease line. The crease may hook down at its inner end. (confirmed, S02, S03, S05, S06)
- **Lower lid:** thinner and lighter than the upper (L\* ≈ 59), broken, and open at the inner corner, with 2–4 tiny ticks toward the outer end. (confirmed, S02–S07)
- **Iris:** a dark outline ring around 3 flat tone bands, dark at the top and light at the bottom (S03: L\* 48 → 66 → 80; S02: 35 → 64 → 87). The top edge of the lightest band is a soft dome. The bands are hard-edged at head scale; close-ups add soft gradients and fine hatching in the upper iris and the pupil. (confirmed, S01–S07; close-up detail tentative, S02)
- **Pupil:** the darkest fill (L\* 21–26, never black), a vertical oval inside a mid-grey ring (L\* 46–49) drawn as a thin light outline or a band of tone. (confirmed, S02, S03, S04, S07)
- **Highlights:** soft light-grey lifts, never white: one wide bar at the top middle of the iris. Close-ups add one or two small grey spots on the upper outer side. (owner rule; S01–S08; spots tentative, S02)
- **Closed eye:** one heavy, tapered stroke curving downward, at lash-line weight, with the lash flicks kept at one end and the crease kept above as a thin light line. (tentative, S06)
- **Brows:** a single tapered stroke, heaviest at the inner end and flicking out toward the outer end. About 0.65 of the silhouette weight and lighter than the lash line (L\* ≈ 36). (confirmed, S03, S05, S06, S07)
- **Detail drops with size:** at full-body scale an eye is just the lash arc and the iris tone with one soft highlight: no lower lashes, lid band or crease. The brow becomes a short dash. (tentative, S09, S10)
- **Deriving new eye styles (owner, 2026-12-06):** these references are a foundation for new eye styles, made by adapting and combining their traits.
  - **Free to vary:** how much the upper lid covers the iris; lid thickness and angle; the outer-corner turn; the number and placement of lash flicks; the lower-lid treatment; the iris band layout; the highlight shapes.
  - **Fixed:** the weight and value hierarchy, flat-band iris shading, grey (never white) highlights, loose tone shapes and the hand habits.
  - A new eye must not match any one reference eye. If it does, change it.
- **Study:** coloured irises (the hue of each band); eyes in strong expressions.

### Mouths

- **Neutral mouth:** a short dash, tapered at both ends and lighter than the lash line (L\* ≈ 42), sometimes with a small dip in the middle. (confirmed for the neutral face: O1, S01, S03–S07)
- **Study:** whether an open mouth is filled, and at what value; how teeth and tongue are toned; whether the corners close; whether lips are ever drawn.

### Hands

- The silhouette is at interior-detail weight (0.3–0.5), heavier on the underside. Fold lines are thinner, short and open-ended. (tentative, H1, H2)
- No fingernails, knuckle wrinkles, veins or palm lines. (confirmed, H1–H3)
- **Study:** line weight between the fingers, how fingertips taper in the line, how much shading a hand gets.

### Perspective

- Lines thin as forms turn edge-on; the nearer form's line runs over the farther one's. (owner-approved conventions, T1; S01, S05)
- **No depth weighting:** near forms don't get heavier lines (section 3). (tentative, S09)
- **The far eye at the silhouette:** it compresses into a narrow shape with thinner lines. Its lash flicks cross over and stick out past the face contour, and the contour isn't broken for them. (tentative, S01, S08)
- **Profile:** the iris becomes a narrow vertical ellipse and keeps its tone bands and highlight; the lash flicks fan forward. (tentative, S08)
- **Blush follows the cheek in 3D:** right under the eye when seen from below, at the front of the cheek near profile, a single soft patch near the jaw on a tilted head. (tentative, S05, S07, S08)
- **Study:** whether foreshortened forms get extra overlap lines; how line weight behaves in extreme close-ups.

---

## 8. Reference log

IDs are used as evidence in the rules above. **O** = owner's own drawing, spec or correction; **E**, **H**, **T** = earlier references; **S** = study references for this file. Linked files are in the odd-style repo; **S** files are in this repo's `references/`.

| ID | File | Aspect | What it taught (rules only) | Notes |
|---|---|---|---|---|
| O1 | odd-style [`references/chibi_head_brush.svg`](https://github.com/alaaclaudeai1/odd-style/blob/main/references/chibi_head_brush.svg) + `sources/linework-spec.md` | linework, brush, weight, greyscale values | sections 1–3; value bands; light from above; hand habits | owner's own drawing and spec |
| O2 | owner correction 2026-11-29 (odd-style [`STYLE.md`](https://github.com/alaaclaudeai1/odd-style/blob/main/STYLE.md), Corrections) | colour | per-character palettes, line colour, soft tints, tint by area | |
| E1 | [`eyes/eyes_size_and_shading_main.webp`](https://github.com/alaaclaudeai1/odd-style/blob/main/references/eyes/eyes_size_and_shading_main.webp) | eye shading | shadow steps, no white dots, iris lighting | |
| E2 | [`eyes/eye_lid_shadow_technique.png`](https://github.com/alaaclaudeai1/odd-style/blob/main/references/eyes/eye_lid_shadow_technique.png) | eye shading | shadows hug the edge in soft steps | technique only, not its style |
| H1 | [`hands/hands_sheet_cuffs_gestures.webp`](https://github.com/alaaclaudeai1/odd-style/blob/main/references/hands/hands_sheet_cuffs_gestures.webp) | hands | overlaps, open fold lines, hand weight, blush accents, shadows hugging overlaps; warm brown line colour | |
| H2 | [`hands/hands_sheet_fist_studies.png`](https://github.com/alaaclaudeai1/odd-style/blob/main/references/hands/hands_sheet_fist_studies.png) | hands | overlaps, open wrist contours, fold lines in a lighter tint of the plum line colour, blush accents | |
| H3 | (not saved) | hands | low detail, pink fingertips | artist notice: no reupload, no AI training |
| T1 | [`female-tpose-angles/sheet1–3.webp`](https://github.com/alaaclaudeai1/odd-style/blob/main/references/female-tpose-angles) | perspective | overlap order, edge-on thinning | |
| S01 | `references/heads/S01_head_turn_60.png` | head structure, perspective, eyes | far eye at the silhouette, lash flicks past the contour, edge-on thinning | sent 2026-12-06 with S02–S10 as references for eyes, head structure and body perspective, and as a base for deriving new eye styles |
| S02 | `references/eyes/S02_eyes_four_angles.webp` | eyes (close-up, four angles) | iris tone bands, grey highlights and spots, thin parallel lid strokes, loose tone shapes | |
| S03 | `references/heads/S03_head_front_a.png` | head structure, eyes | silhouette weight scale, value hierarchy of the face, iris and lid values, blush build, hand habits | |
| S04 | `references/heads/S04_head_front_b.png` | head structure, eyes | confirms S03; lash flicks toward the viewer's left on both eyes | |
| S05 | `references/heads/S05_head_tilted_three_quarter.webp` | head structure, perspective, eyes | stroke joins, brow taper, heavy-lid look, loose lid bands, blush on a tilted head | |
| S06 | `references/heads/S06_heads_eyes_open_closed.webp` | eyes (open and closed) | closed-eye stroke, crease with hook, brow taper, hand habits | |
| S07 | `references/heads/S07_head_from_below.webp` | perspective, eyes | blush under the eye from below, lower-lid ticks, stroke joins | |
| S08 | `references/heads/S08_head_near_profile.png` | perspective, eyes | profile iris, far lashes past the contour, pencil-like grain | |
| S09 | `references/perspective/S09_bodies_dramatic_angles.webp` | body perspective | no depth weighting, uniform thin lines at body scale | higher-resolution copy of T1 sheet 3 |
| S10 | `references/perspective/S10_bodies_turnaround.webp` | body perspective | detail drops with size, head line stops at the ear | higher-resolution copy of T1 sheet 1 |

---

## 9. Checklist for drawing anything new

1. **Palette:** load or build the character's palette card. Line colour = the darkest palette tone, never black.
2. **Construct** from the construction guides in odd-style (`head3d`, `body3d`, `hand3d`, `eyes`), never from a reference image.
3. **Give every stroke a role:** weight ratio (section 3), dryness (section 2), main or soft line colour (section 4).
4. **Plan the strokes:** 3–5 per closed form, heavy end on the shadow and lower side, the light-side top thinnest and most broken.
5. **Leave the gaps** where forms meet; the nearer form's line runs on.
6. **Interior lines only at folds and overlaps,** open-ended and flicked.
7. **Fills flat under the ink; soft tone as swipes;** shadows hug their edge in 2–3 soft steps; blush where the rules put it. No form shading on skin: the mid and dark tones belong to the eyes. Let tone shapes sit loosely on the lines.
8. **Check against the study references for feel, not shape.** If it looks like a reference design, redo it.
9. **Verify:** render and zoom 4–8× (odd-style `tools/compare.js`). Look for streaks along the line, a solid core, frayed tails, blunt starts and a visible change of weight along each stroke.

---

## 10. Open questions (waiting for references)

- **Colour:** hue ranges for skin, hair, eyes and clothing; saturation ceiling; colours per character; whether dark fills break the high-key rule. All study references so far are greyscale.
- **Shading:** hair and clothing shading method and tone count; hair shine; rim or reflected light; hue shift in shadows; ground shadows. (Skin is answered: no form shading.)
- **Colour treatment:** overall temperature, grading, background vs character treatment.
- **Line weight:** weight at overlaps and in shadow.
- **Mouths and expressions:** open mouths, speech, strong emotions.
- **For the owner to decide:**
  - **Ears:** the base heads (S01, S03–S07) draw the ear over the head line, which keeps running; O1 and the full-body sheets stop the head line at the ear. O1 applies until the owner decides.
  - **Line grain:** the references look like pencil (fine speckle inside the stroke); the owner's spec asks for bristle streaks and never speckle. The spec applies until the owner says otherwise.
  - **Small grey highlight spots** in close-up eyes (S02): they fit "no white dots" because they're grey, but the owner hasn't confirmed them.
- **Engine follow-ups** (rules here that odd-style's engine may not draw yet; check against its renderers): loose, offset tone shapes (section 2); hatch strokes inside the blush (section 2); the three-band iris and grey close-up spots (section 7, Eyes); the closed-eye stroke (section 7, Eyes).
