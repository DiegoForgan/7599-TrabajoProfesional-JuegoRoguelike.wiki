Para atacar el testing del juego recurrimos a un método más "artesanal" que con los otros componentes de la solución. Principalmente esto se debió a nuestro desconocimiento del motor Unity y la dificultad para diseñar y verificar tests automatizados en una aplicación de este tipo.

## Pruebas Unitarias

* A nivel de desarrollo, se realizó testing unitario de cada funcionalidad agregada. Esto ocurrió en el ambiente de cada desarrollador, con metodología de caja blanca.
* Al hacer un _pull request_ y requerir la revisión por parte del compañero, también se testeó con la misma metodología y en caso de requerir correcciones, eran solicitadas al autor.

## Pruebas de integración

Las pruebas de integración, ya sea entre los distintos componentes del juego o bien con el resto de la solución, se llevó a cabo generando _builds_, que eran testeados por los desarrolladores en forma independiente. Los _bugs_ identificados eran levantados como tarjetas en el tablero de [Trello](https://trello.com/b/jpnfDYNv/escape-from-nodnol) del proyecto.

A mediados del mes de Enero de 2023 se trabajó intensamente en la generación de una _demo_ jugable, que fue entregada al tutor. Con esta demo, se armó un equipo de unos 5 _testers_, entre familiares y amigos con los que se hizo la siguiente actividad:

* Descarga, instalación y ejecución del juego en sus equipos.
* Navegación y uso de la UI.
* Uso de las funcionalidades de FIUBA CloudSync.
* Experiencia de _gameplay_.

Estos pasos se hicieron en sesiones de aproximadamente 30 minutos con cada uno, en presencia de los desarrolladores, recopilando valioso feedback que fue incorporado al juego, o bien registrado para futuras versiones.

En general podemos decir que el _feedback_ recibido fue muy positivo, si una cuestión generalizada fue la alta dificultad del juego, por lo que se decidió ajustar los parámetros de los elementos (armas, hechizos, enemigos) para lograr una mejor experiencia. Si bien esto lo pudimos realizar, queda para un futuro seguir este ajuste en forma iterativa, hasta alcanzar su punto ideal.

