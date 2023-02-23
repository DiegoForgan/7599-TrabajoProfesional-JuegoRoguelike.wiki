Esencialmente, un juego realizado en _Unity_ consiste de un grupo de escenas y scripts. Las escenas agrupan diferentes _game objects_, que pueden ser por ejemplo personajes, imágenes, botones y todo tipo de objetos. Los scripts, en cambio, contienen el código para dar vida a todos estos objetos y lograr que interactuen entre si y con el jugador. A cada escena se pueden asociar los scripts que se necesiten agreagar, y además los distintos _game objects_ de la escena pueden tener scripts propios.

### Diseño inicial

En este contexto, cuando planteamos inicialmente el diseño de escenas del juego, se nos ocurrió hacer una escena por nivel, por lo que terminamos teniendo 10 escenas en nuestro juego para los niveles. Dado que los objetos se instancian y se destruyen con cada escena, esto nos representaba un problema de comunicación entre las distintas escenas, y dificultaba la parametrización de la longitud del juego. Por otro lado, habia ciertos elementos que era necesario repetir, como el HUD y los menúes de pausa y game over.

La estructura de escenas original se podía representar de la siguiente manera:

* StartScreen
* Menu
* Story 1 - Beginning
* Tutorial
* Level 1
* Level 2
* Level 3
* Level 4
* Level 5
* Story 2 - Middle
* Level 6
* Level 7
* Level 8
* Level 9
* Level 10
* Story 3 - Ending

### Refactor

A fin de solucionar  el problema planteado en la sección anterior, se decidió encarar un _refactor_ de la sección correpondiente al juego. De esta forma, todas las escenas del juego (niveles y cinemáticas) fueron nucleadas en una única escena denominada GameLoop. Se agregó en el script principal asociado a esta escena ([GameManager](https://github.com/DiegoForgan/7599-TrabajoProfesional-JuegoRoguelike/wiki/Dise%C3%B1o-T%C3%A9cnico:-Manager-Classes-(GameManager))) toda la lógica para poder manejar la secuencia que necesitábamos para lograr generar los niveles y contar la historia del juego. Asimismo, la solución para comunicar las escenas del menú principal y el game loop fue utilizar clases estáticas, como recomienda la documentación de _Unity_. El nivel tutorial fue eliminado del _scope_ al evaluar las funcionalidades a incluir en la versión demo, a principios de 2023, por lo que no está incluido (figura sin embargo entre las mejoras a incorporar como [Próximos Pasos](https://github.com/juanmg0511/7599-TrabajoProfesional-Documentacion/wiki/Documentaci%C3%B3n-del-Proyecto:-Reflexi%C3%B3n-(Pr%C3%B3ximos-Pasos))).

Las escenas que forman parte del desarrollo final, entonces son:

* **StartScreen**: Es una escena muy simple, a modo de bienvenida, con un background y el título del juego.
* **Menu**: Muestra el menú principal, se encarga de orquestrar los distintos managers y la conexión con la API de FIUBA CloudSync.
* **GameLoop**: El juego propiamente dicho, como se describe más arriba.

