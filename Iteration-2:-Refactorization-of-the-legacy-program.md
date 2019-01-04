The aim is to refactor the code of the legacy program so the program stays correct. The steps of refactorization are provided in every exercise.

There are references to the book [Clean Code: A Handbook of Agile Software Craftsmanship Robert C. Martin(2008)](https://www.investigatii.md/uploads/resurse/Clean_Code.pdf) in parentheses.

### Source code

* [Original legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiLegacy.java)

* [Hidden tests for the original legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiLegacyTest.java)

* [Refactored legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiRefactored.java)

* [Hidden tests for the refactored legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiRefactoredTest.java)

* [Utility enum Player for the refactored legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/Player.java)

### Exercises

1. **Replace Magic Numbers with Named Constants (G25)**

    * Replace size of the board (8) with private constant *SIZE*.

1. **Constants versus Enums (J3)**

    * Use *Player* *enum* to represent the players' values.
    * *Player.O* for 'O' and 0; *Player.X* for 'X' and 1; *Player.NONE* for '_' and -1.
    * Update the initialization of the game, use *enum*s.
    * Update the prints of the game state, use *enum*s.

1. **Replace the binary operation with more readable code** (??)

    * The following line uses a bitnary operation to turn 0 to 1 and 1 to 0, and set as a tile value.

        ```playground[r][c] = 1 ^ playground[tile.get(0)][tile.get(1)];```

    * Use *if/else* to turn *Player.O* to *Player.X* and *Player.X* to *Player.O*. (??)

1. **Class Organization (Ch. 10)**

    * Make instance variables private (for *playground*, *onTurn*, *winner*, *leftO*, *leftX*)
    * Use getters to access them from the tests.

1. **Small! Blocks and Indenting (Ch. 3)**

    * Return early, so the indent level won't be great, and functions will be more readable.
    * The function check() should return false right after the check if the tile is within the board boundaries and if the tile is empty.
    * The function getPossibleMoves() should *continue* on not empty tile.

1. **Small! Do One Thing (Ch. 3)**

    * Check doesn't do check only. It also finds the tiles to flip and calls the function to flip them.
    * The checking if the tile is within the board boundaries should be moved to an *if* in the move() function.
    * The checking if the tile is empty should be moved to an *if* in the move() function.
    * Create function getValidToFlip() to find the tiles to flip on the move.
    * The function getValidToFlip() would be called from the move() function.
    * The getValidToFlip() would check in 8 directions for the tiles to flip.
    * If getValidToFlip() returns an empty array, so there are no tiles to flip. So the move isn't valid. In the other case, the tiles would be flipped with flipTiles() function.
    * Update function getPossibleMoves() so it would use getValidToFlip() instead of check() function.

1. **Small! (Ch. 3)**

    * Use of map to save the values of the number of tiles for 'X' and 'O'.
    * So the flipTiles() function would be reduced and appending the valued would be easier.
    * Create the function initGame() to fill the map with initial values for number of 'X' and 'O'. Call it from the constructor. Update the getters.

1. **Dead Function (F4)**

    * Remove the functions, which are never called.
    * Such a functions: *turn()* (??), *check()*, *flipTiles()*

1. **Duplication (G5)**

    * Create a function withinPlayground() to do repetitive check if the tile is within the board bounds.

1. **Dead Code (G9)**

    * Remove commented out lines of code.

1. Follow Code Conventions (??)

    *  Loops which iterate over collections or arrays, can be replaced with the foreach iteration syntax (available in Java 5 and newer)

1. **Dead Code (G9)**

    * Delete the commented out code.
