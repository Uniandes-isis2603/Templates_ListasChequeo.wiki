# Lista de Chequeo de la Implementación Servicios Rest


|  Elemento por revisar|   Descripción   |  Comentario |
|:--------------------|:------------|:--------|
| **DTO: Cada clase DTO debe:**| | |
| - Implementar serializable| | |
| - Tener un constructor sin parámetros | |
| - Los tipos de los atributos deben ser serializables| Por ejemplo Long y no long. Integer y no int  | |
| - Tener setter/getter para cada atributo| | |
| - Si ya se está conectando con la lógica, se debe tener un constructor que recibe un entity y que copia sus valores al dto. | Se debe Preguntar si el objeto que recibe no es null | |
| - Tener un método ``toEntity``| Crea un nuevo entity (``new``), le copia los atributos de ``this`` y lo retorna| |
| **DetailDTO: Cada clase DetailDTO debe:**| | |
| - Tener un constructor sin parámetros e invocar super() | |
| - Los tipos de los atributos deben ser o de un tipo XyzDTO o de una Colección. En este caso de ser de tipo List<XyzDTO>| 
| - Tener setter/getter para cada atributo. En el caso de los atributos colección los tipos de retorno y de los parámetros deben ser List<XyzDTO>. | | |
| - Si ya se está conectando con la lógica, se debe tener un constructor que recibe un entity y que copia sus valores al dto. Se invoca al super() | Se debe Preguntar si el objeto que recibe no es null | |
| - Tener un método ``toEntity``| Crea un nuevo entity (``new``), le copia los atributos de ``this`` y lo retorna. Se invoca super()| |
| **Resource: Cada clase Resource debe:**| | |
| - Tener al comienzo la anotación del @Path al que corresponde el recurso| A menos que sea un subrecurso o | | 
| | que la anotación esté en cada método lo que noes una buena práctica| |
| - Tener definidas las anotaciones @Consumes @Produces| Para especificar en qué formato viajan los datos. | |
| |En nuestros ejemplos es: ``MediaType.APPLICATION_JSON``| |
| - Tener la inyección de dependencias a la lógica |Ejemplo:  `` @Inject private EstudianteLogic estudianteLogic;``  | |
| - Cada método recibe DTOS y llama a la lógica con entities| | |
| - La lógica retorna entities y el método del recurso lo convierte a DTO| | |
| - Exceptions: | - En la signatura del método definir la excepción que venga de la lógica | |
|               | - Si es un error de que el recurso no existe (por ejemplo `Get /estudiantes/123` y el estudiante 123 no existe) disparar ``WebApplicationException``| 