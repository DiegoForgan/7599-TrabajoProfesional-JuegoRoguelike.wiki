## Introducción

Esta clase, como su nombre lo indica, se encarga de gestionar uno de los aspectos multimedia del juego: **el audio**. En este apartado se explicara su implementación asi como tambien su manejo dentro del motor _Unity_

## Responsabilidades/Funciones

Las funciones que debe realizar la clase _AudioManager_ son:

* _PlaySound_ - Reproducir/Iniciar un sonido
* _StopSound_ - Detener la reproducción de un sonido
* _UpdateVolume_ - Controlar el nivel de volumen de los sonidos dentro del juego

## Diseño de la Clase

La instancia de esta clase debe ser única durante todo el ciclo de ejecucion de la aplicación por lo que se implementó el patrón de diseño _singleton_. Este patrón nos asegura que **siempre** que se haga referencia a la instacia, se devolverá la misma y en caso de no existir se creará una.  

Por otro lado, esta clase debe hacer uso de los componentes que trae _Unity_ preparados para manipular sonidos. Estos componentes son conocidos con el nombre de _AudioSource_ (fuentes de sonido) y los _AudioClip_ (clips de audio). Son gestionados por el _AudioManager_ a traves de un _Array_ que conteniene todos los sonidos con su correspondiente _AudioSource_ que a su vez se encanrga de reproducir o detener cada _AudioClip_.  

**Para mas informacion al respecto de estos componentes, revisar la documentacion oficial de _Unity_.:**
* [AudioClip - Documentación](https://docs.unity3d.com/ScriptReference/AudioClip.html)  
* [AudioSource](https://docs.unity3d.com/ScriptReference/AudioSource.html)

_NOTA_: Es importante destacar que no se tuvieron en cuenta otras cosas para el diseño de la clase y posterior manipulacion del sonido ya que se trata de un juego en 2D. De acuerdo a lo que pudimos averiguar, al tener que lidiar con un esceneario en 3D es necesario tener en cuenta la espacialidad del sonido que será reproducido (por ejemplo: En un juego de tipo FPS, no es lo mismo escuchar disparos provenientes de una dirección u otra. La experiencia de juego se ve afectada por completo).

## Implementación
La clase en cuestion, se implementó siguiendo la idea de tener una base de datos en memoria con los clips de audio listos para ser reproducidos o detenidos en cualquier momento.   
Por este motivo, esta instancia permanece creada durante toda la ejecución de la aplicación y puede ser utilizada de igual manera en cualquier momento.  
Como atributo de clase, contamos con un arreglo que almacena objetos de tipo _Sound_.  

``` c#
public Sound[] sounds;
```  

A su vez, cada sound tiene asociado los siguientes atributos:  

``` c#
public class Sound
{
    public string name;        // nombre del sonido
    public AudioClip clip;     // clip de audio, es una referencia al archivo
    public float volume;       // volumen al cual se reproducira el sonido
    public float pitch = 1f;   // tono del sonido (se deja en 1 pues sino sonaria mas agudo/grave)
    public bool loop;          // indica si el sonido debe ser loopeado
    public AudioSource source; // componente de Unity para iniciar o detener el sonido
}
```  
### PlaySound y StopSound  
Con esta base tenemos la siguiente implementacion para el método _PlaySound_:  
``` c#

public void PlaySound(string name){
      Sound s = findSoundClip(name);
      s.source.Play();  
}
```
Gracias a las clases provistas por _Unity_, tenemos una implementación sencilla y bastante directa. Aqui vale la pena mencionar que el método _findSoundClip_ es quien buscará dentro del arreglo de objetos _Sound_ por el sonido deseado para luego ser reproducido por el _AudioSource_ correspondiente.  

De forma análoga se comporta el método _StopSound_ por lo que no tiene mucho sentido detallarlo en esta sección pero que de todas maneras puede consultarse en el repositorio del proyecto.  

### UpdateVolume

Este método se encuentra implementado de la siguiente manera:

``` c#
public void UpdateVolume(float newVolumeLevel) {

      foreach (Sound sound in sounds)
      {
          sound.source.volume = newVolumeLevel / 100;
      }
    }
```  
Donde es interesante destacar que cada sonido se actualiza de manera independiente por lo que hay que ir uno por uno actualizandolos.  
A su vez el volumen debe ser ajustado en un valor contenido en el intervalo [0,1]. Esto ultimo motiva el uso de la parametrización dividiendo por la constante 100.


