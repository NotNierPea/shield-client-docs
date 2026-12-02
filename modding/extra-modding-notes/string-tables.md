---
description: Your own CSV tables, with a type for each column.
---

# String Tables

The game's string tables are "compiled": each cell holds a typed value instead of text. In [zm\_mansion\_weapons.csv](https://github.com/ate47/bo4-source/blob/main/gamedata/weapons/zm/zm_mansion_weapons.csv), for example (the table of the weapons a map loads), the weapon names are hashes.

Shield builds a table like that from a CSV file in your mod. The first row of the file gives each column's type.

## Adding a table

Add an entry to the `data` list of your `metadata.json`:

```
{
    "name": "My tables",
    "data": [
        {
            "type": "stringtable",
            "name": "gamedata/shield/test.csv",
            "path": "test.csv"
        }
    ]
}
```

* `name`: the table's name, the one scripts use (`#"gamedata/shield/test.csv"`). With the name of one of the game's tables, yours is used in its place.
* `path`: the CSV file, from your mod's folder (a full path works too).
* `separator` (optional): the character between cells, `,` by default (see below).

## Column types

| Type        | A cell is                                                                                                             |
| ----------- | --------------------------------------------------------------------------------------------------------------------- |
| `string`    | Text.                                                                                                                 |
| `int`       | A whole number, or a hexadecimal one with `0x`.                                                                       |
| `float`     | A number with decimals.                                                                                               |
| `bool`      | `true`, anything else is false.                                                                                       |
| `hash`      | A name, kept as its hash. `hash_<hex>` gives a hash directly. `hash7` and `hash8` are other hash types the game uses. |
| `undefined` | Nothing: GSC reads `undefined`.                                                                                       |

An example with every type:

```
string,int,hash,bool,float,undefined
aaa,123,ar_accurate_t8,true,6.7,
bbb,456,hash_123456789,false,13.823,
ccc,0x1F,ar_accurate_t8,true,12.6,
```

An unknown type in the first row, or an `int` or `float` cell that isn't a number, stops the table from loading. The log says which column, or which row and column.

## Separator

For cells with a lot of commas, use another separator, such as a tab for a TSV file:

```
{
    "name": "Sep test",
    "data": [
        {
            "type": "stringtable",
            "name": "gamedata/shield/test.csv",
            "path": "demo.tsv",
            "separator": "\t"
        }
    ]
}
```

The separator has to be one character.
