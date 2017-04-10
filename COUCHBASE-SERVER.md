##  Couchbase server

##  Usando Couchbase

Una vez instalado el servidor, podemos almacenar, recuperar y consultar documentos Couchbase. Podemos comenzar con la herramienta de linea de comandos **cbc** o con el **navegador**.

Cada elemento en una base de datos va a través del ciclo  CRUD básico.
-  **C**reate: Cuando el dato es insertado por primera vez.
-  **R**ead: Cuando una aplicación recupera datos.
-  **U**pdate: Cuando el dato es modificado.

##  Acceso al documento via consola web

Podemos usar la consola web para editar y crear documentos JSON. Para acceder a documentos unsado la consola web:

    1  Nos logeamos en el servidor con username(Administrator) y password(password) por defecto.
    2  Una vez logeado, vamos a la sección Data Buckets.
    3  Click en el botón Documents del default buckets.
    4  Para recuperar un documento, escribir el ID del documento y hacer click en ID de búsqueda. A continuación, se abrirá la página de edición del documento.
    5  Para crear un nuevo documento, volvemos a la sección Documents y hacemos click en Ceate Document.

Referencias:

[https://developer.couchbase.com/documentation/server/4.6/sdk/webui-cli-access.html#concept_j3z_zhm_zs__cli-access](https://developer.couchbase.com/documentation/server/4.6/sdk/webui-cli-access.html#concept_j3z_zhm_zs__cli-access)