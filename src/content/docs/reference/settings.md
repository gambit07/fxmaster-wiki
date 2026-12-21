---
title: Settings
description: User-facing FXMaster world and client settings, defaults, and performance considerations.
---

## Configurable settings



| Setting | Scope | Default | Purpose |
|---|---|---:|---|
| Enable Effects | Client | On | Enables effect rendering for the current user; changing it requires a reload |
| Enable Tooltips | World | On | Shows parameter descriptions in particle and filter configuration |
| Tooltip Direction | Client | Automatic | Positions parameter tooltips automatically or on a selected side of the control |
| Disable FXMaster Controls Button Highlighting | Client | Off | Hides active-effect highlights on the main FXMaster, Particle Effects, Filter Effects, and API Effects buttons. Sound Effects Manager still highlights during playback. |
| Include Foundry Grid in FX Stack | Client | Off | Allows FXMaster effects to appear over normal grid lines while controls remain above |
| Include Foundry Darkness/Fog in FX Stack | World | Off | Adds **Foundry Darkness/Fog** to [Manage Layers](../../regions/manage-layers/). Lighting and fog affect rows below it. Effects above it can appear over unexplored areas. |
| Apply Region Behaviors to Overhead Levels | World | Off | Allows multi-Level Region effects and suppression in overhead overlays |
| Enable FXMaster Debugging | World | Off | Writes FXMaster debug, warning, and error messages to the console |
| Disable Effects For Everybody | World | Off | Emergency world-level rendering override; changing it requires a reload |

## Client versus world scope

A **client** setting affects only the browser where it is changed. A **world** setting affects the shared world configuration and generally requires Game Master permission.

Players can disable local rendering without changing the scene definitions used by everyone else.

## Tooltips and grouped controls

**Enable Tooltips** controls help in the effect managers and Region sheets. **Tooltip Direction** defaults to **Automatic** on each client. The module settings keep their descriptions inline. When a switch exposes more controls, an outline groups the related settings. A dashed outline marks the focused slider.

## Performance-sensitive setting

**Apply Region Behaviors to Overhead Levels** can add Region masks and effect runtimes for visible overlays. Test it on representative maps and player hardware before enabling it world-wide.

## Stored module data

FXMaster and FXMaster+ also maintain hidden migration markers and feature data, including custom particle definitions, SoundFX rules, collapsed interface state, Water feature settings, and release state.

Do not edit hidden settings from the console except during a targeted repair with a known schema and a world backup.
