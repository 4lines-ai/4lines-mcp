# Architectural design principles

<!-- Generated from the canonical 4Lines architectural reference source. Do not edit by hand; run the skills generator to update. -->

Covers composition, room proportions, spatial hierarchy, daylight and orientation, and privacy gradients from the entrance to the night zone.

## Composition and spatial hierarchy

- Establish one clear organizing idea before placing walls: a central spine, an L around a patio, a bar along the main facade, or a compact core separating day and night zones.
- Give the day zone (living, dining, kitchen) the largest share, the longest facade frontage and the strongest connection to light, views or outdoor space; keep secondary rooms subordinate.
- Place spare area into the day zone and bedrooms in proportion, rather than stretching corridors, hallways or a standard bathroom.
- Align structural walls, partition lines and opposite door openings whenever practical so rooms feel calm, easy to build and visually legible.
- By default, a requested total area means BUILT area measured to the outer face of the facade walls; size the outer footprint first, then allocate interior rooms inside it. When the user explicitly specifies usable or net area (for example, "100 m2 usable"), honor that usable/net requirement instead of treating it as built area, and report both totals clearly. In plans with patios, terraces or excluded areas, state explicitly what each figure sums and distinguish requested area from measured area.

## Proportions and room shape

- Use rectangular proportions around 1.2 to 1.7 times longer than wide as a design criterion and target for habitable rooms, evaluating furnishing, usable frontage and real clear passage first rather than treating the ratio as a rigid pass/fail cutoff or guarantee.
- Bathroom figures are for a bathroom with its fixtures in a row, in a small or ordinary flat: 1.50 to 1.55 m wide is the usual width, and 1.40 m still works well for a second bathroom or a tight home; in a house it can be somewhat larger. Narrower, or a compact linear row down to 2.00 m long (down to 2.00 x 1.20 m clear interior) or slightly under 1.40 m wide is less practical, not invalid — explain what is sacrificed in clearance or fixture size. Judge furnishing, usable frontage and clear passage before the figure.
- Avoid gratuitous jogs, acute angles or tiny alcoves created by ad-hoc wall shifts; absorb leftover strips into an adjacent room, wardrobe niche or storage space.

## Daylight, ventilation and orientation

- Put living rooms, dining areas and bedrooms on exterior facade walls with genuine windows; place interior bathrooms, hallways, walk-in closets, storage and laundries toward the deeper core or party walls. In a detached house with facade to spare, a bathroom with its own window is better.
- When facade frontage is tight, keep habitable rooms shallow enough for daylight to reach the rear, and favor open or glazed connections from the kitchen to the day zone.
- Do not place a window in a party wall (medianera); mark party walls with `no_openings: true` and respect existing facade constraints on fixed footprints.
- When orientation is given in the brief, place the main day zone toward the best light and shelter bedrooms from excessive glare or street noise; when orientation is omitted, state your assumption clearly.

## Privacy gradients

- Sequence spaces from public (entry, living, dining) to semi-private (kitchen, study, guest toilet, patio) to private (bedrooms, bathrooms, en-suite, and the lobby or hallway that serves them when there is one).
- Avoid opening the front door directly onto a bedroom door or a bathroom interior; offer a brief threshold or a clean view toward the day zone while shielding private rooms.
- A bathroom normally does not open directly into a living room or dining area, and `validate_plan` warns when it does (`bath_opens_to_living`); in a very small flat it can be considered, or when the user asks for it. Do not force access to a bedroom or shared bathroom through another bedroom or bathroom.
- Keep an en-suite bathroom paired strictly with its own bedroom, and treat it as an en-suite only when the home has another bathroom reachable without crossing a bedroom.
