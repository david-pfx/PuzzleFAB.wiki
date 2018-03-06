Compiler
--------
The parser uses a PEG grammar.
There is a dependency on a parser generator called Pegasus which has been customised to work with .NET 3.5.
This is built as part of the project.
There is no AST phase, the GameDef is constructed directly.
Rules are expanded (similar to PuzzleScript) and compiled into Virtual Machine code.

The implementation of the language compiler is complete, with all known valid programs compiling correctly. 
The parser is a little picky, and some games that PuzzleScript accepts may compile with warnings or minor errors, and should be corrected.

Most features are included, including rigid, startloop/endloop, random and randomdir.
A few are not: real-time games, flickscreen and zoomscreen. 
At the same time the language contains some minor extensions.

* **pause_at_end_level** makes the engine wait for an extra input at the end of each level
* **pause_on_again** makes the engine wait for an extra input when processing an again loop.
* Commands for **undo** and **reset** (start over, disarding any checkpoint).

Runtime
-------
At runtime there is:

* a GameDef object with static information about the game, including the Levels
* a GameModel object with the current game state
* a stack of Gamestate objects, one for each move, allowing undo
* a Rulestate object during rule evaluation, which is discarded when evaluation is complete or aborted.
* a set of Trail objects to track each pattern match.

Performance is generally good but falls short in two areas.

1. The Unity player allocates a game object for each possible sprite. 
It takes a while to allocate (say) 20x20x4 or 1600 game objects.
A future release will take a different approach and improve this a lot.

1. Pattern matching on non-moving objects requires scanning the entire level.
For some games this can be a bit slow.
This too is on the list for a future release.

## API and Testing

The Puzzlang engine is invoked through a clearly defined API, which provides a strong separation between the game logic and player logic.
There is no common source code, just the public exports from a library DLL in its own namespace.
The engine is provided with a small mainline for manual testing and has a test suite of some hundreds of test cases, 
both of which use the same API.

The Puzzlang library is built with Visual Studio, but could easily be built with Mono instead.
However the test cases are specific to Visual Studio.

## Unity Player

The Unity player is quite small and simple, and accesses the game player only through the defined API.
Many aspects of the visual design could be improved with no impact on the Puzzlang engine, or the player could 
even be rewritten to target a different environment if desired (such as a native mobile platform).

The language scripts specify the levels, sprites, text and sound triggers used in the game.
Choosing different graphic elements, fonts, sounds and music would require changes to the player.

User games should be placed in the Games directory.
Every file with a TXT extension is taken to be a games script.

The Unity scripts are C# and can be modified with either Visual Studio or Mono, at your choice.
Unity supports a wide variety of platforms, but Puzzlang has not been tested on them yet. 
Indeed the project should be portable to just about any device, desktop or server platform with a modest amount of effort.
Feel free to try, and let me know on GitHub or at polyomino/puzzlang.
