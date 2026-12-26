# roblox-studio-standards
<img width="1200" height="630" alt="before-after-skillpreview" src="https://github.com/user-attachments/assets/52a3f57b-88ab-4184-ad0d-a20306c5486a" />

> [!NOTE]
> **Left (Before):** Most objects and UI elements are generated at runtime, leading to missing UI, repetitive geometry, and visual/mechanical glitches.  
> **Right (After):** Pre-built, persistent Studio instances with clean proportions, varied environment assets, and properly scaled UI (`SHOP`).

An agent skill that gives AI coding agents a short set of rules for building Roblox experiences through the **Roblox Studio MCP server**. It keeps agents from falling into common anti-patterns, such as:

* Generating worlds at runtime
* Making one tool call per instance
* Building characters out of basic blocks
* Laying out UI in fixed pixels

## What the skill enforces

| Rule | Summary |
| --- | --- |
| **Edit-Time Baking** | Build static worlds, templates and `StarterGui` screens in Edit mode so they're saved in the place file. Don't generate them with `Instance.new()` loops when a player joins. |
| **Batched Luau Execution** | Send one self-contained, multi-line `execute_luau` script per section, asset group or UI screen in `"Edit"` mode, wrapped in `ChangeHistoryService:SetWaypoint()`. Don't send one-liners per instance. |
| **No `.Source` in `execute_luau`** | `execute_luau` lacks the `Network` capability, so it can't set `Script.Source` or create executable scripts. Create instances with `execute_luau` and edit scripts with the MCP script tools or Script Sync. |
| **Mesh Assets Over Block Assemblies** | Use `MeshPart` assets and rigs (`search_asset`, `insert_asset`, `generate_procedural_model`, `generate_avatar`) for characters, NPCs, vehicles, foliage and detailed props. At runtime, clone templates from `ServerStorage`/`ReplicatedStorage`. |
| **Frame-Budgeted Loops** | Keep heavy work out of `RenderStepped` and unbounded `Heartbeat`. Use `CollectionService` tags, spatial queries, throttled server updates and client-side `TweenService` interpolation instead. |
| **Scale-Based UI** | Size and position UI with `Scale` and layout objects (`UIListLayout`, `UIGridLayout`, `UIPadding`, `UICorner`, `UIStroke`, `UIScale`) instead of hardcoded pixel offsets. Use a consistent palette and a clear type hierarchy. |

The full rule text is in [`SKILL.md`](SKILL.md).

## Installation

Clone or copy this folder into your agent's skills directory. For example:

- **OpenCode:** `~/.config/opencode/skills/roblox-studio-standards/`
- **Claude Code:** `~/.claude/skills/roblox-studio-standards/`

```sh
git clone https://github.com/hypocalcemia/roblox-studio-standards.git ~/.config/opencode/skills/roblox-studio-standards
```

The agent finds the skill through the `name` and `description` frontmatter in
`SKILL.md`. To make sure it loads on every Roblox task, you can add a line like
this to your global agent instructions (for example `AGENTS.md` or `CLAUDE.md`):

```md
- Load and follow `roblox-studio-standards` for Roblox projects and Studio MCP sessions.
```

## Requirements

- An agent that supports `SKILL.md`-style skills (OpenCode, Claude Code or similar).
- Roblox Studio with the Studio MCP server connected, for the tools the rules refer to
  (`execute_luau`, `search_asset`, `insert_asset`, and so on).

## License

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

Copyright (c) 2026 hypocalcemia. Licensed under
[Creative Commons Attribution-NonCommercial 4.0 International](LICENSE).

- ✅ **Free to use** in your own projects, including Roblox games you publish.
- ✅ **Free to share, fork and adapt**, as long as you give credit and link back here.
- ❌ **No commercial use of the skill itself.** That means no selling it, bundling it
  into paid products, skill packs or courses, or offering it as part of a paid service.

If you want to use it commercially, open an issue to ask about permission.
