## Introducción  
Esta sección explica el funcionamiento, implementación y _tradeoffs_ asociados al algoritmo de generación de mapas _RoomFirst_.

## Funcionamiento / Descripción
Este algoritmo, como su nombre lo indica _Room First_ ("Habitaciones Primero") va a comenzar la creacion del nivel por las habitaciones en lugar de los pasillos (recordemos que _Corridor First_ adopta la estrategia contraria).
Para lograr su cometido, este algoritmo implementa una técnica que se llama _Binary Space Partitioning_ <sup>1</sup>_(BSP)_ o en español ("Partición Binaria del Espacio").

BSP, o partición de espacio<sup>1</sup>.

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
