---
description: Change any weapon's fields from a mod's metadata.json.
---

# Weapon Def Editing

A mod can change the fields of the game's weapons (clip size, ammo, damage, models, sounds and about 600 more) from its `metadata.json`, without a fastfile.

* The weapon is changed in memory: when its fastfile loads, and each time the mods are read.
* What a field held before is kept, so reading the mods again (`reload_mods`) first gives every weapon its own values back, then applies the edits.
* For online games, everyone in the game should have the same mod.

## The weapons section

Add a `weapons` object to your `metadata.json`: each key is a weapon, and its object holds the fields to set.

```
{
    "name": "Ray Gun edits",
    "weapons": {
        "ww_random_ray_gun3_zm": {
            "iClipSize": 999,
            "iMaxAmmo": 999
        }
    }
}
```

* The weapon's name is its asset's name, the one scripts give `getweapon()`: `ray_gun_zm`, not `ray_gun`. Use `weapondef` (below) to check it.
* Field names don't care about case (`iclipsize` works too).
* A field the weapon doesn't have, or a value that doesn't fit it, is skipped. The log says why, starting with `[weapondef]`.

## Finding fields: the weapondef command

The `weapondef` console command shows a loaded weapon's fields and what they hold:

| Command                             | What it does                                                       |
| ----------------------------------- | ------------------------------------------------------------------ |
| `weapondef ray_gun_zm ammo`         | Every field with `ammo` in its name, and its value.                |
| `weapondef ray_gun_zm iMaxAmmo`     | That one field.                                                    |
| `weapondef ray_gun_zm`              | Every field.                                                       |
| `weapondef ray_gun_zm iMaxAmmo 999` | Sets a field, for testing: it lasts until the mods are read again. |
| `weapondef reset`                   | Drops what was set from the console.                               |

The weapon has to be loaded (in the level, or in the menus for the frontend's weapons). Setting a field of one that isn't loaded is kept for when it comes in.

## Values

| Kind of field  | Value                                                                                                                                      | Examples                                   |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------ |
| Number         | A whole number (or `0x` hexadecimal), `true` or `false`. It has to fit the field: a field that can't be negative takes no negative number. | `"iClipSize": 30`, `"unlimitedAmmo": true` |
| Decimal number | Any number.                                                                                                                                | `"adsspread": 0.5`                         |
| Choice         | One of its names, or its number (see Choices).                                                                                             | `"weapClass": "PISTOL"`                    |
| Name           | A name, kept as its hash: sounds, texts, other weapons. `hash_<hex>` gives a hash directly.                                                | `"firesound": "my_fire_sound"`             |
| Asset          | The name of a loaded asset: a model, effect, image, material, rumble...                                                                    | `"worldModel": "my_world_model"`           |

A value can be written as a JSON number, `true`/`false`, or a string (`"30"` works like `30`).

### Assets

* The asset has to be loaded. If it isn't yet, the field waits, and is set when the asset comes in.
* Some asset fields are lists, with one asset for each variant of the weapon: `viewmodel`, `frontendmodel`, `worldModel`, `models_cd0`, `stowedmodel`, `clipmodel` and `images_cf8`, `images_d00`, `images_d08`. `"viewmodel"` sets all of them, `"viewmodel[1]"` only the second one.
* `weapondef <weapon> viewmodel` shows each one, and the type of asset a field takes.

### Fields without a name

The game has no name for some fields. They go by `var_<hash>`, as the game's dumps call them (`#hash_2e4a8800` works too), or by where they are in the weapon (`sound100`, `fx_bc8`, `image_c70`). Those are known to be the kind they say, but not what they do: `weapondef` shows what they hold, which helps.

## Choices

| Field                                                                                                                             | Names                                                                                                                                                                          |
| --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `sessionMode`                                                                                                                     | `ZOMBIES`, `MULTIPLAYER`, `CAMPAIGN`, `WARZONE`, `ALL`                                                                                                                         |
| `weapClass`                                                                                                                       | `RIFLE`, `MG`, `SMG`, `SPREAD`, `PISTOL`, `GRENADE`, `ROCKETLAUNCHER`, `TURRET`, `NON_PLAYER`, `GAS`, `ITEM`, `MELEE`, `KILLSTREAK_ALT_STORED_WEAPON`, `PISTOL_SPREAD`, `BALL` |
| `weapType`, `inventoryType`, `offhandClass`, `offhandSlot`, `lockontype`, `guidedMissileType`, `projExplosionType`, `gadget_type` | `weapondef <weapon> <field>` shows the value's name. A wrong name puts the whole list in the log.                                                                              |

## Example

```
{
    "name": "Weapon tweaks",
    "priority": 10,
    "weapons": {
        "ray_gun_zm": {
            "iClipSize": 40,
            "iMaxAmmo": 400,
            "iStartAmmo": 400,
            "playerdamage": 1500,
            "unlimitedAmmo": false
        }
    }
}
```

When two mods set the same field of a weapon, the mod read last wins. Mods are read from the lowest `priority` to the highest (0 when left out), then by folder name.
