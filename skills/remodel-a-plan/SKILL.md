---
name: remodel-a-plan
description: Remodel an existing floor plan with the 4Lines connector. Use when the user describes, sketches or sends the plan of a flat or house that already exists and wants rooms joined, split, moved or resized, a kitchen opened to the living room, or a renovation drawn with what is demolished and what is new.
---

# Remodel a plan

A remodel starts from what is there. Draw the existing state first, exactly as given, then change it the way an architect would: interior partitions move freely, a facade does not move without the user's permission, and anything the user has locked stays where it is.

## Order of work

1. **Keep the original, if the user wants it.** When the user has a draft of this plan and prefers it stays as it is, copy it first with `duplicate_plan` and work on the copy; the copy keeps the same element ids. If they have not said and the change is large, ask once before copying.
2. **Draw the existing plan** on a draft (`create_plan`, with `height_m` when the storey is not 3.00 m), with the measures the user gives: `add_walls` (facade usually 0.30 m, partitions 0.10 m), `add_openings`, `set_room`. When the user describes a renovation, mark what exists today with `phase: "inicial"`, what comes down with `"derribo"` and what is new with `"nueva"` (the default); the editor then shows the initial state, the final state and demolition plus new work. A door bricked up (tapiar) is `"derribo"` on the opening of a wall that stays; one cut new in an existing wall (picar) is `"nueva"`. Furniture takes the same `phase` (a WC or a wardrobe that comes out is `"derribo"`), and so do the open-space dividers. A party wall (medianera) takes `no_openings: true`, and then no window goes into it. Where two rooms share one space without a wall (living room and entry), draw the line between them with `add_dividers` so each keeps its own name and area. Pillars are `pillar` (concrete or masonry, any size) or `pillar_h` / `pillar_i` (steel); one inside a wall is normal. A balcony door (balconera) is a window with `balcony_door: true`: no sill, 2.10 m high, and a way through to a terrace drawn as a room. A built-in wardrobe between two partitions is `add_furniture` with `kind: "wardrobe"`, `against_wall` and a point inside the gap, `built_in: true` (the server fits it once to the gap and says the width and depth it measured; a `depth_m` you send is kept, otherwise the niche depth, and anything deeper than the niche is cut to it; it does not follow the walls afterwards), plus `doors` and `leaves`; any wardrobe takes the depth measured on site. A service shaft (patinillo), a stair opening or a double height is an opening in the floor slab: `add_slab_opening` with two corners, on each level it crosses; never a piece of furniture.
3. **Dimension the survey, as a sketch is dimensioned.** When the user wants the existing state measured on the plan (a croquis acotado), put every dimension in one `add_dimensions` call with `view: "initial"`: `{wall_id, face: "exterior"}` for each facade, a `chain` along a facade through the jambs of its windows, `{from, to}` with a room id as `face` for the clear width and depth of each room (`"interior"` only works on a wall with the outside on one side), and `{opening_id, face}` for each opening. A dimension tied to a wall or an opening follows it. Put what was measured on site in `text` ("E 2,48 · V 2,22 · medido ___"); the response returns what each dimension really measures (`measured_m`), so compare the two instead of doing the arithmetic. A legend is `add_annotations`: numbered tags (without `text` they take 1, 2, 3...) and a text per entry beside the building; the outline of an area under works is a dashed closed polyline with `add_lines`. Check it with `view_plan` and `view: "initial"`: a dimension shows in the drawing it was made for.
4. **Read it before changing it.** `describe_plan` gives every room with its area, its doors and how it is reached from the entrance; `validate_plan` lists what already does not work; `view_plan` with `annotate: ["ids", "dimensions"]` shows the wall ids to refer to. Tell the user what the plan has before proposing what to change.
5. **Change it with the editing tools**, each with its own reach:
   - move a partition: `update_wall` with `move_m` + `towards` (the walls that die into it follow, and anchored doors and furniture keep their place along it);
   - remove a partition: `delete_wall`, then `delete_room` on the label it leaves without a space; take a door out with `delete_opening`, never by deleting its wall;
   - new partitions: `add_walls` with `parallel_to` + `at_m` for an exact clear width;
   - split or join an open space without building: `add_dividers` / `delete_divider`;
   - doors: `update_opening` to move, widen, re-hang or turn one sliding; `hang_doors` after the rooms are relabelled;
   - dimensions, lines and notes: `update_annotation` and `delete_annotation` by id.
   `references/dwelling.md` and `references/doors.md` are the rules the result is judged by.
6. **Furnish what changed** with the room composers (see the `furnish-a-room` skill), with `openings_policy: "keep"` when the user wants doors and windows left as they are.
7. **Check and show.** `validate_plan` and `describe_plan` again, `measure` with `kind: "route"` from the entrance to any room whose access changed, then one `view_plan` and the `claim_url`; `view: "demolition"` draws what comes down in yellow and what is built in red, as the editor does. Where Claude shows interactive apps, every `view_plan` call adds another viewer card to the conversation, and a viewer already open follows the plan's saved changes live; `validate_plan` with `include_preview: true` returns the drawing without a card.

## Defaults

- An interior partition can be moved or removed without asking; a facade wall needs the user's permission (for a bathroom row, `design_bathroom` takes it as `may_move_facade: true`, and its error carries `question`, the question for the user with the wall and the centimetres).
- A wall or an opening marked `locked` keeps its body and its place.
- A partition is not moved if it leaves a corridor under 0.90 m.
- A cramped day zone beside a dedicated entry or hall: removing that partition and the label it leaves is the right correction; say what was removed and what the day zone gained.

## What a good result looks like

- What the user asked for, and nothing else moved without being said.
- The final state passes `validate_plan`: no `room_unreachable`, no `room_only_through_private`, no `sealed_space_without_room`, passages of 0.90 m or more.
- Every change listed for the user in words of the trade: which wall moved and how much, which door changed, which rooms grew or shrank and by how many m2.

## Design principles behind the rules

The rules in `references/` are the ones the 4Lines server applies, in its own words; who calibrated them is in the plugin README. On remodelling:

- Walls may move to distribute the spaces better, in a non-substantial way. Square bathrooms work badly.
- If the living-dining-kitchen is too small, the entry can be removed and joined to the living room.
- An interior partition moves when it can, and not for a small toilet; no corridor is left narrower than it should be because of it.
- Windows are adjusted to the layout unless they are locked.

## References

- `references/dwelling.md`: circulation from the front door, standard room sizes and minimum passages. Read it before proposing a change.
- `references/doors.md`: hinged or sliding, which way a leaf opens, what the composers may change in a door or a window.
