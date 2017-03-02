# Implementación Servicios Rest


|Elemento por revisar|Descripción|Comentario |
|--------------------|-----------|-----------|
| **Definición DTO**|Cada clase DTO debe: | |
| - Implementar serializable| | |
| - Estar anotada con @XmlRotElement|  |
| - Tener un constructor por defecto | |
| - Tener un constructor que recibe un entity y que copia sus valores al dto. | Se debe Preguntar si el objetoq ue recibe no es null | |
| - Tener setter/getter para cada atributo| | |
| - Tener un método toEntity| Crea un nuevo entity (new), le copia los atributos de this y lo retorna| |
