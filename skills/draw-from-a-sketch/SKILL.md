---
name: draw-from-a-sketch
description: Turn a hand-drawn sketch, a photo or a picture of a floor plan into an editable 4Lines plan. Use when the user sends an image of a plan (a sketch on paper, a page of a notebook, a printed or scanned plan, a screenshot) and wants it drawn, traced or passed to a plan with its dimensions, its doors and its furniture.
---

# Draw a plan from a sketch

The picture is the brief. The plan has to be the one on the paper, with its measures, its doors and its names: draw what is there, say what could not be read, and leave improvements for when the user asks for them.

## Order of work

1. **Read the picture once, in order.** First the whole, then one enlarged crop per side with its dimensions, not one crop per figure. Come out of it with a list: every written dimension by side and chain; the rooms with their names as written; each door (its wall, its hinge side, the way it opens), each window and each passage without a leaf; stairs, furniture, scale bar, north and notes. Draw as soon as the outline and the partitions are clear: a wrong detail is cheaper to correct on the plan than to look for again in the picture.
2. **Settle the scale** with the first of these the picture has: written dimensions, a scale bar, squared paper whose square is known, one measure from the user. The figures give the unit away: 3500 is millimetres, 350 centimetres, 3.50 metres, 11'-6" feet (inputs stay in meters; `create_plan` takes `units: "imperial"` so that the plan reads in feet). With none of them, ask one question, the length of a facade; if the user does not know, take the interior doors as 0.80 m and say that every size is approximate.
3. **Make the figures agree.** A written dimension rules over the drawn proportion. A chain adds up to its total: when it does not, keep the total and the figures that appear twice, let the odd span take the difference, and write it down as a doubt. Look at where the ticks land to know whether a dimension runs to the outer face, the inner face or the axis of the wall; with no clue, overall dimensions are between outer faces.
4. **Straighten what the hand bent.** Walls run horizontal, vertical and in line with each other, unless the figures at both ends say otherwise or the slant is plainly meant: a chamfer, the edge of the plot. Thickness as written; otherwise facade 0.30 m and partitions 0.10 m, or a single one when the paper draws them alike.
5. **Draw it in one call** with `apply_plan_json` on a draft (`create_plan`): walls by their axis, half a thickness in from the outer face; openings; rooms with the names of the paper; and the furniture it shows, in its place and turned as drawn. On the way:
   - a door opens as the paper draws it, even outwards; one with two leaves is two doors side by side, and a passage without a leaf is a gap between two walls with a line of `add_dividers`, so that each room keeps its area;
   - a window keeps the default sill when the paper gives none: from 1.50 m up, the height the plan is cut at, it stops being drawn, and every window of the sketch has to be seen;
   - a built-in wardrobe says its `doors`, because without them it takes hinged leaves; a room without a name on the paper takes a plain one, and the user is told.
6. **Compare it with the picture** in one or two rounds of `validate_plan` with `include_preview: true`: the same outline, and the same number of rooms, doors and windows, each on its wall. A finding that comes from the paper (a tight passage, a door that opens outwards) is told, not corrected.
7. **Put the written dimensions back** when the paper has them: `add_dimensions` tied to walls and openings, one entry per figure with `from`, `to` and `direction`. The answer gives what each one really measures (`measured_m`): it is the best proof that the plan and the paper say the same.
8. **Show it and tell the doubts.** One `view_plan` with `annotate: []`, the `claim_url` when the draft is unclaimed and claimable, and a short list of what was not clear and what you decided, first what changes a measure (see `references/design-presentation.md`). From there the user corrects in one sentence. To furnish it or change its layout, the `furnish-a-room` skill and the `remodel-a-plan` skill.

## Interactive viewer and previews

- On hosts that show interactive apps, every `view_plan` call adds another viewer card to the conversation, and a viewer already open follows the plan's saved changes live.
- The picture of `validate_plan` is for you: the user does not see it. End an answer that draws or changes a plan with one `view_plan` with `annotate: []`, which is what shows it to them.
- Use `validate_plan` with `include_preview: true` to inspect the drawing along the way in a bounded 2 to 3 round visual review loop without opening another viewer card, and reserve `view_plan` for meaningful milestones, close-ups (`room_id` or `box_m`), renovation phase views and the final look (see `references/design-presentation.md`).
- Inspect the rendered preview honestly: do not claim a preview looks clean if a preview was not requested, failed to render, or was not returned by the client — state clearly what was and was not checked visually.

## What a good result looks like

- Someone puts the plan beside the paper and finds the same home.
- The written figures are met to the centimetre, and the ones worked out from the drawing are told as approximate.
- Nothing is there that the paper does not have, and what could not be read is said instead of guessed in silence.

## References

Load these files on demand only when resolving a specific doubt — do not bulk-load all references up front.

- `references/design-presentation.md`: the bounded 2 to 3 round visual review loop using `validate_plan` with `include_preview: true`, reserving `view_plan` for presenting or zooming, views and annotations, and delivering a clear summary.
