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
Teniendo en cuenta los pasos anteriores podríamos concatenar las peticiones haciendo uso de las variables globales 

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

* Instalación Nodejs
* Instalación Newman
* Preparación de colecciones para la ejecución con Newman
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
Para ejecutar las pruebas desde un proyecto maven, incluya en la dependencia y el repositorio de la librería.

**incluya el repositorio en el parent pom.xml** 
```html
<repositories>
        <repository>
            <id>csw-releases</id>
            <name>csw release</name>
            <url>http://157.253.238.75:8081/content/repositories/releases/</url>
        </repository>
    </repositories>
```
Ahora incluya la dependencia en el proyecto.api

```html
<dependency>
            <groupId>co.edu.uniandes.csw</groupId>
            <artifactId>postman-simple</artifactId>
            <version>1.0</version>
</dependency>
```
la librería `postman-simple` no incluye autenticación con auth0. Si su proyecto utiliza autenticación con `auth0-utils`, utilice la librería `postman` descrita a continuación.

```html
<dependency>
            <groupId>co.edu.uniandes.csw</groupId>
            <artifactId>postman</artifactId>
            <version>1.0</version>
</dependency>
```

## Postman y arquillian

Para ejecutar el test es necesario desplegar el war del proyecto para que reciba las peticiones de las colecciones postman, para esto cree test con arquillian que permite el depliegue del war de la aplicación en un contenedor.

```java
@RunWith(Arquillian.class)
public class BookStoreIT {

    @Deployment
    public static WebArchive createDeployment() {
        return ShrinkWrap.create(WebArchive.class, "backstepbystep-web.war")
                // Se agrega las dependencias
                .addAsLibraries(Maven.resolver().loadPomFromFile("pom.xml")
                        .importRuntimeDependencies().resolve()
                        .withTransitivity().asFile())
                // Se agregan los compilados de los paquetes de servicios
                .addPackage(BookResource.class.getPackage())
                // El archivo que contiene la configuracion a la base de datos.
                .addAsResource("META-INF/persistence.xml", "META-INF/persistence.xml")
                // El archivo beans.xml es necesario para injeccion de dependencias.
                .addAsWebInfResource(new File("src/main/webapp/WEB-INF/beans.xml"))
                // El archivo web.xml es necesario para el despliegue de los servlets
                .setWebXML(new File("src/main/webapp/WEB-INF/web.xml"));

    }
    /**
     * Test para la colección de postman
     */
    @Test
    public void postman() throws   IllegalArgumentException {
        PostmanTestBuilder tp = new PostmanTestBuilder();
        try {
           tp.setTestWithoutLogin("backstepbystep-paso5.postman_collection");
        } catch (IOException ex) {
            Logger.getLogger(BookStoreIT.class.getName()).log(Level.SEVERE, null, ex);
        }
        String desiredResult="0";
       if( tp.getAssertions_failed() != null)
          Assert.assertEquals(desiredResult,tp.getAssertions_failed());
       if( tp.getIterations_failed() != null)
           Assert.assertEquals(desiredResult,tp.getIterations_failed());
       if ( tp.getPrerequest_scripts_failed() != null)
           Assert.assertEquals(desiredResult,tp.getPrerequest_scripts_failed());
       if( tp.getRequests_failed() != null)
            Assert.assertEquals(desiredResult,tp.getRequests_failed());
       if( tp.getTest_scripts_failed() != null)
            Assert.assertEquals(desiredResult,tp.getTest_scripts_failed());
    }

}
```

La instrucción `tp.setTestWithoutLogin("backstepbystep-paso5.postman_collection");` sirve para especificar el nombre de la colección que se va a correr con `Newman`, la colección debe estar en la ruta `proyecto>proyecto.api>collections`.

También puede especificar el environment .

`tp.setTestWithoutLogin("backstepbystep-paso5.postman_collection","postma_env");`

**Los asserts que encuentra en el test se ejecutan contra la tabla de resultados de newman**


## Postman y auth0

Para los proyectos que usan autenticación con la librería `auth0-utils`, debe utilizar la librería `postman`

