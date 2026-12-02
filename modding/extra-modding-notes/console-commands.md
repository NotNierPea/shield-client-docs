---
description: Console commands for working on mods.
---

# Console Commands

Type these in the game's console.

## Reloading mods

| Command                       | What it does                                                                             |
| ----------------------------- | ---------------------------------------------------------------------------------------- |
| `reload_mods`                 | Reads every mod in `project-bo4/mods` again: its `metadata.json` and the files it names. |
| `reload_mods_luireload`       | The same, then reloads the menus (LUI), so Lua changes show right away.                  |
| `reload_mods_lobbylaunchgame` | The same, then starts the lobby's game.                                                  |
| `reload_mods_killserver`      | The same, then shuts down the running server.                                            |

* They only work in the menus. In a game they print `can't load mods while in-game!`, because scripts can't be swapped while they run.
* `mods reloaded.` means every mod was read without a problem. `mods reloaded with errors, see logs.` means one wasn't: the console and `project-bo4.log` say which mod and why.
* A mod with `"enabled": false` in its `metadata.json` is skipped.

## Other commands

| Command                 | What it does                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------- |
| `reload_images`         | Reloads the replaced images, after you edit them or after `reload_mods` (see Custom Camos). |
| `weapondef`             | Shows or changes a weapon's fields (see Weapon Def Editing).                                |
| `readjson`, `writejson` | Read and write JSON values, for Lua (see Lua JSON Commands).                                |
