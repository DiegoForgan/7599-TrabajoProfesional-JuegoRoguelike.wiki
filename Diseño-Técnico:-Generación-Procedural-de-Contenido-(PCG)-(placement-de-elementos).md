## Introducción  

Además de los distintos algoritmos y estrategias para la generación de los _dungeons_, se debe atacar la problemática de situar a los distintos elementos una vez que se completa el diseño del mapa. Esta sección pretende explicar el camino que se tomó para cumplir con dicho objetivo de la mejor manera posible.

## Diseño de Clases  

Desde el punto de diseño de clases, se decidió implementar una clase abstracta _Spawer_ con dos estrategias de _placement_ que serán explicadas en el próximo apartado. Esta clase permite desacoplar la lógica de posicionamiento del resto del código y de ser necesario modificar o agregar nuevas estrategias.