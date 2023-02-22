## Introducción
En esta seccion se describirá el objetivo y las particularidades de implementación acerca de la clase _SessionManager_.

## Responsabilidades/Funciones

Las funciones que debe realizar la clase _SessionManager_ son:

* Inicialización, Persistencia y Recuperación de los settings configurados por el usuario mediante el uso de [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).
* Mantener el estado de los settings durante la ejecución del juego.
* Reportar si un setting es válido de aplicar, si se trata de un _cheat_ del _developer mode_.

## Diseño de la Clase
Esta clase se diseñó teniendo en cuenta que era necesario utilizarla en más de una escena. Como todos los objetos se instancian y se destruyen con la escena a la que pertenecen, se tomó la decisión de plantearla como una clase estática, siendo ésta la forma recomendada de comunicarse entre escenas en Unity.

Mas precisamente, en este caso el usuario configura los settings en el menú principal, y el game loop debe consultar que _cheats_ se encuentran activados. La presistencia se maneja desde la escena que contiene el menú principal.

## Implementación
Se trata de una clase muy simple, con tres tipos de métodos:

* **Inicilización:** ejecuta al iniciar el juego, carga los settings del disco o asigna valores por default.
* **Persistencia:** guarda a disco los valores.
* **Getters/Setters:** los _getters_ de los settings pertenecientes al _developer mode_ devuelven siempre **false** a menos que el _developer mode_ se encuentre activado.

A continuación mostramos la clase de interés junto con sus atributos y métodos. Para simplificar la lectura, se dejan únicamente las firmas de los métodos y se remueven aquellas anotaciones que son propias del motor _Unity_

### Vista General a la clase _SettingsManager_
```c#
using UnityEngine;

// This class is used to manage a user's session data (token and username)
public static class SessionManager
{
    // Default values
    private const string DEFAULT_SESSION_TOKEN = "";
    private const string DEFAULT_SESSION_USERNAME = "";

    // Current values
    // Session
    private static string sessionToken;
    private static string sessionUsername;

    // Reads all session values from PlayerPrefs
    // If not found, assigns default
    public static void InitializeSession();
    // Saves all current session values to PlayerPrefs
    public static void PersistSession();

    // Returns if there is a user logged in
    // Session must be checked against server, as the token may be exired!
    public static bool IsUserLoggedIn();
    // Sets session state with opened in session 
    public static void SetSession();
    // Sets session state for no user logged in
    public static void ClearSession();

    // Getters
    // Returns the current value for "Session Token"
    public static string GetSessionToken();
    // Returns the current value for setting "Session Username"
    public static string GetSessionUsername();

    // Setters
    // Sets the current value for "Session Token"
    public static void SetSessionToken();
    // Sets the current value for "Session Username"
    public static void SetSessionUsername();
}
```
