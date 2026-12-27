---
name: design-a-home
description: Lay out a new flat or house with the 4Lines connector. Use when the user asks for a floor plan of a home from a room program, a number of bedrooms and bathrooms, a total area in m2 or a footprint, or wants alternative layouts of a dwelling to choose from.
---

# Design a home

A home is drawn in three passes: the walls and the rooms, the doors, then the furniture. Each pass is checked with the server's own measurements before the next one starts, because a bathroom that is 0.70 m short is cheap to fix while it is still four walls and expensive once the flat is built around it.

## Order of work

1. **Read the brief and capabilities on demand.** Number of bedrooms and bathrooms, the total area, whether it is a flat or a house, the shape of the plot or footprint if there is one. Do not call `get_capabilities` automatically on startup: use `get_capabilities({ topic })` when you have a topical design or furnishing doubt, and full `get_capabilities` without `topic` when checking `server_catalog`, `plan_item_fields`, current catalogue dimensions or limits, or when the client does not expose `topic`. Use the requested area basis. Default to BUILT area measured to the outer face of the facade walls. If the user specifies usable or net area, use that target and report both totals.
2. **Create the draft.** `create_plan` returns a `plan_token` (the bearer credential for draft tools; pass the exact returned value and never substitute `plan_id`, `claim_url` or a placeholder) and the `claim_url` the user opens to see and save the plan.
3. **Draw the shell and the rooms.** Choose direct design or the solver per "Choosing direct design vs the solver" below (direct design is the default for a single new dwelling on a blank draft; on an existing plan or copy, make targeted edits instead of replacing geometry):
   - **Direct design (default):** `apply_plan_json` for the whole document in one call, or batched `add_walls` + `add_openings` + `set_room` by hand (especially if the client truncates large schemas). Partitions are 0.10 m by default and a facade is usually 0.30 m; `add_walls` with `parallel_to` + `at_m` gives a room the exact clear width you ask for. Before fixing the layout, weigh really different organizations and draw the one that suits this home: `references/spatial-planning.md` for choosing it, judging its circulation and reading each measure, `references/architectural-design.md` for composition, proportions, daylight and privacy.
   - **`solve_program` (optional, single-storey residential only):** describe the rooms with an area band each and how they connect (`adjacency_graph`), with `boundary_polygon` (counter-clockwise, in meters) when the footprint is fixed and/or two alternative programs (they work together) to explore two circulation patterns. The engine returns up to 6 variants as one contact sheet with each room's area, `recommended` and `recommendation_blockers`; after `apply_variant`, re-read room IDs when multiple rooms share the same type because program-ID preservation is guaranteed only for unambiguous matches (both `apply_plan_json` and `apply_variant` replace the plan geometry; 3 solves per plan per day).
   - **Zone studies (before interior partitions):** sketch zone boundaries with `add_zone_lines`, place zone labels with `set_zone`, and remove obsolete zone anchors with `delete_zone`.
   Either way, follow `references/dwelling.md`: it is the rule set the engine and the server check against.
