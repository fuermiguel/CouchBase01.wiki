Bienvenido a mi primer contacto con la base de datos **CouchBase**.

![CouchBase_image](https://upload.wikimedia.org/wikipedia/commons/6/67/Couchbase%2C_Inc._official_logo.png)

En los dispositivos móviles se utiliza una versión de Couchbase reducida, llamada Couchbase Lite. El nombre no debe llevarnos a confusión, podemos utilizar las típicas operaciones CRUD (Create, Read, Update y Delete), pero también ejecutar operaciones sobre Vistas e Índices. Incluso ejecutar operaciones MapReduce, lo que nos da toda la potencia de una base de datos en la palma de nuestra mano.

Todas las operaciones que se realicen, se ejecutarán en el dispositivo sobre su juego de datos aprovechando las capacidades de procesamiento de los terminales.

A esto hay que sumarle que, en todo momento, el usuario va a tener una copia de la información actualizada en su dispositivo, por lo que la experiencia de usuario será plenamente satisfactoria, no tiene por qué experimentar incómodos tiempos de espera entre operaciones ni ver eternos iconos de loading.

Para conseguir sincronizar los datos, Couchbase se apoya en Sync Gateway, otro de sus productos, un componente que está en constante comunicación entre los diferentes dispositivos y el servidor Couchbase Server del cual debe obtener la información.

![arquitectura Couchbase](https://github.com/fuermiguel/Imagenes/blob/master/couchbase-mobile.jpg)
Referencias:

[https://www.paradigmadigital.com/techbiz/la-base-datos-nosql-movil-necesita/](https://www.paradigmadigital.com/techbiz/la-base-datos-nosql-movil-necesita/)