```html
<dependency>
            <groupId>co.edu.uniandes.csw</groupId>
            <artifactId>postman</artifactId>
            <version>1.0</version>
</dependency>
```
Para ejecutar el test es necesario desplegar el war del proyecto para que reciba las peticiones de las colecciones postman, para esto cree test con arquillian que permite el depliegue del war de la aplicación en un contenedor.

```java
@RunWith(Arquillian.class)
public class BookStoreIT {

    @Deployment
    public static WebArchive createDeployment() {
        return ShrinkWrap.create(WebArchive.class, "backstepbystep-web.war")
                // Se agrega las dependencias
                .addAsLibraries(Maven.resolver().loadPomFromFile("pom.xml")
                        .importRuntimeDependencies().resolve()
                        .withTransitivity().asFile())
                // Se agregan los compilados de los paquetes de servicios
                .addPackage(BookResource.class.getPackage())
                // El archivo que contiene la configuracion a la base de datos.
                .addAsResource("META-INF/persistence.xml", "META-INF/persistence.xml")
                // El archivo beans.xml es necesario para injeccion de dependencias.
                .addAsWebInfResource(new File("src/main/webapp/WEB-INF/beans.xml"))
                // El archivo web.xml es necesario para el despliegue de los servlets
                .setWebXML(new File("src/main/webapp/WEB-INF/web.xml"));

    }
    /**
     * Test para la colección de postman
     */
    @Test
    public void postman() throws   IllegalArgumentException {
        PostmanTestBuilder tp = new PostmanTestBuilder();
        try {
           tp.setTestWithLogin("backstepbystep-paso5.postman_collection","postman_env");
        } catch (IOException ex) {
            Logger.getLogger(BookStoreIT.class.getName()).log(Level.SEVERE, null, ex);
        }
        String desiredResult="0";
       if( tp.getAssertions_failed() != null)
          Assert.assertEquals(desiredResult,tp.getAssertions_failed());
       if( tp.getIterations_failed() != null)
           Assert.assertEquals(desiredResult,tp.getIterations_failed());
       if ( tp.getPrerequest_scripts_failed() != null)
           Assert.assertEquals(desiredResult,tp.getPrerequest_scripts_failed());
       if( tp.getRequests_failed() != null)
            Assert.assertEquals(desiredResult,tp.getRequests_failed());
       if( tp.getTest_scripts_failed() != null)
            Assert.assertEquals(desiredResult,tp.getTest_scripts_failed());
    }

}
```
La instrucción `tp.setTestWithLogin("backstepbystep-paso5.postman_collection","postma_env");` sirve para especificar el nombre de la colección y el environment que se va a correr con `Newman`, la colección y el environment deben estar en la ruta `proyecto>proyecto.api>collections`.

El **environment** debe tener las variables que se utilizan en la colección como `host,username,password`

```json
{
	"values": [{
		"type": "text",
		"value": "test@test.com",
		"enabled": true,
		"key": "username"
	}, {
		"type": "text",
		"value": "12345678",
		"enabled": true,
		"key": "password"
	}, {
		"type": "text",
		"value": "http://localhost:8181/bakery-api/api",
		"enabled": true,
		"key": "host"
	}],
	"name": "auth0_dev",
	"_postman_exported_using": "Postman/5.0.1",
	"_postman_exported_at": "2017-06-24T23:06:21.203Z",
	"id": "d98635ae-7293-0193-bb1a-9066dba4a402",
	"_postman_variable_scope": "environment",
	"timestamp": 1497218141355
}
```


En la colección postman tenemos 3 variables que se declaran en el environment que son {{host}}, {{username}} y {{password}}
Las variables username y password se utilizan en la primera petición que es Login y sirven para obtener el id_token que será utilizado en el resto de las peticiones.
como puede ver en la siguiente colección

