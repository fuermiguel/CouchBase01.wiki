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
-  Creamos un nuevo Data Bucket.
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

Referencias:

[https://www.couchbase.com/downloads#couchbase-mobile](https://www.couchbase.com/downloads#couchbase-mobile)

[https://developer.couchbase.com/documentation/mobile/1.4/installation/sync-gateway/index.html?language=ios](https://developer.couchbase.com/documentation/mobile/1.4/installation/sync-gateway/index.html?language=ios)

                      