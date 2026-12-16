# Road Atlas — Prop Review Workflow

This guide records the working method established while revising Neon Rex for Vapor Lane. Read it before starting a new prop so the process stays consistent across sessions.

## Project purpose
Road Atlas is a developer-facing visual asset library for Vapor Lane roadside/environment props. It is the **gallery and source-of-truth catalogue**, not a per-prop review form. It should show the current working assets, their visual references, renderer references, dimensions, status, and implementation notes.

## Established Neon Rex direction
- Asset: Neon Rex
- Environment: Vapor Lane
- Category: Dinosaur
- Original asset reference supplied by user: `vapor-lane/vapor-dino-neon.png` (the original file was not found at that path on the current experiment branch; do not claim it is stored in the repository until verified).
- Renderer reference: `decoDino`
- Native design space: 400 × 214 px
- Current gallery version: Ghostwild V6
- Current source page: repository-root `neon-rex-ghostwild-v6.html`
- Gallery entry: `road-atlas/index.html`
- Direction: mischievous but intimidating; retain some of the original goofy/innocent charm without becoming childlike.
- Key visual cues: hot-pink neon outline, dark body fill, cyan dorsal plates, hollow amber/yellow eye, restrained mouth and teeth.
- Readability priorities: jaw must sit naturally within the head/snout; teeth should read clearly without dominating; forelimb must look attached to the torso and read as an arm with a hand/claw; legs should remain distinct; preserve the original recognizable body proportions.
- V6 is approved for inclusion in the gallery, **not yet approved as a replacement in the live game renderer**. Never conflate gallery approval with game integration.

## What we learned from the Neon Rex iterations
1. The original asset's charm matters. A technically cleaner dinosaur can still be the wrong design if it loses the goofy, slightly innocent character.
2. The user preferred a hollow glowing eye over a filled pupil. The pupil made the character feel too innocent and children's-book-like; the hollow amber eye felt wilder and more ghostly.
3. Keep the glow slightly irregular rather than perfectly uniform.
4. A mouth must be anatomically anchored to the head silhouette. A floating jaw/teeth arrangement reads as misplaced.
5. The forelimb needs a clear shoulder/upper-arm connection, elbow/forearm, and hand/claw. A small detached-looking hook is not enough.
6. Compare each iteration to the original and the approved concept, not only to the immediately previous draft.
7. The user wants to see a browser preview through the repository's deployed GitHub Pages URL where possible. Avoid making them repeatedly download standalone HTML files just to inspect a preview.

## Required workflow for each new prop
1. **Inspect the real source asset first.** Use the supplied original image and repository source. Do not rely on a text description alone when an image is available.
2. **Verify repository paths and branches.** Fetch the actual current files before editing. Never assume a filename or folder exists based on an earlier conversation.
3. **Separate observations from proposals.** Describe what is actually visible before suggesting changes. Do not invent renderer behavior or undocumented technical constraints.
4. **Clarify the design intent.** Capture the user's own notes, desired personality, and review focus (e.g. silhouette, readability, polish, animation).
5. **Preserve identity.** Identify the strongest recognizable features and keep them unless the user explicitly wants a redesign.
6. **Iterate in focused passes.** Change a small number of related features per version. Avoid redesigning the entire prop when the feedback targets one area.
7. **Respect native dimensions.** Use the source's actual design space and aspect ratio. Do not stretch artwork to fit a preview. Always check both enlarged view and approximate gameplay size.
8. **Use the correct rendering medium.** If the original prop is procedural canvas/vector drawing, prefer revising the drawing code so it remains editable and consistent with the existing renderer. Use a raster image only when the project needs one or the user chooses that route.
9. **Compare against the approved reference.** Keep the original and current candidate available for comparison. Never assume a generated preview is approved.
10. **Approval gate.** Ask the user before calling a version approved or integrating it into the game. A gallery entry is not the same as replacing the live game renderer.
11. **Keep the gallery useful.** Show only current working/approved assets in the main gallery. Put old iterations in a clearly labeled archive/history area; do not clutter the active gallery with every draft.
12. **Preserve history safely.** Verify exact paths before moving or deleting files. Prefer retaining commits/branches or copying versions into an archive before removing anything. Never delete branches or files just to make the gallery look tidy.
13. **Preview/deployment discipline.** A successful commit is not proof that GitHub Pages deployed. Verify the Pages build/deployment and test the actual URL before saying the preview is live. Keep the production game homepage and renderer untouched unless the user explicitly approves a production change.

