 Welcome to the twE105_1920-zoso_games wiki!
# **ADIOS CALAVERA**
Este programa es un juego basado en uno de mesa que podríamos encontrar en cualquier casa.
El juego consiste en que cada jugador avance con sus respectivas piezas hasta cruzar la linea final con todas sus fichas.
El programa esta diseñado para dos jugadores, cada uno cuenta con 8 fichas o piezas, además nos permite realizar diferentes funciones como el menú de inicio, finalizar turno, guardar partida y continuarla, etc. Se ha creado un tablero específico para este juego a través de un fichero de texto.


# **Objetivos principales**
El objetivo principal ha sido en todo momento recrear un juego de tablero. Se ha conseguido crear un juego que enfrenta a dos jugadores, con sus respectivas fichas, las cuales están en direcciones perpendiculares respecto a las del otro jugador.
Gracias a determinadas funciones podemos sabes la posición actual de las fichas, el número de movimientos que le corresponde a cada una, la posibilidad de realizar el movimiento deseado, en el caso que no se pudiera realizar ese movimiento el jugador sería avisado. Por ultimo otro de los objetivos principales es que el programa te avise una has vez has logrado el objetivo del juego, es decir ganar a tu adversario.

En cuanto al resultado, final se han podido cumplir los objetivos, incluso añadiendo alguna función extra.
### Funciones que realiza el juego
- Menú principal: el juego te da la opción de empezar una nueva partida, con combinación básica y de regresar al menú.
- Piezas y movimiento de piezas: el juego contiene varias funciones que se encargan de: seleccionar las coordenadas de la ficha y revisar si la pieza seleccionada pertenece a ti o al otro jugador. También comprueba si hay o no hay alguna ficha en la casilla seleccionada y si el movimiento es correcto, con una función que comprueba si es posible moverse hacia el destino, si queda movimiento y si hay obstáculos en el camino. Otras funciones controlan si es tu turno y la cantidad dependiendo de la posición de la pieza.
- Cambio de turno: una vez el jugador a realizado sus correspondientes y deseados movimientos, aparece la función fin de turno que pregunta al usuario si ha acabado ya y se desea continuar la con la partida. Posteriormente el turno es cedido al otro jugador.
- Legada a meta: con otra función nos avisa cuando una pieza haya llegado a la meta, es decir al final del tablero.
- Fin del juego: por último cuando un jugador consiga mover todas sus fichas hacia la meta, por consecuencia ganando, una función avisará del final de la partida y del ganador.
-Guardar y continuar partida: el juego tiene la opción de guardar hasta 5 partidas poniéndoles nombre y continuarla en otro momento, además de la posibilidad de sobrescribir partida.
### Ficheros 
- Se han utilizado ficheros para el tablero el cual nos proporciona su forma y dimensiones, para obtener los peones (fichas), su forma y su disposición inicial en el tablero. Para el tema de las fichas al haber dos jugadores encontramos dos ficheros, con diferente representación de piezas en cada uno para poder distinguir las de un jugador y otro.
También incluye las coordenadas del tablero en donde no se pueden realizar movimientos o estacionamientos, lo que incluye el centro y las dos casillas.
