### Objective

Refactor the code of the legacy program so the program remains functional. Every exercise corresponds to a step of refactoring. Keep the original structure of the code. You should write own tests so the program would maintain functional. The program should pass all your and hidden tests.

This exercise focuses on the structure of the code.

**Class Organization**. According to the standard Java convention, a class should begin with a list of variables. Public static constants, if any, should come first. Then private static variables, followed by private instance variables. There is seldom a good reason to have a public variable. Public functions should follow the list of variables. It is also a good practice to put the private utilities called by a public function right after the public function itself. 

Sometimes we need to make a variable or utility function protected so that it can be accessed by a test. If a test in the same package needs to call a function or access a variable, make it protected.

(??? protected or getters?)

**Small! Blocks and Indenting**. Functions should be small, so it fits easily on a screen without scrolling. To reduce the width of the function, return early, so the indent level won't be great, and code would be more readable. Next steps would reduce the length of the function.

**No Duplication**. Duplication in the code reduces the quality of the code significantly. It brings additional work, risk and unnecessary complexity. Create functions to extract the duplicate code.

**Do One Thing**. ...

### User stories you should implement for this exercise

**User story**: Make instance variables protected.

**User story**: Return early, so the indent level won't be great, and code would be more readable.

**User story**: Eliminate the duplication.

**User story**: Every function should do one thing.

**User story**: Create function *initGame* to set up the game.

**User story**: Use of map to save the tiles count for 'X' and 'O'.

***

### Provided source code

Source code from [previous exercise](https://github.com/s-thora/agile-xp/wiki/Iteration-3:-Exercises-1-to-3)

### Example source code

[Example source code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiRefactoredConst.java)

### Provided tests

None. Tests from previous iteration may be used.

***

### Expected answer

Refactored the issues in the user stories. Passed the hidden tests.

### Example answer

[Example answer](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiRefactoredProtected.java)

***

### Hidden tests

[Hidden tests](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiRefactoredProtectedTest.java)
