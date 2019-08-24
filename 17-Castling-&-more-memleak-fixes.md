Implemented castling as a legitimate move in `King` and `Rook`. I later realized it would be ambiguous if the move is played with the rook, as well as that even if it weren't there was a nasty `segfault` lurking in my attempt at implementing it, so it was removed from `Rook` and remains only in `King`.

I also deleted all of the dangling references in all of the pieces.