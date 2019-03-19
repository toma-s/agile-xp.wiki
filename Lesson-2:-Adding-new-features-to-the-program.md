The aim is to add some features to the legacy code.

Tests from previous iteration may be used.

### Source code:

* [Original legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiFixed.java)

* [Hidden tests for the original legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiFixedTest.java)

* [Resulting code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiFeatureMoves.java)

* [Hidden tests for the resulting](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiFeatureMovesTest.java)

* [Utility enum Player for the original and resulting code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/Player.java)

### Features:

1. **Conventional board enumeration**

    * The board won't be numerated 0-7 like the indexes of a 2-dimentional grid, but A-H horizontally and 1-8 vertically.
    * Use Alpha *enum* to represent the values of the grid indexes.
    * *Alpha.A* for 0, *Alpha.B* for 1 ...
    * Use the conventional board enumeration on the printed out playground
    * Create function *getTile*, which takes row (A-H) and column (1-8) as arguments, to return the tile value

    * *move* function would get conventional input like (Alpha.A, 8).

2. **Show the possible moves**

    * Change function *areValidMoves* so it would find tiles, which can be moved on, and rename it to *getPossibleMoves*.
    * The funtion *areValidMoves* would call the *getPossibleMoves* function and return a boolean.
    <!---* The possible moves would be printed out on the board.--->