**Objective**: Add a feature to the legacy code: **Conventional board enumeration**. Keep the original structure of the code. You should write own tests so the program would maintain functional and new features would be implemented correctly. The program should pass all your and hidden tests.

Specific user stories you should implement for this exercise:

**User story**: The board won't be numerated 0-7 like the indexes of a 2-dimentional grid, but A-H horizontally and 1-8 vertically.

**User story**: Use Alpha *enum* to represent the values of the grid indexes.

**User story**: *Alpha.A* for 0, *Alpha.B* for 1 ...

**User story**: Use the conventional board enumeration on the printed out playground

**User story**: Create function *getTile*, which takes row (A-H) and column (1-8) as arguments, to return the tile value

**User story**: *move* function would get conventional input like (Alpha.A, 8).


***

### Provided source code
[Original legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiFixed.java)

### Provided tests
None. Tests from previous iteration may be used.


***

### Expected answer

Feature implementation, which passes all hidden tests.

### Example answer

[Resulting code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiFeatureBoard.java)

[Utility enum Player for the original and resulting code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/Player.java)


***

### Hidden tests
[Hidden tests](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiFeatureBoardTest.java).