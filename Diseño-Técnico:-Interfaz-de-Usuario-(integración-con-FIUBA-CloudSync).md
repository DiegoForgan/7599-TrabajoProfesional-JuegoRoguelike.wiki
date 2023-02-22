## Introducción
En esta seccion se describirá las características de diseño e implementación de la interfaz de comunicación entre el juego y el servicio de sincronización en la nube FIUBA CloudSync.

## Diseño

El juego se diseñó para que toda la comunicación con la API se produzca desde la escena "Menu". Por lo tanto, su clase controladora, _MainMenuManager_ tiene como responsabilidad hacer las llamadas a la API. Para ello, se apoya a su vez en la clase _APIRequestHandler_, que implementa las llamadas mediante [UnityWebRequet](https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequest.html).

Los mensajes desde y hacia la API se realizan en el formato JSON, para lo que se cuenta con clases accesorias con la implementación del formato esperado, y su serialización y des-serialización en forma sencilla.

La clase cuenta con métodos públicos que encapsulan las llamadas a las distintas operaciones, que son lanzadas mediante corrutinas, a modo que lograr que la ejecución sea asincrónica. La lista de operaciones disponibles es:

* Chequear disponibilidad de usuario/email.
* Chequear sesión.
* Recuperar contraseña.
* Registrarse.
* Login.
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

Las funciones que debe realizar la clase _APIRequestHandler_ son:

* Definir valores de URL de los servers.
* Definir valores de paths base y querystring de consultas.
* Definir valores default para operaciones con la API.
* Implementar comunicación con la API del servicio FIUBA CloudSync.
* Actualizar elementos de UI luego de resueltos los request.

