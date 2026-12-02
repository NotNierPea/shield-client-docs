---
description: Another asset in place of the one the game asks for.
---

# Asset Redirects

A redirect swaps an asset's name: when the game asks for one asset, it gets another one instead.

## The redirect section

Add a `redirect` list to your `metadata.json`. The Shield support mod uses one to show its own loading spinner:

```
{
    "name": "redirect test",
    "redirect": [
        {
            "type": "image",
            "origin": "t7_menu_loadingspinner_flipbook",
            "target": "loading_shield"
        }
    ]
}
```

* `type`: the asset type's name, such as `image`, `material`, `xmodel`, `weapon` or `fx`. A wrong one shows `without a valid type` in the log.
* `origin`: the name the game asks for.
* `target`: the asset it gets. It has to be loaded, by a fastfile or by a mod.
* Both can be `hash_<hex>`, for an asset only known by its hash.

Redirects apply to your mods' own assets too: the name is swapped before anything is looked up.
