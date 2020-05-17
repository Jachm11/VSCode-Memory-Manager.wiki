
# Historias de Usuario y Tareas

1. Yo como usuario quiero una extensión de Visual Studio Code para visualizar el uso de la memoria.
    * Creación del VSPointer.
    * Implementación del Garbage Collector.
    * Una interfaz grafica.
    * Memoria remota.
     
1. Yo como usuario quiero una clase especial de puntero para facilitar el uso de memoria.
    * Sobrecargar el operador * para almacenar el valor en el puntero.
    * Sobrecargar el operador & para obtener el valor almacenado. 
    * Sobrecargar el operador = para copiar la referencia de otro puntero. 
    * Sobrecargar el operador = para copiar el valor de dato (Si el tipo es compatible).
    * Eliminar el puntero. 

1. Yo como usuario quiero que la extensión elimine punteros sin referencia para evitar fugas de memoria.
    * Crear un singleton recolector de basura.
    * Asignar un ID a los VSPointer.
    * Crear un thread que revise el conteo de referencias de los punteros y cuando llegue a 0 libere el espacio 
      en memoria.

1. Yo como usuario quiero tener acceso a un servidor para guardar los datos.
    * Encriptación de contraseña por el algoritmo MD5.
    * Enviar y recibir datos por medio json.
    * Implementar un recolector de basura.
    * Almacenamiento de datos de varios usuarios.

1. Yo como usuario quiero una interfaz para visualizar como se administra la memoria.
    * Mostrar lo que está almacenado en el recolector de basura.
    * Proveer al usuario la opción de conectarse a un servidor remoto para guardar los punteros.
    * Inicio de sesión para el servidor.
    * Guardar la conexión dentro de json. 
    * Implementar un visualizacion estética




# Features

## 1. Implementación de un Garbage Collector como parte de una una extención para VSCode (User Stories: 1, 2, 3)

## 1. Mostrar una interfaz grafica (Heap Visualizer) con los VSptr activos (User Storie: 5) 

## 1. Poder utilizar un servidor como memoria remota donde almacenar los punteros (User storie:4 )