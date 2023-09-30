# Turns

Turns are a core concept in PuzzleTree.

- Games are played in a series of Turns.
- Turns update the game state.
- You can undo Turns.
- Each key press or mouse click triggers a Turn.

Turns are made up of some number of Frames. Each Frame will do some processing of the game state, then render the changes to the grid layers. Processing happens in 'PuzzleTree Nodes': nodes with scripts which define certain update functions. This is where you write your game logic. All nodes are updated in tree order, using a depth-first traversal. All of a node's children will update before its next sibling.

Frames can request an update to happen again, which queues an 'again frame' to be run after a set amount of time. Among other things, this allows for animations or other repeated changes to happen within a single Turn (or in other words: in response to a single input).

Inputs are buffered, so any input received during a turn will start a new turn once all again frames have finished executing. The wait time between again frames will automatically shorten to get through long input queues in a timely manner.

Key repeat is built in. Holding a key down will trigger repeated turns at a specified interval, until the key is released.

Realtime Turns can be scheduled to run at a regular interval of your choice.

A sample turn execution:

```mermaid
flowchart LR

input((input)) --> frame1[frame<br>updates] --> render1[render] --> again1{again?} --> frame2[frame<br>updates] --> render2[render] --> again2{again?} --> finished([finished])

```

The `again interval`, `key repeat interval`, and `realtime interval` can be configured on the [`PTGame`](/reference/nodes/PTGame.md) node. You can also specify if you want Turns run on key release events in addition to the usual key press events.

Key release Turns do not save to the undo stack. Their changes are treated as a continuation of the previous Turn. This is also true for Mouse move, Mouse release, and Realtime Turns.
