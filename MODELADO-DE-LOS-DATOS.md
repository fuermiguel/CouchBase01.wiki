##  Modelado de los datos

El ejemplo que vamos a modelar es el siguiente:

![Modelo Entidad/Relacion](https://github.com/fuermiguel/Imagenes/blob/master/EntidadRelacion.PNG)

Tenemos un **Cliente** con sus atributos que puede contratar uno o más proyectos con sus propios atributos y que por último se genera una factura con sus propios atributos. Este sería el punto iicial que puede expandirse en cualquier momento sin tener que suponer un problema (escalable).

##  De tablas a JSON

En Couchbase Mobile se almacenan los datose en documentos y no en tablas y filas. Un Documento es un objeto JSON que contiene un número de pares Keyvalue. Esto significa que puede tomar las formas validas pra JSON.

Mostramos en el recuadro un ejemplo de formato JSON:


<table style="width:100%">
<tr>
<th>
<code><p> align="left">
{
  "cif": "42860010q",</br>
  "nombre": "Miguel",</br>
  "telefono fijo": "928000000",</br>
  "telefono movil": "637000000",</br>
  "apellidos": "Gonzalez Canales",</br>
  "direccion": "Benito Perez Galdós",</br>
  "type" : "cliente-proyecto"</br>
}
</p></code>
</th>
<th>
<code>
{
 "id_proyecto" : "00001",
 "tipo_proyecto " : "",
 "direccion_proyecto " : "Benito Perez Galdós",
 "type" : "proyecto"
}
</code>
</th>
</tr>
</table> 

