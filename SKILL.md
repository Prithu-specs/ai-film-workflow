---
name: ai-film-workflow
description: Plan, generate, review, and hand over AI film productions with controlled assets, scene packets, continuity records, and short video clips. Use for new films or when stabilizing an existing AI-video workflow.
---

# AI Film Workflow

Use this workflow to turn a story concept into a repeatable AI-film production system. Adapt the details to the user's film; do not assume any past project's characters, tools, world rules, models, or duration settings.

## Start with the project brief

Before paid generation, capture the premise, audience, runtime, delivery platform, emotional arc, technical target, budget, and deadlines. Separate binding references from inspirational ones. Turn ambiguous statements into observable facts such as materials, proportions, placement, colour, camera format, or exclusions.

## Establish the canon and assets

Create a short, versioned canon covering characters, world/location, key props, scale, materials, colour and lighting states, camera language, sound language, and known failure modes. Build and approve reference assets before creating scene video:

- Main characters: turnaround, movement states, costume/prop states, and identity-defining details.
- Supporting characters and creatures: silhouette, clothing, material, scale, and movement rules.
- Locations and hero objects: wide geography, close detail, story-state variants, and scale reference.
- Audio: motif, ambience, foley, transition, and silence rules.

Treat an approved reference as controlling. Do not replace it with a new interpretation unless the user authorizes a revised version. Keep exploratory, approved, active, superseded, rejected, and archived assets distinct.

## Convert the script into production units

Define the film, scene, beat, shot, and generated clip separately. Every scene needs a beginning state, change, ending state, emotional purpose, and approved assets. Use storyboards or a written shot list before expensive rendering. Each shot should include framing, one primary action, camera movement, duration, sound cue, and first/last-frame condition.

## Build a scene packet before rendering

For each scene, record:

- Story goal and world state.
- Required and excluded subjects.
- Exact approved reference bundle.
- Shot/clip plan and continuity handoff from the preceding clip.
- Music, ambience, foley, dialogue, transition-tail, and silence direction.
- Observable approval criteria.
- Model, format, duration, per-attempt cost, authorized attempt count, and approver.

Read [the reusable checklist](references/workflow-checklists.md) when creating a new scene packet, reviewing a clip, or closing a project.

## Prompt with fixed and variable blocks

Use a fixed continuity block for the immutable visual facts. Add a variable shot block for the specific action, camera, lighting, sound, and final-frame handoff. Attach the approved image or previous clip's final frame for any uniquely shaped character, hero object, landmark, or mechanism. State known failure modes as precise negative constraints.

Keep one physical action per generated clip. Use short, controlled clips—typically three to five seconds—as the default building block, adjusting only when the story and the selected model justify a different length.

## Protect continuity and credits

Confirm the exact model, aspect ratio, resolution, duration, credit cost, and batch size immediately before generation. Generate one controlled clip, review it against the approval criteria, then use its final state to define the next clip. Capture composition, character pose, object position/scale/material, world state, screen direction, lighting, ambience, foley tail, and music phrase after every approved clip.

When a result fails, identify the specific defect and change only the relevant reference or prompt block. Do not regenerate an entire scene because of a single failed clip. Keep rejected outputs recoverable until a replacement is approved unless the user explicitly requests permanent deletion.

## Edit and hand over

Edit approved clips first. Use sound bridges, score continuation, and lighting progression to make separate generations feel like one film. Preserve an approval and edit decision log. Deliver the current script, canon, asset inventory, scene packets, approved clips, project files, audio stems, captions, exports, and lessons learned so another creator can continue safely.
