## Introducción
En esta seccion se describirá el objetivo y las particularidades de implementación acerca de la clase _SettingsManager_.  

## Responsabilidades/Funciones

Las funciones que debe realizar la clase _SettingsManager_ son:

* Persistencia de los settings configurados por el usuario mediante el uso de PlayerPrefs(https://docs.unity3d.com/ScriptReference/PlayerPrefs.html)
* Reportar si un setting es válido de aplicar, si se trata de un _cheat_ del _developer mode_.

## Diseño de la Clase
Esta clase se diseñó teniendo en cuenta que era necesario utilizarla en más de una escena. Como todos los objectos se instancias y se destruyen con la escena a la que pertenecen, se tomó la decisión de plantearla como una clase estática, siendo esta la forma recomendada de comunicarse entre escenas en Unity.
Mas precisamente, en este caso el usuario configura los settings en el menú principal, y el game loop debe consultar que _cheats_ se encuentran activados. La presistencia se maneja desde la escena que contiene el menú principal.

## Implementación
Se trata de una clase muy simple, con tres tipos de métodos:

* Inicializador: ejecuta al iniciar el juego, carga los settings del disco o asigna valores por default.
* Persistidor: guarda a disco los valores.
* Getters/Setters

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
    public static void SetSoundVolume();
    // Sets the current value for setting "Starting Difficulty"
    public static void SetStartingDifficulty();
    // Sets the current value for setting "Developer Mode ON"
    public static void SetDeveloperModeOn();
    // Sets the current value for setting "Use QA Servers ON"
    public static void SetUseQaServersOn();
    // Sets the current value for setting "Regenerate Dungon ON"
    public static void SetRegenerateDungeonOn();
    // Sets the current value for setting "Load Next Level ON"
    public static void SetLoadNextLevelOn();
    // Sets the current value for setting "Kill Enemies ON"
    public static void SetKillEnemiesOn();
    // Sets the current value for setting "Regenerate Health ON"
    public static void SetInfiniteHealthOn();
    // Sets the current value for setting "Regenerate Mana ON"
    public static void SetInfiniteManaOn();
    // Sets the current value for setting "Level Dump ON"
    public static void SetLevelDumpOn();
    // Sets the current value for setting "Show Info ON"
    public static void SetShowInfoOn();
}
```

### Método de inicialización
```c#
// Reads all settings values from PlayerPrefs
// If not found, assigns default
public static void InitializeSettings()
{
    soundVolume = PlayerPrefs.GetInt("settings_soundvolume", DEFAULT_SOUND_VOLUME);
    startingDifficulty = PlayerPrefs.GetInt("settings_startingdif", DEFAULT_STARTING_DIFFICULTY);
    // Booleans cannot be stored as PlayerPrefs, so ints are used
    // 0 = false, 1 = true
    // These inline IFs translate boolean values to ints and viceversa during initialization
    developerModeOn = (PlayerPrefs.GetInt("settings_developeron", (DEFAULT_DEVELOPER_MODE_ON == true ? 1 : 0)) == 1 ? true : false);
    useQaServersOn = (PlayerPrefs.GetInt("settings_useqaservon", (DEFAULT_USE_QA_SERVERS_ON == true ? 1 : 0)) == 1 ? true : false);
    regenerateDungeonOn = (PlayerPrefs.GetInt("settings_redungeonon", (DEFAULT_REGENERATE_DUNGEON_ON == true ? 1 : 0)) == 1 ? true : false);
    loadNextLevelOn = (PlayerPrefs.GetInt("settings_loadnextlon", (DEFAULT_LOAD_NEXT_LEVEL_ON == true ? 1 : 0)) == 1 ? true : false);
    killEnemiesOn = (PlayerPrefs.GetInt("settings_killenemion", (DEFAULT_KILL_ENEMIES_ON == true ? 1 : 0)) == 1 ? true : false);
    infiniteHealthOn = (PlayerPrefs.GetInt("settings_reghealthon", (DEFAULT_INFINITE_HEALTH_ON == true ? 1 : 0)) == 1 ? true : false);
    infiniteManaOn = (PlayerPrefs.GetInt("settings_regeemanaon", (DEFAULT_INFINITE_MANA_ON == true ? 1 : 0)) == 1 ? true : false);
    levelDumpOn = (PlayerPrefs.GetInt("settings_leveldumpon", (DEFAULT_LEVEL_DUMP_ON == true ? 1 : 0)) == 1 ? true : false);
    showInfoOn = (PlayerPrefs.GetInt("settings_showinforon", (DEFAULT_SHOW_INFO_ON == true ? 1 : 0)) == 1 ? true : false);
}
```

### Método de persistencia
```c#
// Saves all current settings values to PlayerPrefs
public static void PersistSettings()
{
    PlayerPrefs.SetInt("settings_soundvolume", soundVolume);
    PlayerPrefs.SetInt("settings_startingdif", startingDifficulty);
    PlayerPrefs.SetInt("settings_developeron", (developerModeOn == true ? 1 : 0));
    PlayerPrefs.SetInt("settings_useqaservon", (useQaServersOn == true ? 1 : 0));
    PlayerPrefs.SetInt("settings_redungeonon", (regenerateDungeonOn == true ? 1 : 0));
    PlayerPrefs.SetInt("settings_loadnextlon", (loadNextLevelOn == true ? 1 : 0));
    PlayerPrefs.SetInt("settings_killenemion", (killEnemiesOn == true ? 1 : 0));
    PlayerPrefs.SetInt("settings_reghealthon", (infiniteHealthOn == true ? 1 : 0));
    PlayerPrefs.SetInt("settings_regeemanaon", (infiniteManaOn == true ? 1 : 0));
    PlayerPrefs.SetInt("settings_leveldumpon", (levelDumpOn == true ? 1 : 0));
    PlayerPrefs.SetInt("settings_showinforon", (showInfoOn == true ? 1 : 0));

    PlayerPrefs.Save();
}
```
