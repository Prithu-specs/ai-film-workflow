---
name: ai-film-workflow
description: Default Filmcraft workflow for planning, generating, reviewing, and handing over AI film productions. For narrative projects, begin with character-led storytelling and editorial direction, then build controlled assets, scene packets, continuity records, and short video clips.
---

# AI Film Workflow

Use this workflow by default to turn a story concept into a repeatable AI-film production system. Adapt the details to the user's film; do not assume any past project's characters, tools, world rules, models, or duration settings.

## Default narrative layer

For every narrative film, short film, screenplay, storyboard, or scene-based video project, use the narrative process below before building the production brief. It is the default story, direction, art, lighting, sound, and editorial layer for Filmcraft projects. Preserve the user's original moral, mythology, and premise unless they request a reinterpretation. Skip this layer only for a non-narrative deliverable such as a product demonstration, a factual explainer, a music visualizer, or a user-requested format with no characters.

### Build people before plot

For every principal character, establish:

- who they were before the film, their work or daily practice, and one private pressure;
- what they want in the immediate scene, what they will not say directly, and what they stand to lose;
- a visible behavior, relationship, object, or spatial habit that makes them legible without explanatory dialogue; and
- a choice that changes another character's options.

Write dialogue with an objective: seek information, protect status, test trust, avoid pain, make or refuse an offer, or change terms. Replace biography speeches with behavior, precise questions, interrupted actions, and consequences. Do not reduce a character to a moral lesson, helper, victim, or villain.

### Expand without padding

Add pressure and relationship, not repeated plot. Open with a principal character doing their work well; introduce the second with an active reason to enter that world; let another character expose a competing value through a credible offer or action; reveal history only when it changes the present choice; show a visible temptation, choice, and immediate cost; end with a changed relationship or practice, not an unearned rescue.

For an 8–10 minute short, use 8–10 distinct beats. Each adds new information, pressure, reversal, or consequence. Keep one core dilemma; do not add subplots simply to extend runtime.

### Make each scene a unified cinematic decision

For every scene, make these linked decisions:

| Role | Required decision |
| --- | --- |
| Writer | Character objective, subtext, turn, and consequence. |
| Director | Blocking, visible action carrying the beat, and reaction to withhold. |
| Art director | Objects, clothing, location condition, and biographical visual details. |
| Lighting | Motivated source, emotional contrast, time-of-day state, and readable shadows. |
| Sound and music | Dialogue priority, room tone, foley, silence, and the exact music entrance or absence. |
| Editor | Beginning state, cut point, needed reaction, transition handoff, and the information inherited by the next scene. |

A character's choice should alter blocking, prop ownership, sound, or the next cut. If it changes none of these, strengthen the dramatic action.

### Voice localization and accent continuity

Before selecting voices or generating dialogue/voiceover, read the script and canon to identify the country and region portrayed on screen, then identify the intended language and audience market. Base the voice accent on the story world and approved audience direction, not the production company's location, tool defaults, or the music style. If the story location or market is unclear and would change the accent choice, ask the producer before voice generation.

For English dialogue, use the English variety that fits the story and audience: for example, an Indian setting intended for English-speaking viewers can use Indian English accents; a US-market story can use US English accents. Keep narration, principal and supporting characters, pickups, and later scene batches consistent in that chosen variety. Make a deliberate character-specific accent exception only when the script or approved canon calls for it, and record that exception. Do not let voices drift between Indian and US English across scenes or batches.

Choose music independently from the dialogue accent. A film set in India may use Western, Indian, or another musical style when supported by the approved music brief; a Western score does not change the required voice accent.

### Dialogue-first music mix

Keep spoken dialogue and character vocalizations clearly intelligible above the score. Set music below the voices and duck it during dialogue; do not let a strong cue, transient, or sustained instrument mask words. Preserve the score's intended emotion while reducing its level where speech needs focus. Review the mix on speakers and headphones at ordinary listening volume. If a first-time listener cannot follow every line without effort, the mix fails and must be rebalanced before delivery.

### Edit as a second writing pass

Protect the character turn: select the performance where an objective is visible, enter once the objective is active, and leave after a choice changes a relationship. Cut on a decision, completed action, changed look, or purposeful sound bridge, never simply to add pace.

- Build an assembly with completed actions and room tone before score or transitions.
- Give each principal character reaction space when their choice changes the scene.
- Use silence after consequential disclosure or refusal; do not use music to label a character as good, bad, or redeemed.
- Track prop ownership, hand placement, wardrobe state, screen direction, eye line, lighting, dialogue joins, and lip sync across cuts.
- Before picture lock, confirm a first-time viewer can identify every character's want, the central choice, its cost, and the changed ending without narration.

Create an edit handoff with beat timing, cut-in and cut-out instructions, sound intention, final-frame handoff, captions, and a continuity checklist.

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

## Audio asset delivery and generation indexing — mandatory

