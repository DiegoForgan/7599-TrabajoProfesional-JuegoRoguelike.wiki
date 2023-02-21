## Introducción

Esta clase, como su nombre lo indica, se encarga de gestionar uno de los aspectos multimedia del juego: **el audio**. En este apartado se explicara su implementación asi como tambien su manejo dentro del motor _Unity_

## Responsabilidades/Funciones

Las funciones que debe realizar la clase _AudioManager_ son:

* _PlaySound_ - Reproducir/Iniciar un sonido
* _StopSound_ - Detener la reproducción de un sonido
* _UpdateVolume_ - Controlar el nivel de volumen de los sonidos dentro del juego

## Diseño de la Clase

La instancia de esta clase debe ser única durante todo el ciclo de ejecucion de la aplicación por lo que se implementó el patrón de diseño _singleton_. Este patrón nos asegura que **siempre** que se haga referencia a la instacia, se devolverá la misma y en caso de no existir se creará una.  

Por otro lado, esta clase debe hacer uso de los componentes que trae _Unity_ preparados para manipular sonidos. Estos componentes son conocidos con el nombre de _AudioSource_ (fuentes de sonido) y los _AudioClip_ (clips de audio). Son gestionados por el _AudioManager_ a traves de un _Array_ que conteniene todos los sonidos con su correspondiente _AudioSource_ que a su vez se encanrga de reproducir o detener cada _AudioClip_.  

_NOTA_: Es importante destacar que no se tuvieron en cuenta otras cosas para el diseño de la clase y posterior manipulacion del sonido ya que se trata de un juego en 2D. De acuerdo a lo que pudimos averiguar, al tener que lidiar con un esceneario en 3D es necesario tener en cuenta la espacialidad del sonido que será reproducido (por ejemplo: En un juego de tipo FPS, no es lo mismo escuchar disparos provenientes de una dirección u otra. La experiencia de juego se ve afectada por completo).
