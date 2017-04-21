##  Notas

-  No vamos a usar resolución de conflictos en la replicaciones. (Esta versión es solo para un usuario, con lo que no se nos va a dar ese problema).
-  Las base de datos tendría que tenerlas en local para usarlas offline y luego sincronizarlas cuando esté online.
-  La base de datos sino existe escreada la primera vez que quiera almacenar un docuemnto
-  Las plantillas que creo están en la apliación creadas o puedo crearlas dinamicamente. Podría cargar en el servidor un nuevo documento y cuando sincronizo con la aplicación, me genere una nueva entrada en el menú y un formulario nuevo.**No lo hacemos complica mucho el programa** 
-  Las plantillas serán activities de la apliación.
-  En el login podemos usar validación por facebook que la proporciona la api.""Cuidado que tiene que funcionar offline""

##  Flujo de la aplicación

-  Primero entramos en el módulo aplicación  y abrimos la activity de login. Metemos los datos y los pasamos al módulo aplicación para comprobarlos. Esto será con una base de datos cargada en local.
-  Una vez comprobados tenemos que cargar los tipos de documentos desde una base de datos en local, e una activity.
-  Una vez seleccionado el tipo de documento, cargamos la plantilla del formulario que están creadas de manera estática como activitys en la aplicación.
-  Una vez completado el formulario lo guardamos en la base de datos local y ¿Esperamos a que sincronice?.