---
name: roblox-studio-standards
description: Rules for Roblox Studio MCP edits, edit-time baking, asset sourcing, frame-budgeted runtime code, and responsive UI.
---

# Roblox Studio Standards

- **Edit-Time Baking:** Do not run `Instance.new()` loops in `Script`/`LocalScript` on player join to build worlds, assets, or UI. Bake static hierarchies, templates, and `StarterGui` screens into the place file in Edit mode before Play.
- **Batched Luau Execution:** Do not send one-line `execute_luau` calls per instance. Run one self-contained multi-line Luau script per section, asset group, or UI screen in `"Edit"` DataModel mode, wrapped in `ChangeHistoryService:SetWaypoint()`.
- **No `.Source` in `execute_luau`:** `execute_luau` lacks `Network` capability and cannot set `Script.Source` or create executable scripts. Keep instance creation (`execute_luau` in Edit mode) separate from script edits (use MCP script tools or Script Sync).
- **Mesh Assets Over Block Assemblies:** Do not build characters, NPCs, creatures, vehicles, foliage, tools, or detailed props from many primitive `Part` blocks. Insert `MeshPart` assets and rigs via `search_asset`, `insert_asset`, `generate_procedural_model`, or `generate_avatar`, and clone templates from `ServerStorage`/`ReplicatedStorage` at runtime.
- **Frame-Budgeted Loops:** Do not rebuild geometry, mass-instantiate objects, or run heavy simulation/pathfinding in `RenderStepped` or unbounded `Heartbeat`. Use `CollectionService` tags, spatial queries, throttled server updates, and client `TweenService` interpolation.
- **Scale-Based UI:** Do not use hardcoded pixel offsets on `Frame`/`TextLabel`. Bake `StarterGui` UIs with `Scale` sizing/positioning, `UIListLayout`/`UIGridLayout`, `UIPadding`, `UICorner`, `UIStroke`, `UIScale`, a consistent palette, and clear type hierarchy.
