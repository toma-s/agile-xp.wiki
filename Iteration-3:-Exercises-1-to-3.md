### Objective

Refactor the code of the legacy program so the program remains functional. Every exercise corresponds to a step of refactoring. Keep the original structure of the code. You should write own tests so the program would maintain functional. The program should pass all your and hidden tests. 

This exercise focuses the basic steps of refactoring.

**Replace Magic Numbers with Named Constants**. As a result, such variables get a name, which describes its meaning. It becomes easier to read, maintain and change the code.

**Constants versus Enums**. Enums are available in Java since the 5th version, in some cases they are more suitable than constants. Also enums may have methods, e.g. for getting the value.

**Replace binary operations with more readable code**. Binary operations don't make a significant improvement in time efficiency, but they decrease readability too much.

### User stories you should implement for this exercise:

**User story**: Replace size of the board (8) with private constant SIZE.

**User story**: Use Player enum to represent the players' values.

**User story**: 
* Player.W for 'W' and 0; 
* Player.B for 'B' and 1; 
* Player.NONE for '_' and -1.

**User story**: Replace a binary operation with more readable code

***

### Provided source code

Source code from [previous exercise](https://github.com/s-thora/agile-xp/wiki/Iteration-2:-Exercise-2)

### Example source code

[Original code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiFeatureMoves.java)

### Provided tests
None. Tests from previous iteration may be used.

***

### Expected answer

Refactored the issues in the user stories. Passed the hidden tests.

### Example answer

[Example answer](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiRefactoredConst.java)

***

### Hidden tests

[Hidden tests](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiRefactoredConstTest.java)
