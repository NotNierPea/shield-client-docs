---
description: Notes on Shield's mod features, one page each.
---

# Extra Modding Notes

Shield reads every mod in `project-bo4/mods`: a mod is a folder with a `metadata.json` in it. Each of Shield's mod features has its own page here.

## Pages

| Page                                                  | What it covers                                                                              |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| [Console Commands](console-commands.md)               | `reload_mods` and the other commands for working on mods.                                   |
| [String Tables](string-tables.md)                     | Your own CSV tables, with a type for each column.                                           |
| [Localized Entries](localized-entries.md)             | Your own texts, or the game's replaced.                                                     |
| [BGCache](bgcache.md)                                 | Caching what the host and the players have to share.                                        |
| [Asset Redirects](asset-redirects.md)                 | Another asset in place of the one the game asks for.                                        |
| [Weapon Def Editing](weapon-def-editing.md)           | Changing any weapon's fields from `metadata.json`.                                          |
| [GSC/CSC Functions](gsc-csc-functions.md)             | Shield's script functions: JSON saves, debug drawing, keys, hashes, dvars, HUD and logging. |
| [BO3 HUD Elements](bo3-hud-elements.md)               | BO3's script HUD elements in BO4 GSC, for every mode and coop.                              |
| [Stack Traces and Hashes](stack-traces-and-hashes.md) | Names instead of hashes in GSC errors, and hash files for mods.                             |
| [Lua JSON Commands](lua-json-commands.md)             | Reading and writing JSON files from Lua.                                                    |

## metadata.json at a glance

```
{
    "name": "My mod",
    "enabled": true,
    "priority": 0,
    "data": [],
    "cache": [],
    "redirect": [],
    "weapons": {}
}
```

| Key        | What it is                                                                                                                                                                                    |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`     | The mod's name, for the log. The folder's name when left out.                                                                                                                                 |
| `enabled`  | `false` skips the mod. `true` when left out.                                                                                                                                                  |
| `priority` | The order mods are read in: lowest first, then by folder name. `0` when left out.                                                                                                             |
| `data`     | The files the mod adds: scripts and Lua (see Scripts and Lua), string tables, localized entries and hash files. An entry with `"ignore_error": true` doesn't count as an error when it fails. |
| `cache`    | See BGCache.                                                                                                                                                                                  |
| `redirect` | See Asset Redirects.                                                                                                                                                                          |
| `weapons`  | See Weapon Def Editing.                                                                                                                                                                       |

When two mods add an asset with the same name, the one read first is used. When two mods set the same field of a weapon, the one read last wins.
