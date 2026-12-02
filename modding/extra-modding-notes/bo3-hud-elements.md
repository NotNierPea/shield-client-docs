---
description: >-
  BO3's script HUD elements (newhudelem and the rest) in BO4 GSC, for every mode
  and coop.
---

# BO3 HUD Elements

BO4 took out the script HUD elements BO3 had. Shield adds them back and they work as they did in BO3: you make an element in GSC, set its fields, and give it something to show. The host sends each element to the players who should see it, so they work in coop and online, in every mode.

* GSC (server scripts) only, not CSC.
* Every player with Shield sees them. Players without Shield see nothing, and nothing breaks for them.
* Bots don't get them.
* Up to 1024 elements at once, shared by everyone.
* All elements are removed when the level ends or restarts.

## Quick example

```
show_hello(player)
{
    hud = newclienthudelem(player);
    hud.horzalign = "center";
    hud.vertalign = "top";
    hud.alignx = "center";
    hud.aligny = "top";
    hud.y = 40;
    hud.fontscale = 2;
    hud.color = (1, 0.85, 0.2);
    hud settext("Hello ", player.name);

    wait 5;
    hud fadeovertime(1);
    hud.alpha = 0;
    wait 1;
    hud destroy();
}
```

## Making an element

| Function                   | Who sees it                                                             |
| -------------------------- | ----------------------------------------------------------------------- |
| `newhudelem()`             | Every player                                                            |
| `newclienthudelem(player)` | Only that player                                                        |
| `newteamhudelem(team)`     | Only the players on that team                                           |
| `newscorehudelem(player)`  | Only that player. BO3 used it for scores; here it draws like `setvalue` |
| `newdebughudelem()`        | Every player (same as `newhudelem`)                                     |

Teams are `"allies"`, `"axis"`, `"free"`, `"neutral"`, `"spectator"` and `"team3"` to `"team18"`. A string or a hash (`#"axis"`) both work. In zombies the players are on `"allies"`.

An element made for one player is destroyed when that player leaves.

With 1024 elements already in use you get the script error `out of hudelems`.

## Removing an element

```
hud destroy();
```

Destroying an element notifies `"death"` on it, so threads running on it can stop with `self endon(#"death");`:

```
blink()
{
    self endon(#"death");
    while (true)
    {
        self fadeovertime(0.5);
        self.alpha = 0;
        wait 0.5;
        self fadeovertime(0.5);
        self.alpha = 1;
        wait 0.5;
    }
}
```

## What it shows

An element shows one thing at a time: calling one of these methods replaces what it showed before (a move that is going on keeps going).

### Text: settext

```
hud settext(text, ...);
```

Takes any number of parameters (strings, numbers, hashes and vectors) and joins them into one text, up to 255 characters.

```
hud settext("Round ", level.round_number, ": ", count, " left");
```

The text is shown as given: a hash shows as its name, and localized string references aren't translated.

### Number: setvalue

```
hud setvalue(value);
```

Shows the number with up to 6 digits, and decimals only when it has some (`42`, `1234.5`). A million or more shows in short form (`1.23457e+06`).

### Timers: settimer, settimerup, settenthstimer, settenthstimerup

| Method                      | Shows                                   |
| --------------------------- | --------------------------------------- |
| `settimer(seconds)`         | Counts down from `seconds` to `0:00`    |
| `settimerup(seconds)`       | Counts up, starting at `seconds`        |
| `settenthstimer(seconds)`   | Counts down with hundredths: `00:30.00` |
| `settenthstimerup(seconds)` | Counts up with hundredths               |

Past an hour the hours are shown too (`01:05:03`). A countdown stays at zero when it ends and nothing is notified, so wait for the end in your script.

Each player's game runs the timer on its own clock, so it stays smooth even with a high ping.

### Player name: setplayernamestring

```
hud setplayernamestring(player);
```

Shows the player's name with their clan tag, like `[TAG]Name`.

### Image: setshader

```
hud setshader(material);
hud setshader(material, width, height);
```

* `width` and `height` are in screen units (the 640x480 screen, see Positions). Without them, or with 0, the image is as tall and wide as the font.
* The material has to be loaded, by the map or by your mod's fastfile. `"white"` is always loaded: tint it with `color`.
* A label is drawn to the left of the image, and the two are aligned as one.

### Waypoint: setwaypoint

```
hud setwaypoint(constantsize);
hud setwaypoint(constantsize, offscreen_material);
```

Turns the element into a waypoint: `x`, `y` and `z` become a position in the world, and the element is drawn where that point is on the screen.

