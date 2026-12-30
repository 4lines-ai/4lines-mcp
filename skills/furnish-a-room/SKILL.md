---
name: furnish-a-room
description: Furnish rooms of a floor plan with the 4Lines connector. Use when the user asks to furnish a plan, or to lay out or redo a kitchen, a bathroom, a bedroom or a living-dining room, or to place, move or resize furniture.
---

# Furnish a room

Four rooms have a composer on the server that lays the whole room out in one call, to the rules in `references/`: `design_kitchen`, `design_bathroom`, `design_bedroom` and `design_living`. They measure the room, pick the walls and do the arithmetic, and what comes out is ordinary furniture that can still be moved (`move_furniture`), resized or edited (`update_furniture`) or removed (`delete_furniture`). Everything else (a study, a laundry, a single shelf, a piece the catalogue does not have) is placed with `add_furniture`.

## Order of work

1. **Find the rooms.** `query_plan` with `{"filter":{"kind":"room"}}` lists every room with its id, area, size and the doors and windows on its walls. `describe_plan` reads the same rooms with how each is reached from the entrance, and `get_plan` returns the full plan JSON when exact stored coordinates are needed.
2. **Respect layout scope, then lay out each room with its composer**, passing `in_room`:
   - **Furnish-only scope:** When the user asks only to furnish an existing layout (or keep the layout fixed), preserve partitions, doors and windows by passing `openings_policy: "keep"` to the room composers whenever available; if `openings_policy` is unavailable or a piece does not fit without moving a wall or opening, propose the layout change and wait for explicit authorization instead of executing wall or opening moves. On a new-home design or within an authorized remodel, normal small interior adjustments remain allowed.
   - kitchen or `ldk`: `design_kitchen`. Leave `shape` and `against_wall` out and the server chooses among a straight run, an L, a U, an island and a peninsula (in an `ldk` it splits the room into kitchen, dining and sitting zones first, and the kitchen is a straight run or an L); the answer says `shape_chosen` and why the others lost. In a kitchen or an `ldk` the dining table comes with it.
   - bathroom: `design_bathroom`, the linear row basin, wc, shower.
   - bedroom: `design_bedroom`. Leave `bed` out: the bed follows the room area.
   - living, living-dining or `ldk`: `design_living`, after `design_kitchen` in an `ldk` (a dining table already there stays and the sitting group goes round it).
   Calling a composer again REPLACES what it placed, so a second call with other arguments is how to change a room.
3. **Read what each call says.** `summary` is the layout in one line, written by the server for the user; `reasoning` lists the rules that decided it; `openings_adjusted` lists every door or window the composer re-hung or slid along its own wall; `walls_adjusted` any partition it moved; `warnings` what did not fit and by how much.
4. **Place and tune the rest** with `add_furniture`, to the rules in `references/furniture.md`: `against_wall` + `side` for anything that stands against a wall (the server does the wall-face arithmetic), `x`/`y` only for free-standing pieces. `measure` with `kind: "fits"` gives the places where a piece of a given size stands, with the `place_with` to send. To nudge a piece, `move_furniture` with `along_m` or `dx_m`/`dy_m`, relative to where it is; to change dimensions, design, phase or options without re-placing it, `update_furniture` (resizing a wall-flush piece keeps its back flush to that wall); to remove unwanted pieces, `delete_furniture`.
5. **Check.** `validate_plan` (with `include_preview: true` during your bounded 2 to 3 round review loop, see `references/design-presentation.md`); `measure` with `kind: "clearance"` on a piece or a door gives the free meters on each side; `view_plan` with `annotate: ["tags"]` writes the kind and size of every piece on the drawing, and with `room_id` it returns a close-up of one room.
6. **Show it.** One `view_plan` at the end, with `annotate: []`: it is what shows the furnished plan to the user.

## Interactive viewer and previews

