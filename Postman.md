# Ejecución de colecciones Postman desde Maven

## Contenido

* instalación Nodejs 
* instalación Newman
* Preparación de colecciones para la ejecución con Newman
* Ejecución de Newman en linea de comandos
* Ejecución de Newman como módulo de Nodejs
* Maven lifecycle configuración del archivo pom.xml
* Maven  exec plugin
* Netbeans 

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
## Maven lifecycle
**maven** permite que se ejecuten tareas dentro del ciclo de vida definido en `pom.xml`. Para la ejecución de nuestra prueba con **newman** debemos hacer referencia a la fase `package` en el plugin de ejecución para que nuestras tareas se ejecuten cuando exista el *.war. 
```html
<plugin>
  <artifactId>exec-maven-plugin</artifactId>
  <groupId>org.codehaus.mojo</groupId>
  <version>1.6.0</version>
  <executions>
     <execution>
          <goals>           
              <goal>exec</goal>          
          </goals>
          <id>exec-glassfish</id>
          <phase>package</phase>  
          <configuration>
              <executable>/Users/Asistente/GlassFish_Server/glassfish/bin/asadmin.bat</executable>
            <arguments>
                <argument>start-domain</argument>            
            </arguments>
          </configuration>
              </execution> 
                    <execution>
                        <id>exec-node-newman</id>
                        <phase>package</phase>
                        <configuration>
                            <executable>
                                node
                            </executable>
                            <arguments>
                                <argument>
                                    /Users/Asistente/AppData/Roaming/npm/collection_runner.js
                                </argument>  
                            </arguments>
                        </configuration>
                        <goals>
                            <goal>exec</goal>
                        </goals>
                    </execution>
                    <execution>
                        <goals>
                            <goal>exec</goal>
                        </goals>
                        <id>stop-glassfish</id>
                        <phase>package</phase>
                        <configuration>
                            <executable>/Users/Asistente/GlassFish_Server/glassfish/bin/asadmin.bat</executable>
                            <arguments>
                                <argument>stop-domain</argument>
                            </arguments>
                        </configuration>
                    </execution> 
                </executions>
           </plugin>       
```

## Maven exec plugin

Para a ejecución  de las pruebas necesitamos definir las siguientes tareas en el plugin de ejecución.


### Desplegar la aplicación
```html
<execution>
          <goals>           
              <goal>exec</goal>          
          </goals>
          <id>exec-glassfish</id>
          <phase>package</phase>  
          <configuration>
              <executable>/Users/Asistente/GlassFish_Server/glassfish/bin/asadmin.bat</executable>
            <arguments>
                <argument>start-domain</argument>            
            </arguments>
          </configuration>
  </execution> 
```
Se debe buscar el archivo ejecutable que en este caso para glassfish sería `/Users/Asistente/GlassFish_Server/glassfish/bin/asadmin.bat` y como argumento `start-domain` para desplegar el war obtenido en la fase `package` 

### Correr el archivo nodejs
 
```html
  <execution>
       <id>exec-node-newman</id>
             <phase>package</phase>
                <configuration>
                   <executable>
                         node
                    </executable>
                       <arguments>
                           <argument>
                               /Users/Asistente/AppData/Roaming/npm/collection_runner.js
                           </argument>  
                            </arguments>
                        </configuration>
                        <goals>
                            <goal>exec</goal>
                        </goals>
                    </execution>
                  <execution>
```

En esta ejecución debemos definir `<executable>node</executable>` y pasar la ruta del archivo **node** como argumento.

### Apagar el servidor 
```html
 <execution>
         <goals>
           <goal>exec</goal>
             </goals>
           <id>stop-glassfish</id>
            <phase>package</phase>
              <configuration>
             <executable>/Users/Asistente/GlassFish_Server/glassfish/bin/asadmin.bat</executable>
              <arguments>
              <argument>stop-domain</argument>
             </arguments>
             </configuration>
       </execution> 
```
para que el servidor no interfiera en otras tareas programadas por último paramos el servidor con el paramentro `stop-domain`

### Output en Netbeans

Si tiene conflictos en la codificación de la salida por consola de netbeans, puede crear un archivo `bat` o `sh` según el sistema operativo que este utilizando e incluir los comandos para generar texto sin codificación.

```shell
/Users/Asistente/AppData/Roaming/npm/newman run /Users/Asistente/Documents/crud_bakers.postman_collection.json -e /Users/Asistente/Documents/bakery_dev.postman_environment.json --disable-unicode
```
con `--disable-unicode` se pueden evitar los conflictos de codificación

### Cambio en el pom para ejecución de shell

```html
<execution>
       <id>exec-shell-newman</id>
             <phase>package</phase>
                <configuration>
                   <executable>
                        /Users/Asistente/Documents/jenkins/workspace/Bakery-head/Bakery/bakery-api/run.bat
                    </executable>
                        </configuration>
                        <goals>
                            <goal>exec</goal>
                        </goals>
                    </execution>
                  <execution>
```

`output`  

![netbeansOut](https://github.com/Uniandes-isis2603/Templates_ListasChequeo/blob/master/imagenes/netbeansOutput.png)
![netbensout](https://github.com/Uniandes-isis2603/Templates_ListasChequeo/blob/master/imagenes/netbeansOutput2.png)