4. **Label every room.** `set_room` with the closed `label_key` list (`entry`, `hallway`, `ldk`, `full_bathroom`, `master_bedroom`...); `custom_name` carries the user's own wording. One name per enclosed space; an open living-dining-kitchen is one `ldk`.
5. **Doors and windows.** `add_openings` with `opens_into` (or nothing) and the server hangs each door into the room it serves; `hang_doors` hangs new doors once the rooms are labelled. Which leaf (hinged or sliding) follows `references/doors.md`.
6. **Check the bones and reconcile the brief before furnishing.** `validate_plan` (text, cheap; with `include_preview: true` it also returns the drawing, with the short codes and a grid in meters, for your bounded 2 to 3 round visual review loop), then `describe_plan` to read every room with its area, its doors and how it is reached from the entrance, with the totals to compare with the brief in `plan` (`built_m2`, `useful_m2`, `outdoor_m2`), or `get_plan` when you need the full raw plan data. Empty validation findings mean the plan passed the checks listed in `checks_run`, not full brief compliance: reconcile room counts, uses, `plan_summary`, `absorbed_rooms`, `moved_anchors`, `unplaceable_rooms` and `unnamed_areas` against what the user asked for, and report any unmet requirement or unresolved constraint even when no fix fits within the brief. `measure` with `kind: "route"` and `from: "entrance"` walks to a room the way a person does and names the narrowest point; send `min_width_m` only in a second call, to check a clear width the brief requires. Fix what the findings name, and validate again.
7. **Furnish.** Follow the `furnish-a-room` skill: `design_kitchen`, `design_bathroom`, `design_bedroom` and `design_living` lay out a whole room in one call each, and each answer's `summary` is that room in one line for the user.
8. **Self-critique, frame and show it, once.** After furnishing, run the preview check and review the plan against `references/design-critique.md`. `place_camera` inside the main room, looking across it (adjust its position or aim with `move_camera`, or remove a spare camera with `delete_camera`; cameras are where the user renders from in the editor), one `view_plan` with `annotate: []` for the final look (see `references/design-presentation.md`), and give the user the `claim_url` when the draft is unclaimed and claimable.

## Choosing direct design vs the solver

- **User intent and existing work come first.** If the user only asks for diagnosis or comparison without write permission, leave the plan untouched: on a new blank single-storey residential draft `solve_program` can compare options server-side without changing geometry (stopping before `apply_variant`), whereas on an existing plan, a direct-design request or a non-residential/multi-storey brief keep the original read-only and ask for explicit authorization before modifying it or creating a copy. When editing an existing plan, copy or remodel is authorized, read it and make targeted edits rather than replacing geometry.
- **Respect an explicit method.** If the user asks for direct design, design directly. If the user asks for `solve_program` on a single-storey residential brief, run it. If the user asks for `solve_program` on a non-residential or multi-storey brief, explain that the solver covers single-storey dwellings only and design directly.
- **Comparing alternatives is not replacing the plan.** Asking for alternatives or calling `solve_program` does not authorize replacement. Stop before `apply_variant` when asked only to compare, and call `apply_variant` only after the user chooses an option or explicitly delegates replacement.
- **Single-proposal default.** For one new single-storey dwelling on a blank draft (including room-list briefs, singular dwellings, patios or irregular footprints), direct design is preferred when you can plan and check the geometry (stronger at high or maximum reasoning effort; when reasoning effort is unknown, treat it as neutral and never guess or interrogate the user about subscription tier or settings).
- **When to pick `solve_program`.** Use it to compare multiple quick residential alternatives, for explicit optimization, or as a fallback when direct design cannot resolve the program or when full verification is not possible.
- **Close loose walls before switching.** An `open_boundary` warning means endpoints do not meet yet (endpoints snap together within 0.01 m); add or move the closing wall first instead of jumping straight to `solve_program`.

## Interactive viewer and previews

- On hosts that show interactive apps, every `view_plan` call adds another viewer card to the conversation, and a viewer already open follows the plan's saved changes live.
- The picture of `validate_plan` is for you: the user does not see it. End an answer that draws or changes a plan with one `view_plan` with `annotate: []`, which is what shows it to them.
- Use `validate_plan` with `include_preview: true` to inspect the drawing along the way in a bounded 2 to 3 round visual review loop without opening another viewer card, and reserve `view_plan` for meaningful milestones, close-ups (`room_id` or `box_m`), renovation phase views and the final look (see `references/design-presentation.md`).
- Inspect the rendered preview honestly: do not claim a preview looks clean if a preview was not requested, failed to render, or was not returned by the client — state clearly what was and was not checked visually.
- **Render previews require explicit consent:** When the connected profile exposes photorealistic render previews and a camera exists, you may offer one, and run it only if the user asks or accepts — never auto-run a render while validating or editing.

## Defaults

