Welcome to the masav-plataforma-ISI wiki!
 
Trabajamos en el diseño e implementación de una plataforma para juegos. En el que, de partida, vamos a tener alojado el popular juego de "carcassonne" (se podría meter más juegos en el futuro). Estamos en la primera fase, es decir, transformando la idea sobre papel al código.

Como primer objetivo inmediato, dentro de una semana, hemos de tener listo las base de datos(dos colecciones de usuarios, lista de mensajes, de puntuaciones, etc) y definir los diferentes elementos canvas. Ese avance nos permitirá facilitarles el trabajo a uno de los grupos con el que interopermos. 

En la primera reunión decidimos definir el esquema de proyecto y diseñar las diferentes páginas de navegación sobre papel. Tras unos días centrados en la apariencia del sitio, actualmente, nos centramos más en la parte que nos relaciona con nuestros compañeros de la UI(User Interface) y como no, al grupo de la AI(Artificial Intelligence)

Miercoles 19 Noviembre
Hemos realizado una segunda reunión con los demás miembros de nuestro equipo (IA e IU) y hemos quedado con ellos en que tenemos que pasarles de nuestra base de datos el id de los usuarios que vayan a jugar en la partida, ellos se encargarían de la implementación del resto de la partida. Lo que si nos deberían de dar al finalizar la partida es la id del usuario ganador junto con los puntos que ha acumulado en la partida, estamos pensando si necesitamos solo esa información del primero o del resto de personas también.

Jueves 20 Noviembre
Después de realizar la parte gráfica de nuestra plataforma sobre papel, nos hemos dispuesto a realizarla a partir del tutorial de canvas que se nos proporcionó en nuestra primera práctica. El resultado ha sido que hemos entendido como funcionan los canvas y la inclusión de tres de ellos como si fueran los tres menus que queriamos implementar desde nuestros bocetos(los cuales subiremos en breves). El menu de juego en general (Botones de juego y de partidas), un chat entre usuarios y la pantalla del juego en general.

Viernes 21 Noviembre
Hemos realizado la creación de nuestros tipos de botones en el menu normal, los cuales hemos creado a partir de una herramienta que hemos encontrado por internet ya que los botones predefinidos no nos acabaron de convencer. Una vez generado el botón lo hemos introducido en nuestra página.

Martes 25 Noviembre
Después de hablar con Pedro nos damos cuenta que lo estamos enfocando mal, nos proponemos hacer ya mismo el envío de mensajes por chat y realizar un diagrama del funcionamiento general de nuestra plataforma, para verlo todo más claro.

Otros días. Agregado al código para crear las partidas y poder utilizar el chat, aún no logramos que se impriman los mensajes en pantalla. Realizado los prototipos de diagramas ER y de tabla de datos. Hablado con los demás grupos lo que necesitan para funcionar, con que les pasemos las Id de usuarios que juegan una partida y el numero de jugadores que vamos a meter en ella. Ellos deben de devolvernos la puntuación para actualizarla en la base de datos.

3 Diciembre. Corregidos diagramas ER y las tablas de datos. Hechos los subscribe y los publish.

10 Diciembre. Durante esta semana hemos sido capaces de completar el proceso de crear una partida, y crear la botonera para poder acceder a crear partida, además de introducir el login y una tabla que nos indiquen nuestras partidas creadas, tenemos de prueba definidas un par de partidas a modo  de items en nuestra colección para que aparezcan en nuestra tabla. También hemos hecho un formulario para crear una partida nueva y queremos que se muestre al pulsar el boton New Game.

Después de hablar con el grupo de IA llegamos al acuerdo de pasarles los parámetros que necesitan para comenzar la partida por una de las funciones que nos proporcionan (generar_partida), con los campos id_partida, nºjugadores, array de jugadores que juegan en la partida. Nos comentan que si necesitamos ver su código nos metamos en el repositorio de albertoflorez. Aún tenemos que discutir cómo nos pasaran ellos a nosotros el que la partida ha terminado, pero de momento parece que utilizando una función de la misma forma que para pasarles los parámetros de una partida nueva.

15 Diciembre. Estos días hemos conseguido unir los dos archivos de cliente y servidor, estando por separado, hasta ahora lo teníamos todo guardado en un solo archivo y por eso las colecciones de lib no funcionaban, ahora esas bases de datos, tras el cambio, están operativas.

También hemos conseguido que al pulsar el botón new Game se nos habra una pestaña con un formulario en el que podremos elegir las características de la partida que queremos añadir a nuestra base de datos, ahora falta que al pinchar en el botón de crear, añadido también a dicha pestaña, nos lo guarde en la base de datos.

Implementados los botones de los juegos alien invasion y frootwars además del carcassone. De esta manera podemos elegir el juego al que queremos acceder. Lo que se ve de momento es el canvas de dichos juegos, no los juegos en si.

Para hoy tenemos que terminar la funcionabilidad del chat para que escriba sólo la persona que esté logueada pueda hablar por él. 

18 Diciembre. Hemos terminado el chat, ya nos pinta, guarda y nos enseña los mensajes de solamente el chat en el que nos encontramos.Además hemos añadido funcionalidades a nuestras bases de datos, agregando partidas, borrándolas, añadiendo un estado para impedir al jugador tocar botones mientras espera compañeros de partida, y asegurándonos de que no se pueden crear dos partidas con el mismo nombre, además de añadir la opción de poder cancelar la partida y dejar de esperar la cola.


