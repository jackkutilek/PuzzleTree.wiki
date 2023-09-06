# Frame Context

Data stored at `context.frame` in each update Frame.

## Engine-set Reserved Keys

### `context.frame.key`

on frame updates, this value will be the reason for the update: the pressed key, the released key, or 'again'. Compare with the constants on [Inputs](#inputs) to determine the update reason in your scripts.

### `context.frame.pressed_keys`

an array of [Directions](#directions) of keys that are pressed for the current turn.

### `context.frame.is_repeat_turn`

this is `true` when the running turn is a 'repeat turn' - triggered by a held key press.

### `context.frame.mouse_cell`

the cell that the mouse currently points to.

### `context.frame.mouse_is_down`

this is `true` when the mouse button is down.

## Script-set Keys

### `context.frame.again`

you can queue another turn with no input by setting this to `true`.

### `context.frame.no_save`

set to `true` to prevent saving the results of this turn in the undo stack. Useful for turns that animate certain visual feedback (when you can't move into a wall, etc.) without polluting the undo stack with superficial state changes.

### `context.frame.cancel`

set to `true` to stop processing this turn after the current node, and cancel any queued again turns. nothing gets added to the undo history.

### `context.frame.finish_frame_early`

set to `true` to stop updating any more nodes (including late updates), and finish the frame. An again frame can still happen afterwards, before the turn ends.

### `context.frame.winning`

set to `true` when the level is considered completed. (tip: Consider making your final node be a 'win-check' node that looks for the win condition as the final late update.)

### `context.frame.checkpoint`

set to `true` to set a checkpoint at the end of this turn. This makes reset load this turn's end state instead of the state from after the level load (and initial update).

### `context.frame.force_release_keys`

an array of key [Directions](#directions) to 'force release' at the end of the frame, without queuing a release turn. This will also prevent key repeats, since the engine will think the key is not pressed anymore.

### `context.frame.force_release_all_keys`

set to `true` to force release all keys at the end of this frame. This is just shorthand for adding `Directions.ALL_DIRS` to `context.force_release_keys`.

### `context.frame.force_release_mouse`

set to `true` to force release the mouse button at the end of this frame, without queuing a release turn.

### `context.frame.again_interval`

use this to dynamically change the game's `again_interval`

### `context.frame.key_repeat_interval`

use this to dynamically change the game's `key_repeat_interval`
