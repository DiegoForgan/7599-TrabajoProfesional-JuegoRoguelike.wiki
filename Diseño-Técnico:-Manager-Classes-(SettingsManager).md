## Introducción
En esta seccion se describirá un poco el objetivo y las particularidades de implementacion acerca de la clase _DungeonGeneratorManager_.  
Tratandose de un juego con componentes PCG para su creacion de niveles, es de esperarse que esta clase sea de un grado de importancia elevado y es por ese motivo que vamos a describirla.

## Responsabilidades/Funciones

Las funciones que debe realizar la clase _DungeonGeneratorManager_ son:

* Seleccionar el algoritmo correcto o la estrategia de selección de algoritmo adecuada para crear los distintos _dungeon_ (calabozos/niveles)
* Realizar el dump del calabozo actual cuando es requerido por el usuario
* Ejecutar las tareas de manera ordenada y en sintonía con el _flow_ del juego para no entrar en potenciales errores

## Diseño de la Clase
Esta clase se diseñó teniendo en cuenta que iba a ser la gestora de todas las interacciones que involucren crear un nuevo calabozo desde cero.  
Por ese motivo, es importante que se mantenga instanciada durante todo el loop principal de juego (esto implica desde el inicio de la primer cutscene o cinemática hasta el final del epilogo o que el jugador decida salir por voluntad propia y volver al menú principal). Al tener este _GameObject_ presente únicamente en la escena correspondiente al juego, solucionamos esta parte del problema.

## Implementación
A continuacion mostramos la clase de interes junto con sus atributos y métodos. Para simplificar la lectura, se dejan unicamente las firmas de los métodos y se remueven aquellas anotaciones que son propias del motor _Unity_
### Vista General a la clase _DungeonGeneratorManager_
```c#
public class DungeonGeneratorManager : MonoBehaviour
{
    // Atributos
    private Dungeon dungeon;
    private AbstractDungeonGenerator randomWalkGenerator;
    private AbstractDungeonGenerator corridorFirstGenerator;
    private AbstractDungeonGenerator roomFirstGenerator;
    private string algorithmName;
    private string dungeonSize;
    private List<AbstractDungeonGenerator> algorithmsList;

    //Metodos
    public void GenerateRandomWalkDungeon()  
    public void GenerateCorridorFirstDungeon()
    public void GenerateRoomFirstDungeon()
    private void ShowGenerationMessage(string nameToShow)
    public void DumpLevelToFile() {
    public void GenerateDungeonUsingRandomAlgorithm()
    internal Vector2Int GetRandomFloorPositionOnDungeon()
    internal Dungeon GetDungeon()
    public string GetAlgorithmName() 
    public string GetDungeonSize() 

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
