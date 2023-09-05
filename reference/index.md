# Engine Nodes

## PTGame

The root node of the game! It manages the engine and has some properties that allow you to configure the behavior of your game.

### Properties

- `Ldtk Project Resource`: a reference to the LDTK Project resource to initialize the game from
- `Reload Ldtk Project`: check this property to force a reload of the LDTK project, in case you need to do that for some reason. This _should_ happen automatically as the LDTK project is modified, so mostly it is helpful when developing the engine. It unsets itself after doing the reload.
- `Starting Level`: the level index to load at game start.
- `Clear Color`: the color to fill any letter-boxed regions of the screen
- `Run Turns On Keyup`: check this to have the game run turns on key release, in addition to the usual key press turns. Release Turns do not create entries in the undo history, but can modify state to be saved before the next Key/Mouse press Turn.
- `Enable Mouse Turns`: check this to have the game run turns on mouse events: when the mouse is pressed, released, or when it moves into a new cell. Move and Release Turns do not create entries in the undo history, but can modify state to be saved before the next Key/Mouse press Turn.
- `Key Repeat Interval`: time in seconds between repeat turns run while a key is held down.
- `Again Interval`: time in seconds between successive again frames.
- `Log Level`: increase this number to get increasingly verbose logging from the engine. Logs are currently a bit limited; what gets logged at each level will evolve in future versions of PuzzleTree.

## PTTiles

A tile grid which allows multiple tiles (and multiple copies of tiles) to be stacked in each cell.

LDTK allows multiple tiles per cell in a single layer, so PuzzleTree does too.

And although LDTK doesn't support rotated tiles, PTTiles do. Any tile may be rotated to face any of the 4 directions. The default is UP; each tile is drawn facing UP in the TileSet.

It is implemented as a wrapper around the Godot TileMap. It automatically creates child TileMaps as needed, having at least as many TileMaps as the tallest stack in the layer.

PTTiles will be automatically created from Tiles or Auto-layer layers in the LDTK project. You can define additional layers in your Godot scene, too, though you will have to initialize their TileSet and grid size. To simplify this process, PTTiles have a method to copy these settings from another LDTK-generated PTTiles.

I've outlined some of the most useful PTTiles functions below. See `PuzzleTree/core/PTTiles.gd` for a complete list of available functions.

### Modifying the Layer

`stack_tile_at_cell(tile :int, cell :Vector2i, dir? :Direction)`

Stacks a tile at the given cell, rotated by the given direction.

If the cell is empty, it places it in the top-level tilemap node. If a tile already exists at the cell, the tile will be placed in the lowest empty child tilemap. If none are empty (or there are no child tilemaps yet!), it will create one.

`remove_tile_at_cell(tile :int, cell :Vector2i, dir? :Direction)`

Removes the lowest copy of the tile from the stack at the given cell. If dir is provided, then the lowest copy of the tile that matches the given direction will be removed.

`replace_tile_at_cell(replace :int, with :int, cell :Vector2i, replace_dir? :Direction, with_dir? :Direction)`

Replaces the lowest (rotated) tile with the given (rotated) tile. This actually removes 'replace' and adds 'with' onto the cell's tile stack.

`clear_cell(cell :Vector2i)`

Empties the tile stack at the given cell.

### Examining the Layer

`get_tiles_at_cell(cell :Vector2i) -> int[]`

Returns an array of tile id's corresponding to the tiles in the cell's tile stack.

`get_tile_dir_at_cell(tile :int, cell :Vector2i) -> Direction`

Gets the direction of the lowest instance of the tile in the cell's tile stack.

`is_empty_at_cell(cell :Vector2i) -> boolean`

Returns `true` if the cell's tile stack is empty.

`has_tile_at_cell(tile :int, cell :Vector2i) -> boolean`

Returns `true` if the tile is in the cell's tile stack.

`get_cells_with_tile(tile :int) -> Vector2i[]`

Returns an array of all cells that have at least one instance of the given tile in their tile stack.

`get_used_cells() -> Vector2i[]`

Returns an array of all cells that have at least one tile in their tile stack.

### Layer Management

