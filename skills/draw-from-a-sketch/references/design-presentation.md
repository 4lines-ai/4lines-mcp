# Visual review loop and presentation

<!-- Generated from the canonical 4Lines architectural reference source. Do not edit by hand; run the skills generator to update. -->

Covers the bounded 2 to 3 round visual review loop using `validate_plan` with `include_preview: true`, reserving `view_plan` for presenting or zooming, views and annotations, and delivering a clear summary.

## Bounded visual review loop (2 to 3 rounds)

- Limit internal self-review to 2 to 3 focused rounds using `validate_plan` with `include_preview: true`; do not loop indefinitely tweaking tiny offsets once the plan works.
- Round 1 (shell and openings): after drawing walls, rooms and doors/windows, run `validate_plan` with `include_preview: true` plus `describe_plan`. Fix any open boundary, missing room, blocked access, bad proportion or wrong door swing before furnishing.
- Round 2 (furnished plan): after running the room composers and placing remaining furniture, run `validate_plan` with `include_preview: true`. Apply the self-critique checklist to the actual rendered image and fix genuine defects in one clean batch.
- Optional Round 3 (targeted verification): run one final `validate_plan` with `include_preview: true` only if Round 2 made non-trivial geometry or furniture changes; confirm the fix landed cleanly and stop.
- Stop early after Round 2 when there are zero unresolved warnings, the brief is satisfied, and the rendered preview looks clean and legible.
- Inspect the actual image honestly: do not claim a preview looks clean if a preview was not requested, failed to render, or was not returned by the client — state clearly what was and was not checked visually.

## When to call `view_plan`

- On hosts that render interactive apps, every `view_plan` call adds a new viewer card to the conversation, while an already open viewer updates live as saved changes land.
- The user does not see the picture of `validate_plan`: an answer that draws or changes a plan ends with one `view_plan` with `annotate: []` (the clean drawing), also when a viewer is open further up in the conversation.
- Reserve `view_plan` for: (1) showing the user a meaningful milestone or the finished plan, (2) a close-up inspection of one complex room or zone via `room_id` or `box_m`, or (3) presenting distinct renovation views (`view: "initial"`, `"demolition"` or `"final"`).
- By default the picture carries the short code of each element (W3, F42) and a grid in meters: use a code wherever an id is asked for. When the codes would overlap only the walls carry theirs, and the answer says which families are missing: ask for one with `codes: ["furniture"]`, frame a room with `room_id`, or ask `query_plan` what is at a point. `annotate: ["tags"]` writes piece kinds and sizes; the final presentation view goes clean, with `annotate: []`.

## Views, annotations and cameras

- For renovation plans, check and present the states the user cares about: `"initial"` for the existing survey, `"demolition"` for what comes down and what is built, and `"final"` for the completed layout.
- For measured sketches or deliverables, place clean exterior and room dimensions with `add_dimensions` and brief numbered tags or notes with `add_annotations`, keeping each label in the view it was made for.
- A camera is a point of view saved with the plan, and a plan is complete without one. When the user wants the view of a room, `place_camera` puts it inside, aimed across the space, and `move_camera` adjusts it.

## Professional delivery

- Write in the user's language in clear, plain architectural terms; keep raw element IDs, internal coordinates and JSON payloads out of the visible answer.
- Summarize the essentials in one concise pass: layout approach chosen (direct design or ranked alternatives) and, for a new home, the main organization choice with what it gained and gave up, requested area versus measured BUILT and usable areas (explaining what each figure sums when patios, terraces or excluded areas are present), room-by-room highlights or changes (for remodels, which wall moved and which rooms grew or shrank), and how the plan meets the brief.
- Be transparent about any assumption you made (for example orientation or wall thickness), any requested item that could not fit as asked (absorbed or unplaceable rooms, tight clearances), or any tool check unavailable in the client.
- When delivering a claimable draft, close with one clear link using `claim_url`: it opens the draft in the 4Lines editor, live, where it can be saved to an account; to go on with the saved plan, connect with that same account; if working on a saved plan on an account session where a project link is available, share that link instead (never invent a link when none was returned).
