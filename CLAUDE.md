# Perfect Style: the art style rulebook

This repo preserves the owner's art style, the **Starbristle Method**: its linework, brush strokes, line weight, colour palette, shading and overall colour treatment. Read this file and `ART-STYLE.md` at the start of every session.

The construction side of the style (proportions, face placement, perspective, eye designs) and the code that draws it (the brush engine, construction guides and animation engine) live in the **odd-style** repo: https://github.com/alaaclaudeai1/odd-style. Ask the owner to attach it when a task needs to draw something.

## The one rule: study, don't reproduce (owner, 2026-12-06)

The owner sends reference images that show aspects of the style: facial expressions, perspective, mouths, hands, eyes and more.

- **Study them to extract the visual rules underneath.** Never draw, trace, redraw, or measure and rebuild the faces, eyes, mouths, hands, poses or characters they show.
- **Write rules, not designs.** A rule describes a behaviour that applies to any new character, pose or illustration ("interior lines are thinner than the silhouette"), with a value someone can build from (a width ratio, hex codes, a number of tone steps). It never describes one reference's design.
- **New work is built from the rules,** never from a reference image. If a finished drawing looks like a specific reference design, it has been copied: redo it.
- **Respect artists' notices.** If an image says not to reupload it or not to use it for AI training, don't save it in the repo. Record only general observations in your own words, and note the notice in the reference log.
- If the owner calls an image a **design reference** (one to follow closely), it's the opposite kind. If it's unclear which kind an image is, ask.

## When references arrive

1. **Ask which aspect each image shows** if the owner hasn't said.
2. **Check for an artist notice** (see above).
3. **Save it** as `references/<aspect>/S##_<short-name>.<ext>`, numbering on from the last S entry in the reference log. The aspect folders are `eyes`, `heads`, `mouths`, `hands`, `expressions`, `perspective` and `overall-style` (for linework, brush, colour, shading and anything that isn't one feature). Add a folder if a new aspect comes up.
4. **Log it** in `ART-STYLE.md` section 8.
5. **Study it** following "How a reference is studied" in `ART-STYLE.md`. Answer the study questions of every section it touches, measure where you can, and write each finding as a rule with its evidence and status. Confirm, refine or record a conflict with the rules already there; never silently override an owner rule.
6. **Move answered questions** out of section 10 (open questions), and add new ones.
7. **Commit and push.** The cloud container is temporary, so anything not pushed is lost.

Then tell the owner, in plain words, which rules the reference added or changed.

## Rule status

- **owner:** the owner's instruction, spec or correction. Binding.
- **confirmed:** shown by 3 or more references.
- **tentative:** shown by 1 or 2 references.
- **open:** still a question.

When the owner corrects a rule, update it straight away and mark it **owner**, with the date.

## Repo layout

- `ART-STYLE.md`: the rulebook. Sections 1–6 are the rendering rules, 7 is how they apply to specific features, 8 is the reference log, 9 is the checklist for drawing anything new, 10 is open questions and engine follow-ups.
- `sources/linework-spec.md`: the owner's brush-ink spec, verbatim. Never edit the owner's text.
- `references/<aspect>/`: the study references. Never edit or delete them.