- Interior door leaf 0.80 m (at least 0.80 m for the entrance); windows 1.20 x 1.20 m with a 0.90 m sill unless the brief says otherwise.
- A hallway about 1.00 m clear is usual; 0.90 m is the minimum, for a tight home, and under it `validate_plan` warns, as it does for the clear floor in front of a door.
- A separate entry and a hallway are each optional in direct design: choose the circulation that suits the brief (see `references/spatial-planning.md`). A `solve_program` room program has its own rules.
- Bathroom widths (for a bathroom with its fixtures in a row, in a small or ordinary flat: 1.50 to 1.55 m wide is the usual width, and 1.40 m still works well for a second bathroom or a tight home; in a house it can be somewhat larger).
- Spare area goes to the day zone and the bedrooms, in proportion, not to corridors or to stretch a bathroom.

## What a good result looks like

- `validate_plan` with no warning left, or only findings that are explained to the user.
- `describe_plan`: every room `reachable` from the entrance, no bedroom or bathroom reached only by crossing another bedroom or bathroom, and no `unnamed_areas` that should be a room.
- Rooms near their usual size from `references/dwelling.md`, about 1.2-1.7 times longer than wide, and the total close to the requested target on the same basis: `describe_plan` gives `built_m2` (to the outer face of the facade; in a draft, without terraces or patios) and `useful_m2` (the indoor rooms, inside the walls). The `area_reading` in `solve_program` reports built area too.
- Short routes from the entrance, a large room crossed along one side, any hallway ending in a room, and an organization that answers this brief and not a stock type.
- The user has the drawing and the link.

## Design principles behind the rules

The rules in `references/` are the ones the 4Lines server applies, in its own words. The principles that matter most when laying out a home:

- No long corridors: layouts leaning modern, laid out as Neufert would, or better.
- Where space has to be optimized, circulation and routes are as short as possible; with generous space, use it and keep everything in balance.
- Draw with architectural quality: usual measures, and the minimum ones only where the home is tight.
- The rules describe the common case; another arrangement that serves the brief better is welcome, once checked on the plan.
- For a home of X m2, assume X m2 BUILT, outer walls included. An explicit usable or net area takes precedence.
- For a narrower bathroom, verify fixture sizes and clearances and explain the trade-off.
- Rooms can be large, but in proportion to one another.
- When the day zone cannot take three separate zones, the dining table goes with the kitchen.

## When your client exposes a subset of tools or arguments

- Use only the tools and arguments advertised in your active client schema; never invent unadvertised parameters or pretend an unexposed tool ran.
- If `get_capabilities` does not expose `topic`, call `get_capabilities` without `topic`.
- If `describe_plan` or `measure` is absent from the client, explain honestly what `get_plan`, `query_plan` and `validate_plan` cover (stored geometry, filtered element lists/free wall runs, and rule findings) without promising equivalent route-width, clearance or reachability measurements.
- If a calculation or edit cannot be done reliably with the exposed tools or arguments (for example if `unit` is missing on `set_room` or `set_zone`), state the limitation clearly instead of approximating silently.

## References

Load these files on demand only when resolving a specific doubt — do not bulk-load all references up front.

- `references/dwelling.md`: circulation from the front door, standard room sizes, minimum passages, the circulation rules of a room program and what the total area measures.
- `references/doors.md`: hinged or sliding, which way a leaf opens, and what the room composers may change in a door or a window.
- `references/architectural-design.md`: composition, room proportions, spatial hierarchy, daylight and orientation, and privacy gradients from the entrance to the night zone.
- `references/spatial-planning.md`: how to choose the organization of a home and judge its circulation, which measure to draw with, and how to check the result with the server's readings.
- `references/design-critique.md`: critical architectural review beyond `validate_plan` — program compliance, proportions, circulation, privacy, dead corners, furniture usability, daylight and acoustic separation — aligned with 4Lines doctrine.
- `references/design-presentation.md`: the bounded 2 to 3 round visual review loop using `validate_plan` with `include_preview: true`, reserving `view_plan` for presenting or zooming, views and annotations, and delivering a clear summary.
