---
description: >-
  Shield's own script functions: JSON saves, debug drawing, keys, hashes, dvars,
  HUD and logging.
---

# GSC/CSC Functions

Shield adds these functions to the game's scripts. GSC runs on the host (the server), CSC on each player's own game (the client).

| Functions                                                                     | GSC | CSC |
| ----------------------------------------------------------------------------- | --- | --- |
| JSON: `ShieldToJson`, `ShieldFromJson`, `ShieldRemoveJson`, `ShieldParseJson` | Yes | Yes |
| 3D debug drawing: `Shield3DDrawText`, `Shield3DDrawLine` and the rest         | Yes | No  |
| Keys: `ShieldGetKey`                                                          | Yes | Yes |
| Hashes: `ShieldHashLookup`, `ShieldRegisterHash`                              | Yes | Yes |
| Dvars: `ShieldRegisterDVarName`                                               | Yes | Yes |
| HUD: `ShieldRegisterHudElem` and the rest                                     | Yes | Yes |
| Log: `ShieldLog`                                                              | Yes | Yes |
| Cache: `PreCache`, `ShieldPrecacheModel` (see BGCache)                        | Yes | No  |

## Saving data: JSON

```
ShieldToJson(name, value);      // saves value; with no value (or undefined) the file is deleted
ShieldFromJson(name) -> value;  // undefined when there's no file
ShieldRemoveJson(name);         // deletes the file
ShieldParseJson(text) -> value; // reads a JSON text, no file
```

* GSC saves to `project-bo4/saved/server/<name>.json`, CSC to `project-bo4/saved/client/<name>.json`. Each one only sees its own folder, and GSC's files are on the host's PC.
* `name` is up to 40 characters, without `/` or `\`.
* A value can be a number, a string, a vector, a hash, an array or a struct, up to 10 levels deep (not an entity). Vectors and hashes come back as vectors and hashes.
* `ShieldParseJson` turns JSON objects into structs and JSON lists into arrays.

```
stats = spawnstruct();
stats.kills = 10;
stats.best_round = level.round_number;
ShieldToJson("my_mod_stats", stats);

saved = ShieldFromJson("my_mod_stats");
if (isdefined(saved))
{
    ShieldLog("best round: " + saved.best_round);
}
```

## 3D debug drawing

Text and lines in the world, for testing. GSC only. They draw on the host's screen only.

```
Shield3DDrawText(text, origin_or_entity, scale = 1.0, color = (1, 1, 1), alpha = 1.0);
Shield3DRemoveText(text);
Shield3DClearTexts();

Shield3DDrawLine(name, origin_or_entity, scale = 1.0, color = (1, 1, 1), alpha = 1.0);
Shield3DRemoveLine(name);
Shield3DClearLines();
```

* A text is known by its own text: drawing the same text again moves it, and `Shield3DRemoveText` takes the text.
* A line goes from the middle of the screen to the point. `scale` is its width (at least 2). It is known by its `name`.
* With an entity instead of a point, it follows the entity. That entity has to be a living AI (a zombie, for example): the text or line goes away when the AI dies, and right away for any other entity.

```
zombie = getaiteamarray(level.zombie_team)[0];
Shield3DDrawText("target", zombie, 1.5, (1, 0, 0));
Shield3DDrawLine("to_target", zombie, 3, (1, 0, 0));
```

## Keys

```
ShieldGetKey(key) -> bool
```

`key` is a Windows virtual key code (`0x46` for F, `0x70` for F1). It returns true once per press, and only while the game window is in front. It reads the keyboard of the PC that runs the script: the host's, for GSC.

## Hashes

```
ShieldHashLookup(hash) -> string; // its name, if Shield knows it (else the hash)
ShieldRegisterHash(type, names...);
```

`ShieldRegisterHash` teaches Shield names, so lookups and script errors show them. `type` is 1 for asset hashes (`#"name"`), 2 for script names (functions, fields), or 0 for both. See Stack Traces and Hashes.

## Dvars

```
ShieldRegisterDVarName(name, description = "");
```

Adds a dvar's name and description to the console's list, so it can be found there.

## Shield HUD

A simpler HUD than the BO3 HUD Elements, drawn only on the PC that runs the script (the host's, for GSC). For a HUD every player sees, use BO3 HUD Elements.

```
ShieldRegisterHudElem(id, text = "", color = 0xFFFFFFFF, x = 0, y = 0, anchor_x = 0, anchor_y = 0, align_x = 0, align_y = 0, scale = 1.0);
ShieldHudElemSetText(id, text);
ShieldHudElemSetX(id, x);
ShieldHudElemSetY(id, y);
ShieldHudElemSetColor(id, color_vec) | ShieldHudElemSetColor(id, color_rgba) | ShieldHudElemSetColor(id, r, g, b);
ShieldHudElemSetScale(id, scale);
ShieldRemoveHudElem(id);
ShieldClearHudElems();
```

* `id` is a hash, like `#"my_counter"`. Registering the same id again replaces that element.
* `x` and `y` are in screen pixels, from the anchor.
* `anchor_x` and `align_x`: 0 left, 1 center, 2 right. `anchor_y` and `align_y`: 0 top, 1 middle, 2 bottom. The anchor is the point of the screen `x` and `y` start from; the align is which side of the text sits there.
* A color number is `0xAABBGGRR` (red in the lowest byte, an alpha of 0 is opaque). `r, g, b` are all numbers 0 to 1, or all 0 to 255.
* `scale` is at least 0.01.
* Hidden while the game is paused.

```
ShieldRegisterHudElem(#"my_counter", "Kills: 0", 0xFF00FFFF, -20, 20, 2, 0, 2, 0, 1.0);
ShieldHudElemSetText(#"my_counter", "Kills: " + kills);
```

## Log

```
ShieldLog(value);
```

Writes a string, number, vector or hash to the console and `project-bo4.log`, with `[ GSC VM ]` or `[ CSC VM ]` in front.