Before handing dialogue, music, ambience, or SFX to a video tool, create one authoritative manifest with one row per source file: stable asset ID, scene, cue/type, character or purpose, exact filename, local source path, exact destination folder, and upload status. Keep the manifest, mixing note, and README/index in a clearly named project audio bundle. A ZIP is a convenience backup; it does not replace uploading the original files into the scene folders when the service supports individual files.

Upload each original file to the matching scene and type folder (Dialogue, Music, or Music and Sound/SFX). Check the destination folder after each batch and mark a row `uploaded` only when the exact filename is visibly present there. Record `pending`, `failed`, or `misfiled` honestly; do not infer success from a click, a queued upload, a ZIP, or a prior claim. Reconcile filename/count differences and remove accidental duplicate or wrong-scene copies only after confirming the correct copy exists.

Before each video generation, read the active script beat and select only its approved visual assets plus the exact dialogue, music, ambience, and SFX cues listed for that time range. Show or record the complete selected-asset inventory, filename, scene folder, timing, and approval state. Confirm that every required item is selected in the composer; an uploaded file is not automatically an attached generation reference. Stop if a required file, approved frame, or attachment proof is missing. Never substitute a similarly named file or invent a cue.

Immediately before submission, verify scene/beat, selected references and audio files, count, filenames, model, resolution, aspect ratio, duration, and displayed cost. After upload or generation, inspect the resulting folder/job state and update the manifest and ledger with observable evidence. Do not report completion until that verification is done.

## Paid-generation preflight hard stop

For this user's LIONKEY film, place this exact bold project-safety line at the very beginning and very end of every image/video prompt:
**Family-friendly stylised 3D animated feature still for viewers of every age. NO NUDITY OR SEXUAL CONTENT. NO HUMANS. This is an animated movie.**

[approved scene prompt and timed action go here]

**Family-friendly stylised 3D animated feature still for viewers of every age. NO NUDITY OR SEXUAL CONTENT. NO HUMANS. This is an animated movie.**

Repeat the line verbatim at both boundaries. This describes intended content; it does not bypass or guarantee acceptance by a provider's moderation system. The “NO HUMANS” constraint is specific to this film unless another project's producer requests it.

Immediately before a paid job, inspect the actual composer and record the exact approved visual-reference IDs and required dialogue/music/SFX filenames selected for that job, with beat timecodes. Project-folder presence or upload completion is not attachment proof. If exact dialogue lip sync is required, the approved dialogue recording must be attached to a provider input that supports it; prompt text and a generic Sound On control are not equivalent. If the selected route cannot accept the dialogue source, stop before spending and present an approved separate sync/edit path.

Read the prompt back from the composer, including both safety lines. Verify scene/beat, attachments, model/mode, resolution, aspect ratio, duration, output count, displayed cost, and authorized attempts. Missing or ambiguous evidence blocks submission. After dispatch, verify job ID/status. On moderation rejection, record the exact provider state and refund status; do not rephrase to evade the filter, auto-retry, or spend again without fresh approval.

## Prompt with fixed and variable blocks

Use a fixed continuity block for the immutable visual facts. Add a variable shot block for the specific action, camera, lighting, sound, and final-frame handoff. Attach the approved image or previous clip's final frame for any uniquely shaped character, hero object, landmark, or mechanism. State known failure modes as precise negative constraints.

Keep one physical action per generated clip. Use short, controlled clips—typically three to five seconds—as the default building block, adjusting only when the story and the selected model justify a different length.


### Reference-board and spatial-continuity check

Inspect each approved reference at full size before attaching it. Identify whether it is a single scene view or a contact sheet, multi-view board, map, inset, or collage. Do not attach a multi-view board as a shot reference. Select the exact approved view or make a deterministic pixel crop; never ask image generation to recreate an “exact” crop or location plate. If an inset or overlay blocks required geography, use an unobscured approved view or pause for direction rather than inventing the hidden area.

List the shot’s fixed spatial anchors and relative positions (such as canopy, buffet/table, hedge, building, gate, and character working position) in the continuity block. Keep those anchors and scale unchanged across the sequence. Before submission, verify the attached reference is the intended single view and the prompt locks its layout. After rendering, compare the actual output to the source and checklist; shifted, missing, duplicated, or invented anchors fail review.

## Protect continuity and credits

Confirm the exact model, aspect ratio, resolution, duration, credit cost, and batch size immediately before generation. Generate one controlled clip, review it against the approval criteria, then use its final state to define the next clip. Capture composition, character pose, object position/scale/material, world state, screen direction, lighting, ambience, foley tail, and music phrase after every approved clip.

When a result fails, identify the specific defect and change only the relevant reference or prompt block. Do not regenerate an entire scene because of a single failed clip. Keep rejected outputs recoverable until a replacement is approved unless the user explicitly requests permanent deletion.

## Edit and hand over

Edit approved clips first. Use sound bridges, score continuation, and lighting progression to make separate generations feel like one film. Preserve an approval and edit decision log. Deliver the current script, canon, asset inventory, scene packets, approved clips, project files, audio stems, captions, exports, and lessons learned so another creator can continue safely.
