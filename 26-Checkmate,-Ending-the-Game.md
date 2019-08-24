This commit added check and end conditions.

For Draw:
* Stalemate - no moves can be made by the party whose turn it is, but they're not under check
* 75 Move Rule - if 75 moves are played without moving a pawn, the game is automatically drawn
* Insufficient Mating Material - if it's impossible to checkmate for both parties, regardless of how stupidly the opponent plays, the game is automatically drawn

Some Drawing conditions weren't implemented, including:
* There is sufficient mating material, but the position is blocked.
* Three-fold repetition. 

For win:
* The king is checked
* There's no piece that could move to change that
Note: There was a bug with this at this point where I checked for mate for the wrong player color, that was subsequently fixed.

If one of the ending conditions above is reached, the game automatically resets on the next key press.

If a king is under check, the player can no longer play any moves that don't remove that check.

![Midgame](https://github.com/MATF-RG18/RG136-chess/blob/master/Screenshots/03%20Mid-game%20Position.png?raw=true)