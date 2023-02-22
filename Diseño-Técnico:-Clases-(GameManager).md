## Introducción
De las clases descritas en este apartado, probablemnte la de mayor extension y mas importante sea esta. Dado que tenemos un sistema de _gameplay_ relativamente complejo, necesitamos de un gestor de juego capaz de orquestar los distintos componentes que forman parte del videojuego.  
En las siguientes secciones se desarrollará esta clase con el fin de entender un un poco mejor su funcionamiento.

## Responsabilidades/Funciones

Las funciones que debe realizar la clase _GameManager_ son:
* Destruir las instancias de los enemigos o los items que quedaron sin ser eliminados cuando se finaliza un nivel.
* Gestionar el flujo del juego configurando la escena cuando se trata de una cinematica o de un nivel tradicional
* Delegar en el _DungeonGeneratorManager_ la creacion del dungeon pero utilizar su informacion para luego posicionar los distintos _GameObjects_ en el mismo. Estos _GameObjects_ son los enemigos, los items, el personaje principal y los jefes en caso de ser necesario.
* Manejar el flujo del cronometro interno del juego para contabilizar el tiempo que lleva dura la partida.

## Diseño de la Clase
Esta clase sorpresivamente no fue concebida inicialmente en el desarrollo del juego ya que se comenzó con un prototipo muy pequeño y "manejable".  
A medida que el desarrollo fue creciendo e implementando nuevas cosas como el Menu Principal o el _gameloop_ completo, se volvió necesario tener un componente que orqueste a los demas.
Esta clase junto con otras mas mencionadas, implementa un patrón _singleton_ para instanciarse una sola vez durante la ejecución de la aplicación. Por otro lado también tiene referencias a ciertos apartados de la interfaz gráfica ya que puede decidir cuando una u otra pueden ser mostradas en pantalla.

## Implementación más significativa
A continuacion mostramos la clase de interes junto con sus atributos y métodos. Para simplificar la lectura, se dejan unicamente las firmas de los métodos y se remueven aquellas anotaciones que son propias del motor _Unity_

### Vista General a la clase _GameManager_
```c#
public class GameManager : MonoBehaviour
{   
    public static GameManager gameManager;
    private GameObject gameOverUI;
    private GameObject player;
    private Player playerComponent;
    private HUD _hud;
    private DungeonGeneratorManager dungeonGenerator;
    private GameObject[] cinematics;
    private GameObject hud;
    private GameObject FPSCounter;


    private System.Diagnostics.Stopwatch stopWatch;
    private ItemSpawner itemSpawner;
    private EnemySpawner enemySpawner;
    private DoorSpawner doorSpawner;
    private int difficultyLevel;
    private int startingLevel;
    private int level;

    //CONSTANTS
    private const string PROYECTILE_TAG = "proyectile";
    private const string ENEMY_TAG = "enemy";
    private const int MID_LEVEL = 5;
    private const int FINAL_LEVEL = 10;
    
    //ALGORITHM NAMES CONSTANTS
    private const string RANDOM_WALK_ALGORITHM = "randomwalk";
    private const string CORRIDOR_FIRST_ALGORITHM = "corridorfirst";
    private const string ROOM_FIRST_ALGORITHM = "roomfirst";
    private const string RANDOM_ALGORITHM = "Random";

    
    public static GameManager Instance{ get{ return gameManager; } }
  

    // METODOS
    public TimeSpan GetTimeElapsed();
    public void StartStopWatch(); 
    public void StopStopWatch(); 
    public void ResetStopWatch();    
    public void CreateNewDungeon();   
    private void PlacePlayerAndBossOnRandomWalkDungeon();  
    private void CreateMidLevelBossDungeon();   
    private void PlaceMidLevelBossAndPlayerOnRandomWalk();   
    private void PlaceDungeonDoor();    
    private void PlaceItemsOnDungeon();    
    private void PlaceBossLevelItemsOnDungeon();   
    private void PlaceEnemiesOnDungeon(); 
    private void PlaceFinalBossOnDungeon();   
    private void PlaceMidLevelBossOnDungeon();  
    private void PlacePlayerOnDungeon();  
    public void DumpLevelToFile();    
    public void GenerateDungeonByName(string algorithm);   
    public void ShowGameOver();
    public void LoadNextLevel();
    internal void SetCinematicScene(int currentLevel);
    private void destroyAllSpawns();
    private void destroyProyectilesCasted(); 
    private int countRemainingEnemies();   
    internal void CreateNewLevel();  
    private bool IsMidLevelBossLevel();   
    public bool IsFinalLevel(); 
    private void rechargePlayerManaAndHealth();    
    private void disableAllCinematics();   
    public string GetCurrentTimeElapsed(); 
    public string GetCurrentAlgorithm(); 
    public string GetCurrentDungeonSize();
    public int GetCurrentEnemiesCount(); 
}
```
### CreateNewLevel

Este método se encarga de derivar el flujo del juego hacia donde corresponda una vez que se sabe que el mismo es un nivel jugable y no una cinemática.
La implementacion es la que sigue:

```c#
internal void CreateNewLevel()
    {
        level++;
        disableAllCinematics();
        player.SetActive(true);
        hud.SetActive(true);
        _hud.UpdateLevelName("Level - " + level);

        if (IsFinalLevel()) CreateFinalBossDungeon();
        else if (IsMidLevelBossLevel()) CreateMidLevelBossDungeon();
        else CreateNewDungeon();

        rechargePlayerManaAndHealth();

        
        GameManager.Instance.ResetStopWatch();
        GameManager.Instance.StartStopWatch();
    }
```
Aquí podemos ver como se gestiona el uso de la UI en el caso del _HUD_ y como se deshabilitan las cinemáticas. Un punto de mejora que se menciona en el análisis general del trabajo es por ejemplo la toma de decision entre que tipo de _Dungeon_ crear (agregar nuevos tipos implican tocar esta clase).  

### CreateNewDungeon
Cabe destacar que este método será el usado para ejemplificar pero los métodos _CreateFinalBossDungeon_ y _CreateMidLevelBossdungeon_ tienen implementaciones muy parecidas, variando unicamente en el posicionamiento de jefes en lugar de enemigos.

``` c#
    public void CreateNewDungeon()
    {
        destroyAllSpawns();                           // Elimina entidades de la escena que no fueron borradas anteriormente
        GenerateDungeonByName(RANDOM_ALGORITHM);      // Crea un calabozo de acuerdo al algoritmo especificado (en este caso uno Random)
        PlacePlayerOnDungeon();                       // Coloca al jugador en un tile valido del mapa
        PlaceItemsOnDungeon();                        // Coloca los items (salud, mana, oro y llave) en lugares dentro del mapa
        PlaceEnemiesOnDungeon();                      // Coloca a los enemigos en el mapa
        PlaceDungeonDoor();                           // Posiciona la puerta de salida del calabozo
    }
```