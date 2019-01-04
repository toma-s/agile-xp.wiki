The aim is to find bugs in the legacy program and fix them, but keep the original structure of the code. The user should write his/her own tests to find the bugs and fix them.

### Source code

* [Original legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiLegacyBuggy.java)

* [Fixed legacy code](https://github.com/s-thora/agile-xp/blob/master/sample%20project/src/ReversiLegacy.java)

* [Hidden tests](https://github.com/s-thora/agile-xp/blob/master/sample%20project/test/ReversiLegacyTest.java)

### Bugs to find

1. **Move on not empty tile**

    Function *isValidMove* returns *true* if the move is made on a tile, which isn't empty. The function should return _false_ in that case.

    Example:

    <kbd><img src="https://github.com/s-thora/agile-xp/blob/master/images/move_on_occupied.png" data-canonical-src="https://github.com/s-thora/agile-xp/blob/master/images/move_on_occupied.png" height="250" /></kbd>
    
    

1. **Move out of the board**

    Function *isValidMove* should check if the move is within the board bounds before searching tiles to flip.

    Example:

    <kbd><img src="https://github.com/s-thora/agile-xp/blob/master/images/move_out_of_board.png" data-canonical-src="https://github.com/s-thora/agile-xp/blob/master/images/move_out_of_board.png" height="250" /></kbd>

    
1. **Double flip doesn't work properly**

    * Example:

    <kbd><img src="https://github.com/s-thora/agile-xp/blob/master/images/double_flip_wr_flip.png" data-canonical-src="https://github.com/s-thora/agile-xp/blob/master/images/double_flip_wr_flip.png" height="500" /></kbd>

    * Original code:

        Function *isValidMove* looks for the tiles to be flipped. It searches in 8 directions. It returns *true* if it finds tiles to flip in one of the directions. 

        The function returns *true* after a successful search in each of the directions.

        Example for the right direction:

        ```java
        private boolean isValidMove(int r, int c, boolean flip) {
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
    
        Function should search in all 8 directions, instead of stopping when the first correct one was found.

        Function *isValidMove* would have a boolean variable *valid*, which would mean that there were found tiles to flip and the flipping is valid. Initially the *valid* variable is set as *false*. The function will set *valid* as true instead of returning *true* after a search in every direction. The function will return the value of *valid* at the end.

        Example for the right direction:

        ```java
        private boolean isValidMove(int r, int c, boolean flip) {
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

    When the tile is flipped, the number of 'X's and 'O's is updated.

    * Example:

        <kbd><img src="https://github.com/s-thora/agile-xp/blob/master/images/double_flip_wr_count.png" data-canonical-src="https://github.com/s-thora/agile-xp/blob/master/images/double_flip_wr_count.png" height="500" /></kbd>

    * Original code:

        Function *flipTiles* does not check if tile to be flipped has the same value as the player on turn.

        So, when 'O' is on turn, the tile which already has 'O' value, can be flipped into 'O' again and the number of 'O' tiles will increase.

    * Solution example:

        Check if tile to be flipped has the same value as the player on turn, break otherwise.

        ```java
        private void flipTiles(ArrayList<ArrayList<Integer>> toFlip) {
          for (int i = 0; i < toFlip.size(); i++) {
            ArrayList<Integer> tile = toFlip.get(i);
            int r = tile.get(0);
            int c = tile.get(1);
            if (playground[r][c] == onTurn) break;  // fix
            ...
          }
        }
        ```

        
