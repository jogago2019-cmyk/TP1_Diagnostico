# TP1 DIAGNOSTICO
programación de app para dispositivos moviles
## 1 - ¿A qué nos referimos cuando hablamos de APP?
Una APP es un programa diseñado para en dispositivos móviles. Su objetivo es permitir que el usuario final realice una tarea específica, como comunicarse, acceder a información, entretenerse o utilizar servicios digitales mediante una interfaz gráfica.
## 2 - ¿Qué es el Frontend y qué es el Backend?Da una definición con sus palabras y explique cómo se comunican habitualmente
El Frontend es la parte de la aplicación con la que el usuario interactúa directamente. Incluye la interfaz gráfica, botones, formularios y pantallas que permiten usar la aplicación.
El Backend es la parte del sistema que funciona en el servidor y se encarga de procesar la lógica de la aplicación, gestionar la base de datos y manejar la información.
Ambas partes se comunican normalmente a través de APIs,para enviar y recibir datos entre el cliente (app) y el servidor.
## 3 - ¿Qué es una API REST? ¿Cuál es su función principal cuando desarrollamos  una aplicación para dispositivo moviles?
Una API REST es un tipo de interfaz de programación que permite la comunicación entre diferentes sistemas a través de internet utilizando protocolos HTTP.
Su función principal en una aplicación móvil es permitir que la app interactúe con un servidor, enviando solicitudes para obtener, guardar o modificar información en una base de datos
## 4 - ¿Qué es el formato JSON? Escribe un ejemplo simple de cómo se vería un objeto “Alumno” con nombre, apellidó y una lista de 3 notas en este formato
Json: es un formato de intercambio de datos, utilizado para transmitir información entre aplicaciones y servidores.
Ejemplo:
{
"nombre": "Jose",
"apellido": "Gomez",
"notas": [8, 7, 9]
}

## 5 - ¿Qué es una librería (o biblioteca) y qué es un framework?¿Son lo mismo? Justifique tu respuesta.
Una librería es un conjunto de funciones o herramientas que los desarrolladores pueden utilizar para resolver tareas específicas dentro de un programa. (esta librería es creadas por otros programadore para facilitar el trabajo).
Un framework es una estructura de desarrollo que proporciona una base o arquitectura para desarrollar software, aplicaciones. Actúa como una plantilla que simplifica y acelera los procesos de desarrollo.
No son lo mismo, ya que la 	 es utilizada por el programador cuando la necesita, mientras que el framework define la estructura general del proyecto.
## 6 - ¿Qué es un sistema de control de versiones y para qué sirve?Explique que sucede si dos desarrolladoras modifican la misma linia de código en el mismo archivo y como se resuelve.
Un sistema de control de versiones es una herramienta que permite registrar, organizar y gestionar los cambios realizados en el código de un proyecto.
Sirve para trabajar en equipo, mantener un historial de los cambios hechos  y recuperar versiones anteriores del código si ocurre un error.
Si dos desarrolladores modifican la misma línea de código en un archivo, se genera un conflicto de versiones. Este conflicto debe resolverse manualmente revisando los cambios y decidiendo qué versión mantener o cómo combinarlas.
## 7 - ¿Qué es la Programación Orientada a Objetos (POO)? Define brevemente los conceptos de clase, objeto y herencia.
La Programación Orientada a Objetos (POO) es un paradigma de programación que organiza el software utilizando objetos, los cuales representan entidades con datos y comportamientos.
•	Clase: es una plantilla o modelo que define atributos y métodos.
•	Objeto: es una instancia concreta creada a partir de una clase.
•	Herencia: es un mecanismo que permite que una clase derive de otra y herede sus propiedades y métodos.
##  8 - ¿Cuál es el propósito de los modificadores de acceso public y private en el contexto de la programación orientado a objetos?
Los modificadores de acceso public y private se utilizan para controlar la visibilidad de atributos y métodos dentro de una clase.
•	public: permite que el elemento sea accesible desde cualquier parte del programa.
•	private: restringe el acceso únicamente a la clase donde fue definido.
Esto ayuda a proteger la información y mantener una mejor organización del código.


## 9 - Explique las principales diferencias entre los sistemas operativos iOS (iPhone) y Android desde el punto de vista del desarrollo (lenguajes nativos, tiendas de aplicaciones y tipos de dispositivos). Además, mencione si conoce algún otro sistema operativo para móviles que exista o haya existido en el mercado.
Diferencias entre iOS y Android desde el punto de vista del desarrollo
	Lenguajes nativos:
	iOS utiliza principalmente Swift y Objective-C.
	Android utiliza Kotlin y Java.
	Tiendas de aplicaciones:
	iOS distribuye aplicaciones a través de la Apple App Store.
	Android utiliza la Google Play Store.
	Tipos de dispositivos:
	iOS funciona exclusivamente en dispositivos de Apple.
	Android está disponible en múltiples fabricantes como Samsung, Xiaomi o Motorola.
Otros sistemas operativos móviles que existieron son Windows Phone, BlackBerry OS y Symbian.

## 10 - ¿Cómo piensa que una aplicación móvil podría facilitar la vida de una persona con discapacidad visual en Las Lajitas?
Una aplicación móvil podría ayudar mediante funciones de accesibilidad, como lectura de pantalla, comandos de voz y navegación guiada por audio.
También podría integrar GPS con indicaciones por voz, reconocimiento de objetos o lectura de textos usando la cámara del teléfono. De esta manera, la persona podría desplazarse con mayor facilidad y acceder a información de forma sencilla.

