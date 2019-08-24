Implemented a `Move` class.

```c++
class Move{
	public:
		Move(Field* dest, ChessPiece* moving, Chessboard cb);

		Field* from;
		Field* dest;
		ChessPiece* moving;
		ChessPiece* eaten = nullptr;

		string toString(void);
};
```

It's a class containing one move, including field from which and to which we're moving a piece, piece that we're moving, and a possible piece that we're eating. Eaten piece is necessary for undoing moves later.

Made printing a bit prettier.