```json

{
	"variables": [],
	"item": [{
		"request": {
			"method": "POST",
			"header": [{
				"description": "",
				"value": "application/json",
				"key": "Content-Type"
			}],
			"description": "",
			"body": {
				"mode": "raw",
				"raw": "{\"userName\": \"{{username}}\", \"password\": \"{{password}}\"}"
			},
			"url": "{{host}}/users/login"
		},
		"response": [],
		"name": "login",
		"event": [{
			"listen": "test",
			"script": {
				"type": "text/javascript",
				"exec": ["console.log(responseBody);", "var data = JSON.parse(responseBody);", "postman.setGlobalVariable(\"id_token\",postman.getResponseHeader(\"id_token\"));", ""]
			}
		}]
	}, {
		"request": {
			"method": "POST",
			"header": [{
				"description": "",
				"value": "application/json",
				"key": "Content-Type"
			}, {
				"description": "",
				"value": "id_token={{id_token}}",
				"key": "Cookie"
			}, {
				"description": "",
				"value": "username={{username}}",
				"key": "Cookie"
			}],
			"description": "",
			"body": {
				"mode": "raw",
				"raw": "{\"name\":\"v3yH1UIBLr\",\"id\":\"581985502082200\"}"
			},
			"url": "{{host}}/categorys"
		},
		"response": [],
		"name": "categorys create",
		"event": [{
			"listen": "test",
			"script": {
				"type": "text/javascript",
				"exec": ["console.log(responseBody);", "var data = JSON.parse(responseBody);", "postman.setGlobalVariable(\"new_id\",data.id);", "postman.setGlobalVariable(\"new_type\",data.type);", "", ""]
			}
		}]
	}, {
		"request": {
			"method": "GET",
			"header": [{
				"description": "",
				"value": "id_token={{id_token}}",
				"key": "Cookie"
			}, {
				"description": "",
				"value": "username={{username}}",
				"key": "Cookie"
			}],
			"description": "list all categorys",
			"body": {},
			"url": "{{host}}/categorys"
		},
		"response": [],
		"name": "categorys list",
		"event": [{
			"listen": "test",
			"script": {
				"type": "text/javascript",
				"exec": ["var data= JSON.parse(responseBody);", "tests[\"Status code is 200\"] = responseCode.code === 200;", "tests[\"categorys count\"] = data.length >= 0;", ""]
			}
		}]
	}, {
		"request": {
			"method": "GET",
			"header": [{
				"description": "",
				"value": "id_token={{id_token}}",
				"key": "Cookie"
			}, {
				"description": "",
				"value": "username={{username}}",
				"key": "Cookie"
			}],
			"description": "find categorys",
			"body": {},
			"url": "{{host}}/categorys/{{new_id}}"
		},
		"response": [],
		"name": "categorys find",
		"event": [{
			"listen": "test",
			"script": {
				"type": "text/javascript",
				"exec": ["console.log(responseBody);", "var data = JSON.parse(responseBody);", "tests[\"Status code is 200\"] = responseCode.code === 200;", ""]
			}
		}]
	}, {
		"request": {
			"method": "PUT",
			"header": [{
				"description": "",
				"value": "application/json",
				"key": "Content-Type"
			}, {
				"description": "",
				"value": "id_token={{id_token}}",
				"key": "Cookie"
			}, {
				"description": "",
				"value": "username={{username}}",
				"key": "Cookie"
			}],
			"description": "",
			"body": {
				"mode": "raw",
				"raw": "{\"name\":\"4QyVaPPmsv\",\"id\":\"581985528852000\"}"
			},
			"url": "{{host}}/categorys/{{new_id}}"
		},
		"response": [],
		"name": "categorys edit",
		"event": [{
			"listen": "test",
			"script": {
				"type": "text/javascript",
				"exec": ["console.log(responseBody);", "var data = JSON.parse(responseBody);", "tests[\"Status code is 200\"] = responseCode.code === 200;", ""]
			}
		}]
	}, {
		"request": {
			"method": "DELETE",
			"header": [{
				"description": "",
				"value": "id_token={{id_token}}",
				"key": "Cookie"
			}, {
				"description": "",
				"value": "username={{username}}",
				"key": "Cookie"
			}],
			"description": "",
			"body": {},
			"url": "{{host}}/categorys/{{new_id}}"
		},
		"response": [],
		"name": "categorys delete"
	}],
	"info": {
		"schema": "https://schema.getpostman.com/json/collection/v2.0.0/collection.json",
		"name": "crud_Bakery",
		"description": "",
		"_postman_id": "37ed5853-1bdf-50a9-61a5-aeaf3c5a5a82"
	}
}
```


