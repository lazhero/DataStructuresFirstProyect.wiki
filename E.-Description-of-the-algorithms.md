# Creation of the board
For the creation of the board, there were various methods involved in the process.

## Board (class)
### startBoard
This method is the one in charge of connecting all the methods needed to initialize the board, such as creating the content and the visuals and calling the game manager.

***

## PathGenerator (class)
### generateCircle
This method generates an n-length  board using the square class

### generatePhase1
This method creates a "u" using squares

The methods start with a position being generated with different coordinates, these modify the x and y coordinates depending on which generator is being used.

To create the circle we used CoorR, CoorD, CoordL,CoordU.

In GeneratePhase it was needed to use the generators in a different way, it depends on which side of the board you're standing on, for example for the left face it's needed to use CoordR,CoorD,CoordL.

***

## GameManager (class)
### GameManager
StarTurn
It moves the player N spaces, if N>0 is true it moves the player forward, if N<0 it goes backward. It uses a variable to know which player it needs to move, on the other hand, each player number has an associated node from the list, as it progresses it obtains the next node.

Teleport()
It obtains a random position on the board and moves the player there.

Exchange()
Exchanges the position of two players, it exchanges the nodes associated to each player and re draws them.

***

# Dice
Two random numbers between 1 and 6 are generated and added up.
###

***

## YellowSquare (class)
This event activates the event information window, and after hitting the ok button, activates the chosen event
###

***
## AfterEvent(class)
This class shows the information, after a duel, who wins, who loses, and what will happen to the players.
###