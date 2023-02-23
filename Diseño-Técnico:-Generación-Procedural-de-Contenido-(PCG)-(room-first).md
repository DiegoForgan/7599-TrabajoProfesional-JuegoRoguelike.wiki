## Introducción  
Esta sección explica el funcionamiento, implementación y _tradeoffs_ asociados al algoritmo de generación de mapas _RoomFirst_.

## Funcionamiento / Descripción
Este algoritmo, como su nombre lo indica _Room First_ ("Habitaciones Primero") va a comenzar la creacion del nivel por las habitaciones en lugar de los pasillos (recordemos que _Corridor First_ adopta la estrategia contraria).
Para lograr su cometido, este algoritmo implementa una técnica que se llama _Binary Space Partitioning_ <sup>1</sup>_(BSP)_ o en español ("Partición Binaria del Espacio").
Su funcionamiento es el que sigue:
1. Se definen 4 parámetros: el vértice inferior izquierdo del mapa, el vértice superior derecho del mapa, el ancho mínimo que deben tener las habitaciones y el alto mínimo. Los dos primeros valores van a delimitar un rectángulo sobre el cual se trabajará en los pasos siguientes.
2. Se toma el espacio de trabajo y se verifica que pueda caber una habitacion (esto se sabe por los parametros que tambien se mencionan en el punto anterior).
3. Se toma una decision al azar entre realizar un "corte" horizontal o vertical del espacio de trabajo para obtener una partición.
4. Se realiza iterativamente el proceso definido en el punto 2 y 3 hasta llegar a un punto donde no se puede partir mas dado que no entrarian habitaciones del tamaño minimo pedido.
5. Terminado el punto 4, contamos con la ubicacion de todas las habitaciones que tendrá el mapa. De esta manera podemos optar por cubrir esos espacios usando nuevamente _Random Walk_ o simplemente generar habitaciones de forma rectangular. En nuestro caso particular, adoptamos la segunda opción para tener variedad de niveles.
6. Se obtiene la ubicación de los centros de cada habitación generada para poder conectarlas mediandte pasillos en los pasos siguientes
7. Se colocan todas estas ubicaciones en un _HashSet_ y se elige una posicion al azar.
8. Se quita la ubicacion elegida y se busca el centro más cercano a este.
9. Se unen ambos centros mediante un pasillo
10. Se repite el proceso desde el punto 8 al 9 hasta que no queden mas centros de habitaciones por considerar
11. Se termina colocando las paredes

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

### Método _X1_
``` c#
```

### Método _X2_
``` c#
```

## Ejemplo de dungeon generado con este algoritmo
Debajo se presenta un dungeon generado por el juego utilizando este algoritmo. Como se puede apreciar, los niveles tienen una forma uniforme y típicamente relacionable a un calabozo.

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
