## Introducción  
Esta sección explica el funcionamiento, implementacion y tradeoff asociados al algoritmo de generación de mapas _CorridorFirst_.

## Funcionamiento / Descripción
Como su nombre lo indica, _CorridorFirst_ ("Pasillos Primero"), es un algoritmo que comienza la creacion de los mapas construyendo los pasillos que van a vincular las distintas habitaciones del mismo.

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
### Método _GeneraterandomWalkPath_
``` c#
  
```

## Pros y Contras del Algoritmo
### Pros
A continuación listaremos aquellos aspectos que nos resultan positivos de usar este algoritmo:  

* 

### Contras
Aquí listaremos aquellos aspectos negativos que encontramos al utilizar el algoritmo:
* 