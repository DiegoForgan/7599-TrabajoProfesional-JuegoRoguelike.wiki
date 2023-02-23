## Introducción  
Esta sección explica el funcionamiento, implementacion y _tradeoffs_ asociados al algoritmo de generación de mapas _CorridorFirst_.

## Funcionamiento / Descripción
Como su nombre lo indica, _CorridorFirst_ ("Pasillos Primero"), es un algoritmo que comienza la creación de los mapas construyendo los pasillos que van a vincular las distintas habitaciones del mismo.

Los pasos realizados por esta estrategia son:

1. Para comenzar, se realiza una pasada similar a la del algoritmo previo [_Random Walk_](https://github.com/DiegoForgan/7599-TrabajoProfesional-JuegoRoguelike/wiki/Dise%C3%B1o-T%C3%A9cnico:-Generaci%C3%B3n-Procedural-de-Contenido-(PCG)-(simple-random-walk)) pero con el objetivo de generar tramos horizontales y verticales que hagan de pasillos. 
2. Durante este proceso, se van guardando aquellas posiciones que son candidatas a contener una habitación, ya sea porque son el final de un pasillo o porque son intersecciones de un pasillo horizontal y otro vertical.
3. A través de un cálculo y algunos parámetros configurables, se determina la cantidad de habitaciones a crear. 
4. Tomando el listado de ubicaciones candidatas a tener habitaciones y el valor previamente mencionado, se comienza a crear cada habitación. Aquí tomamos la decisión de generar las habitaciones con el algoritmo de [_Random Walk_](https://github.com/DiegoForgan/7599-TrabajoProfesional-JuegoRoguelike/wiki/Dise%C3%B1o-T%C3%A9cnico:-Generaci%C3%B3n-Procedural-de-Contenido-(PCG)-(simple-random-walk)) y por lo tanto cada una de ellas tiene forma irregular.
5. Finalizada la colocación de habitaciones, se verifica que no queden pasillos sin salida, y en caso de haberlos se guardan esas ubicaciones.
6. Se agregan habitaciones en los pasillos sin salida encontrados en el punto anterior.
6. El proceso termina con la creación de las paredes alrededor de los pisos definidos.

Este método resulta de la combinación entre una versión adaptada del algoritmo de la **caminata del borracho**<sup>1</sup> para la generación de los pasillos y [_Random Walk_](https://github.com/DiegoForgan/7599-TrabajoProfesional-JuegoRoguelike/wiki/Dise%C3%B1o-T%C3%A9cnico:-Generaci%C3%B3n-Procedural-de-Contenido-(PCG)-(simple-random-walk)) para las habitaciones.

## Pros y Contras del Algoritmo
### Pros
A continuación listaremos aquellos aspectos que nos resultan positivos de usar este algoritmo:  

*  Se generan niveles con una separación bastante marcada entre habitaciones y pasillos. 
*  Los niveles generados permiten al jugador explorar más y dosificar el encuentro con enemigos. Esta es una mejora considerable respecto del [_Random Walk_](https://github.com/DiegoForgan/7599-TrabajoProfesional-JuegoRoguelike/wiki/Dise%C3%B1o-T%C3%A9cnico:-Generaci%C3%B3n-Procedural-de-Contenido-(PCG)-(simple-random-walk)) simple donde todas las entidades comparten una única gran habitación.

### Contras
Aquí listaremos aquellos aspectos negativos que encontramos al utilizar el algoritmo:

* Utilizando el algoritmo sin modificar, los pasillos generados eran de un ancho bastante pequeño haciendo que por momentos el nivel no sea jugable. Tuvimos que atacar este problema interviniendo la etapa de creación de pasillos.

## Implementación  
A continuación se exponen los aspectos más relevantes de la implementación realizada.  

### Método _CorridorFirstGeneration_
``` c#
private void CorridorFirstGeneration(){
        HashSet<Vector2Int> floorPositions = new HashSet<Vector2Int>();
        HashSet<Vector2Int> potentialRoomPositions = new HashSet<Vector2Int>();
        //1. We create the corridors of the new dungeon according to the parameters set by the designer
        CreateCorridors(floorPositions, potentialRoomPositions);
        //2. With the information about the different corridors present on the map,
        //   we proceed to create rooms at random BUT POSSIBLE positions
        HashSet<Vector2Int> roomPositions = CreateRooms(potentialRoomPositions);
        //3. With corridors and some random rooms generated, we get the dead ends that were not filled by a room.
        List<Vector2Int> deadEnds = FindAllDeadEnds(floorPositions);
        //4. Given the dead end candidates, rooms are created when necessary.
        CreateRoomsAtDeadEnds(deadEnds, roomPositions);
        //5. Information about corridors and rooms is merged
        floorPositions.UnionWith(roomPositions);
        //6. Draw floor tiles on screen to represent corridors and rooms
        tilemapVisualizer.PaintFloortiles(floorPositions);
        //7. Finally, walls are calculated and then drawn on screen to complete the dungeon
        HashSet<Vector2Int> wallsPositions = WallGenerator.GenerateWalls(floorPositions);
        tilemapVisualizer.PaintWallstiles(wallsPositions);
    }  
```
### Método _CreateCorridors_
``` c#
private void CreateCorridors(HashSet<Vector2Int> floorPositions, HashSet<Vector2Int> potentialRoomPositions)
    {
        Vector2Int currentPosition = startPosition;
        potentialRoomPositions.Add(currentPosition);
        
        for (int i = 0; i < corridorCount; i++)
        {
            List<Vector2Int> corridor = GenerateDungeonRandomWalkCorridor(currentPosition, corridorLength);
            currentPosition = corridor[corridor.Count - 1];
            potentialRoomPositions.Add(currentPosition);
            floorPositions.UnionWith(corridor);
        }
    }  
```  
### Método _CreateRooms_  

``` c#
private HashSet<Vector2Int> CreateRooms(HashSet<Vector2Int> potentialRoomPositions)
    {
        HashSet<Vector2Int> roomPositions = new HashSet<Vector2Int>();
        int roomsToCreateCount = Mathf.RoundToInt(potentialRoomPositions.Count * roomPercent);

        List<Vector2Int> roomsToCreate = potentialRoomPositions.OrderBy(x => Guid.NewGuid()).Take(roomsToCreateCount).ToList();

        foreach (Vector2Int roomPosition in roomsToCreate)
        {
            HashSet<Vector2Int> roomFloor = RunRandomWalk(roomPosition);
            roomPositions.UnionWith(roomFloor);           
        }

        return roomPositions;
    }
```
## Ejemplo de dungeon generado con este algoritmo
Debajo se presenta un dungeon generado por el juego utilizando este algoritmo. Como se puede apreciar, el resultado es un híbrido de los otros dos métodos implementados.

```
                                                                            █ █                    
                                                                           █ █ █  █    ██          
                                                                        ██ █   █ █ █  █  █         
                                                    ██                 █  █ █  █ █  ██   █         
                                                   █  █        █       █   ██  ███  █   ███        
                                                ███ █ ████   ██ █      █                   █       
                                               █   █  █   ███    █     █ █ █               █       
                                               ██  █  █         █     ██    █              █       
                                              █             █   █    █                     ██      
                                             █                  █     ██                  █  █     
                                             █                  █  ███                       █     
                                             █                  █ █                      ███ █████ 
                                            █           ██      ████ █                   ███      █
                                           █                                                    █ █
                                            █                                                   ██ 
                                            █                                          ████     █  
                                             █                                            ████  █  
                                              █         ██████    ████████            ████    █ █  
                                              █        █     █    █       ████         █     █  █  
                                               █    ███       █  █           █     ████     █   █  
                                               █    █          ██            █    █          ███   
                                               █    █                        █    █                
                                               █    █                        █    █                
                                               █    █                        █    █                
                                               █    █                        █    █                
                                               █    █                        █    █                
                                               █    █                        █    █                
                                               █    █                        █    █                
                                               █    █                        █    █ █              
                                               █    █                     ████     █ █             
                                               █    █                    █           █             
                                               █    █                     █ █     █ █              
                      █                        █    █                     █         ███            
                     █ ██ ████                 █    █                    █             █           
                 ██  █ █ █    █                █    █                    █             ██          
                █  ██         █                █    █                    ██              █         
             ██ █       █  █ █                 █    █                   █                █         
            █  ██            █                 █    █                   █                █         
             █            █  █                 █    █                  █                 █         
           █  █            ██                  █    █                  █   █           ██          
        █ █ ███            ██                  █    █                ███             █ █           
       █ ██                  █                 █    █               █  █               █           
 ██   █                     █ ██████████████████    █████████████████                  █           
█  █  █                                                                              ██            
█   ██                                                                           ████              
██        █                                                                      █                 
  ██   █  █                                                                      █                 
  █       █ ███         ████████████████████████    █████████████████████  █     █                 
  █ ████  ██  █        █                       █    █                    ███     █                 
   █   █   █   ██     █                        █    █                      █     █                 
        █  █     █    █                        █    █                       █  ██                  
        █ █      █    █                        █    █                        ██                    
         █     ███    █                        █    █                                              
              █       █                        █    █                                              
               ██     █                        █    █                                              
                 █    █                        █    █                                              
                 █    █                        █    █                                              
                 █    █                        █    █                                              
                 █    █                        █    █                                              
                 █    █                        █    █                                              
                 █    █                        █    █                                              
                 █    █                        █    █                                              
                 █    █                   ███  █     █                                             
                 █    █                  █   ███     █                                             
                 █    █                 █             █                                            
                 █    █                 █     █      █                                             
                 █    █                  █            █                                            
                 █    █              ████      █      █                                            
              █ █     █             █                █                                             
             █ █ █    █             █                ████                                          
             █ ███    █            █                     █                                         
            ██ █ █    █            █  █                  █                                         
           █     █    ██████████████ █               █   █                                         
           █    ██                                      █                                          
          █     █                                      █                                           
        ██                                           █ █                                           
       █                                          ██ ██                                            
       █                 ████████████████       █ █ █                                              
       █                      █        █      ██  █                                                
       █              █  ████ █         █          █                                               
        █                 █    █        █     █████                                                
         ██                  ██        █        █                                                  
          █                ██          █       █                                                   
          █           █    █            █ █ ███                                                    
          █    █      █ ███           ██    █                                                      
          █               █          █      █                                                      
         █              █ █        ██       █                                                      
         █   █   ███     █        █      ███                                                       
          █ █ ███  █    █        █    ███                                                          
           █        █ ██         █  ██                                                             
                     █           █ █                                                               
                                  █                                                                
```

---

<sup>1</sup> Monaghan, Zina. <ins>Comparing Procedural Content Generation Algorithms for Creating Levels in Video Games.</ins> M.Sc in Computing (Advanced Software Development). Technological University Dublin [2019]. Sección 3.1.2.2, página 21.
