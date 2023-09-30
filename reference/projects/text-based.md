# Text-based PuzzleTree Project

The `.ptp` format borrows heavily from PuzzleScript.
Each section is defined by an all-caps section title.
Currently, you cannot define Entity layers in text-based project files.

### Sections

#### TILESET

The first line is a path to a tileset image, relative to the project file.

`path/to/tileset.file`

The second line defines the size of each tile, width then height.

`width height`

#### TILES

Each line defines the name for each tile in the tileset in order, starting from the top left tile going left-to-right, top-to-bottom.

`tileName`

#### LAYERS

Each line consists of a single string defining the name of a different tile layer.

You can define a default tile to be added to the layer at every cell in a level: append `|tileName` to the end of the line. This is useful for defining a background tile you want at the bottom of every cell's tile stack.

`layerName(|tileName)`

#### LEGEND

The LEGEND maps single text characters to a list of tiles to add to each layer.

`[character] = LayerName1[tileName1 tileName2] LayerName2[tileName3]`

#### LEVELS

The LEVELS section describes the layout of each level. Levels are separate by newlines.

The first line is the name of the level.

`levelName`

The remaining lines describe the layout of the level, using characters defined in the LEGEND. Spaces are parsed as empty cells.

```
ccc
c c
ccc
```

## Example File

Here is a complete example file describing the first two levels of the Sokoban level set 'Sasquatch':

```
TILESET
./tileset.png
5 5

TILES
ground
crate
target
wall
start

LAYERS
BG|ground
Grid

LEGEND
# = Grid[wall]
$ = Grid[crate]
@ = Grid[start]
. = Grid[target]
* = Grid[target crate]
+ = Grid[target start]

LEVELS

Level 1
   ###
  ## # ####
 ##  ###  #
## $      #
#   @$ #  #
### $###  #
  #  #..  #
 ## ##.# ##
 #      ##
 #     ##
 #######

Level 2
 ## #####
## ## . #
# ## $. #
 ## $   #
## $@ ###
# $  ##
#.. ## ##
#   # ##
##### #
```
