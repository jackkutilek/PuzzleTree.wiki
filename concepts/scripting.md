# PuzzleTreeNode Scripts

A `PuzzleTreeNode` is not anything formal, but just a name I use for a `Node` (or any of its subclasses!) with a script that defines at least one of the [Callback](#Callbacks) methods defined below, and is a descendent of a [PTGame](/reference/nodes/PTGame.md) node.

The PuzzleTree engine will invoke these callbacks at the relevant times during the game's execution. PuzzleTreeNodes are updated in the order they are found in the scene tree (depth-first traversal). Use this fact to schedule your various node scripts relative to each other.

## Organization

I think of each PuzzleTreeNode as a feature/rule/behavior/aspect of my game. It is not a script for any single object, but a script to perform one step of the Turn update process.

For example: The player can push crates. A `push_crates` node can be dedicated to realizing this behavior, and nothing else. Or maybe you'd like to decorate walls with border tiles dynamically - you can define a `wall_borders` node which checks each wall tile in the wall layer, and determines if borders need to be added or removed, and then does so.

If the node needs to tell another node about something, it writes some data into the context, ready for the other node to read it later.

I often have `movement` handled in a single node, too, similar to how it works in PuzzleScript where it is a distinct phase of each turn. Other nodes will tell `movement` of movements they want to make, and `movement` will resolve collisions and move the tiles that it can. The [PTMovement](#ptmovement) node is a basic implementation of this, though you might want to write your own version of it.

## Callbacks

Any script on any scene node (which is a descendent of [PTGame](/reference/nodes/PTGame.md)) can define one or more of these callbacks, and they will be called at the relevant points in the game's execution. All callbacks take the game's `context` object as a parameter.

### `init_update(context)`

Called once when a level is loaded. Useful for processing level data into a new format to be used during regular frames.

### `frame_update(context)`

Called once in each Frame. If `context.again` is set during the Frame, it will be called multiple times in a single Turn.

### `reset_update(context)`

Called when you undo or reset the game state. This is useful for synchronizing non-tile visuals with the changes to the game state caused by the undo or reset.

## Late Callbacks

All callbacks have a "late" version as well, specified by a `late_` prefix (ex: `late_frame_update`, `late_init_update`). These are called after the normal version of the event has been called on all nodes in the tree. This creates a two-phase update system, where the first phase might make some changes, and the 'late' phase reacts to those changes in ways that (ideally) don't impact the other nodes in the same frame. This helps keep similar code in the same script, even if part of it depends on changes from scripts lower in the scene tree.

I think of late frame updates as happening after the "main changes" of the turn. It's a place to tidy up and finalize decorative tile placement, or check if you should trigger an again turn, before the screen is rendered with the frame's changes.

## Realtime Turns

If your `PTGame` is configured to, it will run frame updates at regular intervals with the `context.frame.key` set to `Inputs.REALTIME`. These updates are scheduled into the Turn queue just like any other input.

You can also implement Godot's standard `_process` callback in your PuzzleTreeNodes to get more frequent updates, though you won't have access to `context`.

Any changes to PTTiles or PTEntities that you make during these updates will accumulate and be saved at the start of the next state-saving input Turn.

## Script Template

PuzzleTree includes a script template: the 'PuzzleTreeNode' script template. It pre-defines some of the update callbacks, to get you writing your script faster, or simply to remind you of the available callbacks. Use it when creating a script by choosing `Puzzle Tree Node` from the template dropdown in the "Create Script" dialog.

## Accessing Data

Each update callback gets the `context` object as a parameter, providing ready access to any state you are keeping in it.

You can easily access grid data by getting a reference to any of the `PTTiles` or `PTEntities` nodes that PuzzleTree created from the LDTK project file. Get a node via `get_node("%[NodeName]")`. See the documentation for [PTTiles](#pttiles) or [PTEntities](#ptentities) for more information on how to interface with the grid data. I like to store these references in an `onready` variable in scripts that interface with them frequently. (I may even set them as entries in `context` in the future to make it even easier.)