* For an icon, call `setshader` first, then `setwaypoint`. For text, set `label`: it is drawn above the icon. Calling `settext` or `setshader` after `setwaypoint` turns it back into a normal element.
* `offscreen_material` (optional): an image shown at the edge of the screen while the point is off screen. Without one, the waypoint is hidden while it's off screen.
* `constantsize`: accepted, but the icon always keeps its size on the screen, at any distance.

### Following an entity: settargetent, cleartargetent

```
hud settargetent(entity);
hud cleartargetent();
```

For waypoints. With a target, the waypoint follows the entity, and `x`, `y`, `z` are an offset from its origin (`hud.z = 80;` puts it above a zombie's head). `cleartargetent` goes back to the world position.

Destroy the element (or clear the target) when the entity is gone.

## Fields

| Field                                                                                                              | Values                                                                                                     | Default     | What it does                                                                                       |
| ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- | ----------- | -------------------------------------------------------------------------------------------------- |
| `x`                                                                                                                | number                                                                                                     | 0           | Horizontal position in screen units, from the point `horzalign` sets. For a waypoint: the world x. |
| `y`                                                                                                                | number                                                                                                     | 0           | Vertical position in screen units, from the point `vertalign` sets. For a waypoint: the world y.   |
| `z`                                                                                                                | number                                                                                                     | 0           | Waypoints only: the world z.                                                                       |
| `alignx`                                                                                                           | `"left"`, `"center"`, `"right"`                                                                            | `"left"`    | Which side of the element sits at `x`.                                                             |
| `aligny`                                                                                                           | `"top"`, `"middle"`, `"bottom"`                                                                            | `"top"`     | Which side of the element sits at `y`.                                                             |
| `horzalign`                                                                                                        | see Positions                                                                                              | `"subleft"` | Where `x` is measured from.                                                                        |
| `vertalign`                                                                                                        | see Positions                                                                                              | `"subtop"`  | Where `y` is measured from.                                                                        |
| `font`                                                                                                             | `"default"`, `"bigfixed"`, `"smallfixed"`, `"objective"`, `"big"`, `"small"`, `"extrabig"`, `"extrasmall"` | `"default"` | The font.                                                                                          |
| `fontscale`                                                                                                        | over 0, at most 4.2                                                                                        | 1           | Text size. Higher values are cut to 4.2.                                                           |
| `fontstyle3d`                                                                                                      | `"normal"`, `"shadowed"`, `"shadowedmore"`, `"bordered"`, `"borderedmore"`                                 | `"normal"`  | Shadow or outline on the text (Shield's own values: BO4 has no list for it).                       |
| `color`                                                                                                            | vector, each 0 to 1                                                                                        | `(1, 1, 1)` | Text and image color.                                                                              |
| `alpha`                                                                                                            | 0 to 1                                                                                                     | 1           | Opacity.                                                                                           |
| `glowcolor`                                                                                                        | vector, each 0 to 1                                                                                        | `(0, 0, 0)` | Color of an outline around the text.                                                               |
| `glowalpha`                                                                                                        | 0 to 1                                                                                                     | 0           | Opacity of that outline (0: none).                                                                 |
| `label`                                                                                                            | string                                                                                                     | none        | Text shown before the content. Put `&&1` in it to place the content inside: `"Kills: &&1 / 24"`.   |
| `sort`                                                                                                             | number                                                                                                     | 0           | Drawing order: higher values are drawn over lower ones.                                            |
| `foreground`                                                                                                       | 0 or 1                                                                                                     | 0           | Drawn over every element without it.                                                               |
| `hidewheninmenu`                                                                                                   | 0 or 1                                                                                                     | 0           | Hidden while the game is paused.                                                                   |
| `hidewhendead`                                                                                                     | 0 or 1                                                                                                     | 0           | Hidden from a player while that player is dead.                                                    |
| `hidewheninkillcam`, `hidewhenindemo`, `immunetodemogamehudsettings`, `immunetodemofreecamera`, `fadewhentargeted` | 0 or 1                                                                                                     | 0           | Kept and readable, no effect yet.                                                                  |
| `archived`                                                                                                         | 0 or 1                                                                                                     | 1           | Kept and readable, no effect yet.                                                                  |

* Fields that take names accept a string or a hash: `hud.alignx = #"center";`. A wrong name gives a script error such as `'centre' is not a valid value here`.
* Reading a field gives its value back: `if (hud.alignx == "center")`.
* You can add your own fields to an element too: `hud.my_data = 5;`.

## Positions

Positions and sizes are in units of a 640x480 screen, scaled to the real screen. `horzalign` and `vertalign` pick the point that `x` and `y` are measured from, and `alignx` and `aligny` pick which side of the element sits there.

| horzalign                                      | vertalign                                      | Measured from                                                                                    |
| ---------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `"subleft"`                                    | `"subtop"`                                     | The top left of the centered 4:3 area (the default).                                             |
| `"left"`                                       | `"top"`                                        | The left / top edge of the safe area.                                                            |
| `"center"`                                     | `"middle"`                                     | The center of the screen.                                                                        |
| `"right"`                                      | `"bottom"`                                     | The right / bottom edge of the safe area: use negative `x` / `y` to come inwards.                |
| `"fullscreen"`                                 | `"fullscreen"`                                 | The whole screen, stretched: 0 to 640 and 0 to 480 cover all of it, and image sizes stretch too. |
| `"noscale"`                                    | `"noscale"`                                    | Real screen pixels.                                                                              |
| `"alignto640"`                                 | `"alignto480"`                                 | As in BO3.                                                                                       |
| `"center_safearea"`                            | `"center_safearea"`                            | The center of the safe area.                                                                     |
| `"user_left"`, `"user_center"`, `"user_right"` | `"user_top"`, `"user_center"`, `"user_bottom"` | The edges and center of the area the player's safe area setting gives.                           |

For the top right corner, 10 units in:

```
hud.horzalign = "right";
hud.vertalign = "top";
hud.alignx = "right";
hud.aligny = "top";
hud.x = -10;
hud.y = 10;
```

## Animations

| Method                                  | Then set                      | What happens                                     |
| --------------------------------------- | ----------------------------- | ------------------------------------------------ |
| `fadeovertime(seconds)`                 | `color`, `alpha`              | The color and opacity change over that time.     |
| `moveovertime(seconds)`                 | `x`, `y` and the align fields | The element slides to the new place.             |
| `scaleovertime(seconds, width, height)` | nothing                       | An image grows or shrinks to `width` x `height`. |
| `changefontscaleovertime(seconds)`      | `fontscale`                   | The text grows or shrinks.                       |

The time has to be over 0 and at most 60 seconds. As in BO3, call the method first, then set the fields:

```
hud moveovertime(1.5);
hud.x = 150;
hud scaleovertime(1.5, 96, 16);
wait 1.5;

hud fadeovertime(1);
hud.color = (1, 0.2, 0.2);
hud.alpha = 0.3;
```

## Text effects

```
hud setpulsefx(letter_ms, decay_start_ms, decay_duration_ms);
hud setcod7decodefx(letter_ms, decay_start_ms, decay_duration_ms);
```

* `setpulsefx`: the letters appear one by one, one every `letter_ms`.
* `setcod7decodefx`: the same, with the letters not shown yet as random characters, as if decoding.
* After `decay_start_ms` the text fades out over `decay_duration_ms` (0: it stays).

All three are in milliseconds, 0 or more. They are simpler versions of BO3's effects.

```
hud settext("Objective updated");
hud setpulsefx(60, 4000, 1000);
```

## Coop and online

* The host keeps the elements and sends each player only the ones that player sees, right after you change them.
* Timers, fades and moves run on each player's own game, so they stay smooth with ping.
* When hundreds of elements change every frame, the changes are spread over a few frames to keep the connection safe, so some show up a little late.

## Differences from BO3

* Not in CSC.
* `settext` joins any number of parameters, and doesn't translate localized strings.
* `fontstyle3d` takes Shield's own values (see Fields).
* The glow is an outline around the text in `glowcolor`.
* `setpulsefx` and `setcod7decodefx` are simpler.
* The killcam and demo fields, `fadewhentargeted` and `archived` have no effect yet.

## Shield's own HUD functions

The Custom HUD functions in [Extra Modding Notes](https://shield-client.gitbook.io/shield-documentation/modding/extra-modding-notes) (`ShieldRegisterHudElem` and the rest) draw only on the machine that runs the script, which for GSC is the host. Use these BO3 elements when every player should see your HUD.

## Full example

A round counter everyone sees, and a marker over an entity with an icon at the screen edge when it's off screen.

```
round_counter()
{
    hud = newhudelem();
    hud.horzalign = "left";
    hud.vertalign = "top";
    hud.alignx = "left";
    hud.aligny = "top";
    hud.x = 10;
    hud.y = 10;
    hud.fontscale = 1.5;
    hud.label = "Round &&1";
    hud.hidewheninmenu = 1;

    hud endon(#"death");
    while (true)
    {
        hud setvalue(level.round_number);
        wait 1;
    }
}

mark(ent, text)
{
    hud = newhudelem();
    hud.z = 80;
    hud.color = (1, 0.5, 0);
    hud setshader("white", 8, 8);
    hud setwaypoint(1, "white");
    hud settargetent(ent);
    hud.label = text;

    ent waittill(#"death");
    hud destroy();
}
```
