#Welcome to the 2048 wiki!
Please visit the README for some basic info on the app.

## The source files
* `boardDriver.cpp`: This is the driver to the program. It contains the `main()` method, display functionality, and the loops for different play styles (AI, Human and reviewing stored games).
* `include/board_2048.cpp`: A wrapper for the board, along with accompanying methods. For efficiency this will be separated into a `game` class that stores variables such as `score`, `storedgame` and `storingGame`. Most methods here aren't checked for accuracy or efficiency.
* `board_t.cpp`: A wrapper for an `unsigned int[16]` array with constructors.
* `direction_t.hpp`: Contains `direction_t` enum for convenient direction reference.
* `gameStorage.cpp`: Contains class `storedGame` that facilitates reading and writing game files.
* `gamestate.cpp`: The `gamestate` class takes a snapshot of a game at a specific time.
* `globals.cpp`:   Contains variables to be accessed by various parts of the program. Currently holds variables for `predictions.cpp`.
*`predictions.cpp`: Some AI algorithms to choose the next move for a given board.
