## DATABASE

Una Database es un container y espacio de nombres para documentos. Las bases de datos son representadas con la clase **Database** .
La mayoría de las aplicaciones solo necesitan una base de datos, pero se puede usar **Manager** para crear tantas como se necesiten. Multiples bases de datos son independientes unas de otras. Si la aplicación a desarrollar soporta multiples usuarios, cada uno con su propio contenido y configuraciones, entonces debería considerarse usar una base de datos para cada uno. Usualmente la mejor practica es usar una única base de datos.

Una base de datos tiene los siguientes elementos:

-  **Name**. El nombre solo puede contener letras en minuscalas ASCII,números y algunos caracteres especiales _$()+-/. Debe ser menor de 240bytes y comenzar por caracter.
-  **Document**. Cada docuemnto es identificado univocamente por un ID.
-  **Views**. Cada view tiene un unico nombre, y a persistent index as well as map and reduce functions.
-  **Filter functions**. Estas son usadas para replicar subconjuntos de documentos.
-  **Replications** Cada replication especifica una base de datos remota para sincronizar documentos hacia o desde ella, y otros parámetros.

##  Bajando Una base de datos remota

A menudo queremos crear una clonación de una base de datos al dispositivo local. Para hacer esto simplemente creamos una bases de datos vacía, entonces comenzamos una pull replication que bajará la base de datos remota. La replicación es asíncrona.
**Nota**: Es posible, bloquear hasta que la replicación esté completa. 

##  Instalando una base de datos previamente creada.

Si la app necesita sincronizar gran cantidad de datos inicialmente, pero después no varía mucho, puede ser más eficiente unir una base de datos a la aplicación e instalarla la primera vez que se ejecuta. Si alguno de los contenidos cambia en el servidor después de haberla creado, la primera replications que se haga descargará los nuevos datos. Para utilizar una base de datos previamente creada, se debe configurar la base de datos, crear la base de datos en su paquete de aplicaciones como un recurso e instalar la base de datos durante el inicio.   

A continuación, necesitamos encontrar los archivos de la base de datos. La ubicación de estos está determinada por la instancia Manager; Están en un directorio llamado **CouchbaseLite** cuya ubicación predeterminada es específica de la plataforma. (En iOS y Mac OS, está en el directorio de soporte de aplicaciones.) El archivo de base de datos principal tiene una extensión **.cblite**. Si su base de datos tiene archivos adjuntos, también necesita el directorio **"databasename attachments"** que está en la misma ubicación que él.

En Android la ubicación es la siguiente:

    /data/data/nombre_paquete/files

##  Database Listener

Una vez que la base de datos está inicializada hay que comprobar que funciona correctamente. El Database Listener es un componente que nos provee de un punto de entrada HTTP a la base de datos. Este componente es opcional y es a menudo usado para las siguientes funciones.

-  Debugging.
-  Peer-to-peer.
-  Hybrid development.

Aquitectura del sistema Couchbase.

![database listener](https://github.com/fuermiguel/Imagenes/blob/master/diagrams.002-650x366.png)

Observar que una base de datos puede comunicarse directamente con otra base de datos con un oyente, en lugar de tener que utilizar el servidor como intermediario.

Añadimos las siguientes lineas al código.

    Credentials credentials = new Credentials(null, null);
    LiteListener liteListener = new LiteListener(manager, 5984, credentials);
 
    Thread thread = new Thread(liteListener);
    thread.start();

Este código crea un database listener en el puerto 5984 y inicia un hilo nuevo.
Hay que activar el puerto de la siguiente manera:

    abd forward tcp:5984 tcp:5984

Ahora podemos acceder la base de datos via <code>http://localhost:5984/nombre_base_de_datos</code>

##  Motores de almacenamiento

Hay dos motores de almacenamiento disponibles con Couchbse Lite: SQLite y ForestDB. En el caso de SOLite, usará el sistema de dependencias ya disponible en la mayoría de las plataformas(IOS,Android,Windows..). Para usar ForestDB, el projecto dbe incluir la dependencia adecuada.

ForestDB es una libreria de persistencia key-value, es un keyvalue-map donde las keys y values son binarios blobs.

    dependencies {
    compile 'com.couchbase.lite:couchbase-lite-android:+'
    compile 'com.couchbase.lite:couchbase-lite-android-forestdb:+'
    }

##  Notificaciones de la base de datos

Se pueden registrar notificaciones cuando los documentos son añadiddos/actualizados/borrados desde la base de datos. En la práctica, las aplicaciones no las utilizan tanto como las consultas en vivo y las notificaciones de cambio de documentos. Puede usarse para una notificación ligera de cambios en la base de datos. Las notificaciones se producen cuando la transacción se a completado y no inmediatemente.





Referencias:

[https://developer.couchbase.com/documentation/mobile/current/guides/couchbase-lite/native-api/database/index.html?language=android](https://developer.couchbase.com/documentation/mobile/current/guides/couchbase-lite/native-api/database/index.html?language=android)

[https://www.raywenderlich.com/134752/couchbase-tutorial-android](https://www.raywenderlich.com/134752/couchbase-tutorial-android)