**Objective**: Add a feature to the legacy code: **Show the possible moves**. Keep the original structure of the code. You should write own tests so the program would maintain functional and new features would be implemented correctly. The program should pass all your and hidden tests.

Specific user stories you should implement for this exercise:

**User story**: Change function *areValidMoves* so it would find tiles, which can be moved on, and rename it to *getPossibleMoves*.

**User story**: The funtion *areValidMoves* would call the *getPossibleMoves* function and return a boolean.

**User story**: The possible moves would be printed out on the board.

***

### Provided source code
[Original legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiFeatureBoard.java)

### Provided tests
None. Tests from previous iteration may be used.


***

### Expected answer

Feature implementation, which passes all hidden tests.

### Example answer

[Resulting code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiFeatureMoves.java)

[Utility enum Player for the original and resulting code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/Player.java)


***

### Hidden tests
[Hidden tests](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiFeatureMovesTest.java).