## Feedback and review brief conventions
For every review, record:
- Asset name, environment, category, original filename (if known), renderer reference (if known), native dimensions (if known).
- User design notes verbatim or faithfully summarized.
- Tags and review focus.
- Current status: New / Under Review / Revision Needed / Approved / Archived.
- Separate **Observed** facts from **Suggested** changes.
- Include a short list of risks/tradeoffs and a concrete next pass.

If a separate review form is useful, it must be clearly presented as an optional tool. It is not the Road Atlas itself. The main Road Atlas should remain a browsable gallery.

## Repository conventions
- Keep the main game renderer untouched during isolated concept work.
- Store gallery pages and catalogue documentation under `road-atlas/`.
- Keep isolated procedural concept pages in descriptive, versioned filenames (e.g. `neon-rex-ghostwild-v6.html`).
- Keep one clearly identified working version in the gallery; link archived/rejected experiments separately.
- Commit source changes to the working experiment branch first. Verify the commit and the GitHub Pages deployment before telling the user a live page is updated.
- Do not claim a page is deployed merely because a commit succeeded.
- Do not assume a folder is published by GitHub Pages just because it exists in a non-deployed branch.

## Session handoff checklist
At the start of a future prop session:
- Read this guide.
- Check the current Road Atlas page and current branch before editing.
- Identify the latest approved/working asset and its true source file.
- Confirm source dimensions and renderer reference from repository evidence.
- Ask only for missing essential information; do not make the user repeat details already documented.
- Keep the original game asset unchanged until the user explicitly approves integration.
- End with one clear next action for the user, not an unnecessary new tool or review form.


## Gallery preservation / non-regression rules (mandatory)
The Road Atlas is a persistent multi-prop gallery. It must never collapse into a page dedicated only to the newest prop.

Before every gallery edit:
1. Fetch the latest `road-atlas/index.html` from the target branch and inspect the complete current gallery structure.
2. Preserve every existing prop family, card, description, renderer reference, variant, preview, link, filter, status, and archive note unless the user explicitly requests a change to that specific item.
3. Make an additive or narrowly scoped edit to the current page. Never rebuild the gallery from a one-prop review desk, a stale local copy, or memory.
4. Keep all props that have not yet been worked on in the active catalogue. They remain part of the working set even if their visuals are pending.
5. When a new design is approved, update only that prop's active card with its newest approved visual and metadata. Do not remove or replace the other props.
6. Preserve earlier iterations in the archive/history area and in Git history. Do not delete source files or branches as routine cleanup.
7. Never turn an existing visual reference into a generic placeholder. If a visual is missing or broken, preserve the card and report the issue rather than silently removing the reference.
8. Keep the states distinct: source/catalogue record exists; visual reference exists; concept approved for gallery; approved for game integration. One does not imply another.
9. After editing, compare the new gallery with the prior committed version and check that all unrelated cards, preview links, filters, navigation, and archive content remain.
10. Commit the gallery and workflow-document changes on the experiment branch, then verify the Pages deployment before claiming the live site changed.

### Asset card data to preserve
For each prop family, retain its name, environment/zone, category, renderer identifier, known variants, native dimensions when verified, current preview/source links, design notes, and separate catalogue/visual/approval statuses. Do not invent a visual capture: use a clearly labeled pending state only when no genuine visual reference is available.
