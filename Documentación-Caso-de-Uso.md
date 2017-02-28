# Ejemplo

| Elemento | Descripción 
|----|-----|
|ID|CU2|
|Nombre	|Crear libro|
|Actor	|Empleado|
|Resumen|Ingresando la información de un nuevo libro, un empleado de la tienda puede crear un libro en el sistema|
|Entrada|Datos del libro: nombre, editorial, fecha de publicación, e isbn.|
|Salida|id del libro|
|Escenario|1. Creación Exitosa|
|Curso Básico de Eventos| |
| |1. El usuario ingresa los datos de libro: nombre, id de la editorial, fecha de publicación e isbn|
| |2. El sistema revisa que exista una editorial con el id especificado
| |3. El sistema revisa que la fecha de publicación sea menor a la fecha actual
| |4. El sistema revisa que no exista otro libro con el mismo isbn
| |5. El sistema crea un libro con los datos suministrados
|Escenario	2. |Creación con errores|
|Flujos de Eventos de Excepción|
| |Paso 2: Si no existe editorial con el id suministrado, el sistema muestra un mensaje de error y vuelve al paso 1|
| |Paso 3: Si la fecha de publicación es mayor o igual a la fecha actual, el sistema muestra un mensaje de error y vuelve al paso 1|
| |Paso 4: |Si ya existe otro libro con el mismo ISBN, el sistema muestra un mensaje de error y vuelve al paso 1|

```
| Elemento | Descripción 
|----|-----|
|ID|CU2|
|Nombre	|Crear libro|
|Actor	|Empleado|
|Resumen|Ingresando la información de un nuevo libro, un empleado de la tienda puede crear un libro en el sistema|
|Entrada|Datos del libro: nombre, editorial, fecha de publicación, e isbn.|
|Salida|id del libro|
|Escenario|1. Creación Exitosa|
|Curso Básico de Eventos| |
| |1. El usuario ingresa los datos de libro: nombre, id de la editorial, fecha de publicación e isbn|
| |2. El sistema revisa que exista una editorial con el id especificado
| |3. El sistema revisa que la fecha de publicación sea menor a la fecha actual
| |4. El sistema revisa que no exista otro libro con el mismo isbn
| |5. El sistema crea un libro con los datos suministrados
|Escenario	2. |Creación con errores|
|Flujos de Eventos de Excepción|
| |Paso 2: Si no existe editorial con el id suministrado, el sistema muestra un mensaje de error y vuelve al paso 1|
| |Paso 3: Si la fecha de publicación es mayor o igual a la fecha actual, el sistema muestra un mensaje de error y vuelve al paso 1|
| |Paso 4: |Si ya existe otro libro con el mismo ISBN, el sistema muestra un mensaje de error y vuelve al paso 1|
```