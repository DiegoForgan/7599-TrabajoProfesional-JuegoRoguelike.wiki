## Introducción
La dificultad de un juego es un factor fundamental del mismo. Esto es asi ya que puede frustrar o aburrir al jugador de turno si ésta no se encuentra calibrada y escalando de forma correcta y progresiva.

Por ese motivo, nuestro acercamiento fue pensar a la dificultad como un concepto que se pueda adaptar a las necesidades de desafio de cada persona y en esta sección se plasman las evidencias de ello.

<p align="center">
  <img width="400" src="https://raw.githubusercontent.com/DiegoForgan/7599-TrabajoProfesional-JuegoRoguelike/develop/Docs/dda.flow.channel.png" alt="Autómata celular"/>
  <br />
  <i>Figura 1</i> - Concepto de flujo de dificultad<sup>1</sup>
</p>

Podemos decir que existe un "flujo" entre estos dos estados, en los que el juego debe intentar permanecer, en términos de dificultad.

## Puntos Sensibles
En _Escape From Nodnol_ tenemos algunos puntos fundamentales que podemos manipular para aumentar o disminuir la dificultad asociada al juego. Fueron estos puntos los que tuvimos que tomar en cuenta a la hora de implementar mecánicas para hacer más fácil o difícil el recorrido por los niveles.

Algunos puntos sensibles en el sentido previamente explicado son:

* Cantidad de enemigos en el mapa.
* Tipo de enemigos a instanciar.
* _Stats_ de los enemigos (cuanto daño hacen, su velocidad, su cadencia de ataque, etc.).
* Tamaño de los niveles.
* Cantidad de ítems presentes en el mapa.
* Beneficio otorgado por los ítems (cuanto curan, cuánta mana otorga, etc.).

## Puntos Considerados
Si bien todos los puntos anteriormente descritos influyen directamente en la dificultad y la experiencia de juego, se tomó la decisión de implementar sistemas adaptativos para algunos de ellos. Esta decisión viene aparejada fundamentalmente de la dificultad (valga la redundancia) de generar un óptimo nivel de desafío para el jugador.  
Hay factores como las _stats_ de los enemigos que nos dimos cuenta rápidamente que pueden desbalancear por completo el juego y deberían ser modificados una vez que el resto del diseño se asiente.

Por ese motivo, elegimos utilizar los siguientes aspectos para manejar la dificultad:  

* Cantidad de enemigos en el mapa.
* Tipo de enemigos a instanciar.
* Cantidad de ítems presentes en el mapa.

### Sistema Hamlet
Para lograr el cometido de variar la dificultad, hemos utilizado una interpretación propia y muy simple del **Sistema Hamlet**<sup>2</sup>, utilizado en el motor del conocido juego HalfLife. Esencialmente, lo que se hace en nuestro caso es parametrizar la "oferta" de ítems y enemigos al nivel de dificultad seleccionado (aunque se cuenta con una cuota de aleatoriedad), ajustándolos si el jugador pierde, o aumentándola si logra vencer un nivel dado.

Desde el punto de vista del jugador, cada nivel del juego se puede representar con la siguiente máquina de estados, siendo el objeto a encontrar la llave. Podría interpretarse a su vez la puerta como un obstáculo, o bien decir que este componente del ejemplo no está presente en nuestro juego.

<p align="center">
  <img width="512" src="https://raw.githubusercontent.com/DiegoForgan/7599-TrabajoProfesional-JuegoRoguelike/develop/Docs/dda.game.states.png" alt="Autómata celular"/>
  <br />
  <i>Figura 2</i> - Diagrama de estados del jugador durante el <i>gameplay</i><sup>3</sup>
</p>

En versiones más avanzadas de este tipo de implementaciones, el juego puede alterar la "oferta" en tiempo real, en base al estado actual y los parámetros que han sido configurados para ser monitoreados. 

Como ya hemos mencionado en otras secciones, este tipo de sistemas es muy difícil de _tunear_, y se requeriría de un largo proceso iterativo con jugadores experimentados para lograrlo, sobre todo al aumentar la cantidad de parámetros a modificar y monitorear.

## Estrategias
Describimos a continuación las distintas estrategias utilizadas para graduar la dificultad:  

### Cantidad de enemigos en el mapa  
Esta estrategia consiste en determinar con un componente azaroso y un factor basado en la dificultad, la cantidad de enemigos de un tipo que van a instanciarse en el mapa. La lógica detras de esto es sencilla y sus resultados se ven rápidamente. Por pruebas que pudimos ir haciendo es considerablemente mas difícil terminar un nivel de forma satisfactoria cuantos más enemigos haya.  

### Tipo de enemigos a instanciar  
Como no todos los enemigos tienen las mismas características, tenemos el caso de entidades mas fuertes y otras mas débiles. Cuanto más débiles sean los enemigos del mapa, más fácil será el juego y viceversa. Esta estrategia es implementada en conjunto con la estrategia anterior.

### Cantidad de ítems presentes en el mapa
Esta estrategia es análoga pero contraria a la estrategia de _Cantidad de enemigos en el mapa_ ya que como tenemos items que **benefician** al jugador, cuantos mas haya en el mapa, más fácil será atravesarlo. En resumen, la estrategia es similar pero invirtiendo el efecto de las cantidades. 

## Elección de la dificultad
El jugador puede seleccionar el nivel de dificultad inicial desde el menú de opciones, sin embargo dependerá de su rendimiento si el juego le propondrá bajarlo o subirlo.  
Para lograr esto, simplemente se verifica la finalización de los 10 niveles presentes en el juego. Cuando se termina el juego en un nivel distinto al nivel de dificultad máximo, el juego automáticamente invitará una nueva partida subiendo en 1 el valor de la dificultad.  
En caso de perder, el juego sugerirá bajar el nivel del desafío hasta lograr una mayor masterización de los controles y _gameplay_.

---

<sup>1</sup> Zohaib, Mohammad. <ins>Dynamic Difficulty Adjustment (DDA) in Computer Games: A Review</ins>. Hindawi. Advances in Human-Computer Interaction. Volume 2018, Article ID 5681652. Sección 1, página 2.  
<sup>2,3</sup> Zohaib, Mohammad. <ins>Dynamic Difficulty Adjustment (DDA) in Computer Games: A Review</ins>. Hindawi. Advances in Human-Computer Interaction. Volume 2018, Article ID 5681652. Sección 3, página 6.
