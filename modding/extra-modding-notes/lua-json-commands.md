---
description: Reading and writing JSON files from Lua.
---

# Lua JSON Commands

Lua can't read or write files itself, so Shield adds two console commands that do it. Lua runs them with `Engine[@"exec"]`, and `readjson` puts what it read in a dvar for Lua to read.

## The commands

```
readjson <dvar> <section> <key> <type> [default] [readonly] [file]
writejson <section> <key> <value> <type> [file]
```

* `section`: where the key is in the file. Subsections go with `/` (`lua/colors`), and `""` means the top of the file.
* `type`: `string`, `bool`, `int32_t`, `uint32_t`, `int64_t` or `uint64_t`.
* `default` (`readjson`): the value when the key is missing or of another type. `0` when left out.
* `readonly` (`readjson`): `true` by default. With `false`, a missing or bad value is written to the file as the default.
* `file`: the JSON file, from the game's folder. `project-bo4.json` (Shield's own settings) when left out.
* A value with spaces needs quotes.

## Examples

```
-- in project-bo4.json
Engine[@"exec"](Engine[@"getprimarycontroller"](), "readjson shield_username identity name string")
Engine[@"exec"](Engine[@"getprimarycontroller"](), "readjson shield_ui_color lua ui_color uint64_t 0")

Engine[@"exec"](Engine[@"getprimarycontroller"](), "writejson identity name test_username string")
Engine[@"exec"](Engine[@"getprimarycontroller"](), "writejson demonware ipv4 test_ip string")

-- in a file of your own
Engine[@"exec"](Engine[@"getprimarycontroller"](), 'readjson shield_enh_ZombiesMods "" ZombiesMods bool false false project-bo4/saved/server/EnhancementMain.json')
Engine[@"exec"](Engine[@"getprimarycontroller"](), 'writejson "" ZombiesMods 1 bool project-bo4/saved/server/EnhancementMain.json')
```

A file in `project-bo4/saved/server` or `project-bo4/saved/client` is one GSC or CSC can read and write too, with `ShieldFromJson` and `ShieldToJson` (see GSC/CSC Functions).

When a second copy of the game runs on the same PC, the `lua`, `sprays_gestures` and `unlock` sections of `project-bo4.json` are kept apart for it, in `project-bo4-2.json`.
