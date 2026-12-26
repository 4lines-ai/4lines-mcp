# 4Lines MCP

The 4Lines connector and its design skills, for Claude and any other assistant that speaks MCP. The server itself is hosted at `mcp.4lines.ai`; this repository holds the plugin that connects to it.

With it, your assistant draws architectural floor plans: it lays out a home, furnishes its rooms, remodels a plan you give it and reviews a plan the way an architect would. Four skills carry the order of work, the defaults and the design rules the 4Lines server applies.

The design rules in this package were calibrated with the help and collaboration of Sergi Pujadó Soler, Architect.

## Install

### Claude Code

```
/plugin install 4lines --marketplace 4lines-ai/4lines-mcp
```

Or in two steps: `/plugin marketplace add 4lines-ai/4lines-mcp`, then `/plugin install 4lines@4lines`. Once it is listed in the Claude directory, it is added on claude.ai and in Cowork from there.

### Codex

```
codex plugin marketplace add 4lines-ai/4lines-mcp
codex plugin add 4lines@4lines
```

### Other assistants

Add a remote MCP server (Streamable HTTP, no account or key) with this address:

```
https://mcp.4lines.ai/mcp/drafts
```

That is enough to draw. If your assistant also reads skills in the `SKILL.md` format, copy the folders in `skills/` to the place where it looks for them.

## Skills

| Skill | Use it when |
|---|---|
| `design-a-home` | The user wants a new flat or house: a room program, a total area, a footprint. |
| `furnish-a-room` | A room or a whole plan needs its kitchen, bathroom, bedroom or living room laid out. |
| `remodel-a-plan` | The user describes or sends an existing plan and wants it changed. |
| `review-a-plan` | The user asks whether a plan works, or wants its problems found and fixed. |

Each skill keeps the design rules in `references/`, word for word as the server states them. The same rules come back from the server with `get_capabilities` and a `topic` (`dwelling`, `kitchen`, `bathroom`, `bedroom`, `living`, `doors`, `furniture`).

These are design criteria for drawing with 4Lines. They do not replace the project of a qualified professional or the building regulations of each place.

## Use it

Ask your assistant for a plan in your own words: "a 90 m2 flat with three bedrooms and two bathrooms", "furnish this bedroom", "move the kitchen to the living room", "is this plan any good?". It draws on a 4Lines draft, checks the result with the server's own measurements, shows you the drawing and gives you a link to open the plan in the 4Lines editor, where you can keep editing it, save it to your account and render it.

Besides walls, doors, windows, rooms and furniture, a draft takes what a drawing for a client or a builder needs:

- **Dimensions** (`add_dimensions`): single dimensions and chained runs along a wall face, measured by the server, with the line where you ask for it.
- **Annotations** (`add_lines`, `add_annotations`): lines and texts on the drawing, edited or removed with `update_annotation` and `delete_annotation`.
- **Openings in the floor slab** (`add_slab_opening`, `delete_slab_opening`): a services shaft, a stair well or a double height, from 0.10 x 0.10 m; the plan reads them back in `slab_openings` and the drawing hatches them.
- **Renovation phases**: walls, openings and furniture carry a phase (there today, demolished, new), and `view_plan` draws the existing state, the demolition plan or the final state with `view: "initial"`, `"demolition"` or `"final"`.

## Connector

`.mcp.json` points at `https://mcp.4lines.ai/mcp/drafts`, the drafting tools of the 4Lines MCP server. It needs no account: each plan is an anonymous draft. Documentation: https://4lines.ai/mcp/ and, for Claude, https://4lines.ai/mcp/claude/

## Data

What your assistant sends to mcp.4lines.ai is the plan itself: walls, doors, windows, room names, furniture and cameras, plus the room program when the layout engine is used. An unclaimed draft lives on 4Lines servers for seven days, renewed every time a tool touches it; opening the link and saving the plan to a 4Lines account is what keeps it. The plugin runs nothing on your computer and stores nothing itself. Privacy policy: https://4lines.ai/legal/mcp-privacy

## Help and license

Questions and help: hello@4lines.ai. Released under the MIT License (see `LICENSE`).
