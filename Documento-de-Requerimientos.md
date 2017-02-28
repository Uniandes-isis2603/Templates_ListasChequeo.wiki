# Documento de Especificación de Requerimientos
|Elemento| Descripción|
|------|----|
|Versión	1.0 |Inicial Básica|
|Fecha	|Marzo 15 de 2008|
|Autor	|Grupo Los 5 Magníficos|
## Contexto
La librería de la Universidad El Pensador quiere ofrecer a sus usuarios una tienda virtual para sus productos, libros, ropa, cuadernos, esferos, etc.. Quiere contar con un catálogo de la librería en línea donde se pueda hacer búsquedas bajo distintos criterios y adquirir los productos por internet.

## Alcance
Este sistema se ocupará solo de la venta de los libros.

[Glosario de Términos](Glosario)

[Requerimientos Funcionales](Listado de Requerimientos)

## Reglas de negocio
No existen dos libros con el mismo ISBN
No se puede eliminar un autor si tiene algún libro registrado
Requerimientos No Funcionales
Algunos requerimientos no funcionales, relacionados con atributos de calidad son:

El software debe soportar varios usuarios trabajando simultáneamente
La interface usuario debe ser muy intuitiva y agradable.
## Otras Restricciones
Entre los otros requerimientos, están

El software deberá funcionar en servidores de aplicaciones Glassfish 4.x y servidores de bases de datos MySQL
la integración continua debe hacerse con Jenkins
La administración de versiones debe hacerse en Github
:
