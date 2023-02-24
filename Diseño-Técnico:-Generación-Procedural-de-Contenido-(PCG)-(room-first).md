## Introducción  
Esta sección explica el funcionamiento, implementación y _tradeoffs_ asociados al algoritmo de generación de mapas _RoomFirst_.

## Funcionamiento / Descripción
Este algoritmo, como su nombre lo indica _Room First_ ("Habitaciones Primero") va a comenzar la creación del nivel por las habitaciones en lugar de los pasillos (recordemos que _Corridor First_ adopta la estrategia contraria).

Para lograr su cometido, este algoritmo implementa una técnica que se llama _Binary Space Partitioning_<sup>1</sup> _(BSP)_ o en español ("Partición Binaria del Espacio").

Su funcionamiento es el que sigue:

1. Se definen 4 parámetros: el vértice inferior izquierdo del mapa, el vértice superior derecho del mapa, el ancho mínimo que deben tener las habitaciones y el alto mínimo. Los dos primeros valores van a delimitar un rectángulo sobre el cual se trabajará en los pasos siguientes.
2. Se toma el espacio de trabajo y se verifica que pueda caber una habitación (esto se sabe por los parámetros que también se mencionan en el punto anterior).
3. Se toma una decisión al azar entre realizar un "corte" horizontal o vertical del espacio de trabajo para obtener una partición.
4. Se realiza iterativamente el proceso definido en el punto 2 y 3 hasta llegar a un punto donde no se puede partir mas dado que no entrarían habitaciones del tamaño mínimo pedido.
5. Terminado el punto 4, contamos con la ubicación de todas las habitaciones que tendrá el mapa. De esta manera podemos optar por cubrir esos espacios usando nuevamente [_Random Walk_](https://github.com/DiegoForgan/7599-TrabajoProfesional-JuegoRoguelike/wiki/Dise%C3%B1o-T%C3%A9cnico:-Generaci%C3%B3n-Procedural-de-Contenido-(PCG)-(simple-random-walk)) o simplemente generar habitaciones de forma rectangular. En nuestro caso particular, adoptamos la segunda opción para tener variedad de niveles.
6. Se obtiene la ubicación de los centros de cada habitación generada para poder conectarlas mediante pasillos en los pasos siguientes.
7. Se colocan todas estas ubicaciones en un _HashSet_ y se elige una posición al azar.
8. Se quita la ubicacion elegida y se busca el centro más cercano a este.
9. Se unen ambos centros mediante un pasillo.
10. Se repite el proceso desde el punto 8 al 9 hasta que no queden mas centros de habitaciones por considerar.
11. Se termina colocando las paredes.

<p align="center">
  <img width="512" src="https://raw.githubusercontent.com/DiegoForgan/7599-TrabajoProfesional-JuegoRoguelike/develop/Docs/bsp.png" alt="Generación de dungeon por BSP"/>
  <br />
  <i>Figura 1</i> - Generación de _dungeon_ por BSP<sup>3</sup>
</p>

## Pros y Contras del Algoritmo
### Pros
A continuación listaremos aquellos aspectos que nos resultan positivos de usar este algoritmo:  

* Al igual que con _Room First_, tenemos _dungeons_ que favorecen la exploración y el posicionamiento de varios enemigos e items.
* 
* 

### Contras
Aquí listaremos aquellos aspectos negativos que encontramos al utilizar el algoritmo:

* Debido a como se configura el algritmo de BSP, todos los mapas serán creados en el primer cuadrante del espacio de trabajo que tenemos en la escena de _Unity_. Esta estrategia de creación es la unica que hace esto.
* 

## Implementación
A continuación se exponen los aspectos más relevantes de la implementación realizada.

### Método _CreateRooms_
``` c#
private void CreateRooms()
    {
        //1. Generate rooms space by partitioning the total dungeon size
        List<BoundsInt> roomsList = BinarySpacePartitioning(new BoundsInt((Vector3Int) startPosition,
         new Vector3Int(dungeonWidth,dungeonHeigth,0)), minRoomWidth, minRoomHeigth);
        //2. Creation of rooms
        HashSet<Vector2Int> floor = new HashSet<Vector2Int>();
        // Room Creation based on a random walk
        if(randomWalkRooms) floor = CreateRandomWalkRooms(roomsList);
        // Room creation using square and rectangular shapes
        else floor = CreateSimpleRooms(roomsList);
        //3. Gather the center of every room created to generate the corridors beetween them
        List<Vector2Int> roomCenters = new List<Vector2Int>();
        ObtainRoomCenters(roomCenters, roomsList);
        //4. Connect the rooms with corridors
        HashSet<Vector2Int> corridors = ConnectRooms(roomCenters);
        floor.UnionWith(corridors);
        //5. Show results on screen to the player
        tilemapVisualizer.PaintFloortiles(floor);
        HashSet<Vector2Int> wallsPositions = WallGenerator.GenerateWalls(floor);
        tilemapVisualizer.PaintWallstiles(wallsPositions);
    }
```

### Método _BinarySpacePartitioning_
``` c#
private List<BoundsInt> BinarySpacePartitioning(BoundsInt spaceToSplit, int minWidth, int minHeigth)
    {
        Queue<BoundsInt> roomsQueue = new Queue<BoundsInt>();
        List<BoundsInt> roomsList = new List<BoundsInt>();
        roomsQueue.Enqueue(spaceToSplit);

        while (roomsQueue.Count > 0)
        {
            BoundsInt room = roomsQueue.Dequeue();
            // Checks if the current splitted space has enough space to contain a room
            if ( room.size.x >= minWidth && room.size.y >= minHeigth){
                // This is just a simple way to choose randomly beetween a Vertical split or a Horizontal split
                if (Random.value < 0.5f){
                    //Prefer splitting Horizontally
                    if(room.size.y >= (minHeigth * 2)) SplitHorizontally(minHeigth,roomsQueue,room);
                    else if (room.size.x >= (minRoomWidth * 2)) SplitVertically(minWidth,roomsQueue,room);
                    else roomsList.Add(room);

                }
                else{
                    //Prefer splitting Vertically
                    if (room.size.x >= (minRoomWidth * 2)) SplitVertically(minWidth,roomsQueue,room);
                    else if(room.size.y >= (minHeigth * 2)) SplitHorizontally(minHeigth,roomsQueue,room);
                    else roomsList.Add(room);
                }    
            }     
        }

        return roomsList;
    }
```
### Método _ConnectRooms_
``` c#
private HashSet<Vector2Int> ConnectRooms(List<Vector2Int> roomCenters)
    {
        HashSet<Vector2Int> corridors = new HashSet<Vector2Int>();
        // Select a random room to start the process
        Vector2Int currentRoomCenter = roomCenters[Random.Range(0,roomCenters.Count)];
        roomCenters.Remove(currentRoomCenter);

        while (roomCenters.Count > 0)
        {
            //Get the closest room to the one being considered on this iteration to make the shortest corridor
            Vector2Int closest = FindClosestRoomCenter(currentRoomCenter ,roomCenters);
            roomCenters.Remove(closest);
            // Create the positions of the new corridor thats going to connect both rooms in consideration
            HashSet<Vector2Int> newCorridor = CreateCorridorBeetweenRooms(currentRoomCenter, closest);
            currentRoomCenter = closest;
            corridors.UnionWith(newCorridor);
        }
        // Return all the positions where corridors should be placed
        return corridors;
    }
```
## Ejemplo de dungeon generado con este algoritmo
Debajo se presenta un dungeon generado por el juego utilizando este algoritmo. Como se puede apreciar, los niveles tienen una forma uniforme y típicamente relacionable a un calabozo.
_NOTA_: Por motivos de _gameplay_ hubo que hacer los pasillos mas anchos y por ese motivo puede perderse un poco la "forma" de los pasillos y habitaciones pero no deja de ser eso.

```
                     █████████    ██████████████    ██████████      
                    █         █  █              █  █          █     
                    █         █  █              █  █          █     
                    █         █  █              █  █          █     
     ████████████████         █  █              █  █          █     
    █                         ████              ████          █     
    █                                                         █     
    █                                                         █     
 ████                                                         █     
█        ████████████                                         █     
█        █          █         ████              ████          █     
█        █           █████████   █              █  █          █     
█        █                       █              █  █          █     
█        █                       █              █  █          █     
█        █   ██████    ███████    ██████████████    ██████████      
 ████    █  █      █  █       █                                     
    █    █  █      █  █       █                                     
    █    █  █      █  █       █       ███████    ██████████         
 ████    █  █      ████       █      █       █  █          █        
█        █  █                 ████████       ████          █        
█        ████                                              █        
█                                                          █        
█                                                          █        
█                                                          █        
█                             ████████       ████          █        
 ████████████████████████    █        ███████    █████    █         
                        █    █                       █    █         
                        █    █                       █    █         
                  ███████    ███          █████████  █    █         
                 █              █        █         █ █    █         
                 █              █        █         █ █    █         
                 █              █        █         ███    █         
         █████████              █        █                █         
        █                       █        █                █         
        █                       █        █            ████          
    █████                       █        █            █             
   █                            █        █         ███              
   █          ████              █        █         █                
   █          █  █              █         █████    █                
   █          █   ██████████████              █    █                
   █          █                               █    █                
   █          █                               █    █████████        
    █████    █                               █              █       
        █    █                               █              █       
        █    █                               █              █       
    █████    █                               █              █       
   █          █                              █              █       
   █          █                              █              █       
   █          █████████                      █              █       
   █                   █                     █              █       
   █                   █                     █              █       
   █                   █                     █              █       
   █                   █                     █              █       
   █          █████    █                     █              █       
    ██████████    █    █                      ███████    ███        
                  █    █                            █    █          
                  █    █                            █    █          
               ████    █          █████████████     █    ██████████ 
              █        █         █             █    █              █
              █        █         █             █    █              █
              █        █         █             █    █              █
              █        ███████████             ██████              █
              █                                                    █
              █                                                    █
              █                                                    █
              █                                                    █
              █       ████████████             █████████           █
               ███████            █████████████         ███████████              
```

---

<sup>1</sup> Noor Shaker, Julian Togelius, and Mark J. Nelson. ​<ins>Procedural Content Generation in Games: A Textbook and an Overview of Current Research​</ins>. Springer [2016]. Sección 3.2, página 33.
