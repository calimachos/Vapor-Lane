# Road Atlas — Prop Review Workflow

This guide records the working method established while revising Neon Rex for Vapor Lane. Read it before starting a new prop so the process stays consistent across sessions.

## Project purpose
Road Atlas is a developer-facing visual asset library for Vapor Lane roadside/environment props. It should help inspect assets, record design feedback, preserve approved directions, and prepare structured briefs for AI-assisted review.

## Established Neon Rex direction
- Asset: Neon Rex
- Environment: Vapor Lane
- Category: Dinosaur
- Renderer reference: `decoDino`
- Native design space: 400 × 214 px
- Working gallery version: Ghostwild V6
- Direction: mischievous but intimidating; retain some of the original goofy/innocent charm without becoming childlike.
- Key visual cues: hot-pink neon outline, dark body fill, cyan dorsal plates, hollow amber/yellow eye, restrained mouth and teeth.
- Readability priorities: jaw must sit naturally within the head/snout; teeth should read clearly without dominating; forelimb must look attached to the torso and read as an arm with a hand/claw; legs should remain distinct; preserve the original recognizable body proportions.
- V6 is the current gallery working direction. Do not silently replace it or treat it as a final in-game integration without explicit approval.

## Required workflow for each new prop
1. **Inspect the real source asset first.** Use the supplied original image and repository source. Do not rely on a text description alone when an image is available.
2. **Separate observations from proposals.** Describe what is actually visible before suggesting changes. Do not invent renderer behavior or undocumented technical constraints.
3. **Clarify the design intent.** Capture the user's own notes, desired personality, and review focus (e.g. silhouette, readability, polish, animation).
4. **Preserve identity.** Identify the strongest recognizable features and keep them unless the user explicitly wants a redesign.
5. **Iterate in focused passes.** Change a small number of related features per version. Avoid redesigning the entire prop when the feedback targets one area.
6. **Respect native dimensions.** Use the source's actual design space and aspect ratio. Do not stretch artwork to fit a preview. Always check both enlarged view and approximate gameplay size.
7. **Use the correct rendering medium.** If the original prop is procedural canvas/vector drawing, prefer revising the drawing code so it remains editable and consistent with the existing renderer. Use a raster image only when the project needs one or the user chooses that route.
8. **Compare against the approved reference.** Keep the original and current candidate available for comparison. Never assume a generated preview is approved.
9. **Approval gate.** Ask the user before calling a version approved or integrating it into the game. A gallery entry is not the same as replacing the live game renderer.
10. **Archive rejected iterations.** Keep the active gallery clean. Put discarded versions in a clearly labeled archive/history area rather than presenting them as current options.

## Feedback and review brief conventions
For every review, record:
- Asset name, environment, category, original filename (if known), renderer reference (if known), native dimensions (if known).
- User design notes verbatim or faithfully summarized.
- Tags and review focus.
- Current status: New / Under Review / Revision Needed / Approved / Archived.
- Separate **Observed** facts from **Suggested** changes.
- Include a short list of risks/tradeoffs and a concrete next pass.

The gallery's Review Desk stores notes locally in the user's browser. The **Copy AI Review Brief** action prepares a structured prompt for the user to paste into a ChatGPT conversation. It does not transmit data automatically. Export JSON to back up or move review notes between browsers/devices.

## Repository conventions
- Keep the main game renderer untouched during isolated concept work.
- Store gallery pages under `road-atlas/`.
- Use descriptive, versioned filenames for isolated experiments (e.g. `neon-rex-ghostwild-v6.html`).
- Keep one clearly identified working version in the gallery; link archived/rejected experiments separately.
- Commit source changes to the working experiment branch first. Verify the commit and the GitHub Pages deployment before telling the user a live page is updated.
- Do not claim a page is deployed merely because a commit succeeded.

## Session handoff checklist
At the start of a future prop session:
- Read this guide.
- Check the current Road Atlas page and current branch before editing.
- Identify the latest approved/working asset and its true source file.
- Confirm source dimensions and renderer reference from repository evidence.
- Ask only for missing essential information; do not make the user repeat details already documented.
- Keep the original game asset unchanged until the user explicitly approves integration.
