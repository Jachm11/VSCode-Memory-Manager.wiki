# Lista Enlazada Genérica

## Descripción
La lista enlazada se utiliza en el programa para almacenar datos de forma secuencial. Es funcional en el proyecto debido a que es  una estructura de crecimiento dinámico y en el proyecto se requiere agregar elementos sin tener un límite predefinido.

## Usos
- Se una en la clase `Garbarge Collector` tanto para almacenar los punteros que han sido instanciados, como para las variables a las que apunta. Durante los ciclos del `Garbage Collector` este recorre la lista enlazada de datos en busca de aquellos cuyas referencias sean 0. Ademas multiples funciones de busqueda y reconocimiento son llevadas a cabo con iteraciones en estas listas.
- Se usa en la clase ServerManager para guardar los usuarios que se conectan al server y almacenar toda la información respectiva a cada uno. Guarda el usuario en la lista cada vez que se conecta y lo elimina cuando se desconecta. Cuando un usuario hace un request el ServerManager busca al usuario en la lista para construir la respuesta a partir de la información. 
