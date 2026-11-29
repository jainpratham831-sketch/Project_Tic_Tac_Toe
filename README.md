Project Name- Tic Tac Toe

Team Members- Pratham Jain Manish Tyagi Kushal Yadav Chinmay Gupta

Description- This is a two-player, console-based Tic Tac Toe game written in C. The 3x3 board is shown with squares numbered 1 to 9, and Player 1 (X) and Player 2 (O) take turns entering the number of the square they want to mark. The first player to get three marks in a row, column or diagonal wins. If all nine squares are filled with no winner, the game is declared a draw, and the players can then choose to play again.

Features- ● Numbered 3x3 board that is redrawn after every move ● Two-player turn system alternating between X and O ● Input validation: rejects letters, numbers outside 1-9, and already-taken squares, without losing the player's turn ● Automatic win detection across all 3 rows, 3 columns and 2 diagonals ● Draw detection when the board is full ● Replay option at the end of each game (y/n)

How to Compile and Run Open a terminal in the folder containing gamecode.c. Compile: gcc -Wall gamecode.c -o gamecode Run: ./gamecode (on Windows: gamecode.exe) Enter a number from 1 to 9 to place your mark. After the game, type y to play again or n to quit.
