## PTPlayer

This node applies inputs as queued movements to instances of the specified tile in the specified layer.

### Properties

- `Player Layer`: the name of the PTTiles that has your player tile
- `Player Tile`: the index of a tile in the tileset associated with the Player Layer.
- `Extra Collision Layers`: a list of layer names separated by commas, which should be included in collision checks in addition to Player Layer.
- `Handle Input`: set this to `false` to disable input handling. In this state, `PTPlayer` will only update `context.player_pos` and `context.camera_pos` to follow the specified player tile.
