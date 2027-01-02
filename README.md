# 4Lines MCP

Architectural floor plans, drawn to scale by your assistant. It lays out a home from a list of rooms, furnishes it, remodels a plan you describe, and reviews one the way an architect would, with walls, doors, windows, areas and furniture that stay editable.

Ask in your own words, in any language:

- "Draw a 90 m2 apartment with three bedrooms and two bathrooms."
- "Furnish this bedroom." Or the kitchen, the bathroom, the living room.
- "Open the kitchen to the living room, and show me what comes down and what is new."
- "Is this plan any good?"
- "List my saved plans, open the ground floor of the beach house and make the main bedroom 40 cm wider."
- "Make a sheet of that floor at 1:50, with its dimensions, and give me the PDF."

You see each plan in the conversation, in 2D and 3D where your assistant shows interactive views, and you get a link to open it in the 4Lines editor.

The design rules in this package were calibrated with the help and collaboration of Sergi Pujadó Soler, Architect.

## What it works on

**Drafts, without an account.** A new plan starts as a draft that anyone can make: no sign-in and no key. It lasts seven days from its last use. Opening its link and saving it to a 4Lines account is what keeps it.

**Your saved plans, when you ask for them.** Your assistant then asks you to sign in to 4Lines. Signing in opens nothing by itself: you choose each plan, and whether it can be read or also edited, and you can take the permission back at any time. Edits go to the plan itself, they are in its version history, and a copy is one request away if you prefer to keep the original as it is.

Besides walls, doors, windows, rooms and furniture, a plan takes what a drawing for a client or a builder needs:

- **Dimensions** (`add_dimensions`): single dimensions and chained runs along a wall face, measured by the server.
- **Annotations** (`add_lines`, `add_annotations`): lines and texts on the drawing, edited or removed with `update_annotation` and `delete_annotation`.
- **Openings in the floor slab** (`add_slab_opening`, `delete_slab_opening`): a services shaft, a stair well or a double height.
- **Renovation phases**: walls, openings and furniture carry a phase (there today, demolished, new), and `view_plan` draws the existing state, the demolition plan or the final state with `view: "initial"`, `"demolition"` or `"final"`.
- **Sheets**, on a saved plan (`apply_drawing_operations`, `export_drawings`): a title block, views at a scale, symbols, legends, door and window schedules, and a PDF at real size. DXF files and some paper sizes depend on the 4Lines plan of the account.

This plugin does not create or retouch images with AI. The plans follow design criteria for drawing with 4Lines: they do not replace the project of a qualified professional or the building regulations of each place.

## Skills

| Skill | Use it when |
|---|---|
| `design-a-home` | The user wants a new apartment or house: a room program, a total area, a footprint. |
| `furnish-a-room` | A room or a whole plan needs its kitchen, bathroom, bedroom or living room laid out. |
| `remodel-a-plan` | The user describes or sends an existing plan and wants it changed. |
| `draw-from-a-sketch` | The user sends a hand sketch, a photo or a picture of a plan and wants it drawn with its dimensions. |
| `review-a-plan` | The user asks whether a plan works, or wants its problems found and fixed. |
| `work-on-a-project` | The plan is saved in the user's 4Lines account: read it, edit it, add a floor, draw its sheets. |

All but `work-on-a-project` keep the design rules they need in `references/`, word for word as the server states them. The same rules come back from the server with `get_capabilities` and a `topic` (`dwelling`, `kitchen`, `bathroom`, `bedroom`, `living`, `doors`, `furniture`).

## Install

### Claude

On claude.ai and in the Claude apps, connect 4Lines directly from the [Claude directory](https://claude.ai/directory/connectors/4lines). It works on any Claude plan, with nothing to configure.

### Claude Code

```
/plugin install 4lines --marketplace 4lines-ai/4lines-mcp
```

Or in two steps: `/plugin marketplace add 4lines-ai/4lines-mcp`, then `/plugin install 4lines@4lines`.

### Codex

```
codex plugin marketplace add 4lines-ai/4lines-mcp
codex plugin add 4lines@4lines
```

### Other assistants

Add a remote MCP server (Streamable HTTP) with this address:

```
https://mcp.4lines.ai/mcp
```

That is enough to draw, with no account or key. If your assistant also reads skills in the `SKILL.md` format, copy the folders in `skills/` to the place where it looks for them.

## Connector

The server is hosted by 4Lines at `mcp.4lines.ai`; this repository holds the plugin that connects to it. `.mcp.json` points at `https://mcp.4lines.ai/mcp/claude`. Documentation: https://4lines.ai/mcp/claude/ for Claude and https://4lines.ai/mcp/ for every assistant.

## Data

The plugin runs nothing on your computer and stores nothing itself. It has no scripts, hooks or keys: it is these texts and the address of the server.

**What your assistant sends to `mcp.4lines.ai`.** The calls it makes to the tools, never your conversation. In them travel the plan (walls, openings, rooms, furniture, cameras, dimensions, and the names and texts you or your assistant give them) and, when the layout engine is used, the list of rooms with their areas. On a saved plan, also what is drawn and written on its sheets, which can include the client, the architect or the address in the title block.

**What 4Lines keeps, and for how long:**

| What | How long |
|---|---|
| A draft | Seven days from its last use. Once saved to an account, the draft is deleted within seven days and the plan stays in the account |
| The copy of a plan shown in the conversation | Seven days |
| Layouts proposed by the layout engine | One hour |
| The answer to each change, so that a retry does not apply it twice | Up to 24 hours |
| An exported PDF or DXF file, and its link | 24 hours |
| Changes to a saved plan | In its version history, for the periods of the account |
| The permission you give on a saved plan, with the account and the application that has it | Until you revoke it, and about seven days more |
| A pseudonymized fingerprint of the IP address, only to count requests against the usage limits | One hour or one day |
| Technical logs of a 5% sample of requests: IP address, client, approximate location, address requested and result | Up to seven days |

**Who else receives it.** Your assistant gets back the plan, its images and its links, under its own privacy policy. Cloudflare hosts the server, its database, its files and its logs. Clerk handles the sign-in and does not receive your plans. The layout engine is run by 4Lines. The data is not sold and is not used to build profiles.

**Links work as keys.** Whoever has the link of an unclaimed draft can see it and save it, and whoever has the link of an exported file can download it for 24 hours, without signing in. Share them only with the people who should see them.

**Your saved plans.** Signing in tells the server which account is yours. With project names turned on in 4Lines, under Connected assistants, your assistant can also list the names and dates of your plans; their contents stay closed until you authorize each one. You review and revoke permissions in that same screen. Revoking stops new access, and does not delete what your assistant already received.

The full policy covers every address of the server, with the legal bases, the company responsible and how to exercise your rights: https://4lines.ai/legal/mcp-privacy

## Help and license

Questions and help: hello@4lines.ai. Released under the MIT License (see `LICENSE`).
