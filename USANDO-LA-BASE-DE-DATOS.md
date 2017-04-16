##  Usando database

##  Consulta de documentos

La forma para consutar datos en Couchbase Lite es registrando un View y lanzando la consulta con las QueryOptions. La priemra cosa que tenemos que saber, es que la View de Couchbase no tiene nada que ver con las Views de IU(interface de usuario).
Una View en Couchbase es un indice de almacenamiento de los docuemntos en la base de datos, la cual es usada para la consulta de los datos. El principal componente de la View es un map funtion. Toma los documentos JSON como entrada, y emite (salidas) pares de (key/value) para ser indexados. Por lo tanto una view index es una lista de pares key/value, ordenadas por key.

##  Agregando datos

