## VSPointer
Esta estructura es un puntero personalizado con características especializadas en aprovechamiento de memoria. El mismo posee un id único que lo diferencia de los demás VSPointers, un idRemote que funciona a la hora de hacer uso de la memoria remota.
También posee un puntero a un template para guardar su valor. 
Este puntero tiene overload en la mayoría de sus operadores con el fin de llevar un control de todos los VSPointers dentro de la estructura Garbage Collector que se explicará en breve.

## Garbage Collector
Esta estructura es la que almacena todos los VSPointers y controla que no hayan memory leaks mediante un thread que se ejecuta cada 5 segundos haciendo las revisiones necesarias. Para almacenar los punteros se utilizan listas enlazadas. El garbage collector es de los pilares más importantes de la biblioteca debido a que tiene funciones muy potentes como generar un JSON con todo su contenido y también construirse desde cero a partir de "parsear" un JSON.

## Garbage Element 
Esta estructura encapsula los VSPointers para añadir atributos más poderosos a la hora de hacer análisis en el garbage collector. El garbage collector guarda garbageElements en una lista enlazada y los procesa debidamente.

## LinkedList
Se utilizan listas enlazadas para guardar todos los punteros y referencias en la biblioteca, esta utiliza un template como valor en cada nodo para ser reutilizada en todas las partes necesarias de la progra.

