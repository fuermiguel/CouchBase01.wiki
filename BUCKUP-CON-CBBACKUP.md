## Copia de seguridad con cbbackup

Es una herramienta de linea de comandos para hacer copias de seguridad de base de datos tanto locales, remotas y combinación de ambas.

El comando <code>cbbackup</code> tiene los siguientes argumentos:

    cbbackup [options] [source] [backup_dir]

**Nota**:El comando está en el directorio de couchbase

Argumentos options:

-  --single-node
-  --bucket-source or -b

    <div>
    couchstore-files:///opt/couchbase/var/lib/couchbase/data/default
</div>

Argumentos source:

-  Referencia al directorio local
-  Referencia al nodo el cluster

    <div>
<pre>
http://HOST:8091

// For distinction you can use the couchbase protocol prefix:
    couchbase://HOST:8091


// The administrator and password can also be combined with both forms of the URL for authentication. 
If you have named data buckets (other than the default bucket) that you want to backup, 
specify an administrative name and password for the bucket:

    couchbase://Administrator:password@HOST:8091 
<pre>
</div>

Referencias:

[https://developer.couchbase.com/documentation/server/3.x/admin/Tasks/backup-cbbackup.html](https://developer.couchbase.com/documentation/server/3.x/admin/Tasks/backup-cbbackup.html)