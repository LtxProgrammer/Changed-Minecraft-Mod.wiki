# Overview

`TransfurVariant.BreatheMode` is an enum that describes how an entity breathes, and has the following values:
* `NORMAL` - Vanilla player breathing behavior
* `WEAK` - Player holds less air in water
* `STRONG` - Player holds more air in water
* `WATER` - Player can only breathe water
* `ANY` - Player can breathe both air and water

If the player's `BreatheMode` can breathe water, they will have the aqua affinity effect (underwater mining speed).