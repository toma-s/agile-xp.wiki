### Objective

Refactor the code of the legacy program so the program remains functional. Every exercise corresponds to a step of refactoring. Keep the original structure of the code. You should write own tests so the program would maintain functional. The program should pass all your and hidden tests

This exercise focuses on handling exceptions. Errors handling not only makes code robust, but also clean.

**Close or release resource in finally block**

**Always provide meaning full message on Exception**

**Use Standard Exceptions**

**Use Exceptions Rather Than Return Codes**

**Provide Context with Exceptions**

### User stories you should implement for this exercise

**User Story:** Do not print out error messages to console

**User story:** Handle errors when reading game configuration file

**User story:** Handle errors on user input

**User story:** Give feedback to the user, when an error occurs

***

There are different ways how and which Java exception should be thrown or handled. There are different approaches on it, but the most important and common will be introduced.

Create two custom exceptions: 

* *IncorrectGameConfigFileException* to handle errors when reading game configuration file;
* *NotPermittedMoveException* to handle errors on user input.

1. In the legacy code, when an error occurs, the message is printed out to console right where it was occurred. Errors should be thrown instead and handled on higher level, where , with the use of *try/catch/finally* block.

1. main: try/catch ...

1. run: Excepton...

1. readGameConfig: empty catch...

1. print -> handle...

1. execute : missing catch...


***

### Provided source code

Source code from [previous exercise](TODO)

## Example source code

[Example source code](TODO)

### Provided tests

None. Tests from previous iteration may be used.

***

### Expected answer

... Passed the hidden tests.

### Example answer

[Example answer](TODO)

***

### Hidden tests

[Hidden tests](TODO)