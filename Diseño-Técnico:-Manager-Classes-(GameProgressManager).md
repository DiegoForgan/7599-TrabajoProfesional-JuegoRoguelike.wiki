## Introducción
En esta seccion se describirá el objetivo y las particularidades de implementación acerca de la clase _GameProgressManager_. Se trata de una de las clases mas importantes del juego, dado que guarda el avance (_game progress_) y puntaje (_score_) del jugador, y permite continuar una partida.

## Responsabilidades/Funciones

Las funciones que debe realizar la clase _GameProgressManager_ son:

* Inicialización, Persistencia y Recuperación del _game progress_ del jugador mediante el uso de [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).
* Definición de valores defaults para inicio de partida.
* Definición de valores máximos y mínimos de dificultad.
* Mantener el estado del _game progress_ durante la ejecución del juego.
* Calcular _score_ obtebido al finalizar (ganar) una partida.
* Serialización para sincronización de _game progress_ y _highscores_ con el servicio FIUBA CloudSync.

## Diseño de la Clase
Esta clase se diseñó teniendo en cuenta que era necesario utilizarla en más de una escena. Como todos los objetos se instancian y se destruyen con la escena a la que pertenecen, se tomó la decisión de plantearla como una clase estática, siendo ésta la forma recomendada de comunicarse entre escenas en Unity.

Mas precisamente, en este caso el progreso se carga o se inicializa al correr el juego, o iniciar sesión; todo desde el menú principal. Lo mismo podemos decir de la persistencia. Sin embargo, y lógicamente, el avance en el juego se da a medida que el usuario va sorteando dungeons en la escena del _game loop_.

Un tema interesante en el diseño de esta clase se dio con el manejo del tiempo. Si bien el tiempo en el juego se mide con un objeto de la clase _StopWatch_, tanto en FIUBA CloudSync como en _PlayerPrefs_ se almacena en forma de **string**. Esto se debe a que _PlayerPrefs_ no puede almacenar objetos complejos. Por este motivo se decidió encapsular toda la lógica de transformación en esta clase, recibiendo del juego objetos de la clase _TimeSpan_ (el formato al que se exporta un _StopWatch_) y realizando todas las conversiones -tanto para guardar como para cargar un tiempo- internamente.

## Implementación
Se trata de una clase relativamente simple, con cinco tipos de métodos:

* **Inicilización:** ejecuta al iniciar el juego, carga el _game progress_ del disco o asigna valores por default.
* **Persistencia:** guarda a disco los valores.
* **Operación de Game Progress:** permite consultar si el juego está finalizado, si el jugador puede continuar partida o resetear el estado, entre otras operaciones.
* **Operación de serialización:** devuelve un JSON con el objeto esperado por la API para actualizar o crear un registro de _game progress_ o _highscore_, con el estado actual. En el caso de _game progress_, también puede devolver opcionalmente un estado inicial.
* **Getters/Setters:**  tienen la funcionalidad esperada para este tipo de métodos.

A continuación mostramos la clase de interés junto con sus atributos y métodos. Para simplificar la lectura, se dejan únicamente las firmas de los métodos y se remueven aquellas anotaciones que son propias del motor _Unity_.

### Vista General a la clase _GameProgressManager_
```c#
using System;
using UnityEngine;
using Newtonsoft.Json;

// This class is used to manage a user's Game Progress data
// Use Stopwatch class to measure time and export to TimeSpan objects for use with this class
// https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.stopwatch?view=net-7.0
public static class GameProgressManager
{
    // Default values
    private const int DEFAULT_NEXT_LEVEL = 1;
    private const int DEFAULT_GOLD_COLLECTED = 0;
    private const int LOWEST_DIFFICULTY_LEVEL = 1;
    private const int HIGHEST_DIFFICULTY_LEVEL = 10;

    // Current values
    // Game Progress
    private static int nextLevel;
    private static int difficultyLevel;
    private static int goldCollected;
    // Since PlayerPrefs and the FIUBA CloudSync API store text, we use strings for storing
    // and persisting this property
    // Time measurements must be passed to this class' setters as TimeSpan objects
    private static string timeElapsed;
    // Use this to mark if the user beat level 10, at any difficulty level
    // This is used so that the final message can be shown!
    private static bool finishedGame = false;


    // Converts a TimeSpan object to a format compatible with the gameprogress format 
    public static string FormatTimeSpanAsString();

    // Reads all gameprogress values from PlayerPrefs
    // If not found, assigns default
    public static void InitializeGameProgress();

    // Resets gameprogess to initial values 
    public static void ResetGameProgress();
    public static bool PlayerCanContinue();

    // Saves all current session values to PlayerPrefs
    public static void PersistGameProgress();

    // Getters
    // Returns the current value for "Next Level"
    public static int GetNextLevel();
    // Returns the current value for setting "Difficulty Level"
    public static int GetDifficultyLevel();
    // Returns the current value for setting "Gold Collected"
    public static int GetGoldCollected();
    // Returns the current value for setting "Time Elapsed"
    public static string GetTimeElapsed();
    // Returns the current value for constant "LOWEST_DIFFICULTY_LEVEL"
    public static int GetLowestDifficultyLevel();
    // Returns the current value for constant "HIGHEST_DIFFICULTY_LEVEL"
    public static int GetHighestDifficultyLevel();
    // Returns the current value for constant "DEFAULT_NEXT_LEVEL"
    public static int GetDefaultNextLevel();

    // Setters
    // Sets the current value for "Next Level"
    public static void SetNexLevel();
    // Sets the current value for "Difficulty Level"
    public static void SetDifficultyLevel();
    // Sets the current value for "Gold Collected"
    public static void SetGoldCollected();
    // Sets the current value for "Gold Collected"
    public static void SetTimeElapsed();

    // Sets complete gameprogress
    // Time must be passed as a TimeSpan object, and is added to the current value!
    public static void SetGameProgress();
    // Adds a timeToAdd to the current time
    public static void AddTimeElapsed();
    // Resets time elapsed to default value
    public static void ResetTimeElapsed();

    // Logs game progress data
    public static void LogGameProgressData();

    // Setter for finishedGame: always sets to *true*
    // Used to signal a game where level 10 has been beat
    public static void SetFinishedGame();
    // Query for game finished condition
    public static bool IsFinishedGame();

    // Generates a json object for a gameprogress record
    // Ready to be posted to the server
    // reset=true creates an empty object, otherwise the current status is used
    public static string GetJsonStringUpdateGameProgress(string newUsername, bool reset);
    // Generates a json object for a highscore record
    // Ready to be posted to the server
    public static string GetJsonStringPostHighscore(string newUsername);
}
```
