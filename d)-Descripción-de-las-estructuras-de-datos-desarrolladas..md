## VSPointer
Esta estructura es un puntero personalizado con características especializadas en aprovechamiento de memoria. El mismo posee un id único que lo diferencia de los demás VSPointers, un idRemote que funciona a la hora de hacer uso de la memoria remota.
También posee un puntero a un template para guardar su valor. 
Este puntero tiene overload en la mayoría de sus operadores con el fin de llevar un control de todos los VSPointers dentro de la estructura Garbage Collector que se explicará en breve.

Una característica importante del VSPointer es que tiene dos formas de funcionar:

Forma local: esta es cuando la remote memory está desactivada y cumple todas las funciones básicas que se especifican en la progra.

Forma remote: esta es cuando la remote memory está activada, básicamente hace lo mismo que la forma local pero le pasa la información necesaria al servidor para que el haga el procedimiento dentro de su garbage collector.

## Garbage Collector
Esta estructura es la que almacena todos los VSPointers y controla que no hayan memory leaks mediante un thread que se ejecuta cada 5 segundos haciendo las revisiones necesarias. Para almacenar los punteros se utilizan listas enlazadas. El garbage collector es de los pilares más importantes de la biblioteca debido a que tiene funciones muy potentes como generar un JSON con todo su contenido y también construirse desde cero a partir de "parsear" un JSON.

El Garbage Collector cuenta con una lista de Garbage Elements y otra lista solo con los punteros que contienen valores. 

Estas listas son:

garbageList: lista que contiene todos los garbage elements.

garbageTotalList: lista que contiene solo los punteros que tienen valores, o sea, los valores a los que apuntan los VSPointers.


## Garbage Element 
Esta estructura encapsula los VSPointers para añadir atributos más poderosos a la hora de hacer análisis en el garbage collector. El garbage collector guarda garbageElements en una lista enlazada y los procesa debidamente. Este elemento es muy importante dentro de la progra, ya que permite guardar los VSPointer sustituyendo su valor de ptr, que se guarda en un template por un tipo void, y este permite manejarlos de manera más versátil. 

Los garbage elements tienen dentro una lista de referencias, y esta lista se va llenando con más garbage elements que apuntan hacia el mismo valor, de esta manera, el garbage element principal será el único que llenará la lista de referencias.

Los garbage elements también poseen dos tipos de id:

id (principal): Este id es el que se utiliza para todas las funciones básicas de los VSPointers y el que se muestra en la interfaz. Este tiene la siguiente forma "id" + "numero": ejemplo "id0", "id1", etc. Además este id se repite en los punteros que son referencias de otros punteros, de esta manera, si tenemos un puntero que tiene n referencias, el puntero principal y las n referencias tendrán el mismo id.

remoteId (remoteMemory): Este es único entre todos los punteros, ya sean punteros principales o referencias, esto se debe a que se utilizan para la remote memory, ya que a la hora de pasarlos al servidor estos se mantienen y para consultarlos se hace una busqueda general entre todos los punteros y referencias que existen.

## LinkedList
Se utilizan listas enlazadas para guardar todos los punteros y referencias en la biblioteca, esta utiliza un template como valor en cada nodo para ser reutilizada en todas las partes necesarias de la progra. Esta lista enlazada funciona con los métodos básicos de una lista, push_back, at, remove, clear, size y otros métodos.



