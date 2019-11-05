Usaremos una base de datos documental, el producto elegido es MongoDB, ejecutado en su versión en la nube para facilitar el acceso a los datos de manera remota.

# Estructura

Se guardarán dos tipos de documentos en dos colecciones distintas: Productos y Posteos

## Productos

Los documentos guardados en la colección de productos tienen el siguiente formato:

`{"_id":"5dafe84d1c9d440000d92d01",
  "id":"1-1",
  "nombre":"Botella de plástico",
  "urlImg":"https://imgur.com/s92omPP",
  "descripcion":"",
  "tags":["botella","plástico","pet"],
  "materiales":[{"id":"0-1",
                 "nombre":"Plástico",
                 "logo":"url_logo",
                 "esReciclable":true,
                 "texto":"",
                 "comoReciclar":"Limpiar y secar"}
                ],
"posteos":["2-1","2-2","2-3","2-4"]}`

Se guarda una colección de materiales como documentos incrustados así como también una colección que guarda referencias a posteos.

## Posteos

Los documentos guardados en la colección de posteos tienen el siguiente formato:

`{"_id":"5daf69bb1c9d4400008ca6dc","id":"2-1","titulo":"Crear cajas con botellas de plástico","tipo":"video","video":"https://www.youtube.com/watch?v=iGOD85w2F7k","img":"","texto":"","tags":["botella","pet","caja","plastico"],"fecha":{"$date":{"$numberLong":"1574392665000"}},"cantGuardados":{"$numberInt":"0"},"productos":["1-1"],"seleccionEditor":true}`

El campo "tipo" define el tipo de posteo, que puede ser video, imagen o texto.