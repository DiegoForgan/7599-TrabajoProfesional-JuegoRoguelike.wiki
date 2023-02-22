## Introducción
En esta seccion se describirá las características de diseño e implementación de la interfaz de usuario del juego y de su clase controladora _MainMenuManager_.

## Diseño

A nivel interfaz de usuario, se compró un kit de elementos de UI para juegos de fantasía, que traía todo lo necesario para construir una UI con Look and Feel profesional. Se aclara que el diseño del _layout_ de la UI es propio, pero utilizando los elementos provistos por el kit.

Se puede encontrar publicado por [PONETI](https://assetstore.unity.com/publishers/38930), en la _Asset Store_, [aquí](https://assetstore.unity.com/packages/2d/gui/classic-fantasy-rpg-ui-kit-193841).

Se optimizó la disposición de los distintos componentes para pantallas con proporción 16:9, pero garantizando su correcto funcionamiento en pantallas 16:10 y 4:3. Todos los elementos del menú principal se encuentran nucleados en la escena "Menu", y son controlados por la calse _MainMenuManager_. Un listado no exhaustivo de las pantallas y componentes disponibles es:

* Menú principal.
* Pantalla de _Highscores_.
* Pantalla de _How to Play_.
* Pantalla de _Settings_.
* Pantalla de _About_.
* Panel de inicio de sesión.
* Panel de sesión iniciada.
* Pantalla de registro en FIUBA CloudSync.
* Pantalla de pedido de recuperación de contraseña.
* Cuadro de dialogo Alert/Confirm.

## Clase _MainMenuManager_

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
* Llamar a las funciones que ejecutan las operaciones sobre la API.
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
