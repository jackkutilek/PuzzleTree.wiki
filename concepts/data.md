# The Game State

All game state that gets tracked by the undo system is stored within three places:

- tile layers,
- entities layers,
- and the `context` dictionary object.

Tiles are the primary data, while the entities and `context` are Dictionaries which can be used to hold additional state to facilitate updating the tile grid. This works best when the data in the dictionaries are simple (non-object) built-in types (or sub-arrays and sub-dictionaries with simple built-in types).

Tiles and Entities are initialized with level data on each leve load, and can be retrieved by name or path from the scene tree.

The `context` starts out blank, and is passed to every PuzzeTree update method on your script nodes.

# Context

The key `frame` on the `context` Dictionary is reserved for engine use. It contains a dictionary, and is defined for your scripts to communicate with the PTEngine and for the PTEngine to communicate with your scripts! It will always exist as an entry on the `context` Dictionary, and includes some data set by the engine to describe the current frame, and some data to be set by your scripts to enable directing the engine in certain ways. See [frame](frame.md) for specifics.

Otherwise, the context dictionary is for you to use however you please. I like to group data for each script node into named sub-dictionaries on the context.

# PTTiles

A tile grid which allows multiple tiles (and multiple copies of tiles) to be stacked in each cell. It is implemented as a wrapper node around the built-in TileMap node.

Any tile stacked in a cell may be rotated to face any of the 4 directions. The default is UP; you draw each tile facing UP in your TileSet image.

See the [reference](/reference/nodes/PTTiles.md) for more details.

## Project-Synced Layers

PTTiles will be automatically created from Tiles or Auto-layer layers in the LDTK project. When you switch levels, these layers will be set to their layout in the new level.

PuzzleTree project definitions don't support rotated tiles, but you can rotate tiles that have been stacked into the live grid.

## Additional Layers

You can define additional tile layers in your Godot scene by adding new instances of the PTTiles node as descendents of a PTGame, though you will have to initialize their texture source and tile size yourself. To simplify this process, PTTiles have a method to copy these settings from another LDTK-generated PTTiles, if you want to re-use the same tileset. You can copy these settings in the node's `_ready` method.

# PTEntities

Entities provide a way to store non-tile data in levels in your project. This is useful for establishing relationships between tiles in a level, and many other things.

Entities work similarly to the `context` dictionary, except they are initialized with level data on level load. You can modify the entity dictionaries however you like during frame updates, and all changes will be tracked by the undo system.

Entities can only be defined in LDTK projects.

Each entity type in LDTK has a matching layer node in PuzzleTree. Upon loading a level in PuzzleTree, the PTEntities node's `entities` property is initialized with dicionaries describing each entity of the layer's type which is defined in that level. Each description has a cell coordinate, size, and any other data that you define on it.

See the [reference](/reference/nodes/PTEntities.md) for more details.
