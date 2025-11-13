Before using Map2Prop you may want to open and edit config.ini next to the executable (if you do not have this file, simply run Map2Prop and it will generate a default one for you). It is not strictly necessary, but it will make things work a lot smoother.

It lets you set various default values, such as the default edge smoothing threshold, as well as set up directories for where it will search for WAD files and place the converted models.

### Sub-configurations

A sub-configuration is declared by a line with title within square brackets (e.g. `[banana]`). Any following properties (up until the declaration of another sub-config) will override the default properties. A sub-config can be selected using the `--gameconfig <title>` argument, or by changing the *game config* property within the default block in config.ini.

## Available properties

| Property              | Description                        |
| --------------------- | ---------------------------------- |
| `smoothing threshold` | Edges between faces with an angle greater than this will be smooth |
| `clip threshold`      | Objects smaller than a cube of this size won't generate clip |
| `rename chrome`       | Set to yes to rename textures with chrome in the name (disables chrome) |
| `output directory`    | Where to place converted files (subdir of CWD, or models/ folder if using *mapcompile*) |
| `steam directory`     | Path to the Steam installation |
| `game config`         | Sub-configuration to use |
| `studiomdl`           | Path to a Sven Co-op studiomdl executable |
| `autocompile`         | Set to yes to have Map2Prop call studiomdl after converting models to compile them |
| `timeout`             | In case studiomdl hangs, make Map2Prop time out after this many seconds |
| `wad cache`           | How many WAD files to keep in memory at a time (in case your search path contains many) |
| `wad list`            | Manually specify WAD files for Map2Prop to search for textures in (will look through these first before the game/mod directory) |

## Default config.ini

```ini
[default]
smoothing threshold = 60.0
clip threshold = 4.0
rename chrome = no
output directory = converted
steam directory = C:/Program Files (x86)/Steam
game config = halflife
studiomdl = %(steam directory)s/steamapps/common/Sven Co-op SDK/modelling/studiomdl.exe
autocompile = yes
timeout = 60.0
wad cache = 10
wad list = 
;Example wad list:
;wad list = %(steam directory)s/steamapps/common/Half-Life/valve/halflife.wad,
;           %(steam directory)s/steamapps/common/Half-Life/valve/liquids.wad,

[halflife]
game = Half-Life
mod = valve_addon

[svencoop]
game = Sven Co-op
mod = svencoop

[cstrike]
game = Half-Life
mod = cstrike
```