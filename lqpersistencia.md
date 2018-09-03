# Lista de Chequeo de la Implementación de la Persistencia

|  Elemento por revisar|   Descripción   |  Comentario |
:--------------------|:------------|:--------|
| **Cada Clase de Entity debe:**| | |
| - Estar anotada con `@Entity` | Para indicar que es un EJB de persistencia | | 
| - Ser Serializable | | |
|- Heredar de `BaseEntity`| Para tener una llave primaria anotada con  `@Id`||
|| No se debe re definir el atributo `id` ni se debe crear otro atributo anotado con  `@Id`.|
|Cada atributo de la clase `Entity `debe ser de un tipo objeto| No debería haber atributos de tipo `int `o `double `sino `Integer `y `Double `||
| - En caso de tener algún constructor, agregar un constructor vacío| ||
| - Cada atributo cuyo tipo es o un `Entity `de otra clase o una colección de `Entities `de otra clase debe tener la anotación `@PostmanExclude`| ||
| - Cada atributo cuyo tipo es o un `Entity `de otra clase o una colección de `Entities `de otra clase debe estar correctamente anotada con @`OneToMany`,@`ManyToOne`, @`ManyToMany `o @`OneToOne `dependiendo del caso. |Verificar con respecto al diseño del modelo de entidades. |
|- Cada atributo cuya anotación tenga la propiedad `mappedBy` debe revisarse que efectivamente el atributo "mapeado" exista y esté bien definido|
||||
| **Cada Clase de `Persistence `debe:**| | |
| - Estar anotada con `@Stateless` | Para indicar que es un EJB de sesión sin estado | | 
| - Declarar un EntityManager| Este  EntityManager debe estar anotado con `@PersistenceContext (unitName = _nombrePU _)` | | |  Donde _nombrePU _ es el nombre declarado en el archivo `persistence.xml` |

