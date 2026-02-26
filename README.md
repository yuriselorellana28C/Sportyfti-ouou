Este proyecto consiste en una aplicación desarrollada en Java utilizando Maven que simula el funcionamiento de una cola de reproducción similar a la utilizada en plataformas de música como Spotify. El programa permite organizar canciones según su nivel de prioridad, reproduciendo primero aquellas que tienen mayor importancia.

El objetivo principal es aplicar el uso de estructuras de datos tipo cola (Queue), así como comprobar la correcta configuración del entorno Java y Maven.




Objetivos del proyecto

Verificar la instalación correcta de Java y Maven.

Crear un proyecto usando la estructura estándar de Maven.

Implementar una cola para gestionar canciones.

Aplicar el concepto de prioridad en la reproducción.

Ejecutar el proyecto desde la consola.

Subir el proyecto a un repositorio GitHub.





Tecnologías utilizadas

Java (JDK 11 o superior)

Maven

Consola del sistema (CMD o Terminal)

Git y GitHub





Estructura del proyecto

El proyecto contiene las siguientes clases principales:

Song.java → Representa una canción con nombre, artista y prioridad.

PriorityPlaylist.java → Controla la cola de reproducción.

App.java → Clase principal que ejecuta el programa.


Además, incluye la carpeta:

docs/ → contiene capturas del entorno configurado.





Funcionamiento

El programa agrega canciones a una cola. Las canciones con prioridad alta se reproducen primero, seguidas por las de prioridad normal.

Durante la ejecución, el sistema muestra en consola el nombre de la canción que se está reproduciendo.

Ejemplo:

Starting playlist...
Now playing: Song name
Playlist finished




Compilación del proyecto

Abrir la consola en la carpeta del proyecto y ejecutar:

mvn clean package




Ejecución

Después de compilar, ejecutar:

java -jar target/queueHandler-1.0-SNAPSHOT.jar




Autor

Nombre: Dayly Yurisell Orellana Orellana
Carné: 0905‑22‑9918
Curso: Programación III
Universidad: Universidad Mariano Gálvez de Guatemala






