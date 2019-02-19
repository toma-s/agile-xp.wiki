**Provided source code**: [Original legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiBuggy.java)

* only class, class attributes and methods names.

**Provided tests**: none.

**Hidden tests**: [Hidden tests](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiFixedTest.java)
* output: test message.


***

<!--**Objective**: Find bugs in the legacy program and fix them, but keep the original structure of the code. Write your own tests to find the bugs and fix them.-->

**Objective**: Find bugs in the legacy program, but the source code is not available. Write your own tests to find the bugs.

***

**Provided source code**

```java
import java.util.ArrayList;
import java.util.List;

class ReversiBuggy {

    public int[][] playground = new int[8][8];
    public int onTurn = 1;
    public int winner = -1;
    public int leftW = 2;
    public int leftB = 2;

    ReversiBuggy() {
        initPlayground();
        printPlayground();
        printOnTurn();
    }

    private void initPlayground() {
        ...
    }

    private void printPlayground() {
        ...
    }

    private void printOnTurn() {
        ...
    }

    private void printState() {
        ...
    }

    boolean move(int r, int c) {
        ...
    }

    private boolean isValidMove(int r, int c, boolean flip) {
        ...
    }

    private void flipTiles(ArrayList<ArrayList<Integer>> toFlip) {
        ...
    }

    boolean areValidMoves() {
        ...
    }

    void gameOver() {
        ...
    }

}

```

***

**Expected answer**

Answer should contain several found mistakes. For each mistake there should be provided: method name, inputs, expected and actual output. Mistakes would be written in the form. Option 1: Initial number of the expected mistakes is 3 and it may be increased or decreased by student. Option 2: The number of the expected mistakes is set by the teacher.

**Example answer**

Mistake 1:

Method name: isValidMove(int r, int c, boolean flip)
Inputs: isValidMove(4, 4, true)
Expected output: false
Actual output: true

Mistake 2:

Method name: isValidMove(int r, int c, boolean flip)
Inputs: isValidMove(0, 10, true)
Expected output: false
Actual output: IndexOutOfBoundsException: 10

Mistake 3:

Method name: isValidMove(int r, int c, boolean flip)
Inputs: isValidMove(2, 3, true); isValidMove(2, 2, true); isValidMove(3, 2, true); isValidMove(2, 4, true); 
Expected output: false
Actual output: IndexOutOfBoundsException: 10