- On hosts that show interactive apps, every `view_plan` call adds another viewer card to the conversation, and a viewer already open follows the plan's saved changes live.
- The picture of `validate_plan` is for you: the user does not see it. End an answer that draws or changes a plan with one `view_plan` with `annotate: []`, which is what shows it to them.
- Use `validate_plan` with `include_preview: true` to inspect the drawing along the way in a bounded 2 to 3 round visual review loop without opening another viewer card, and reserve `view_plan` for meaningful milestones, close-ups (`room_id` or `box_m`), renovation phase views and the final look (see `references/design-presentation.md`).
- Inspect the rendered preview honestly: do not claim a preview looks clean if a preview was not requested, failed to render, or was not returned by the client — state clearly what was and was not checked visually.

## Defaults

- Doors and windows: the composers may re-hang or slide them on the same wall when the layout needs it, and report it. In phased renovations the server automatically preserves `phase: "inicial"` walls, openings and furniture when composing rooms (mark existing furniture `phase: "derribo"` with `update_furniture` first when replacing it); still pass `openings_policy: "keep"` whenever doors or windows (including new ones) must stay untouched or when the brief is furnish-only.
- **Replacing `phase: "inicial"` furniture safely:** If a room composer returns `initial_survey_protected` because existing `phase: "inicial"` furniture blocks replacement and replacement is authorized, mark the existing piece `phase: "derribo"` with `update_furniture` first (on saved account projects, send both steps together in one atomic project batch with top-level `expected_revision`). On drafts, pass `expected_revision` on every write in the sequence: the `revision` read before marking `"derribo"`, the new `revision` returned by that mark when calling the room composer, and — if the composer fails (for example `bathroom_too_narrow`) — re-read with `get_plan`, confirm the piece ID, `"derribo"` phase and `revision` still match your own write, and restore `phase: "inicial"` with `update_furniture` passing that verified `expected_revision`. If `update_furniture` returns `revision_conflict`, stop and re-read — never automatically retry the rollback with someone else's newer revision.
- `design_bathroom` slides an interior partition by itself when a room is a few centimetres short; it touches a facade only with `may_move_facade: true`, after the user agreed. When only the facade can give the centimetres, its error carries `question`, the question for the user already written with the wall and the centimetres. `design_bedroom` moves a window on a plan it did not draw only with `may_move_windows: true`, after the user agreed; when a window stays over the headboard for that reason, the result carries `question`.
- No desk in a bedroom unless the user asked for one (`desk: true`).
- Dining table: sized to the room and the household (`seats` when the user said how many they are), not the small 1.50 x 0.90 one by default.
- The look: new pieces match the ones already in the plan. When the user asks for another, `design` with a set (`light`, `curved`, `platform`, `soft`, `wood`) in the composer dresses the room, `update_furniture` with `design` changes one piece (the catalogue lists the designs of each kind), and `furniture_id: "*"` with a set changes the whole level. Sizes and places stay.
- A studio (one room, several uses) is furnished piece by piece with `add_furniture`: the composers do not coordinate inside a single room.
- A built-in wardrobe (in a niche between two partitions) is a wardrobe with `built_in: true`: send `against_wall` and a point inside the niche, and the server fits it from the face of one partition to the face of the other, keeps a `depth_m` you send or takes the depth of the niche, and says what it measured. Under 0.30 m wide it is refused with the measure. It is then construction: it carries a phase like a wall and does not follow the walls when they move.
- In a renovation, every piece can carry `phase`: `"inicial"` (there today and stays), `"derribo"` (there today and removed, such as the bathtub that comes out) or `"nueva"` (arrives with the works, the default). `validate_plan`, all four room composers, and general or final-room `query_plan` calls (`free_runs` and `swing_read`) evaluate the **final state** and do not warn about elements marked `phase: "derribo"`; filtering `query_plan` by `filter.room_id` of an initial-only (`"derribo"`) room reads both `free_runs` and `swing_read` (`state: "initial"`, `fix: null`) in the **initial state**. `describe_plan` also lists initial-only rooms (keeping areas separated by construction state, where `from_entrance` reachability is final-only and may be `null`); `measure` `kind: "distance"` can measure to or from removed/boarded elements, whereas `clearance` rejects removed/boarded elements and `route`/`fits` reject initial-only rooms; `view_plan` draws `"derribo"` pieces in the `"initial"` and `"demolition"` views and not in `"final"`.

