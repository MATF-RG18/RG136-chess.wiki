This commit introduces a `Game` class which will hold and update game states.

```c++
class Game{
	public:
		Game();
		Game(Chessboard* cb);
		
		Chessboard* cb;

		void playMove(Move* move);
		void playMove(Field* dest, ChessPiece* moving);

		Move undoMove(void);

	private:
		list<Move*> moveHistory;
		//TODO: hashmap with previous positions
};
```

`playMove()` and `undoMove()` functions were implemented here. One move, containing field from which and to which you're moving a piece, the piece being moved, and a piece being eaten (for undoing) is an argument to the `playMove()` function. It checks whether the move is legal and performs it if it is. Played moves are saved in a list of moves, which is used to then undo them later if necessary.

The `TODO` here refers to a particular drawing condition, which I didn't have time to implement as of 25th of August 2019, and that's **Threefold Repetition**. Namely, if the exact same position is repeated three times, the game is automatically drawn. I wanted to make a hashmap of all possible positions (which is why I also overloaded `==` and `!=` for `Chessboard`) with `Chessboard` as key and `int` counter as value, so the game would be automatically drawn in that case.