The aim is to refactor the code of the legacy program so the program remains functional. Every exercise corresponds to a step of refactoring.

There are references to the book [Clean Code: A Handbook of Agile Software Craftsmanship Robert C. Martin](https://www.investigatii.md/uploads/resurse/Clean_Code.pdf) in parentheses.

### Source code

* [Original legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiFeature.java)

* [Hidden tests for the original legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiFeatureTest.java)

* [Refactored legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiRefactored.java)

* [Hidden tests for the refactored legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiRefactoredTest.java)

* [Utility enum Player for the refactored legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/Player.java)

### Exercises

1. **Replace Magic Numbers with Named Constants (G25: General)**

    * Replace size of the board (8) with private constant *SIZE*.
    * When iterating the board rows and columns, two options are used:
    ```for (int i = 0; i <= 7; i++) {}```
    and
    ```for (int i = 0; i < 8; i++) {}```. So the replacement should be done thoughtfully.

1. **Constants versus Enums (J3: Java)**

    * Use *Player* *enum* to represent the players' values.
    * *Player.W* for 'W' and 0; *Player.B* for 'B' and 1; *Player.NONE* for '_' and -1.
    * Update the initialization of the game, use *enum*s.
    * Update the prints of the game state, use *enum*s.

1. **Replace binary operations with more readable code**

    * The following line of code uses a binary operation to turn 0 to 1 and 1 to 0, and set as a tile value.

        ```playground[r][c] = 1 ^ playground[tile.get(0)][tile.get(1)];```

    * Use *if/else* to turn *Player.O* to *Player.X* and *Player.X* to *Player.O*. (?)

1. **Class Organization (Ch. 10: Classes)**

    <!--* Make instance variables private (for *playground*, *onTurn*, *winner*, *leftO*, *leftX*).
    * Use getters to access them from the tests.-->
    * Make instance variables protected

1. **Small! Blocks and Indenting (Ch. 3: Functions)**

    * Return early, so the indent level won't be great, and code would be more readable.
    * The function *isValidMove* should return false right after the check if the tile is within the board boundaries and if the tile is empty.
    * The function *areValidMoves* should *continue* on a not empty tile.

1. **No Duplication (G5: General)**

    * Create a function *withinPlayground* to do repetitive check if the tile is within the board bounds.

1. **Small! Do One Thing (Ch. 3: Functions)**

    * Check doesn't do check only. It also finds the tiles to flip and calls the function to flip them.
    * The checking if the tile is within the board boundaries (calling the *withinPlayground* function) should be moved to the *move* function.
    * The checking if the tile is empty should be moved to an *if* in the *move* function.
    * Create function *getTilesToFlip* to find the tiles to flip on the move.
    * The function *getTilesToFlip* would be called from the *move* function.
    * The *getTilesToFlip* would check in 8 directions for the tiles to flip.
    * Edit function *flipTiles* so it would only flip the tiles, including the update of their count.
    * If *getTilesToFlip* would return an empty array, so there are no tiles to flip. So the move isn't valid. In the other case, it would return an array of tiles, which would be flipped with *flipTiles* function.
    * Update function *getPossibleMoves* so it would call *getTilesToFlip* instead of the *isValidMove* function.
    * Create the function *initGame* to fill the map with initial values for number of 'X' and 'O'. Call it from the constructor.

1. **Small! (Ch. 3: Functions)**

    * Use of map to save the tiles count for 'X' and 'O'.
    * So the size of *flipTiles* function code would be reduced, and increasing/decreasing the values would be easier.
    * Update the function *initGame*.
    <!--* Update the getters.-->

1. **Prefer Exceptions to Returning Error Codes**

    * Raise exceptions on (...)

1. **Follow Code Conventions**

    * Loops which iterate over collections or arrays, can be replaced with the foreach iteration syntax (available in Java 5 and newer)
    * It can be used in functions *flipTiles*, *getTilesToFlip*.

1. **Dead Function (F4: Functions)**

    * Remove the functions, which are never called.
    * Such a functions: *isValidMove*.

1. **Dead Code (G9: General)**

    * Delete the commented out code.
