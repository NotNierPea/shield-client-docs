---
description: Caching what the host and the players have to share.
---

# BGCache

The game keeps a cache of what a level uses that the host and the players refer to by number: event strings, models, weapons, texts, effects and more. Something that isn't in it can't be passed between the host and the players. That includes the `eventstring` GSC sends to Lua (LUI), a custom model or weapon the host spawns, and a hint text.

The host and every player need the same cache, so every player needs the mod. Only what passes between them needs it: something used only in the menus doesn't.

## The cache section

The `cache` list of `metadata.json` adds entries as a level loads:

```
{
    "name": "Cache test",
    "cache": [
        {
            "type": "eventstring",
            "name": "custom_event_string_name",
            "mode": [ "mp" ],
            "map": [ "mp_seaside" ],
            "gametype": [ "tdm" ]
        }
    ]
}
```

* `type`: the kind of entry (see Types).
* `name`: its name.
* `mode`, `map`, `gametype`: when to add it, each one name or a list of names. The modes are `"mp"`, `"zm"`, `"wz"` and `"cp"`.

The entry is added when **any** of `mode`, `map` or `gametype` matches the level. The example adds it in every multiplayer level, on Seaside in any mode, and in every Team Deathmatch. An entry with none of the three is never added.

## Types

`vehicle`, `model`, `aitype`, `character`, `xmodelalias`, `weapon`, `gesture`, `gesturetable`, `zbarrier`, `rumble`, `shellshock`, `statuseffect`, `xcam`, `destructible`, `streamerhint`, `flowgraph`, `xanim`, `sanim`, `scriptbundle`, `talent`, `statusicon`, `locationselector`, `menu`, `material`, `string`, `eventstring`, `moviefile`, `objective`, `fx`, `lui_menu_data`, `lui_elem`, `lui_elem_uid`, `radiant_exploder`, `soundalias`, `client_fx`, `client_tagfxset`, `client_lui_elem`, `client_lui_elem_uid`, `requires_implements`.

## From GSC

```
PreCache(type, name);
ShieldPrecacheModel(model) -> bool;
```

* `PreCache` adds one entry while the level runs, by the type's name (or number). It's quick for tests, but doesn't work in multiplayer: use the cache section there.
* `ShieldPrecacheModel` works like `precachemodel()`, even after the level has started, for a model that's already loaded (a map's static models, for example). It returns whether it worked.

Both are GSC only.
