# Vapor Lane — Road Atlas Asset Design Guide

**Purpose:** reusable production workflow for reviewing, redesigning, and integrating environment props and characters in Vapor Lane.  
**Status:** living project guide. Update it after each approved asset.

## 1. Core art direction

- Preserve Vapor Lane's existing neon, arcade, hand-drawn/procedural visual language.
- Prioritize silhouette recognition and readability at actual in-game scale, not only in a large preview.
- Keep designs expressive but not over-rendered. Details must support the silhouette rather than compete with it.
- Treat the original in-game renderer and original asset as the baseline. Do not replace or modify production renderer code during concept exploration.
- Prefer procedural JavaScript Canvas when the original asset is code-drawn and the revision benefits from remaining editable in code. Use a raster PNG only when the asset genuinely benefits from pixel-level artwork or the user chooses that route.

## 2. Neon Rex — approved direction and lessons

### Direction to preserve
- A goofy, slightly innocent dinosaur foundation, upgraded with mischievous-but-intimidating personality.
- Ghostly / wild-animal energy rather than a cute children's-book mascot.
- Hollow amber/yellow eye glow with a dark interior; avoid a visible round pupil that makes the character look too sweet.
- Pink neon outer contour, deep violet body fill, cyan dorsal spikes.
- A readable dinosaur head, jaw, teeth, arm/forearm with claws, and legs. Keep the anatomy playful and stylized, not realistic.

### Specific iteration lessons
- Do not let the lower jaw float or sit in a position unrelated to the head. It must attach clearly to the skull/muzzle and read as a jaw at thumbnail size.
- Teeth should be visibly attached to the mouth opening and spaced so they remain legible when small.
- The near arm must read as an arm: shoulder connection, upper arm, bent forearm, hand, and a small number of distinct claws. Avoid a disconnected mitten or an unexplained zig-zag.
- Keep the body/tail silhouette close to the approved prototype. Avoid making the torso too bulky or the head too detached.
- Glow should have some variation; avoid an overly uniform neon tube effect that erases line shape.
- Small decorative marks are optional. Never let them look like stray pixels or rendering artifacts.

### Rejected/known problem
- Ghostwild V2 was rejected: the preview proportions/size were wrong and the silhouette was less faithful.
- Early Ghostwild V1/V2/V3 pages were concept previews, not production integration. Do not treat a page being present on GitHub Pages as approval to replace the game asset.
- The later touch-up pass was liked and approved for gallery inclusion by the user. The exact final source/export still needs to be confirmed before integration; do not substitute an earlier V3 preview.

## 3. Standard asset workflow

1. **Inspect the real source.** Read the relevant renderer and examine the actual original asset at native dimensions. Record renderer name, source filename, dimensions, environment, and category.
2. **Review before drawing.** Separate objective observations from design suggestions. Identify what works and what must remain.
3. **Agree on a visual direction.** Offer a small number of materially different directions only when useful. Record the user's chosen direction.
4. **Build one focused procedural Canvas concept.** Match the native design-space dimensions/aspect ratio. Keep drawing functions and proportions understandable and editable.
5. **Preview at two scales.** Check the full-size canvas and a small thumbnail / simulated in-game size. Silhouette, face, limbs, and key details must remain readable.
6. **Iterate from specific feedback.** Change only the criticized areas where possible. Do not regress approved features while fixing another issue.
7. **Get explicit approval.** Mark the revision approved only after the user says it is ready.
8. **Export and validate.** Produce a transparent PNG at the intended dimensions; verify the PNG opens, has the expected pixel dimensions, and has real transparency around the art.
9. **Integrate safely.** Add the source and PNG under a consistent asset folder, add a gallery record with metadata and preview, and preserve the original asset/renderer until the user explicitly approves replacing it in-game.
10. **Verify deployment.** Confirm the commit exists on the Pages publishing branch, check the Actions deployment result, and test the published URL. A successful commit alone does not prove Pages has deployed.

## 4. Canvas and preview rules

- Use the agreed native design space (Neon Rex concept: 400 × 214).
- Set the canvas element's intrinsic `width` and `height` to the design-space dimensions.
- Make the preview responsive with `width: 100%; height: auto`; do not assign an unrelated fixed height.
- Draw at native coordinates. If scaling the drawing context, scale uniformly and preserve the aspect ratio.
- Export from the native canvas using `toBlob` or `toDataURL` with PNG format and transparent background.
- The checkerboard belongs to the preview container, not the exported canvas.
- Inspect the exported PNG itself, not just the HTML preview. Verify alpha transparency and pixel dimensions.

## 5. Repository and release hygiene

- Keep experiments separate from production game code.
- Use descriptive names and version labels. Mark rejected experiments as archived rather than silently deleting the only record of why they failed.
- Keep one clearly identified **approved** source and one approved PNG export. Avoid several competing files named final/final2/final-final.
- Keep a short change log: version, date, what changed, user feedback, approval status.
- Do not modify `index.html` or the live renderer as part of a visual concept pass unless the user explicitly asks for production integration.
- For GitHub Pages, use the configured publishing branch/folder consistently. Check the repository's Pages settings and the Actions workflow after each publishing commit.

## 6. Required handoff package for every approved asset

- Editable source (Canvas/JS or other agreed source format).
- Transparent PNG export at native dimensions.
- Metadata: asset ID, title, environment, category, original filename, renderer reference, dimensions, version, approval date.
- Short design notes: preserved features, approved changes, remaining caveats.
- Gallery entry linking to the preview and downloadable PNG.
- A record of the previous/original version so the change is reversible.

## 7. Review brief template

```text
VAPOR LANE — AI VISUAL REVIEW REQUEST

Asset:
Environment:
Category:
Original filename:
Renderer reference:
Native dimensions:

USER'S DESIGN NOTES:

TAGS:
REVIEW FOCUS:
CURRENT STATUS:

REQUEST:
Review the actual supplied asset. Separate observations from suggestions. Preserve the established art style and gameplay readability. Do not assume undocumented technical behavior. Recommend a clear visual direction and specific improvements.
```

## 8. Session continuity

At the start of a new asset session:
1. Read this guide.
2. Read the relevant Road Atlas record and current source files.
3. Inspect the original asset and the latest approved revision.
4. Summarize the current approved direction and unresolved points before making changes.

After each asset is approved, update this guide with the concrete lessons learned and update the asset's change log.
