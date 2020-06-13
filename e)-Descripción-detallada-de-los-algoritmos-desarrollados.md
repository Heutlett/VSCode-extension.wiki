## Parsing de garbage collector a JSON y JSON String
Este algoritmo se encarga de parsear todos los punteros del garbage collector (ya sea el local o el remoto) a un archivo JSON. Para este se utilizó una librería llamada json.hpp. La cual fue de bastante ayuda ya que funciona de manera muy sencilla.

El procedimiento consiste en crear objetos tipo json, e ir agregando valores a este mediante indices. La libreria permite añadir listas dentro de estos objetos lo cuál facilita sustancialmente el proceso. Una parte del código se puede ver de la siguiente manera:

` 

    json j;

    j["listaPunteros"] = {};

    for(int i = 0; i < garbageList->size(); i++){

        json j2;

        j2["id"] = garbageList->at(i)->id;
        j2["refAddress"] = address;
        j2["vsptrAdress"] = address;
        j2["type"] = garbageList->at(i)->type;
        j2["value"] = garbageList->at(i)->getValue();
        j2["refQuantity"] = garbageList->at(i)->listOfReferences->size()+1;
        j2["idRemote"] = garbageList->at(i)->remoteId;
 
    }

    j["listaPunteros"][i] = j2;

    }
    return j;
`

## Parsing de JSON punteros en garbageCollector
En este algoritmo se utilizan los JSON generados por el algoritmo anterior. El algoritmo va leyendo todos los punteros y los va construyendo dentro del garbage collector. Esta conversión resulta muy sencilla ya que gracias a un planeamiento objetivo se logró implementar de tal forma que sea igual a la forma normal en la que se crean los VSPointers. De esta manera solo se deben instanciar nuevamente los punteros que se encuentran en el JSON mediante un constructor especifico. 

## Generating table in VSCode extension from JSON file
Para esto se utilizan también los JSON files generados por el primer algoritmo, este toma todos los datos relevantes de este json y arma una tabla en un webview de la extension de VSCode. Este algoritmo se encuentra en un loop que se ejecuta cada 2 segundos manteniendo la tabla actualizada en su mayor parte del tiempo. Para este algoritmo se tuvieron que utilizar template strings ya que el webview está protegido y no permite la inserción de un html y script propio.

## Intercambio de modo local a remoto y viceversa
Esta es la parte más compleja de la progra, ya que debe pasar todo el estado actual del garbage collector local al garbage collector remoto y viceversa, conservando el estado de todos estos con sus referencias, datos, ids y tipos. Para este procedimiento se utilizaron los json que se generan mediante los algoritmos de parsing que se explicaron previamente, estos se pasan mediante sockets desde la memoria local hacía el servidor y viceversa. 

Cada vez que se hace esta transferencia el garbage collector "emisor", es decir, el que envía los punteros, se vacía después de mandar los punteros y detiene su "thread anti memory leaks" y se queda a la espera de una indicación para volver a funcionar.

