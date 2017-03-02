# Lista de Chequeo de la Implementación Lógica

|  Elemento por revisar|   Descripción   |  Comentario |
:--------------------|:------------|:--------|
| **Cada Clase de lógica debe:**| | |
| - Estar anotada con `@Stateless` | Para indicar que es un EJB de sesión sin estado | | 
| - Inyectar la persistencia| Ejemplo: `@Inject private EstudiantePersistence persistence;` | |
| - Validar reglas de negocio| - En el método que se necesite: | |
|                            | - Se define que se va a disparar la excepción. Por ejemplo `throws BusinessLogicException`||
|                            | - Se hace la validación y se crea la exception con el mensaje apropiado| | 