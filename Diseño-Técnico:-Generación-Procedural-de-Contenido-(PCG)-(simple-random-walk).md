## Introducción  
Esta sección explica una de las estrategias elegidas e implementadas en el trabajo práctico para la generación de contenido, más precisamente en la generación de los niveles o dungeons.

Este es según nuestra consideración, el algoritmo más sencillo que utilizamos para generar mapas.

## Funcionamiento / Descripción
El algoritmo comienza a partir de una posición inicial (en la implementación _startPosition_), un número de iteraciones (en la implementación _randomWalkParameters.iterations_) y una cantidad de pasos (en la implementacion _randomWalkParameters.walkLength_).  

Para cada una de las iteraciones definidas se va a:

1. Definir punto de inicio del recorrido.
2. Para cada paso definido: Elegir un _tile_ al azar dentro de los 4 puntos cardinales (NORTE, SUR, ESTE y OESTE). Esto implica que en cada paso se va a dar hacia arriba, abajo, derecha o izquierda, pudiendo repetirse en cualquier momento un _tile_ ya visitado.
3. Finalmente se añaden todos los _tiles_ recorridos como "piso" para el mapa final.
4. Se repite todo hasta terminar las iteraciones.

Esencialmente, se trata de un método de generación basado en un **autómata celular**<sup>1</sup>, un modelo computacional discreto. El mayor desafío consiste en elegir un set de reglas adecuado para el autómata, de forma de obtener un resultado aceptable. Existen varios sets de reglas estándar, que se pueden consultar en la bibliografía de la materia<sup>2</sup>.

<p align="center">
  <img width="256" src="https://raw.githubusercontent.com/DiegoForgan/7599-TrabajoProfesional-JuegoRoguelike/develop/Docs/cellular.automata.png" alt="Autómata celular"/>
  <br />
  <i>Figura 1</i> - Ejemplo de autómata celular<sup>3</sup>
</p>

## Pros y Contras del Algoritmo
### Pros
A continuación listaremos aquellos aspectos que nos resultan positivos de usar este algoritmo:  

* Es un algoritmo sencillo de entender e implementar.
* Tiene puntos fáciles de mejorar como por ejemplo que no se puedan visitar casillas previamente descubiertas.
* Es una excelente alternativa para niveles poco poblados ya que el resultado final tiene muchos espacios abiertos. En nuestro caso para los niveles de Jefes es una buena combinación.
* Puede usarse como generador de habitaciones en lugar de mapas enteros.

### Contras
Aquí listaremos aquellos aspectos negativos que encontramos al utilizar el algoritmo:
* Los niveles generados a partir de este algoritmo no son los mejores cuando se quiere desarrollar una experiencia de juego basada en _encontrar la llave y luego la puerta de salida_.
* Por su forma irregular en los bordes (es poco probable que se tengan paredes rectas por ejemplo) se dificulta mucho utilizar _tilemaps_. complejos o que queden bien. Es difícil generar de forma procedural el dibujado de esquinas y demás.

## Implementación
A continuación se exponen los aspectos más relevantes de la implementación realizada.

### Método _RunRandomWalk_
``` c#
    //  This method performs a number of random "walks" defined by the "iterations" parameter and returns the final path.
    protected HashSet<Vector2Int> RunRandomWalk(Vector2Int position)
    {
       Vector2Int currentPosition = position;
       HashSet<Vector2Int> floorPositions = new HashSet<Vector2Int>();
       for (int i = 0; i < randomWalkParameters.iterations; i++)
       {
           HashSet<Vector2Int> path = GenerateRandomWalkPath(currentPosition, randomWalkParameters.walkLength);
           floorPositions.UnionWith(path);
           if(randomWalkParameters.startRandomlyEachIteration) currentPosition = floorPositions.ElementAt(Random.Range(0,floorPositions.Count));  
       }
       return floorPositions; 
    }
```
### Método _GeneraterandomWalkPath_
``` c#
    // This method makes a random "walk" starting at "startPosition" and a "walkLength" amount of steps.
    // It returns the path that was generated
    private HashSet<Vector2Int> GenerateRandomWalkPath(Vector2Int startPosition, int walkLength){
        HashSet<Vector2Int> path = new HashSet<Vector2Int>();
        
        path.Add(startPosition);
        Vector2Int previousPosition = startPosition;

        for (int i = 0; i < walkLength; i++)
        {
            Vector2Int newPosition = previousPosition + Direction2D.GetRandomCardinalDirection();
            path.Add(newPosition);
            previousPosition = newPosition;
        }

        return path;
    }
```

