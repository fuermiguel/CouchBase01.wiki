##  Manager

Un Manager es el Objeto inicial que maneja una colección de instancias a Bases de datos Couchbse Lite. Necesitamos crear una intancia de Manager antes de poder trabajar con Objetos Couchbase Lite en las aplicaciones.

##  Creando un Manager

Creamos un Objeto Manager llamando al constructor o inicializando una clase Manager.

    AndroidContext androidContext = new AndroidContext(getApplicationContext());
    manager = new Manager(androidContext, Manager.DEFAULT_OPTIONS);

