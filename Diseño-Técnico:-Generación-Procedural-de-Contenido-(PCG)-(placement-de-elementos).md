## Introducción  

Además de los distintos algoritmos y estrategias para la generación de los _dungeons_, se debe atacar la problemática de situar a los distintos elementos una vez que se completa el diseño del mapa. Esta sección pretende explicar el camino que se tomó para cumplir con dicho objetivo de la mejor manera posible.

## Diseño de Clases  

Desde el punto de diseño de clases, se decidió implementar una clase abstracta _Spawer_ con dos estrategias de _placement_ que serán explicadas en el próximo apartado. Esta clase permite desacoplar la lógica de posicionamiento del resto del código y de ser necesario modificar o agregar nuevas estrategias.  

## Implementación
### Vista general de la clase
``` c#
public abstract class Spawner : MonoBehaviour
{
    // ATRIBUTOS
    private List<GameObject> spawned = new List<GameObject>();
    // this will make max random spawns for enemies the half of the current difficulty level
    // example: On difficulty "4", you will be able to spawn:
    // difficultyLevel * factor => 4*0.5 => 2 (up to 2 enemies of that type)
    private const float SPAWN_DIFFICULTY_FACTOR = 0.5f; //half the current difficulty level
    private const int MIN_SPAWN_AMOUNT = 1;
    
    // METODOS
    protected int getRandomSpawnNumberBasedOnDifficulty(int difficultyLevel, int boost); 
    protected void spawnPrefabsOnDungeonByBoost(Dungeon dungeon, int difficultyLevel, GameObject prefab, int boostValue);
    private int getRandomSpawnNumberForEnemies(int difficultyLevel, int minAmount);
    protected void spawnPrefabsOnDungeonByAmount(Dungeon dungeon, GameObject prefab, int amountToSpawn);   
    protected void spawnFinalBossOnDungeonByAmount(Dungeon dungeon, GameObject finalBossPrefab, int fINAL_BOSS_AMOUNT);    
    protected void spawnMidLevelBossOnDungeonByAmount(Dungeon dungeon, GameObject midLevelBossPrefab, int mIDLEVEL_BOSS_AMOUNT);   
    private void spawnPrefabOnRandomPosition(Dungeon dungeon, GameObject prefab);    
    public abstract void Spawn(int difficultyLevel, Dungeon currentDungeon);
    private void addGameObjectToList(GameObject newSpawn);   
    public void destroyAllSpawedObjects();  
}
```  

### Métodos de spawneo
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

### Elección de la posición de Spawn
Para la elección precisa del _tile_ donde se va a instanciar el elemento deseado, se parte del siguiente método:
``` c#
private void spawnPrefabOnRandomPosition(Dungeon dungeon, GameObject prefab)
    {
        Vector3Int spawnPosition = (Vector3Int)dungeon.GetRandomFloorPosition();
        addGameObjectToList(Instantiate(prefab, spawnPosition, Quaternion.identity));
    } 
```
Donde vamos a hacer énfasis en el método _GetRandomFloorPosition_ que selecciona el _tile_. Este método verifica que el spawn se realice en un cuadrado de 5x5 con todos sus _tiles_ libres. Esta verificacion de cuadrados de 5x5 resulta bastante aceptable para las dimensiones del mapa con el fin de no generar caminos sin salida ni zonas altamente concentradas de entidades vs zonas vacias.