## Ejemplo de dungeon generado con este algoritmo
Debajo se presenta un dungeon generado por el juego utilizando este algoritmo. Como se puede apreciar, los niveles tienen una forma cavernosa y no uniforme.

```
                ██                                                     
               █  █    ██                                              
               █  ██ ██  █                                             
               █    █    █                                             
                █        █                                             
                 █       █                                             
                  █       █                                            
                  █       █                                            
                   ██  █   █                                           
                    ██     █                                           
                   █        █   ████                                   
                   █        ████    █                                  
                    ██           █  █                                  
                     █           ███                                   
                      ██████        ██████                             
   █                        █      █      █                            
  █ █  █                    █           █ █                            
  █  ██ █                  █               █                           
  █   █  ██                 █   █         █  █                         
   ██      █               █    █         ███ █                        
     █  ██ ██              █ █                █                        
      ██ █   █             █ █            █    █                       
         █   ███          █  █            ██    █                      
         █      █        █   █             █    █                      
        █    ███         █                      █                      
        █    █           █                  █   █                      
         █   █         ██                     ██                       
         █   █        █                       █                        
          █  ██      █                   █    █                ██      
           █   █    █                    █  ██  ████          █  █     
            █ █     █                     ██   █    █          █  ███  
            █  ██ ██                     █     █    █  █       █     █ 
        ████ █   █                      █  ████    █  █ █      █     █ 
     ███    ███                         ███         █ █ █      █ ███ █ 
    █         ██                        █ █          ██ █      █ █  █  
    █   █   █ █                                         ████   █ █     
     ██    ██                                               ████ █     
       ██                                                         █    
   █     ██                             █                     ██  █    
  █ █ █  █                                                 █ █  ██     
  █  █ █ █                                                   █ ██      
  █     ██                                           ██     █ █  ████  
 █       █     █                                           █  █      █ 
  █            █                                           █ █        █
 █                                                      █   ██      ██ 
█     █                             ██                              █  
 █                                      █                           █  
█ █                               █  █  █             █         ████   
█                      █             ███ █                      █      
█             █                                          █   █   █     
█    ██       ██      ██        ██                          █    █     
 █   ██       ██     █  ██      █    █                    █     █      
  █  ██   ████ ██    ████                                       █      
   █████  █   █         ███      █             █   █████   ██  █       
    █    █    █         ██     ██     █        ██ █  █     ██  █       
    █  ██      ██             █ █    █ █      ███  ██  ████  ██        
     █ █       █   █       █  █  █  █   ███       █  ██                
    █  █       █         ██ ██  █   █      ██     █                    
   █   █        ████     █     █  █ █        █ ███                     
  █   █            █  ██ █      ██ █          █                        
 █    █             ██  █                                              
█   ██                                                                 
█  █                                                                   
█  █                                                                   
███                                            
```

---

<sup>1,3</sup> Noor Shaker, Julian Togelius, and Mark J. Nelson. ​<ins>Procedural Content Generation in Games: A Textbook and an Overview of Current Research​</ins>. Springer [2016]. Sección 3.4, página 42.  
<sup>2</sup> Ciro Gonçalves Plá Da Silva. <ins>Analysis and Development of a Game of the Roguelike Genre</ins>. B.Sc in Computer Science. Universidade Federal Do Rio Grande Do Sul [2015]. Sección 3.4, página 30.
