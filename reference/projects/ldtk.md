# Using LDTK to define a level

LDTK project files are json files created by the LDTK application.
https://ldtk.io

PuzzleTree defines an import plugin to allow LDTK files to be seen in the Godot FileSystem tab. It also will detect when the project has changed, and update the relevant nodes in your Godot scene.

## World Layouts

PuzzleTree supports all LDTK world layouts: `Free`, `GridVania`, `Horizontal`, `Vertical`.

`Free` and `GridVania` worlds have all levels loaded at once, and the engine runs updates on all levels each turn, as if it were just a single level.

`Horizontal` and `Vertical` worlds have each level loaded in sequence, moving to the next when `context.winning` is set to `true`.

## Tiles

Each `Tiles` or `Auto-layer` layer in LDTK will create a synced PTTiles in the game. `Int-grid` layers with an embedded `Auto-layer` will also create a PTTiles, but an `Int-grid` on its own will not.

Associated tilesets will get loaded into PuzzleTree automatically.

## Entities

Each Entity layer in LDTK will create a synced `PTEntities` in the `PTGame`. `PTEntities` can only be defined in LDTK project files.

See [PTEntities](/reference/nodes/PTEntities) for more details.
