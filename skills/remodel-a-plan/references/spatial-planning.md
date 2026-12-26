# Spatial planning and circulation

<!-- Generated from the canonical 4Lines architectural reference source. Do not edit by hand; run the skills generator to update. -->

Covers how to choose the organization of a home and judge its circulation, which measure to draw with, and how to check the result with the server's readings.

## Start from this home, not from a type

This sheet teaches how to judge a layout, not which one to draw. In direct design a separate entry, a hallway, bedrooms side by side, wet rooms back to back and an open day zone are common answers and none is a requirement; a `solve_program` room program has its own rules.

- Read what is fixed (the entrance, the lit facades, party walls, existing drains and shafts, the structure) and who lives there and how: in a flat, the entrance and the lit facade decide most of the organization.
- For a new home, weigh really different ways of organizing it before drawing, and draw the one that serves this household best. Do not repeat one dwelling type by habit.
- Rooms a little longer than wide are easier to lay out than square ones.
- On a remodel, apply this only to what the brief opens for change: a partition goes when it is unlocked and compatible with the remodel phase, the project constraints and the authorization in the brief.

## Circulation and routes

Circulation is the floor used only to get from one door to another. Where space has to be optimized, circulation and routes are kept as short as possible. With generous space, use it, and keep everything in balance, the rooms growing in proportion to one another.

- A hallway ends in a room, usually the main bedroom or a bathroom: it does not run on past the last door it serves.
- Group the doors: several doors around a small lobby need less floor than the same doors spread along a corridor.
- A route through a room is still circulation. A large room such as a living-dining-kitchen is better crossed along one side, not between the sofa and the television or along the kitchen run, and it still has to take its furniture.
- Keep the circulation that gives something back: storage along it, light or a view at its end, privacy and quiet for the bedrooms. A gallery beside a patio, or an entrance hall that is a room in itself, is architecture and not waste.

## The answer changes with the home

- Compact home: the front door can open into the day zone, and the bedrooms off a small lobby or off the day zone itself. Bedrooms are usually reached without crossing the middle of the living room, and a very small flat can be the exception. A bathroom normally does not open directly into a living room or dining area, and `validate_plan` warns when it does (`bath_opens_to_living`); in a very small flat it can be considered, or when the user asks for it.
- Several bedrooms: privacy between day and night often justifies a hallway or a lobby, kept short. One circulation from the entry to every bedroom and bathroom without crossing the living room is the usual good answer, not the only one.
- Bedrooms together suit small children; apart, they suit teenagers, guests, a shared flat or work at home. Wet rooms share a wall when it costs the layout nothing.

## Measures: draw with architectural quality

Draw with architectural quality: use the usual measure, and go down to the minimum only where the home is tight, saying what is given up. A room drawn exactly at its minimum has nothing to give when the room beside it needs 10 cm.

- **Usual:** a hallway about 1.00 m clear; an interior door leaf of 0.80 m.
- **Minimum:** a hallway of 0.90 m, and 0.90 m of clear floor in front of a door. Under them `validate_plan` warns (`narrow_hallway`, on labelled, straight rectangular hallways; `door_landing_too_shallow`). Hallway width, landing depth and leaf width are three separate measures.
- **Brief requirement:** a figure the user sets, or a regulation the user names, outranks both; when it cannot be met, say so.

## Check it with the readings

- Walk the daily routes on the furnished plan, with the doors open: in with the shopping to the kitchen, from each bedroom to a bathroom at night, a guest to the toilet without passing the bedrooms.
- `describe_plan` shows how each room is reached from the entrance, and `measure` with `kind: "route"` gives the shortest way on foot: its `length_m`, the `rooms_crossed` and the `narrowest` point (leave `min_width_m` out; send it only to check a required width). Read where the narrowest point is before blaming the hallway: it is often a doorway.
- When comparing areas, use one construction state and count each space once; the areas of `entry` and `hallway` alone do not say how much floor goes to movement.
- Tell the user in one sentence what the main choice gained and what it gave up, with measured figures only.
