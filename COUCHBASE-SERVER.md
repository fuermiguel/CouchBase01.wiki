##  Couchbase server

##  Un Vistazo a su arquitectura

El servidor Couchbase tiene una verdadera arquitectura de nada compartido(Shared-nothing). Se configura como un clúster de varios servidores detrás de un servidor de aplicaciones. La Figura muestra dos aplicaciones servidor que interactúan con un clúster de Couchbase. Ilustra que los documentos almacenados en Couchbase pueden replicarse a otros servidores del clúster. La replicación se discutirá más adelante.

![https://github.com/fuermiguel/Imagenes/blob/master/cluster.PNG](https://github.com/fuermiguel/Imagenes/blob/master/cluster.PNG)

Podemos almacenar documentos JSON o datos binarios en el Couchbase Server. Los documentos son uniformemente distribuidos a través del cluster y los datos almacenados en container llamados **buckets**. Los buckets nos dan grupos lógicos de recursos físicos dentro del cluster. Por ejemplo, cuando creamos un bucket en Couchbase, podemos asignar una cierta cantidad de RAM para caché de datos y configurar el número de replicas.

Por diseño, cada bucket está dividido en 1024 particiones logicas llamadas **vBuckets**, estas particiones son usadas para distribuir la información de manera eficiente a través del cluster. Las particiones se asignan a servidores a través del clúster y esta asignación se almacena en una estructura de búsqueda denominada **cluster map**. A cada document ID se le aplica un afunción hash y se obtiene un identificador de un vBucket que a su vez está relacionado con un servidor donde se almacenará el documento. Cuando consultemos algo se seguirá la misma operación(hash-documentID) para saber en que servidor está.



![https://github.com/fuermiguel/Imagenes/blob/master/documnet_id.PNG](https://github.com/fuermiguel/Imagenes/blob/master/documnet_id.PNG)

Se puede replicar un bucket hasta tres veces dentro de un cluster. Debido a que Couchbase Server separa los buckets en particiones, un servidor maneja solo un subconjunto de particiones activas y replicas. Esto significa que en un momento dado, para una partición, solo una copia puede estar activa. Si esta falla, el cluster hace que una partición replica se active, asegurando que la aplicación acceda a los datos.

##  Usando Couchbase

Una vez instalado el servidor, podemos almacenar, recuperar y consultar documentos Couchbase. Podemos comenzar con la herramienta de linea de comandos **cbc** o con el **navegador**.

Cada elemento en una base de datos va a través del ciclo  CRUD básico.
-  **C**reate: Cuando el dato es insertado por primera vez.
-  **R**ead: Cuando una aplicación recupera datos.
-  **U**pdate: Cuando el dato es modificado.

##  Acceso al documento via consola web

Podemos usar la consola web para editar y crear documentos JSON. Para acceder a documentos unsado la consola web:

1. Nos logeamos en el servidor con username(Administrator) y password(password) por defecto.
2. Una vez logeado, vamos a la sección Data Buckets.
3. Click en el botón Documents del default buckets.
4. Para recuperar un documento, escribir el ID del documento y hacer click en ID de búsqueda. A continuación, se abrirá la página de edición del documento.
5. Para crear un nuevo documento, volvemos a la sección Documents y hacemos click en Create Document.

Referencias:

[https://developer.couchbase.com/documentation/server/4.6/sdk/webui-cli-access.html#concept_j3z_zhm_zs__cli-access](https://developer.couchbase.com/documentation/server/4.6/sdk/webui-cli-access.html#concept_j3z_zhm_zs__cli-access)