### Diseño de la Clase
Esta clase se diseñó como una clase estándar de _Unity_. Como se observa en la lista de responsabilidades, y dado el caracter asincrónico de los _requests_, se está utilizando esta clase para actualizar la intefaz de usuario luego de resueltos los requests. Esto dista de ser una situación ideal, y ha sido documentado en la sección de [Deuda técnica](https://github.com/juanmg0511/7599-TrabajoProfesional-Documentacion/wiki/Documentaci%C3%B3n-del-Proyecto:-Reflexi%C3%B3n-(Deuda-t%C3%A9cnica)) de la Wiki de Documentación.

Hemos barajado varias soluciones para este caso, y creemos que la mejor opción sería la de dividir la responsabilidades que hoy tienen _MainMenuManager_ y _APIRequestHandler_ como mínimo en tres clases, según la siguiente propuesta:

* **MainMenuManager:** Lógica del juego asociada a la escena del menú principal.
* **MainMenuUIManager:** Lógica de UI asociada a la escena del menú principal.
* **APIRequestHandler:** Requests a la API.

Escencialmente la propuesta consiste en crear una nueva clase para manejar la UI del menú principal, y así acotar responsabilidades y hacer las clases más compactas y claras.

Un comentario final sobre esta clase es que ha sido un desafío importante trabajar con UnityWebRequest. El soporte para verbos que no sean GET es paupérrimo: por ejemplo para hacer un POST, o un DELETE debe llamarse al método que implementa PUT y luego cambiar programáticamente el verbo en la linea siguiente, antes de lanzar el _request_. En el caso de PATCH, debe _hardcodearse_ el verbo, ya que ni siquiera existe en la biblioteca una constante con el nombre del verbo.<br>Por otro lado, los métodos para serializacion y des-serialización no trabajan correctamente con objetos complejos, por lo que debimos descartar esta funcionalidad y usar otra biblioteca, lo que nos hizo perder muchísimo tiempo en trobleshooting y retrabajo.<br>Es nuestra apreciación que esta biblioteca no esta a la altura del resto del motor, y nos genera cierta sorpresa ver un soporte tan pobre para REST, hoy por hoy el estándar para este tipo de APIs.

### Implementación

A continuación mostramos la clase de interés junto con sus atributos y métodos. Para simplificar la lectura, se dejan únicamente las firmas de los métodos y se remueven aquellas anotaciones que son propias del motor _Unity_.

#### Vista General a la clase _APIRequestHandler_ 
```c#
using System.Collections;
using System.Net;
using System.Text.RegularExpressions;
using UnityEngine;
using UnityEngine.Networking;
using UnityEngine.UI;
using TMPro;
using Newtonsoft.Json;
using System.Collections.Generic;

// This class handles the communication with the FIUBA CloudSync API
// Temporarily, it also controls the Main Menu UI after an async call is resolved
// TODO: separate Request and UI handling responsibilities 
// ---
// API technical documuentation: https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AppServer/wiki/Dise%C3%B1o:-Servidor-Flask-(API)
// OpenAPI 3.0 specification: https://app-qa.7599-fiuba-cs.net/api/v1/swagger-ui/
public class APIRequestHandler : MonoBehaviour
{
    // Resources and Routes 
    // The PR environment of FIUBA CloudSync is not online for the develepment process
    // Use the "Use QA Servers" in the Developer mode settings
    private const string PR_URL = "https://app.7599-fiuba-cs.net/api/v1/";
    private const string QA_URL = "https://app-qa.7599-fiuba-cs.net/api/v1/";
    private const string DEFAULT_AVATAR_URL = "https://ui-avatars.com/api/?background=321FDB&color=FFFFFF&size=512&name=";
    private const string HIGHSCORES_ROUTE = "highscores?start=0&limit=50&sort_column=difficulty_level,achieved_level,gold_collected,time_elapsed&sort_order=-1,-1,-1,1";
    private const string GAMEPROGRESS_ROUTE = "gameprogress";
    private const string SESSIONS_ROUTE = "sessions";
    private const string RECOVERY_ROUTE = "recovery";
    private const string USERS_ROUTE = "users";
    private const string EMAIL_MASK_REGEX = @".(?=.*..@)";

    // UI objects references
    [SerializeField] private GameObject loggedPanel;
    [SerializeField] private GameObject loginPanel;
    [SerializeField] private GameObject newGameButton;
    [SerializeField] private GameObject continueButton;
    [SerializeField] private GameObject highScoresButton;
    [SerializeField] private GameObject howToPlayButton;
    [SerializeField] private GameObject settingsButton;
    [SerializeField] private GameObject backButton;
    [SerializeField] private GameObject aboutButton;
    [SerializeField] private GameObject loginButton;
    [SerializeField] private GameObject highScoresTableMessage;
    [SerializeField] private GameObject highScoresEntryContainer;
    [SerializeField] private GameObject highScoresEntryTemplate;
    [SerializeField] private GameObject lowerButtonRow;
    [SerializeField] private GameObject mainMenu;
    [SerializeField] private GameObject registerMenu;
    [SerializeField] private GameObject resetPasswordMenu;
    [SerializeField] private GameObject profileMenu;
    [SerializeField] private GameObject gameProgessBadge;

    // Returns the base URL to use, depending on the configured setting
    // Use the "Use QA Servers" in the Developer mode settings to use QA environment
    private string GetServerBaseURL();


    // Operations to the API
    // Verifies that a username or email is already registered
    public void CheckUsernameAlreadyTaken();
    // Checks if a session is still valid
    // If it is, it extends it by one time delta (configurable in server)
    public void CheckValidSession();
    // Sends a request to open a new FIUBA CloudSync account
    // Performs field validations, but they should also be done client side
    public void RegisterNewUser();
    // Sends a password reset request
    // Performs username field validation, but it should also be done client side
    public void ForgotPassword();
    public void UserLogin();
    // Logs the user out of the system
    // If the request fails with "unauthorized", the session should be cleared in the client
    public void UserLogOut();
    // Fetches the highscores table from the servers
    public void GetHighScores();
    // Get the user's profile information
    public void GetUserProfile();
    // Close the user's account
    public void CloseUserAccount();
    // Change the user's avatar
    public void ChangeUserAvatar();
    // Update the user's details
    public void UpdateUser();
    // Post a new Highscore record
    public void PostNewHighScore(string postHighsocreJson);

    // Async request and result handling implementation
    private IEnumerator CheckValidSessionRequest();
    // Configures the logged in panel to show a session expired message
    // Should be called from all API requests that error our due to expired session
    private void SetloggedInPanelError(string message);
    // Disables navigation during session operations in the main screen (login/logout)
    private void SessionDisableMainControls();
    // Enables navigation during session operations in the main screen (login/logout)
    private void SessionEnableMainControls();
    private IEnumerator GetGameProgressRequest();
    private IEnumerator GetHighScoresRequest();
    private IEnumerator UserLoginRequest();
    private void setLoggedPanel(LoginResponseDTO loginResponse);
    private IEnumerator UserLogOutRequest();
    private IEnumerator ForgotPasswordRequest();
    private IEnumerator CheckUsernameRequest();
    // Generates a json object from the register form
    // Ready to be posted to the server
    private string GetJsonStringRegisterData();
    private IEnumerator RegisterNewUserRequest();
    private IEnumerator GetUserProfileRequest();
    private IEnumerator GetUserGameProgressProfileRequest();
    private IEnumerator GetUserHighScoresProfileRequest();
    private IEnumerator CloseUserAccountRequest();
    // Generates a json object from the update prodfile form
    // Ready to be posted to the server
    private string GetJsonStringUpdateUserData();
    // Sends the request to update a user, in the profile screen 
    private IEnumerator UpdateUserRequest();
    // Generates a json object from the change avatar form
    // Ready to be posted to the server
    private string GetJsonStringChangeAvatarData();
    // Sends the request to reset an avatar, in the profile screen 
    private IEnumerator ChangeUserAvatarRequest();
    // Generates a json object from the change password form
    // Ready to be posted to the server
    private string GetJsonStringChangePasswordData();
    // Sends the request to reset a password, in the profile screen 
    private IEnumerator ChangeUserPasswordRequest();
    // Sends the request to post a new highscore
    private IEnumerator PostNewHighScoreRequest(string postHighsocreJson);
    // Sends the request to create a new game progressRecord
    private IEnumerator CreateGameProgressRequest(string updateGameProgressJson);
    // Sends the request to update a game progress record
    private IEnumerator UpdateGameProgressRequest(string updateGameProgressJson);

    private void showResponseData(UnityWebRequestResponseDTO response);
    // Updates the Game Progress level and difficulty shown on the main menu
    private void UpdateGameProgressBadge();
}
```
