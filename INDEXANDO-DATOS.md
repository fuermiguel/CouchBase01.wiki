##  Indexando datos

La forma en que se consultan los datos en Couchbase Lite es registrando una View y haciendo una consulta con opciones de consulta. La primera cosa que conocemos acerca de Couchbase Views es que no tienen que hacer nada con el interface de usuario views.

Un View en Couchbase es un indice persistente de un documento en una base de datos, la cual puede se requerida para encontrar datos. El principal componente de una View es la función **map**. Toma un documento JSON como entrada, y emite un número de pares (Key-value) para ser indexadas.

Primero, se definirá la view para indexar los documentos por tipo  "question".  

![index](https://github.com/fuermiguel/Imagenes/blob/master/index.PNG)