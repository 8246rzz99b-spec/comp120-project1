# comp120-project1
Tic-Tac-Toe vs. the Computer

This is my tic-tac-toe project for COMP 120. I made it in C, and it runs in the terminal. You play as O and go first every game. The computer plays as X and picks an empty square at random.

How to run it

Open a terminal in the folder where you saved tic_tac_toe.c. If you are using VS Code, you can open that folder and use the terminal inside VS Code. You need GCC to use the commands below.

Windows PowerShell

gcc -std=c11 -Wall -Wextra -pedantic tic_tac_toe.c -o tic_tac_toe.exe
.\tic_tac_toe.exe

macOS or Linux

gcc -std=c11 -Wall -Wextra -pedantic tic_tac_toe.c -o tic_tac_toe
./tic_tac_toe

The first command compiles the C file. The second command starts the game.

How to play

At the start of the game, the board looks like this.

 0 | 1 | 2
---+---+---
 3 | 4 | 5
---+---+---
 6 | 7 | 8

Type a number from 0 to 8 and press Enter. For example, if you enter 4, your O goes in the middle. After that, the computer tells you which square it picked. The board is printed after each move so you can see what changed and which squares are still open.

If you enter a number outside the board, like 9, the program asks you to try again. It also asks again if you enter a letter or pick a square that already has an O or X.

To win, you need three of your symbols in a row, a column, or a diagonal. If the board fills up and nobody wins, the game is a draw. When the game ends, type y to start a new game or q to quit.

How I set up the code

I used one char array with nine spots for the board. Each empty spot starts as a space. When display_board prints the board, it makes a temporary copy and changes the spaces to numbers. That lets the player see which squares are open while the game still stores those squares as spaces.

I split the game into smaller functions so the order of each turn is easier to follow. Here are a few of the main ones.

• get_human_move keeps asking until the player enters a number for an empty square.
• get_computer_move uses rand() to pick a square. If the square is taken, it picks again.
• is_winner checks the three rows, three columns, and two diagonals for the current player’s symbol.
• play_game handles one game. It takes a turn, shows the updated board, and checks for a winner before switching players.
• play_again reads the answer at the end. When you choose y, the next game starts with a fresh board and O goes first again.

One detail in play_game is that it checks for a win after every legal move, including the ninth one. The last move can fill the board and still give O three in a row, so the program only calls it a draw after checking for that win.