The aim is to find bugs in the legacy program and fix them, but keep the original structure of the code. The user should write own tests to find the bugs and fix them.

### Source code:

* [Original legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiLegacyBuggy.java)

* [Hidden tests for the original legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiLegacyBuggyTest.java)

* [Fixed legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiLegacy.java)

* [Hidden tests for the fixed legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiLegacyTest.java)

### Bugs to find:

1. **Move on not empty tile**

    * Example:

        <kbd><img src="https://github.com/s-thora/agile-xp/blob/master/images/move_on_occupied.png" data-canonical-src="https://github.com/s-thora/agile-xp/blob/master/images/move_on_occupied.png" height="250" /></kbd>
    * Original code:

        Function check() checks if chosen tile is empty and returns _true_ when it isn't. The function should return _false_, because move isn't valid and tiles to flip wouldn't be found.

    * Solution example:

        Function check() checks if chosen tile is empty and returns _false_ when it isn't. 

1. **Move out of the board**

    * Example:

        <kbd><img src="https://github.com/s-thora/agile-xp/blob/master/images/move_out_of_board.png" data-canonical-src="https://github.com/s-thora/agile-xp/blob/master/images/move_out_of_board.png" height="250" /></kbd>

    * Original code:

        Function check() doesn't check if the move is within the board bounds before the search of tiles to flip.

    * Solution example:

        Function check() checks if the move is within the board bounds before the search of tiles to flip.

1. **Double flip doesn't work properly**

    * Example:

        <kbd><img src="https://github.com/s-thora/agile-xp/blob/master/images/double_flip_wr_flip.png" data-canonical-src="https://github.com/s-thora/agile-xp/blob/master/images/double_flip_wr_flip.png" height="500" /></kbd>

    * Original code:

        Function check() looks for the tiles to be flipped. It searches in 8 directions. It returns *true* if found tiles to flip in one of the directions. 

        The function returns *true* after the search in all the directions.

        Example for the right direction:

        ```java
        private boolean check(int r, int c, boolean flip) {
          int opposite = -1;
          if (onTurn == 1) opposite = 0;
          else if (onTurn == 0) opposite = 1;

          if (r <= 8 && c <= 8 && playground[r][c] == -1) {
            ...
              // right
              if (c + step < 8 && playground[r][c + step] == opposite) {
                while (c + step < 8 && playground[r][c + step] == opposite) {
                  ...
                }
                if (step > 1 && c + step < 8 && playground[r][c + step] != -1) {
                  ...
                  return true;
                }
              }

            ...
          } else {
            return false;
          }
          return true;
        }
        ```

    * Solution example:
    
        Function check() will save a boolean variable *valid*, which would mean that there were found tiles to flip and the flip is valid. The function will set *valid* as true instead of returning *true* after every block of search.

        The function will return the value of *valid* after the search in all the directions.

        Example for the right direction:

        ```java
        private boolean check(int r, int c, boolean flip) {
          int opposite = -1;
          if (onTurn == 1) opposite = 0;
          else if (onTurn == 0) opposite = 1;
          boolean valid = false;  // fix

          if (r <= 8 && c <= 8 && playground[r][c] == -1) {
            ...
            // right
            if (c + step < 8 && playground[r][c + step] == opposite) {
              while (c + step < 8 && playground[r][c + step] == opposite) {
                ...
              }
              if (step > 1 && c + step < 8 && playground[r][c + step] != -1) {
                ...
                valid = true;  // fix
              }
            }

            ...
          } 
          return valid;  // fix
        }
        ```


1. **Number of tiles isn't correct on double flip**

    * Example:

        <kbd><img src="https://github.com/s-thora/agile-xp/blob/master/images/double_flip_wr_count.png" data-canonical-src="https://github.com/s-thora/agile-xp/blob/master/images/double_flip_wr_count.png" height="500" /></kbd>

    * Original code:

        Function flipTiles() does not check if tile to be flipped has the same value as the player on turn. So the tile which already has 'O' value can be flipped into 'O' again, when 'O' is on turn. The number of 'O's increases too.

    * Solution example:

        Check if tile to be flipped has the same value as the player on turn. Break if it has.

        ```java
        private void flipTiles(ArrayList<ArrayList<Integer>> toFlip) {
            // int opposite = -1;
            // if (onTurn == 1) opposite = 0;
            // else if (onTurn == 0) opposite = 1; 

          for (int i = 0; i < toFlip.size(); i++) {
            ArrayList<Integer> tile = toFlip.get(i);
            int r = tile.get(0);
            int c = tile.get(1);
            if (playground[r][c] == onTurn) break;  // fix
            ...
          }
        }
        ```

        
