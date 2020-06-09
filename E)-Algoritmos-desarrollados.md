# Ciclos del Garbage Collector
## Descripción
La inicializar el singleton Garbarge collector (GC) con `GCInit()`, se inicializa un thread, `inspect()`  que recorre la lista enlazada de datos cada 3 segundos, si es que hay datos en ella, en busca referencias en 0 para desalojarlo. Ademas se inicializa un segundo thread `startSever()`, que activa un socket para las comunicaciones con la extension. Además utiliza las funciones `toJson()` que crea un string en formato Json de los punteros y `dataToSend()` que crea un string especia, para enviar la extesion, con la informacion de las variables almacenadas en el heap. 

Cada vez que un puntero es creado se ejecuta `newPtr()` que agruega los datos necesarios a ambas listas enlazadas del GC, `VSptrs` y `Data`, de igual forma cuando un puntero es eliminado ejecuta `clear()`.

 
# VSCode WebView Extension
## Descripción
Generada con el API de Visual Studio Code, la extesion es de tipo WebView, lo que permite al ser inicializada mostrar el contenido de un archivo HTML. Este archivo HTML es generado dinamicamente con los datos que se van recibiendo de la liberia. La extesión crea dos socktes uno para la comunicación con la librería y otro para el servidor. El WebView opera como un puente entre la libreria y server, además de ser una interfáz gráfica para el usuario. Desde interfaz el usuario puede acceder a las opciones remotas al iniciar sesion con la contraseña correcta, pedir que sus punteros sean guardados, o pedir la información de un puntero específico mediante us ID.

Para mostrar los datos del heap se utilizó un gráfico de barras vertical implemetado mediante la biblioteca Chart.js. 

# Server Manager
## Descripción
Blah blah

# Algoritmo de encriptación MD5 ??
## Descripción
Blah blah
