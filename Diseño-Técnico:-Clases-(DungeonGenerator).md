## Introducción
En esta seccion se describirá un poco el objetivo y las particularidades de implementacion acerca de la clase _DungeonGeneratorManager_.  
Tratandose de un juego con componentes PCG para su creacion de niveles, es de esperarse que esta clase sea de un grado de importancia elevado y es por ese motivo que vamos a describirla.

## Responsabilidades/Funciones

Las funciones que debe realizar la clase _DungeonGeneratorManager_ son:

* Seleccionar el algoritmo correcto o la estrategia de selección de algoritmo adecuada para crear los distintos _dungeon_ (calabozos/niveles)
* Realizar el dump del calabozo actual cuando es requerido por el usuario
* Ejecutar las tareas de manera ordenada y en sintonía con el _flow_ del juego para no entrar en potenciales errores

## Diseño de la Clase
Esta clase se diseñó teniendo en cuenta que iba a ser la gestora de todas las interacciones que involucren crear un nuevo calabozo desde cero.  
Por ese motivo, es importante que se mantenga instanciada durante todo el loop principal de juego (esto implica desde el inicio de la primer cutscene o cinemática hasta el final del epilogo o que el jugador decida salir por voluntad propia y volver al menú principal). Al tener este _GameObject_ presente únicamente en la escena correspondiente al juego, solucionamos esta parte del problema.

## Implementación
 _GenerateDungeonUsingRandomAlgorithm_, _GenerateRandomWalkDungeon_, _GenerateCorridorFirstDungeon_, _GenerateRoomFirstDungeon_
### PlaySound y StopSound  
 

### UpdateVolume

