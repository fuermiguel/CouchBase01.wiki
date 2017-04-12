##  SyncGateway

Instalarlo en local o en la nube. Usa puertos especificos para la comunicación con el mundo exterior, mayoritariamente CouchLite databases replica a y desde Sync Gateway. 

<table>
<tr>
<th>Puerto</th>
<th>Descripción</th>
</tr>
<tr>
<td>4984</td>
<td>Puerto público externo HTTP usado para la replicación con la base de datos y acceso de otras aplicaciones a la API REST de internet.</td>
</tr>
<tr>
<td>4985</td>
<td>Puerto restringido interno HTTP para administración e inicio de tareas administrativas.</td>
</tr>
</table>

Para instalarlo en Windows, descargamos el archivo y lo ejecutamos.

    couchbase-sync-gateway-community_1.4.0-2_x86_64.exe

Cuando la instalación se completa sync gateway se instala como un servicio pero está parado por defecto.

Lo iniciamos desde el panel de servicios de windows.

###  Como conectar Sync Gateway al Couchbase Server

-  Descargar e instalar Couchbae Server.
-  Abrir la consola de Couchbase Server en http://localhost:8091.
-  En la barra de herramientas seleccionar la pestaña **Data Buckets** y pulsar el botón **Create New Data Bucket**.
-  Creamos un nuevo Data Bucket. Lo llamamos sync_gateway que es el que usa por defecto Sync Gateway. Si se especifica otro nombre, es necesario especificarlo en el archivo de configuración o via linea de comandos.
-  Especificamos los datos de configuración.

    <div>
<pre>
{
    "log": ["*"],
    "databases": {
        "db": {
            "server": "http://localhost:8091",
            "bucket": "mobile_bucket",
            "users": { "GUEST": { "disabled": false, "admin_channels": ["*"] } }
        }
    }
}
</pre>
</div>

Los archivos de configuración se encuentran ``.

**Nota**: No añadir, modificar o borrar datos en el bucket desde el Couchserver, o podria llevar a error al Sync Gateway. Para modificar documentos, se recomienda usar la API REST de Sync Gateway.
Hay que adaptar la configuración del firewall para permitir la conexión a los siguientes puertos: 4369, 8091 al 8094, 9100 al 9105, 9998, 9999, 11209 al 11211, 11214, 11215, 18091 al 18093, y desde 21100 al 21299.

###  Arcivo de configuración

Este archivo determina el copmportamiento de Sync Gateway en tiempo de ejecución. Incluye la configuración de la base de datos o conjunto de bases de datos con las que Sync Gateway tiene que interactuar. Todas las propiedades de la configuración tienen valores por defecto.

Cuando se especifica una archivo de configuración, se hace de la siguiente manera:

    sync_gateway [configuration file]

En Sync Gateway el archivo de configuración es un archivo JSON que define su comportamiento en tiempo de ejecución. Las propiedades de la configuración no distinguen entre mayusculas y minusculas. 
Tienen un sintaxis no estandar JSON. 
    
<div>
<pre>
{
  "interface": ":4984",        // Begin server configuration
  "adminInterface": ":4985",
  "log": ["REST"],
  "databases": {               // Begin database configuration
    "sync_gateway": {
    "server": "http://localhost:8091",
    "bucket": "sync_gateway",
    "sync": `function(doc) {channel(doc.channels);}`
    }
  }
}
</pre>
</div>

Las diferentes secciones a configurar son:

-  Configuración del servidor
-  Log Keys
-  Configuración base de datos
-  Configuración de la Autentificación
    -  Configuración de Facebook
    -  Configuración Mozilla Persona
    -  Configuarción CORS
-  Configuración Webhook
    -  Event handling
    -  Webhook event handler
    -  Configuración cache



Configuración del servidor:
Las propiedades del configuración del servidor son a nivel de root:




Referencias:

[https://www.couchbase.com/downloads#couchbase-mobile](https://www.couchbase.com/downloads#couchbase-mobile)

[https://developer.couchbase.com/documentation/mobile/1.4/installation/sync-gateway/index.html?language=ios](https://developer.couchbase.com/documentation/mobile/1.4/installation/sync-gateway/index.html?language=ios)

[https://developer.couchbase.com/documentation/mobile/1.2/develop/guides/sync-gateway/configuring-sync-gateway/config-properties/index.html](https://developer.couchbase.com/documentation/mobile/1.2/develop/guides/sync-gateway/configuring-sync-gateway/config-properties/index.html)

                      