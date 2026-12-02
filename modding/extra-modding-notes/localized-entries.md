---
description: Your own texts for hints, menus and messages, or the game's replaced.
---

# Localized Entries

A localized entry is a text the game shows by its key, like a trigger's hint or a menu's label. A mod can add its own, or replace the game's.

## Adding a text

Add an entry to the `data` list of your `metadata.json`:

```
{
    "name": "My texts",
    "data": [
        {
            "type": "localizeentry",
            "name": "shield/custom_message_test",
            "value": "custom message text"
        }
    ]
}
```

* `name`: the text's key. Scripts and menus use it as they do the game's own: `#"shield/custom_message_test"`.
* `value`: the text.
* `fallback` (optional): with `true`, your text is only used when no loaded fastfile has that key. Without it, yours replaces the game's.

```
trigger sethintstring(#"shield/custom_message_test");
```

## Online

A text the host sends to the players (a trigger's hint, for example) also needs a `string` entry in the mod's cache, and every player needs the mod: see BGCache. A text that only the menus show doesn't need the cache.
