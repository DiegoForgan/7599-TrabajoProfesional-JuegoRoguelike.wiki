## Introducción
En esta seccion se describirá el objetivo y las particularidades de implementación acerca de la clase _SettingsManager_.  

## Responsabilidades/Funciones

Las funciones que debe realizar la clase _SettingsManager_ son:

* Persistencia de los settings configurados por el usuario mediante el uso de PlayerPrefs(https://docs.unity3d.com/ScriptReference/PlayerPrefs.html)
* Reportar si un setting es válido de aplicar, si se trata de un _cheat_ del _developer mode_.

## Diseño de la Clase
Esta clase se diseñó teniendo en cuenta que iba a ser la gestora de todas las interacciones que involucren crear un nuevo calabozo desde cero.  
Por ese motivo, es importante que se mantenga instanciada durante todo el loop principal de juego (esto implica desde el inicio de la primer cutscene o cinemática hasta el final del epilogo o que el jugador decida salir por voluntad propia y volver al menú principal). Al tener este _GameObject_ presente únicamente en la escena correspondiente al juego, solucionamos esta parte del problema.

## Implementación
A continuacion mostramos la clase de interes junto con sus atributos y métodos. Para simplificar la lectura, se dejan unicamente las firmas de los métodos y se remueven aquellas anotaciones que son propias del motor _Unity_

### Vista General a la clase _SettingsManager_
```c#
using UnityEngine;

// This class has all application settings, and the default values
public static class SettingsManager
{
    // Default values
    // General settings
    private const int DEFAULT_SOUND_VOLUME = 75;
    private const int DEFAULT_STARTING_DIFFICULTY = 5;
    // Developer mode
    private const bool DEFAULT_DEVELOPER_MODE_ON = true;
    private const bool DEFAULT_USE_QA_SERVERS_ON = true;
    private const bool DEFAULT_REGENERATE_DUNGEON_ON = false;
    private const bool DEFAULT_LOAD_NEXT_LEVEL_ON = false;
    private const bool DEFAULT_KILL_ENEMIES_ON = false;
    private const bool DEFAULT_INFINITE_HEALTH_ON = false;
    private const bool DEFAULT_INFINITE_MANA_ON = false;
    private const bool DEFAULT_LEVEL_DUMP_ON = false;
    private const bool DEFAULT_SHOW_INFO_ON = false;

    // Current values
    // General settings
    private static int soundVolume;
    private static int startingDifficulty;
    // Developer mode
    private static bool developerModeOn;
    private static bool useQaServersOn;
    private static bool regenerateDungeonOn;
    private static bool loadNextLevelOn;
    private static bool killEnemiesOn;
    private static bool infiniteHealthOn;
    private static bool infiniteManaOn;
    private static bool levelDumpOn;
    private static bool showInfoOn;

    // Reads all settings values from PlayerPrefs
    // If not found, assigns default
    public static void InitializeSettings()
    // Saves all current settings values to PlayerPrefs
    public static void PersistSettings()

    // Getters
    // Returns the current value for setting "Sound Volume"
    public static int GetSoundVolume() { return soundVolume; }
    // Returns the current value for setting "Starting Difficulty"
    public static int GetStartingDifficulty() { return startingDifficulty; }
    // Returns the current value for setting "Developer Mode ON"
    public static bool GetDeveloperModeOn() { return developerModeOn; }
    // Returns the current value for setting "Use QA Servers ON"
    public static bool GetUseQaServersOn() { return (developerModeOn && useQaServersOn); }
    // Returns the current value for setting "Regenerate Dungon ON"
    public static bool GetRegenerateDungeonOn() { return (developerModeOn && regenerateDungeonOn); }
    // Returns the current value for setting "Load Next Level ON"
    public static bool GetLoadNextLevelOn() { return (developerModeOn && loadNextLevelOn); }
    // Returns the current value for setting "Kill Enemies ON"
    public static bool GetKillEnemiesOn() { return (developerModeOn && killEnemiesOn); }
    // Returns the current value for setting "Regenerate Health ON"
    public static bool GetInfiniteHealthOn() { return (developerModeOn && infiniteHealthOn); }
    // Returns the current value for setting "Regenerate Mana ON"
    public static bool GetInfiniteManaOn() { return (developerModeOn && infiniteManaOn); }
    // Returns the current value for setting "Level Dump ON"
    public static bool GetLevelDumpOn() { return (developerModeOn && levelDumpOn); }
    // Returns the current value for setting "Show Info ON"
    public static bool GetShowInfoOn() { return (developerModeOn && showInfoOn); }

    // Setters
    // Sets the current value for setting "Sound Volume"
    public static void SetSoundVolume(int newSoundVolume) { soundVolume = newSoundVolume; }
    // Sets the current value for setting "Starting Difficulty"
    public static void SetStartingDifficulty(int newStartingDifficulty) { startingDifficulty = newStartingDifficulty; }
    // Sets the current value for setting "Developer Mode ON"
    public static void SetDeveloperModeOn(bool newDeveloperModeOn) { developerModeOn = newDeveloperModeOn; }
    // Sets the current value for setting "Use QA Servers ON"
    public static void SetUseQaServersOn(bool newUseQaServersOn) { useQaServersOn = newUseQaServersOn; }
    // Sets the current value for setting "Regenerate Dungon ON"
    public static void SetRegenerateDungeonOn(bool newRegenerateDungeonOn) { regenerateDungeonOn = newRegenerateDungeonOn; }
    // Sets the current value for setting "Load Next Level ON"
    public static void SetLoadNextLevelOn(bool newLoadNextLevelOn) { loadNextLevelOn = newLoadNextLevelOn; }
    // Sets the current value for setting "Kill Enemies ON"
    public static void SetKillEnemiesOn(bool newKillEnemiesOn) { killEnemiesOn = newKillEnemiesOn; }
    // Sets the current value for setting "Regenerate Health ON"
    public static void SetInfiniteHealthOn(bool newInfiniteHealthOn) { infiniteHealthOn = newInfiniteHealthOn; }
    // Sets the current value for setting "Regenerate Mana ON"
    public static void SetInfiniteManaOn(bool newInfiniteManaOn) { infiniteManaOn = newInfiniteManaOn; }
    // Sets the current value for setting "Level Dump ON"
    public static void SetLevelDumpOn(bool newLevelDumpOn) { levelDumpOn = newLevelDumpOn; }
    // Sets the current value for setting "Show Info ON"
    public static void SetShowInfoOn(bool newShowInfoOn) { showInfoOn = newShowInfoOn; }
}
```
### Métodos de Generacion de Dungeons: _GenerateDungeonUsingRandomAlgorithm_, _GenerateRandomWalkDungeon_, _GenerateCorridorFirstDungeon_, _GenerateRoomFirstDungeon_

Este conjunto de métodos se encargan de pedirle al generador correspondiente que se ocupe de crear un nivel acorde a las características solicitadas.  
Dentro de las opciones tenemos:
* _GenerateRandomWalkDungeon_: Generación de dungeon usando el algoritmo de _Random Walk_
* _GenerateRoomFirstDungeon_: Generación de dungeon usando el algoritmo de _Room First_
* _GenerateCorridorFirstDungeon_: Generación de dungeon usando el algoritmo de _Corridor First_
* _GenerateDungeonUsingRandomAlgorithm_: Generacion de dungeons usando un algoritmo _al azar_ entre _Room First_ y _Corridor First_  

**NOTA:** Se tomó la decision de quitar al algoritmo de _Random Walk_ para los casos de calabozos convencionales ya que presentaban problemas en su diseño para generar niveles desafiantes con varios enemigos. Por ese motivo, se utiliza dicho algoritmo únicamente para los enfrentamientos con los _Boss_ (jefes).

### DumpLevelToFile
Este método cuenta con la siguiente implementación:

``` c#
public void DumpLevelToFile() {

        Debug.Log("Dumping level to file...");

        DateTime now = DateTime.Now;
        CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;

        string filePath = "./" +
                          "Escape.from.NODNOL.v" +
                          Application.version +
                          ".level.dump." +
                          now.ToFileTime() + 
                          ".txt";
        StreamWriter writer = new StreamWriter(filePath, false);
        writer.Write("Escape from NODNOL - v" + Application.version + "\n");
        writer.Write("Level dump" + "\n");
        writer.Write("" + "\n");
        writer.Write("Date generated: " + now.ToLocalTime() + "\n");
        writer.Write("Algorithm used: " + algorithmName + "\n");
        writer.Write(dungeon.ExportDungeon());
        writer.Write("\n");
        writer.Close();

        Debug.Log("Done!");
    }
```  
Por la implementacion del método, podemos ver que ademas del calabozo en si (representado mediante caracteres), se exporta mas información complementaria al mismo como pueden ser:  

* Version de la Aplicacion
* Timestamp de cuando se realiza el dump del nivel
* Nombre del algoritmo utilizado como estrategia para generar todo el nivel
