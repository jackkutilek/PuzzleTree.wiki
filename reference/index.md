# Engine Nodes

## [PTGame](PTGame.md)

The root node of the game! It manages the engine and has some properties that allow you to configure the behavior of your game.

## [PTTiles](PTTiles.md)

A tile grid which allows multiple tiles (and multiple copies of tiles) to be stacked in each cell.

## [PTEntities](PTEntities.md)

A layer corresponding to one of the Entities defined in the LDTK project. It maintains an array of Dictionaries, one for each Entity instance in the level/world.

# Utility Nodes

These helpful, predefined script classes are saved in `PuzzleTree/utils/`. You can create any of them by selecting one in the Create New Node dialog.

## [PTCamera](PTCamera.md)

A custom Camera2d node scripted to operate with various behaviors. It operates as any other PuzzleTreeNode, storing target pos/zoom on late update (or undo/reset) and moving towards target on each \_process update.

## [PTPlayer](PTPlayer.md)

This node applies inputs as queued movements to instances of the specified tile in the specified layer.

## [PTMovement](PTMovement.md)

A script node that can track queued movements of tiles in the grid (tilemap and cell pair). During its frame_update, it will try to apply as many movements as it can, without creating overlapping tiles in the move's specified collision layers.

# Helper Scripts

PuzzleTree also has some helper scripts that are not nodes or script classes. They simply define some enums and helper methods which are useful when writing your scripts. PuzzleTree will configure the project to auto-load these scripts as singletons, so they are ready to use in your game scripts.

## [Directions](Directions.md)

Definition of grid directions, and some helpers for working with these directions.

## [Inputs](Inputs.md)

Definition of the keys set at `context.frame_key`, and some helper methods for interpreting these keys.
