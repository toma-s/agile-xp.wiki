**Provided source code**: [Original legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiBuggy.java)

* only class, class attributes and methods names.

**Provided tests**: none.

**Hidden tests**: [Hidden tests](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiFixedTest.java)

* output: test message.


***


**Objective**: Find bugs in the legacy program, but the source code is not available. Write your own tests to find the bugs. The teacher would check if the tests cover all the bugs.


***


### Provided source code

```java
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

### Expected answer

Answer should contain tests, covering the found mistakes.

### Example answer

**1st bug**

```java
    @Test
    public void testMoveOnNotEmpty() {
        ReversiFixed game = rev;
        assertFalse("move on not empty tile (4,4)", game.move(4,4));

        assertEquals("check if didn't change", 0, game.playground[4][4]);
    }
```
**2nd bug**

```java
    @Test
    public void testMoveOutOfBounds() {
        ReversiFixed game = rev;
        assertFalse("move on tile out of bounds (0,8)", game.move(0,8));

        assertFalse("move on tile out of bounds (0,-1)", game.move(0,-1));
    }
```

**3rd bug**

```java
    @Test
    public void testDoubleFlipDice() {
        int[][] moves = {{2, 3}, {2, 2}, {3, 2}, {2, 4}};
        ReversiFixed game = setMoves(moves);

        assertEquals("check if flipped (2,3) correctly",0, game.playground[2][3]);
        assertEquals("check if flipped (3,4) correctly",0, game.playground[3][4]);
    }
```

**4th bug**

```java
    @Test
    public void testDoubleFlipCount() {
        int[][] moves = {{2, 3}, {2, 2}, {3, 2}, {2, 4}};
        ReversiFixed game = setMoves(moves);

        assertEquals("W left", 5, game.leftW);
        assertEquals("B left", 3, game.leftB);
    }
```

**Utility function**
```java
    private ReversiFixed setMoves(int[][] moves) {
        ReversiFixed game = new ReversiFixed();
        for (int[] move  : moves) {
            int r = move[0];
            int c = move[1];
            game.move(r, c);
        }
        return game;
    }
```
