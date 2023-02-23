## Introducción  
Esta sección explica el funcionamiento, implementación y _tradeoffs_ asociados al algoritmo de generación de mapas _RoomFirst_.

## Funcionamiento / Descripción
X

BSP, o partición de espacio<sup>1</sup>.

## Pros y Contras del Algoritmo
### Pros
A continuación listaremos aquellos aspectos que nos resultan positivos de usar este algoritmo:  

* X1.
* X2.
* X3.

### Contras
Aquí listaremos aquellos aspectos negativos que encontramos al utilizar el algoritmo:

* X1.
* X2.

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