## What a good result looks like

- Every bedroom with its wardrobe, sized to the wall it occupies, 0.60 m clear in front of its doors.
- The bathroom row on the long wall with the shower stretched to the width, 0.70 m clear in front of the wc and the basin.
- A kitchen that turns the corner when the room offers one, the sink under the window, 1.00-1.20 m between facing runs.
- The sofa anchored and facing the focal point, 0.80 m kept on the routes between doors, the television 2.50-4.00 m from the sofa.
- `validate_plan` with no `door_swing_blocked`, `doorway_obstructed`, `furniture_overlap` or `furniture_front_blocked` left.

## Doctrine that looks like a defect and is not

- **A wardrobe behind the door is the rule, not a defect.** If it fits, wardrobes go BEHIND the doors: on the wall perpendicular to the door, on the hinge side, from the corner. The open leaf stands in front of the wardrobe fronts and the doorway and the wardrobe share the same floor, because nobody is in the doorway and at an open wardrobe at once. With the leaf fully open it can stand a few centimetres from the fronts; that is the design. Do not report that normal clearance. A favorable typological rule never silences a real physical collision (such as `door_swing_blocked`, `doorway_obstructed` or `furniture_inside_wall`): always report verified collisions.
- **A sofa in front of a window can be acceptable**, depending on the case. Tall pieces in front of a window (wardrobe, fridge, tall unit) are the fault.
- **Moving a door or a window along its own wall to make the room work is normal practice**, not a defect, unless the opening is locked; room composers report every change in `openings_adjusted`.

## Design principles behind the rules

The rules in `references/` are the ones the 4Lines server applies, in its own words. Their figures are exact and are not rounded:

- The linear bathroom: basin, wc, shower along the long wall with steps of 10 / 20 / 20 cm (2.40 x 1.40 m standard reference; for a bathroom with its fixtures in a row, in a small or ordinary flat: 1.50 to 1.55 m wide is the usual width, and 1.40 m still works well for a second bathroom or a tight home; in a house it can be somewhat larger). Check the actual fixtures and clearances in compact layouts.
- The bed by room area: under 8 m2 one bed, from 8 m2 two beds, from 10 m2 a double.
- The television wall stands 2.50 to 4.00 m in front of the sofa, measured from the television to the sofa opposite; a little less or a little more is fine.
- Kitchens: what is easiest to build and fit, covering the usual 95 % of kitchens.

## References

Load these files on demand only when resolving a specific doubt — do not bulk-load all references up front.

- `references/kitchen.md`: layouts and how they are scored, what is worked out on each wall, the dining table, and the length of the run.
- `references/bathroom.md`: the linear row, its steps and minimum sizes, the compact row, and the double basin.
- `references/bedroom.md`: the bed by area, the 2.60 m square, the headboard wall, and the wardrobe behind the door.
- `references/living.md`: the anchored sofa, the coffee table and routes, and the dining table.
- `references/doors.md`: hinged or sliding, which way a leaf opens, and what the room composers may change in a door or a window.
- `references/furniture.md`: what `add_furniture` works to for the pieces no composer places: bed sizes, the strip beside a door, clearances, the kitchen run, wall units, appliances, and tables with their chairs.
- `references/design-presentation.md`: the bounded 2 to 3 round visual review loop using `validate_plan` with `include_preview: true`, reserving `view_plan` for presenting or zooming, views and annotations, and delivering a clear summary.
