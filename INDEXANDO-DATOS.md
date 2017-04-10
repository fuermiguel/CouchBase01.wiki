##  Indexando datos

La forma en que se consultan los datos en Couchbase Lite es registrando una View y haciendo una consulta con opciones de consulta. 

Un View en Couchbase es un indice persistente de un documento en una base de datos, la cual puede se requerida para encontrar datos. El principal componente de una View es la función **Map**. Toma un documento JSON como entrada, y emite un número de pares (Key-value) para ser indexadas.

Primero, se definirá la view para indexar los documentos por tipo  "question".  

![index](https://github.com/fuermiguel/Imagenes/blob/master/index.PNG)