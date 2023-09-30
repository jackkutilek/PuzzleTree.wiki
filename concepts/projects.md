# Projects

You don't need a Project to make a PTGame, but Projects are currently the only way to define multiple levels for a game.

PuzzleTree Projects are a custom Resource type defined by the PuzzleTree addon. They define Tile and Entity layers, and a series of Levels which define initial configurations in these layers.

PuzzleTree will detect when the project file has changed, and update the relevant nodes in your Godot scene with the changes.

A project file will reference at least one [Tileset](#tilesets) image file by relative path.

There are two file types you can import as a Project resource for your game:

- [LDTK Project](#ldtk-projects): an LDTK project's `.ldtk` file,
- [Text-based](#text-based-puzzletree-projects): a plain text `.ptp` file that adheres to the PuzzleTree Project text format.

### LDTK Projects

LDTK project files are json files created by the LDTK application.
https://ldtk.io

See [the reference page](/reference/projects/ldtk.md) for details.

### Text-based PuzzleTree Projects

The PTP format borrows heavily from PuzzleScript.
Currently, you cannot define Entity layers in text-based project files.

See [the reference page](/reference/projects/text-based.md) for details.

## Tilesets

Each Tiles layer must have a source tileset image where gets its tiles from. A layer may have a distinct tileset, or it can use the same tileset as other layers.

Tilesets must be drawn without any offset or spacing; PuzzleTree assumes there are no gaps between tiles in your tileset images.

You may make tilesets with tiles of any size. Layers can even use tilesets with differenty sized tiles; they will be scaled to render at the same size in the game.
