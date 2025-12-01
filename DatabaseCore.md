# Database Mananger
Se usa como la capa principal de orquestación que coordina todas las operaciones de base de datos. Sus funciones clave incluyen:
* Gestión de Índices: El gestor inicializa y mantiene diferentes tipos de estructuras de indexación (árboles B+, ISAM, archivos secuenciales, R-trees y hashing extensible) según la configuración. Maneja la carga de índices existentes desde archivos y puede reconstruir índices a partir de datos almacenados cuando es necesario.
* Operacionesnes de Registros: El componente proporciona funcionalidad CRUD (Crear, Leer, Actualizar, Eliminar) completa:
> * Agregar nuevos registros tanto al archivo de datos como a la estructura de índice
> * Recuperar registros por clave mediante búsquedas en el índice
> * Actualizar registros existentes con nuevos valores
> * Eliminar registros tanto del almacenamiento como del índice
* Capacidades de Consulta: El gestor soporta búsquedas por rango para recuperar múltiples registros dentro de un intervalo de claves, y proporciona funcionalidad para recuperar todos los registros válidos de la base de datos.
* Gestión de Persistencia: El componente maneja el guardado de todas las estructuras de datos e índices en almacenamiento secundario y proporciona información de diagnóstico sobre el estado del índice.
* Capacidades de Consulta: El gestor soporta búsquedas por rango para recuperar múltiples registros dentro de un intervalo de claves, y proporciona funcionalidad para recuperar todos los registros válidos de la base de datos.
* Gestión de Persistencia: El componente maneja el guardado de todas las estructuras de datos e índices en almacenamiento secundario y proporciona información de diagnóstico sobre el estado del índice.

# FileManager
Se encarga de la gestión de archivos, este maneja operaciones de almacenamiento binario de bajo nivel e implementa gestión eficiente de espacio:
* Inicialización de Archivos: Gestiona múltiples archivos incluyendo un archivo de datos principal y un archivo de cabecera que almacena metadatos sobre espacio libre. Calcula tamaños de archivo e inicializa el sistema de seguimiento de espacio libre.
* Gestión de Espacio Libre: Implementa una estructura de datos de lista libre utilizando un enfoque de lista enlazada donde las posiciones de registros eliminados se rastrean y reutilizan para nuevos registros. La cabeza de esta lista libre se persiste en un archivo de cabecera.
* Operaciones de Almacenamiento de Registros:
> * Agregar registros: Al agregar un registro, primero verifica la lista libre para espacio reutilizable. Si está disponible, recicla esa posición; de lo contrario, agrega al final del archivo.
> * Leer registros: Lee datos binarios de posiciones específicas del archivo y los convierte nuevamente en registros estructurados.
> * Escribir registros: Escribe datos de registros serializados en desplazamientos de bytes específicos en el archivo.
> * Eliminación Lógica: Los registros no se eliminan físicamente sino que se marcan como eliminados actualizando su puntero siguiente y agregando su posición a la lista libre, permitiendo reutilización eficiente del espacio.
> * Recuperación por Lotes: Puede escanear todos los registros almacenados y devolver solo los válidos (no eliminados).

# Modelos de Datos
Proporciona la infraestructura de definición de esquema y serialización.
## Definición de Esquema:
* Especificaciones de campo: Define atributos de datos individuales con nombres, tipos de datos (int, float, str) y tamaños para tipos de longitud variable.
* Estructura de tabla: Representa esquemas de tabla completos incluyendo nombre de tabla, definiciones de campo y campo clave designado. Mantiene indexación de campos y calcula el tamaño binario total necesario para cada registro.
* Generación de Formato Binario: El sistema genera automáticamente cadenas de formato struct que definen cómo deben serializarse los datos a formato binario, teniendo en cuenta diferentes tipos de datos y sus requerimientos de almacenamiento.
* Representación de Registros: Los registros encapsulan valores de datos reales junto con metadatos como posición y punteros de lista enlazada. Proporcionan una propiedad clave que extrae automáticamente el valor de clave primaria según la definición del campo clave de la tabla.

## Serialización/Deserialización:
* Empaquetado: Convierte datos de registros estructurados en bytes binarios según el formato de la tabla, manejando codificación de cadenas y relleno apropiadamente.
* Desempaquetado: Deserializa datos binarios nuevamente en registros estructurados, manejando decodificación de cadenas y conversiones de tipo.