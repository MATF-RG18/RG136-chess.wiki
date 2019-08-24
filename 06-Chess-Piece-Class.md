In this commit I introduced:
```c++
enum PlayerColor{
	White,
	Black
};
```
Which, evidently, is a handy way to refer to player/piece color within the game.

Declaration and definition of the class `ChessPiece` was also added, which includes:
* color of the piece
* string name of the piece
* rank and file the piece is positioned on (this will later change into Field class)
* getters
* overloaded `<<` operator for `ostream` to print info about the chess piece
* print function

The implementations are all pretty straightforward.

I also included "skeletons" of declarations of other piece functions, which inherit `ChessPiece`.