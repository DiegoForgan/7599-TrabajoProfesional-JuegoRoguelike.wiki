## Introducción
En esta seccion se describirá las características de diseño e implementación de la interfaz de comunicación entre el juego y el servicio de sincronización en la nube FIUBA CloudSync.

## Diseño

El juego se diseñó para que toda la comunicación con la API se produzca desde la escena "Menu". Por lo tanto, esta clase tiene como responsabilidad hacer las llamadas a la API. Para ello, se apoya a su vez en la clase _APIRequestHandler_, que implementa las llamadas mediante [UnityWebRequet](https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequest.html).

Los mensajes desde y hacia la API se realizan en el formato JSON, para lo que se cuenta con clases accesorias con la implementación del formato esperado, y su serialización y des-serialización en forma sencilla.

La clase cuenta con métodos públicos que encapsulan las llamadas a las distintas operaciones, que son lanzadas mediante corrutinas, a modo que lograr que la ejecución sea asincrónica. La lista de operaciones disponibles es:

* Chequear disponibilidad de usuario/email.
* Chequear sesión.
* Recuperar contraseña.
* Registrarse.
* Loguin.
* Logout.
* Obtener _highscores_.
* Obtener perfil.
* Actualizar perfil.
* Cambiar contraseña.
* Cambiar _avatar_.
* Cerrar cuenta.
* Guardar _highscore_.
* Obtener _game progress_.
* Guardar _game progress_.

## Clase _APIRequestHandler_

### Responsabilidades/Funciones

Las funciones que debe realizar la clase _MainMenuManager_ son:

* Inicializar el juego:
  * SessionManager.
  * SettingsManager.
  * GameProgressManager.
* Mostrar/ocultar los elementos de UI correspondientes según el estado del juego.
* Actualizar la interactibilidad de los elementos de UI según el estado del juego.
* Validar los datos ingresados en los distintos formularios.
* Cargar el _LevelLoader_ al iniciar o continuar una partida.
* Persistir estado al salir del juego.

### Diseño de la Clase
Esta clase se diseñó como una clase estándar de _Unity_, por lo que cuenta con los métodos Awake(), Start() y Update(), que son aprovechados para funciones de incialización y acutalización de estado y presentación.

En retrospectiva, consideramos que esta clase quedó demasiado compleja, y que podría desdoblarse en varias clases, cada una con responsabilidades más acotadas.

### Implementación

A continuación mostramos la clase de interés junto con sus atributos y métodos. Para simplificar la lectura, se dejan únicamente las firmas de los métodos y se remueven aquellas anotaciones que son propias del motor _Unity_.

#### Vista General a la clase _MainMenuManager_
```c#
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using TMPro;

public class MainMenuManager : MonoBehaviour
{
    private static bool initDone = false;
    private bool loginPanelWasShowing = false;
    private AudioManager audioManager;
    [SerializeField] private APIRequestHandler apiRequestHandler;
    [SerializeField] private Animator loginFormAnimator;
    [SerializeField] private GameObject gameProgessBadge;
    [SerializeField] private GameObject newGameButton;
    [SerializeField] private GameObject continueButton;
    [SerializeField] private GameObject highScoresButton;
    [SerializeField] private GameObject loginButton;
    [SerializeField] private GameObject loginPanel;
    [SerializeField] private GameObject loggedPanel;
    [SerializeField] private GameObject highScoresTableMessage;
    [SerializeField] private GameObject highScoresEntryTemplate;
    [SerializeField] private GameObject devSettingsPanel;
    [SerializeField] private GameObject aboutVersionField;
    [SerializeField] private GameObject registerMenu;
    [SerializeField] private GameObject resetPasswordMenu;
    [SerializeField] private GameObject profileMenu;


    // Start is called before the first frame update
    void Start();

    // Updates the Game Progress level and difficulty shown on the main menu
    private void UpdateGameProgressBadge();
    private void ShowFinishedGameAlert();
	
    // Resets the highscores table
    // Clears results, and writes initial loading message
    public void ClearHighScoresTable();
	
    // Verifies if the user wants to start a new game
    public void StartNewGameConfirm();

    // Starts a new game!
    // Loads first cinematic scene
    private void StartNewGame();
    // Continues a saved game!
    // Loads the game where the game progress record indicates
    public void ContinueGame();
	
    // Toggles the log in panel in the main menu screen
    public void ShowOrHideLoginForm();

    // Settings
    // Applies current settings to UI elements
    public void LoadBasicSettings(GameObject settingsMenu);
    public void LoadDeveloperModeSettings(GameObject settingsMenu);
    // Persists all settings
    public void UpdateSettings();
    // Updates SettingsManager based on UI selection
    public void UpdateSoundVolumeSlider(GameObject sliderContainer);
    public void UpdateUseQAServersToggle(Toggle toggleControl);
    public void UpdateLoadNextLevelToggle(Toggle toggleControl);
    public void UpdateRegenerateDungeonToggle(Toggle toggleControl);
    public void UpdateKillEnemiesToggle(Toggle toggleControl);
    public void UpdateRegenerateHealthToggle(Toggle toggleControl);
    public void UpdateRegenerateManaToggle(Toggle toggleControl);
    public void UpdateLevelDumpToggle(Toggle toggleControl);
    public void UpdateShowInfoToggle(Toggle toggleControl);
    // Shows or hides developer settings from UI
    public void ShowDeveloperModeSettings(Toggle toggleControl);

    // Hides all session related main menu UI elements
    public void HideSessionControls();
    // Shows all session related main menu UI elements
    public void ShowSessionControls();

    // Closes ERROR message in login panel
    public void CloseLoginError();
    // Closes ERROR message in logged in pane
    public void CloseLoggedInError();

    // Saves all user data to disk
    private void PersistAll();

    // Resets the "Reset Password" main menu screen
    public void ResetPasswordMenuForm();
    // Resets the "Register" main menu screen
    public void ResetRegisterMenuForm();
    // Clear methods for register form
    public void RegisterClearUsername();
    public void RegisterClearPassword(string mode);
    public void RegisterClearEmail(string mode);
    public void RegisterClearFirstName(string mode);
    public void RegisterClearLastName(string mode);
    // Validate methods for register form
    public void RegisterValidateUsername();
    public void RegisterValidatePassword(string mode);
    public void RegisterValidatePasswordValidation(string mode);
    public void RegisterValidateEmail(string mode);
    public void RegisterValidateFirstName(string mode);
    public void RegisterValidateLastName(string mode);
	
    // Navigates to profile action
    // actionToOpen must be either
    // "edit": to open the profile details edit form
    // "avatar": to open the change avatar form
    // "password": to open the change password form
    public void OpenProfileAction(string actionToOpen);
    // Goes back to main profile screen
    public void CancelProfileAction();

    // Saves user data and quits the game
    public void ExitGame();
}
```
