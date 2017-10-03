# Postman
* [Pruebas en plataforma postman ](#pruebas_postman)
* [Environment](#environment)
* [Variables](#variables)
* [Tests](#test)
* [Collecciones](#colecciones)
* [Colleciones en modo local](#colleciones_en_modo_local)
* [Libreria postman](#libreria_postman)
* [Postman y arquillian](#postman_y_arquillian)
* [Postman y auth0](#postman_y_auth0)

## Pruebas Postman
Como primer paso vamos a crear pruebas en la plataforma de postman y ejecutar las peticiones verificando que los resultados sean correctos. Despliegue el proyecto para que los servicios esten disponibles para los request desde postman.

![proyecto](https://github.com/Uniandes-isis2603/Templates_ListasChequeo/blob/master/imagenes/Captura%20de%20pantalla%202017-10-03%20a%20la(s)%202.56.38%20p.m..png)

A continuación dirijase a postman y ejecute una petición

![postman](https://github.com/Uniandes-isis2603/Templates_ListasChequeo/blob/master/imagenes/Captura%20de%20pantalla%202017-10-03%20a%20la(s)%203.04.09%20p.m..png)

Como puede ver el servicio respondió correctamente con status `200 ok`

## Environment
Cuando utilizamos información que será utilizada en gran cantidad de peticiones podemos almacenar esta informacion en las variables de un `environment` . Para crear un `environment` dirijase a **manage environments** haciendo clic en el icono de configuración de la parte superior derecha de la pantalla.

![manage environment](https://github.com/Uniandes-isis2603/Templates_ListasChequeo/blob/master/imagenes/Captura%20de%20pantalla%202017-10-03%20a%20la(s)%203.15.19%20p.m..png)

A continuación seleccione add

![environment](https://github.com/Uniandes-isis2603/Templates_ListasChequeo/blob/master/imagenes/Captura%20de%20pantalla%202017-10-03%20a%20la(s)%203.18.50%20p.m..png)

Puede crear una variable llamada **host** que se repetirá en las peticiones de sus colecciones

![host](https://github.com/Uniandes-isis2603/Templates_ListasChequeo/commit/990c483f96d71fb793fa387fdc50213ce1be0a33)

Ahora en su petición,  reemplace `http://localhost:8080/backstepbystep-web/api` con **{{host}}** , para que la petición quede de esta forma `{{host}}/authors`

## Variables
Postman permite que utilicemos variables para concatenar resultados. Para crear variables desde `manage environments` seleccione **globals** 

![globals](https://github.com/Uniandes-isis2603/Templates_ListasChequeo/blob/master/imagenes/Captura%20de%20pantalla%202017-10-03%20a%20la(s)%203.18.50%20p.m..png)

Una variable global sirve por ejemplo para reutilizar el id de un registro que acaba de crear con una petición post, en una petición get, update, o delete.

Para inicializar la variable debe obtener el valor del **id** del `response` de la petición. Para esto dirijase a la pestaña tests de la petición







## Test
## Colecciones
## Colecciones en modo local
## Libreria postman
## Postman y arquillian
## Postman y auth0


