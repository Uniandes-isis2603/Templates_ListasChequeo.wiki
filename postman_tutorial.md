# Postman
* [Pruebas en plataforma postman ](#pruebas_postman)
* [Environment](#environment)
* [Variables](#variables)
* [Tests](#test)
* [Collecciones](#colecciones)
* [Colecciones en modo local](#colecciones_en_modo_local)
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

![test](https://github.com/Uniandes-isis2603/Templates_ListasChequeo/blob/master/imagenes/Captura%20de%20pantalla%202017-10-03%20a%20la(s)%203.38.32%20p.m..png)

Como puede ver, se actualiza el valor de las variables globales con el valor obtenido del `response`

## Test
Los test sirven para condicionar el resultado de la petición según los datos obtenidos en la respuesta
```javascript
console.log(responseBody);
var data = JSON.parse(responseBody);
postman.setGlobalVariable("new_id",data.id);
postman.setGlobalVariable("new_type",data.type);
tests["bakers name"]=data.name==="john";
```
En la petición se verifica que el nombre en la respuesta sea `John`

## Colecciones
Teniendo en cuenta los pasos podríamos concatenar las peticiones haciendo uso de las variables globales 

```html
POST http://localhost:8080/backstepbystep-web/api/authors
```

y en tests, inicialice la variable `new_id` para que contenga el valor de author que acaba de crear

```javascript
var data = JSON.parse(responseBody);
postman.setGlobalVariable("new_id",data.id);
```
a continuación , puede concatenar una petición `GET` haciendo uso de la variable global `new_id` y así obtener el registro que creo en la petición anterior.

```html
GET http://localhost:8080/backstepbystep-web/api/authors/{{new_id}}
```

Repita la mismos pasos para las demas peticiones (PUT,DELETE,GET) hasta completar una colección que ahora puede nombrar como crud_authors.

## Colecciones en modo local

* [Instalación Nodejs](#instalacion_nodejs) 
* [Instalación Newman](#instalacion_newman)
* [Preparación de colecciones para la ejecución con Newman](###preparacion_de_colecciones_para_la_ejecucion_con_newman)
* Ejecución de Newman en linea de comandos
* Ejecución de Newman como módulo de Nodejs

### Instalación Nodejs
Para ejecutar **newman** como módulo de Nodejs debe verificar que tenga **nodejs** instalado, puede hacerlo verificando la versión en la linea de comandos. 
```shell
c:\> node -v
v6.9.5
```
las distribuciones de **nodejs** vienen con **npm** que es el gestor de paquetes que necesitamos para la instalación de **newman**
si no tiene **nodejs** instalado, puede conseguir la distribución para su sistema operativo [aqui](https://nodejs.org/es/download/)

### Instalación de Newman
Una vez haya verificado que tiene **nodejs** instalado, continuamos con la instalación de **newman**, para esto vaya a la linea de comandos. 
```shell
c:/>npm install newman --global 
``` 
Verifique la instalación y revise los comandos disponibles.
```shell
c:/>newman run -h
```
configure varible path para modulos de node
![path](https://github.com/Uniandes-isis2603/Templates_ListasChequeo/blob/master/imagenes/path.png)

### Preparación de colecciones para la ejecución con Newman
Descargue las colecciones previamente creadas en **postman**.

![exportar](https://github.com/Uniandes-isis2603/Templates_ListasChequeo/blob/master/imagenes/postman_export.png)

La manera en que **postman** y **newman** utilizan los headers de las peticiones HTTP **GET**, varia y debemos hacer unos ajustes para que se ejecuten normalmente.
Para editarlo abra el archivo de colecciones previamente descargado y edite los headers de las peticiones **GET**

```javascript
	"request": {
		      "url": "{{host}}/bakers/{{new_id}}",
                      "method": "GET", 
		      "header": [], // los headers se envían vacíos 
		      "body": {}, 
		      "description": "baker instance"
			},
		      "response": []
		}
```
## Ejecución de Newman en linea de comandos

Ahora que ha editado la colección puede validarla en la línea de comandos.

```shell
c:/>newman run sample-collection.json
```

Si la colección depende de un `environment` creado en postman debe incluirlo en el comando

```shell
c:/>newman run sample-collection.json -e sample_environment.json
```
**newman** ejecutará las colecciones y obtendrá los resultados en la linea de comandos. 
**la aplicación debe estar corriendo**

![newman terminal](https://github.com/Uniandes-isis2603/Templates_ListasChequeo/blob/master/imagenes/lineacomandos.png)

## Ejecución de Newman como módulo de Nodejs

**newman** puede se fácilmente usado como un módulo de **nodejs**. Todas las funcionalidades que se encuentran en CLI estan disponibles para programarse desde un archivo nodejs. **Incluya la ruta completa a los archivos(json) de colecciones y environment**
```javascript

var newman = require('newman'); // require newman in your project 
 
newman.run({

    collection: require('sample-collection.json'), //incluya la ruta completa a los archivos de colecciones
    environment: require('sample-environment.json'),//incluya la ruta completa a los archivos de colecciones
}, function (err) {
    if (err) { throw err; }
    console.log('collection run complete!');
});
```

## Libreria postman
## Postman y arquillian
## Postman y auth0


