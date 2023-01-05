Para ganar el juego, el jugador deberá atravesar los 10 niveles SIN PERDER.
El perder la partida en cualquier momento antes de llegar al final, implica volver a empezar desde el primer nivel del juego. Esta nueva partida tendrá las modificaciones de dificultad pertinentes en base al “run” anterior.

### Sistema de generación de contenido (PCG)

Dadas las características de los algoritmos de PCG elegidos para la generación de mapas, se utilizará el método de random walk para los niveles que representan calabozos, mientras que para los niveles del castillo y fuerte se utilizarán aleatoriamente los algoritmos de room first y partición binaria de espacio.

Asimismo, se colocarán en forma procedural los enemigos (tanto en posición como en cantidad y tipo), punto de partida, ítems, llave y puerta de salida.

### Sistema de dificultad adaptativa (DDA)

Para poder calibrar la experiencia al nivel de juego del jugador, se implementará un sistema de dificultad adaptativo. Este sistema busca encontrar el punto óptimo de desafío para el jugador sin llegar a que se frustre (por lo difícil) ni se aburra (por lo fácil).

Al implementarlo se van a designar 10 niveles de dificultad siendo el valor 10 el que represente la mayor dificultad posible. En particular, este valor va a afectar la cantidad de ítems de curación y de recarga de maná dispersos por los distintos calabozos como así también las estadísticas propias de cada enemigo dentro del juego haciéndolos más débiles o más fuertes.

Al perder el juego, el juego ajustará la dificultad bajando el nivel en 1 punto. Al terminar la aventura, el juego comenzará nuevamente desde el primer nivel, pero con dificultad aumentada en 1 punto. El objetivo final será finalizar el juego en el máximo nivel de dificultad (10).
