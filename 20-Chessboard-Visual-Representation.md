We finally see something in our so far abandoned, empty window, and it's the chessboard!

![Chessboard](https://github.com/MATF-RG18/RG136-chess/blob/master/Screenshots/01%20Chessboard%20Visual%20Representation.png?raw=true)

It's comprised of 3D SolidCubes. I decided to implement a perspective like this so it would be easier to view the board from above and analyze the position, while still having a 3D feel, which will become obvious when I insert the pieces.

The lower left field (A1) is currently hovered over by the highlight used for selection. In `main.cc` I implemented a `onSpecialKey()` function to forward to OpenGL which analyzes input of keyboard arrows, using them to navigate the board with the highlight. At this point you still cannot select fields, that will come later.