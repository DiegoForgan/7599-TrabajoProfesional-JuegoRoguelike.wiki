## Introducción
En esta seccion se describirá el objetivo y las particularidades de implementación acerca de la clase _SessionManager_.









## Clase _MainMenuManager_

### Responsabilidades/Funciones

Las funciones que debe realizar la clase _SessionManager_ son:

* Inicialización, Persistencia y Recuperación de la información de sesión mediante el uso de [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html):
  * Nombre de usuario.
  * Token de sesión.
* Mantener el estado de inicio de sesión durante la ejecución del juego.

### Diseño de la Clase
Esta clase se diseñó tomando como base _SettingsManager_. Dado que su funcionalidad es similar, y los valores son los mismos durante toda la ejecución del programa, se tomó la decisión de plantearla como una clase estática.

### Implementación
Se trata de una clase muy simple, con cuatro tipos de métodos:

* **Inicilización:** ejecuta al iniciar el juego, carga los settings del disco o asigna valores por default.
* **Persistencia:** guarda a disco los valores.
* **Operación de sesión**: permite consultar si el usuario está logueado, o setar o borrar una sesión con una sola llamada.
* **Getters/Setters:** tienen la funcionalidad esperada para este tipo de métodos.

A continuación mostramos la clase de interés junto con sus atributos y métodos. Para simplificar la lectura, se dejan únicamente las firmas de los métodos y se remueven aquellas anotaciones que son propias del motor _Unity_

#### Vista General a la clase _SessionManager_
```c#
```
