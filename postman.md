# Ejecución de colecciones Postman desde Maven

## Contenido

* instalación Nodejs 
* instalación Newman
* Preparación de colecciones para la ejecución con Newman
* Ejecución de Newman en linea de comandos
* Ejecución de Newman como módulo de Nodejs
* Maven lifecycle
* Maven plugin
* Glassfish 

### Instalación Nodejs
Para ejecutar `newman` como módulo de Nodejs debe verificar que tenga `nodejs` instalado, puede hacerlo verificando la versión en la linea de comandos. 
```shell
c:\> node -v
v6.9.5
```
las distribuciones de `nodejs` vienen con `npm` que es el gestor de paquetes que necesitamos para la instalación de `newman`
si no tiene `nodejs` instalado, puede conseguir la distribución para su sistema operativo [aqui](https://nodejs.org/es/download/)

### Instalación de Newman
Una vez haya verificado que tiene `nodejs` instalado, continuamos con la instalación de `newman`, para esto vaya a la linea de comandos. 
```shell
c:/>npm install newman --global 
``` 
Verifique la instalación y revise los comandos disponibles.
```shell
c:/>newman run -h
```
### Preparación de colecciones para la ejecución con Newman
Descargue la(s) collecciones previamente creadas en `postman`.



La manera en que `postman` y `newman` utilizan los headers de las peticiones HTTP Get varia y debemos hacer unos ajustes para que se ejecuten normalmente.



