---
description: Names instead of hashes in GSC errors, and hash files for mods.
---

# Stack Traces and Hashes

The game shows a stack trace when a GSC error happens, but scripts only keep hashes of their names (functions, files, fields). Shield keeps a list of the names it knows, so the trace and other lookups can show names instead of hashes.

## Where the names come from

* The names in your mods' scripts are added on their own.
* `project-bo4/strings.txt` (format `string`) and `project-bo4/hashes.csv` (format `common`), when they're there.
* Hash files a mod lists in its `metadata.json` (below).
* `ShieldRegisterHash` from a script (see GSC/CSC Functions).

## Hash files in a mod

Add an entry to the `data` list of your `metadata.json`:

```
{
    "name": "hashes test",
    "data": [
        {
            "type": "hashes",
            "path": "hashes.txt",
            "format": "serious_compiler"
        }
    ]
}
```

`path` is from your mod's folder. `format` is one of these:

| Format             | Each line is                                     | Made by                                                                                     |
| ------------------ | ------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| `string`           | One name. Fast to edit, less exact.              | The format of [atian-cod-tools](https://github.com/ate47/atian-cod-tools)' GSC decompiler.  |
| `common`           | `<hash>,<name>`                                  | [GreyhoundPackageIndex](https://github.com/Scobalula/GreyhoundPackageIndex).                |
| `serious_compiler` | `0x<hash>, <name>`                               | Written by [serious' t8-compiler](https://github.com/shiversoftdev/t7-compiler) on its own. |
| `acts_gdb`         | A GSC debug file (`.gsc.gdb`), not lines of text | atian-cod-tools' compiler, with `-d`.                                                       |
