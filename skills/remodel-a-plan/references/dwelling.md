# Laying out a dwelling

<!-- Generated from the rules the 4Lines MCP server states. Each rule is the exact text the server states; do not edit by hand. -->

How the rooms of a home are arranged and sized: the circulation from the front door, standard room sizes, minimum passages, the circulation rules of a room program and what its total area measures.

These rules are word for word what the 4Lines server states in the places named under each one. The same list comes back from the server with `get_capabilities` and `topic: "dwelling"`.

## Rule 1

LAY OUT THE DWELLING AS NEUFERT WOULD, OR BETTER, leaning modern: start from the brief, who lives there, light and what is fixed, weigh different organizations and draw well-proportioned rooms for this home.

Stated in: `apply_plan_json`.

## Rule 2

WALK IT FROM THE FRONT DOOR, furnished: bedrooms and bathrooms are usually reached without crossing the middle of the living room (a very small flat can be the exception). To optimize space, keep circulation and routes short: group doors, and the hallway ends in a room (main bedroom or bathroom). Cross large rooms along one side; with generous space, use it in balance.

Stated in: `apply_plan_json`.

## Rule 3

Separate entry and hallway are each optional; bedrooms together or apart as needed, wet rooms back to back when it costs nothing, one door between two rooms.

Stated in: `apply_plan_json`.

## Rule 4

Rooms usually read well at 1.2-1.7:1 proportions; a longer room is not an automatic fault: check usability, daylight and layout before moving a partition (e.g. a gallery or kitchen-dining bar).

Stated in: `apply_plan_json`.

## Rule 5

EACH ROOM TO ITS STANDARD SIZE, minimum then usual: full bathroom (basin + wc + shower) 2.40 x 1.40 m, 1.50-1.55 m of width the one that works and about 1.70 x 2.80 when there is room — 5 m2 is already generous in a flat, a bathroom is never a tube; ensuite 3.5-6 m2; toilet 1.00 m wide, 3-4.5 m2; bedroom with its bed and wardrobe: a double 2.60 x 3.10 or 3.20 x 2.50, two singles 2.30 x 3.10 or 3.50 x 2.50, one single 1.40 x 3.10 or 2.10 x 2.50, usually 9-13 m2 and the master 12-18; kitchen 1.80 m wide, 8-14 m2; living-dining-kitchen 3.00 m wide, 22-45 m2; entry 1.30 m wide, 3-6 m2 on its own (6-8 above 120 m2); laundry 2.5-5 m2.

Stated in: `apply_plan_json`.

## Rule 6

Spare area normally goes to day zone and bedrooms in balance rather than empty corridors or a stretched bathroom, keeping circulation that earns its floor (storage, light, views, privacy).

Stated in: `apply_plan_json`.

## Rule 7

DRAW WITH ARCHITECTURAL QUALITY: usual measures (hallway ~1.00 m clear, door leaf 0.80 m), and minimums (0.90 m hallway or clear floor IN FRONT OF a door; validate_plan warns below it) only where tight. Drawing at the minimum leaves no 10 cm margin when an adjacent room needs it, eating the passage.

Stated in: `apply_plan_json`.

## Rule 8

validate_plan measures minimums; inspect layout and routes during editing with validate_plan (include_preview:true), describe_plan and measure, and show the user the finished plan with view_plan.

Stated in: `apply_plan_json`.

## Rule 9

CIRCULATION IS PART OF THE PROGRAM, and the server rejects the call (invalid_program, nothing spent) before the engine runs when it is missing. Three rules: (1) an "entry" room is REQUIRED as soon as the room bands add up, at their midpoints, to more than 25 + 15 x bedrooms m2 — only tighter programs may let the LDK absorb the entrance; give the entry 3-6 m2, or 6-8 above 120 m2. (2) Two or more bedrooms REQUIRE a "hallway" (3-6 m2) serving the night zone: bedroom and bathroom doors never open straight into the living space. (3) With two or more bedrooms, every bedroom and every full_bathroom needs an adjacency edge to the hallway (or to the entry).

Stated in: `solve_program`.

## Rule 10

Total BUILT area of the dwelling in m2, to the outer face of the facade walls. The engine does not size the envelope from it but from the room bands, or from boundary_polygon when one is sent; area_reading gives the built area of each variant against this figure.

Stated in: `solve_program.programs.area_total_m2`.

## Rule 11

Think in CIRCULATIONS and in the area you are distributing, always. When space is tight, circulation is what gets optimized: fewer dedicated halls, tighter passages, access straight into the day zone. With generous space, be generous. The doors an earlier layout left are a DRAFT, not law: while furnishing, sliding a door along its wall or flipping its swing to free the right wall for furniture is normal practice — bathrooms almost always need it.

Stated in: `get_capabilities.furnishing_guide.general`.

## Rule 12

Keep 0.90 m of clean passage; wardrobe or bench on the side clear of the door swing. When the dwelling is tight on area, the entry can open STRAIGHT into the living-dining-kitchen — the day zone absorbs the entrance instead of a dedicated hall. On a plan already drawn, when the day zone is cramped beside a dedicated entry or hall and the brief authorizes reworking unlocked interior partitions: in a phased renovation mark that partition phase:"derribo" with update_wall and update only affected final-state room labels (preserving the initial survey and its hosted openings); on an unphased plan or drawing correction use delete_wall and delete_room on the label left behind — report what changed and what the day zone gained. Propose partition changes outside the brief without executing them; a FACADE wall or locked element always requires explicit permission.

Stated in: `get_capabilities.furnishing_guide.entry`.
