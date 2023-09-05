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
