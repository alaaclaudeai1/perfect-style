# Linework spec (from the owner, verbatim)

Copied on 2026-12-06 from the odd-style repo (`references/linework-spec.md`). Everything below the line is the owner's text.
The example drawing for this spec is [`chibi_head_brush.svg`](https://github.com/alaaclaudeai1/odd-style/blob/main/references/chibi_head_brush.svg) in odd-style.
The implementation is [`tools/brush.py`](https://github.com/alaaclaudeai1/odd-style/blob/main/tools/brush.py) in odd-style.

---

VECTOR BRUSH-INK LINEWORK: STYLE + TECHNIQUE

GOAL
Every ink line must look like a real brush stroke, not a uniform vector stroke and not just a stroke with changing width. The output is pure SVG (paths only), so it imports cleanly into rigging software. Do NOT use filters, blur, dasharray or raster textures. All the brush character is baked into path geometry. Generate the SVG with a script (Python), not by hand-typing coordinates, because it needs hundreds of computed points.

CORE IDEA: ONE STROKE = A BUNDLE OF BRISTLES
1. Define each pen stroke as a centerline through 4-12 key points. Smooth it (Catmull-Rom), then resample at about 2px spacing.
2. Draw the stroke as N thin parallel "bristle" polylines, not one thick line.
   - N ≈ 2.6 × the stroke's nominal width, minimum 3 (fine lines use 3).
   - Each bristle is its own <path> subpath with stroke-linecap/linejoin round and a thin width of about 0.65-1.0px.
   - Bristle width ≈ nominal_width / (N-1) × 1.25 (min 0.65), so neighbouring bristles overlap slightly and read as solid ink where the brush is wet.
   - Bristle i sits at lateral position u_i from -1 to 1 across the stroke. Offset it along the centerline normal by u_i × (current_width - bristle_width)/2. Add a small random jitter to u_i.
   - The union of the bristles looks like one inked line with a streaky, hairy edge.

THICKNESS ("PRESSURE") PROFILE
current_width(t) = nominal_width × pressure(t), t = 0..1 along the stroke.
- Entry (first ~5-8%): short ramp from ~55% to 100%. The stroke starts fairly blunt, like a brush landing.
- Body: full width, optionally with a gentle swell (keyframes like 0.7 → 1.1 → 0.8) so the line is fattest in its middle or where the form turns.
- Exit (last ~22-35%): long smooth taper (smoothstep) down to ~8% so it thins to a flicked tip. Entry is short and exit is long. Never taper both ends equally.
- Where bristles run out of width (tips), they collapse to a single ~1px thread.

WHERE LINES GET THICK OR THIN
- Weight by role. Use these as ratios of canvas width (values for a 380px canvas):
  main silhouette outlines 3-4.6px; secondary contours (ears, brows' top edge) 2-3.3px; interior detail 1.3-2.4px; finest hairlines 1.2-1.5px, in mid-grey (#7c7c7c).
- Weight by position. Lines are thicker on the shadow side and the outer/lower sides of a form, and thinner and drier on the light-facing top side. Make the top of a head or shape the thinnest and most broken line, and a side or bottom contour the heaviest.
- Weight by stroke direction. Heaviest at the start of a stroke (pen down) and thinnest at the end (pen lift). Draw each stroke in the direction that puts its heavy end where the shape is heaviest.
- Short flick marks (e.g. lash ticks) use a nearly full-width start that tapers to a point, plus a small length variation (about +1.5px on alternating marks).

BREAK CONTOURS INTO SEPARATE PEN STROKES
- Don't draw a closed shape as one perfect loop. Split it into 3-5 strokes of roughly 100-450px each.
- Let the strokes overlap 2-4px at the joins. Each one has its own taper, so the joins show slight bumps and thickness changes, like lifting and re-placing a brush.
- Sharp corners (e.g. the notch at a neck) are separate short strokes with straight-line sampling instead of Catmull-Rom, so the corner doesn't round off.
- Open gaps in the outline are fine where a form meets another (e.g. a jaw line stops at the neck).

DRY-BRUSH BEHAVIOUR (the key to the look)
Each stroke has a "dry" value from 0.3 to 1.0. Use 0.3-0.4 for tiny details, about 0.5-0.6 for general lines, and 0.9-1.0 for long outline strokes, especially the top/light side.
- Central bristles (|u| < 0.25) always run the full stroke length. This keeps a solid ink core.
- Outer bristles start late and end early. The further from the center, the more they shorten, so the tail of the stroke frays into streaks.
- Outer bristles also get 0-2 gaps (the bristle lifts off the paper): each gap is about 4-12% of the stroke length, × (1 + dry), placed at random between 15% and 92% along it. Gap probability is higher for outer bristles.
- Result: thin parallel streaks in the direction of travel, ragged edges, and dry broken tails. It should not look like noise or speckle. Streaks always run along the line.

WOBBLE (hand tremor)
- Displace the whole stroke sideways by smooth low-frequency noise (sum of 3 sines at different frequencies, amplitude about 0.5-0.7px; use about 0.1-0.15 for tiny strokes).
- Give each bristle its own micro-noise (~0.18px) so strands aren't perfectly parallel.
- Don't use per-vertex random jitter. That reads as shaky digital noise, not ink.

COLOUR
- Main ink is near-black (#1b1b1b). Light-side or secondary strokes can be slightly softer (#2c2c2c, #3a3a3a). Hairlines and shading strokes are grey (#6c6c6c to #9a9a9a).
- Don't use pure #000. Don't vary opacity on the ink strokes (that makes them look translucent). Opacity is only for soft shading.

FILLS AND SOFT SHADING
- Flat fills are separate shapes with no outline, placed under the ink strokes. Give fills zero wobble so the ink always covers their edges.
- Soft tone areas (blush, shadow) use a few wide swipes: width 9-13px, 20+ bristles, opacity about 0.5, high dryness (~0.9), grey. These make visible directional streaks inside a lightly wobbling flat base shape.

RIGGING STRUCTURE
- Each body part is its own <g id="..."> layer (head, ear-l, eye-r, and so on) with fill shape and ink strokes together, in correct z-order.
- Keep each part's strokes inside its own group so it can be moved or deformed independently.

WHAT TO AVOID
- One uniform-width stroke per line, or a width that changes smoothly but with clean edges. That is "variable width", not brush.
- Perfect closed bezier outlines.
- Symmetrical tapering on both ends.
- SVG filters, dasharray or turbulence. They break in rigging software.
- Heavy noise, speckle or splatter dots.

VERIFY
Rasterize and zoom in on a long outline stroke before delivering. You should see: parallel streaks along the line direction, a solid core, frayed and broken tails, blunt starts, and a visible change in weight along each stroke.
