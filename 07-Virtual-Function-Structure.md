Instead of `file` and `rank` properties within `ChessPiece`, we now have an entire `Field` class, for a handy way to refer to fields, compare them, print them out, etc.

We have two new true virtual functions in `ChessPiece`, making `ChessPiece` abstract.
```c++
virtual Field* getPlayableMoves() = 0;
virtual bool checkIfLegal(Field field) = 0;
```
This will be swiftly undone as I realize what I am doing, and replaced with normal virtual functions.

`getPlayableMoves()` is meant to return a list of fields a selected piece can be moved to within the rules of the game.

`checkIfLegal()` checks whether a singular move is according to the rules of the game.

There were some changes to constructors and print as well.