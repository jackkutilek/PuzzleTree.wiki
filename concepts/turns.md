# Turns

Turns are a core concept in PuzzleTree. Turns update the game state. You can undo Turns. Each key press or mouse click triggers a Turn.

Turns are made up of some number of Frames. Each Frame will do some processing of the game state, then render the changes to the grid layers. Processing happens in 'PuzzleTree Nodes': nodes with scripts which define special update functions. This is where you write your game logic. All nodes are updated in tree order, using a depth-first traversal. All of a node's children will update before its next sibling.

Frames can request an update to happen again, which queues an 'again frame' to be run after a set amount of time. Among other things, this allows for animations or other repeated changes to happen within a single Turn (or in other words: in response to a single input).

Inputs are buffered, so any input received during a turn will start a new turn once all again frames have finished. The wait time between again frames will automatically shorten to get through long input queues in a timely manner.

Key repeat is also built in. Holding a key down will fire repeated turns at a specified interval, until the key is released.

A sample turn execution:

```mermaid
flowchart LR

input((input)) --> frame1[frame<br>updates] --> render1[render] --> again1{again?} --> frame2[frame<br>updates] --> render2[render] --> again2{again?} --> finished([finished])

```

The `again interval` and `key repeat interval` can be configured on the [`PTGame`](/reference/nodes/PTGame.md) node. You can also specify if you want Turns run on key release events in addition to the usual key press events.

Key release Turns do not save to the undo stack. Their changes are treated as a continuation of the previous Turn. This is also true for Mouse move and Mouse release Turns.

# The Game State

All game state that gets tracked by the undo system is stored within three places:

- tile layers,
- entities layers,
- and the `context` dictionary object.

Tiles are the primary data, while the entities and `context` are Dictionaries which can be used to hold additional state that facilitates processing/updating/transforming/evolving/playing the tile grid. The `context` starts out blank, while entities get pre-loaded with certain properties defined in the LDTK project.

There are some reserved keys on the `context` Dictionary. They are used to communicate with the PTEngine from your scripts, and for the engine to communicate with your scripts! They will always exist as entries on the `context` Dictionary.
