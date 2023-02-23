Esencialmente, un juego realizado en _Unity_ consiste de un grupo de escenas y scripts. Las escenas agrupan diferentes _game objects_, que pueden ser por ejemplo personajes, imágenes, botones y todo tipo de objetos. Los scripts, en cambio, contienen el código para dar vida a todos estos objetos y lograr que interactuen entre si y con el jugador. Cada escena cuenta con un script propio (más los que se necesite agreagar), y adméas los distintos game objects de la escena pueden tener scripts asociados.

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