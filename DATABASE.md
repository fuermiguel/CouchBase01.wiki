## DATABASE

Una Database es un container y espacio de nombres para documentos. Las bases de datos son representadas con la clase **Database** .
La mayoría de las aplicaciones solo necesitan una base de datos, pero se puede usar **Manager** para crear tantas como se necesiten. Multiples bases de datos son independientes unas de otras. Si la palicación a desarrollar soporta multiples usuarios, cada uno con su propio conteniso y configuraciones, entonces debería considerarse usar una base de datos para cada uno. Usualmente la mejor practica es usar una única base de datos.

Una base de datos tiene los siguientes elementos:

    -  **Name**. El nombre solo puede contener letras en minuscalas ASCII,números y algunos caracteres especiales _$()+-/. Debe ser menor de 240bytes y comenzar por caracter.
    -  **Document**. Cada docuemnto es identificado univocamente por un ID.
    -  **Views**. Cada view tiene un unico nombre, y a persistent index as well as map and reduce functions.
    -  **Filter functions. Estas son usadas para replicar subconjuntos de documentos.
    -  **Replications** Cada replication especifica una base de datos remota para sincronizar documentos hacia o desde ella, y otros parámetros.