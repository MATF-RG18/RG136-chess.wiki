I wrote a function `print()` in `Chessboard` to allow myself to test piece movement implementations. The output looks something like this:

```WRa1 WNb1 WBc1 WQd1 WKe1 WBf1      WRh1
Wpa2 Wpb2 Wpc2 Wpd2      Wpf2 Wpg2 Wph2 
                         WNf3           
                    Wpe4                
                    Bpe5                
                                        
Bpa7 Bpb7 Bpc7 Bpd7      Bpf7 Bpg7 Bph7
BRa8 BNb8 BBc8 BQd8 BKe8 BBf8 BNg8 BRh8
```

This function is available in the current version of the game to anyone editing the code, but since it was essentially a debugging tool it's not printed out by default.

Because I got a bit carried away copy-pasting before, in commit `16 - Fixed Notation Errors` I changed it so that all the pieces wouldn't be Queens.