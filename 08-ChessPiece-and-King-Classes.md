`King` class is implemented in a very similar fashion to what it ended up being, so for clarification of the implementation at this stage, you may check the comments in the current code.

`bool ChessPiece::fieldAttackedOrOccupied(Field field, Chessboard cb)` was added to `ChessPiece` to make it easier to determine the legal moves in `King`.

A `Chessboard` class was added, containing:
* a matrix of `ChessPiece*` pointers, which is our chessboard essentially, containing `nullptr` if the corresponding field is empty, and a pointer to a chess piece on the field if not
* two matrices of booleans, containing whether corresponding fields are attacked by black or white, respectively
* function for printing the chessboard in the terminal for testing

Because I was lazy at this point, there was a memory leak in a `ChessPiece` constructor:
```c++
//HACK: Leaking memory
this->field = *(new Field(file,rank));
```
which I fixed in the following commits.