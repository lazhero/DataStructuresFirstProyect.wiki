# Creation of the board
For the creation of the board, there were various methods involved in the process.

## Board (class)
### startBoard
This method is the one in charge of connecting all the methods needed to initialize the board, such as creating the content and the visuals and calling the game manager.

***

## PathGenerator (class)
### generateCircle
This method generates a n-length  board using the square class

### generatePhase1
This method creates a "u" using squares

Los metodos inician con una posicion ir utilizado generadores de coordenadas, que modifican una de las coordenadas X Y, dependiendo de que generador estamos utilizando. 
Para formar el circulo se utiliza CoorR, CoorD, CoordL,CoordU.
En el caso de GeneratePhase debe utilizarse los generadores en orden diferente dependiendo en que cara del tablero se encuentra,por ejemplo para la cara izquierda se utilizan CoordR,CoorD,CoordL 

***

## GameManager (class)
### GameManager
StarTurn
Mueve al jugador N espacios, si N> 0 avanza hacia delante, si N<0 retrocede. Utiliza una variable para determinar que jugador mover, por su parte cada numero de jugador tiene asociado un nodo de la lista, al avanzar va obteniendo el siguiente nodo.

Teleport()
Obtiene una random la posicion random en el tablero, y ubica al jugador 

Exchange()
Intercambia la posicion de dos jugadores, intercambiando los nodos asociado a cada uni y redibujandolo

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
This class shows the information, after a duel, who wins, who loses and what will happen to the players.
###