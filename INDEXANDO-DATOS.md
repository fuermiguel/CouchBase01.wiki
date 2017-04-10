##  Indexando datos

La forma en que se consultan los datos en Couchbase Lite es registrando una View y haciendo una consulta con opciones de consulta. 

Un View en Couchbase es un indice persistente de un documento en una base de datos, la cual puede se requerida para encontrar datos. El principal componente de una View es la función **Map**. Toma un documento JSON como entrada, y emite un número de pares (Key-value) para ser indexadas.

Primero, se definirá la view para indexar los documentos por tipo  "question".  

![index](https://github.com/fuermiguel/Imagenes/blob/master/index.PNG)

Ejemplo de indexar la entidad Cliente:

     public static Query getClientes(Database database) {
        //1 Si no existe se crea
        View view = database.getView("app/clientes");
        if (view.getMap() == null){
            //2 si no tiene un mapping crea uno
            view.setMap(new Mapper() {
                @Override
                //3 llamamos a map por cada documento de la base de datos
                public void map(Map<String, Object> document, Emitter emitter) {
                    //4 si el documento es cliente se emite un par key-value para la ciew
                    if(document.get("type").equals("cliente")){
                        emitter.emit(document.get("_id"),null);
                    }
                }
            },"1");//El uno es la versión
        }
        Query query = view.createQuery();
        return query;
    }