`copy_tilemap_settings_from(tiles: PTTiles)`

Use this to copy tileset and grid size information from LDTK-generated PTTiles into additional PTTiles that you define in your Godot scene.

## PTEntities

A layer corresponding to one of the Entities defined in the LDTK project. It maintains an array of Dictionaries, one for each Entity instance in the level/world. Entities are grid-aligned, but can be more than 1 cell wide and/or high.

`entities :Dictionary[]`

After level load, each entity's dictionary has:

- `cell :Vector2i` (pivot cell)
- `width :int` (in cells)
- `height :int` (in cells)
- and any defined fields, keyed on their identifier, of the following types (single or array):
  - `:boolean`
  - `:int`
  - `:float`
  - `:string`
  - `:Vector2i` (cell coordinate)

with values as defined on the entities in each level. I will implement other value types as needed.

You can add other state to the entity's dictionary in your scripts, and it will all be saved to the undo stack before each turn (alongside the context and all the other Layers' data).

Note: unlike PTTiles, PTEntities layers don't render anything. They can be useful to establish relationships between different tiles/cells, or to define regions in a level. For example, the Crate Cables example uses them to link gates with the various targets that need to be active for the gate to open.

# Utility Nodes

These helpful, predefined script classes are saved in `PuzzleTree/utils/`. You can create any of them by selecting one in the Create New Node dialog.

## PTCamera

A custom Camera2d node scripted to operate with various behaviors. It operates as any other PuzzleTreeNode, storing target pos/zoom on late update (or undo/reset) and moving towards target on each \_process update.

PuzzleTree will automatically create a PTCamera node the first time an LDTK project is loaded.

### Properties

- `Tile Size`: used to correctly position the camera within the game grid. It should match the size of tiles in your tileset
- `Mode`:
  - `auto`: fit the current level into the window
  - `scripted`: camera follows the position defined at `context.camera_pos` (cell position). other properties below further modify this behavior.
- `Target Size`: the 'zoom level' of the camera.
- `Eased Follow`: whether the camera should elastically follow the `camera_pos`, or snap there immediately
- `Camera Speed`: how quickly the camera should elastically follow the `camera pos`
- `Snap Size`: snap the camera to a sparse grid of positions, with the distance (in tiles) between positions defined by the Snap Size. This can be used to get a camera that 'flicks' between level screens that are laid out in a regular grid (using the GridVania LDTK project format, for example).

There are also a handful of properties for configuring screen shake.

## PTPlayer

This node applies inputs as queued movements to instances of the specified tile in the specified layer.

### Properties

- `Player Layer`: the name of the PTTiles that has your player tile
- `Player Tile`: the index of a tile in the tileset associated with the Player Layer.
- `Extra Collision Layers`: a list of layer names separated by commas, which should be included in collision checks in addition to Player Layer.
- `Handle Input`: set this to `false` to disable input handling. In this state, `PTPlayer` will only update `context.player_pos` and `context.camera_pos` to follow the specified player tile.

## PTMovement

A script node that can track queued movements of tiles in the grid (tilemap and cell pair). During its frame_update, it will try to apply as many movements as it can, without creating overlapping tiles in the move's specified collision layers.

Currently it very basic and un-optimized, but it gets the job done and is a quick way to get a little guy moving around in your grid.

# Helper Scripts

PuzzleTree also has some helper scripts that are not nodes or script classes. They simply define some enums and helper methods which are useful when writing your scripts. PuzzleTree will configure the project to auto-load these scripts as singletons, so they are ready to use in your game scripts.

## Directions

Definition of grid directions, and some helpers for working with these directions, such as:

- `Directions.UP`
- `shift_cell(cell :Vector2i, dir :Direction) -> Vector2i`
- `opposite(dir :Direction) -> Direction`
- `rotate_cw(dir :Direction) -> Direction`
- etc.

## Inputs

Definition of the keys set at `context.frame_key`, and some helper methods for interpreting these keys, such as:

- `Inputs.PRESS_LEFT`
- `Inputs.AGAIN`
- `is_pressed_key(key) -> boolean`
- `get_key_dir(key) -> Direction`
