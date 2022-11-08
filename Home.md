# Design:
Package
1.	battleship
# Classes
1.	Board
2.	Game
# Board Class:
1.	Generates the boards of both the players
2.	Places the ships on the board at random locations vertically or horizontally.
3.	Constraints
* Board size 10*10
* Number of ships – 4
* Ship sizes 2,3,4,5 – Named as S2, S3, S4, and S4
* Ship alignment – Vertical, horizontal
* Ships should not the collided with each other
* Ships must fix with the board

# Game Class:
1.	Players plays the game taking alternate turns
2.	Computer plays its game
3.	Player2 gives location coordinates through command prompt
4.	Score board is maintained. Initially all scores were set to the ship length. If there is a hit decrement the score corresponding to the ship. Ship sinks when the corresponding score becomes 0
5.	Update the score of the player upon ship sunk
6.	Declare the player a winner when all ships were sunk
7.	Constraints
* 7.1.	Player’s input much be an integer
* 7.2.	Player’s input value should be less than 10
* 7.3.	Player should not choose the square that was already chosen.
* 7.4.	Location coordinates range – 0-9

# Command Line Execution:
Compile: javac battleship\Board.java
Run: java battleship.Board 
