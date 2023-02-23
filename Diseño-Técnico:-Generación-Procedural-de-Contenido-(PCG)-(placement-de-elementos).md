## Introducción  

Además de los distintos algoritmos y estrategias para la generación de los _dungeons_, se debe atacar la problemática de situar a los distintos elementos una vez que se completa el diseño del mapa. Esta sección pretende explicar el camino que se tomó para cumplir con dicho objetivo de la mejor manera posible.

## Diseño de Clases  

Desde el punto de diseño de clases, se decidió implementar una clase abstracta _Spawer_ con dos estrategias de _placement_ que serán explicadas en el próximo apartado. Esta clase permite desacoplar la lógica de posicionamiento del resto del código y de ser necesario modificar o agregar nuevas estrategias.  

## Implementación  
De la clase _Spawner_, heredan otras dos clases llamadas _EnemySpawner_ e _ItemSpawner_ que se encargan de posicionar a los enemigos y a los items respectivamente. En ambos casos, vamos a tener dos métodos fundamentales:
* _spawnPrefabsOnDungeonByBoost_: Genera una cantidad al azar de elementos en el nivel que se creó. El intervalo al azar sobre el cual se decide la cantidad de elementos depende del nivel de dificultad en el que se desarrolla el juego.  
``` c#
protected void spawnPrefabsOnDungeonByBoost(Dungeon dungeon, int difficultyLevel, GameObject prefab, int boostValue)
    {
        int amountToSpawnBasedOnDifficulty = prefab.CompareTag("enemy") ? getRandomSpawnNumberForEnemies(difficultyLevel, boostValue) : getRandomSpawnNumberBasedOnDifficulty(difficultyLevel, boostValue);
        for (int i = 0; i < amountToSpawnBasedOnDifficulty; i++)
        {
            spawnPrefabOnRandomPosition(dungeon, prefab);
        }
    }
```  

* _spawnPrefabsOnDungeonByAmount_: Genera una cantidad finita y previamente definida de elementos. Se utiliza mas que nada para elementos que no deben verse afectados por la dificultad del juego, por ejemplo las llaves que son 1 sola para cada nivel con puerta o los jefes que cumplen la misma condicion para sus respectivos niveles.
``` c#
protected void spawnPrefabsOnDungeonByAmount(Dungeon dungeon, GameObject prefab, int amountToSpawn)
    {
        for (int i = 0; i < amountToSpawn; i++)
        {
            spawnPrefabOnRandomPosition(dungeon, prefab);
        }
    }
```