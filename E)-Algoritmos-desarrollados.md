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
Es la clase que maneja la transmisión de mensajes entre los clientes y el servidor. El servidor tiene acceso a 3 funciones: agregar al usuario `addUser()`, eliminar un usuario `deleteUser()` y la función principal del ServerManager `serverResponse()` que recibe el mensaje que llega al servidor y el id del socket por el que llega para identificar el usuario que está haciendo el request y construir la respuesta a partir de la información. Maneja 3 posibles mensajes del cliente:
- Cuando el cliente envía  p "password llama a la función `passwordResponse()` que revisa si es correcta para dar acceso al cliente.
- Cuando el cliente envía un json con la información llama a la función `jsonResponse()` guarda los datos en el usuario respectivo para poder utilizarlos después.
- Cuando el cliente envía id "id" llama a la función `idResponse()` que busca la información del usuario que hace el request, busca un puntero con la misma id y si lo encuentra envía los datos en forma de json si no envía notfound.

Utiliza el algoritmo de encriptación MD5:

El algoritmo se encarga de tomar strings y aplicarle un hash para encriptarlos. Se utiliza para guardar la contraseña en el servidor de forma encriptada y para comparar si la contraseña que envía el cliente es correcta y si se le puede brindar acceso. 
