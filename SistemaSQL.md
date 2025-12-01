# Propósito
El sistema SQL constituye la capa de procesamiento de consultas que transforma comandos SQL en operaciones de base de datos. Este sistema implementa un pipeline completo que procesa consultas desde texto SQL hasta operaciones ejecutadas.

# Arquitectura
* SQLParser: Componente stateless que transforma texto SQL en planes de ejecución.
* SQLExecutor: Gestiona el estado de la base de datos y ejecuta los planes.
* ExecutionPlan: Representación intermedia que encapsula operaciones y datos.

## Pipeline
1. Análisis léxico: Conversión de texto a secuencia de tokens.
2. Análisis sintáctico: Construcción del AST según reglas gramaticales.
3. Validación semántica: Verificación de coherencia de tipos y referencias.
4. Transformación a IR: Conversión del AST en ExecutionPlan.
5. Optimización estática: Aplicación de simplificaciones y reescrituras.

# Gramática
El sistema implementa la gramática con la librería Lark, este soporta las siguientes acciones:
* CREATE TABLE: Tanto a partir de definiciones de esquema como de archivos CSV.
* SELECT: Con cláusulas WHERE, incluyendo consultas espaciales, de rango y multimedia.
* INSERT: Para agregar nuevos registros.
* UPDATE: Para modificar registros existentes.
* DELETE: Para eliminar registros.

**Caracteríscas del Parser**
* Tipos de datos: INT, FLOAT, DATE, VARCHAR[n], STRING[n], ARRAY[FLOAT].
* Tipos de índices: BTREE, EXTENDIBLEHASH, ISAM, SEQ, RTREE.
* Operadores de comparación: =, !=, <, >, <=, >=, <->.
* Comandos especiales: BETWEEN, espacial IN, y similitud para imágenes (<->).

# SQL Parser
Coordina el pipeline completo de análisis sintáctico, transformando texto SQL plano en estructuras de datos procesables. Implementa el patrón de diseño de cadena de responsabilidad para el procesamiento de lenguaje natural estructurado.

**Funciones principales:**
* Tokenización: Segmenta el texto SQL en tokens léxicos identificables.
* Construcción de AST: Genera un Árbol de Sintaxis Abstracta basado en la gramática definida.
* Manejo de errores sintácticos: Detecta y reporta violaciones de sintaxis con localización precisa.
* Normalización de entrada: Estandariza variaciones de formato y capitalización.

# SQLTransformer

## Mapeo AST → ExecutionPlan
En el SQLTransformer se Transforma la representación sintáctica (AST) en una representación semántica ejecutable (ExecutionPlan).
**Responsabilidades:**
* Extracción de parámetros: Identifica y extrae componentes críticos como nombres de tablas, listas de campos y condiciones.
* Resolución semántica: Valida referencias y compatibilidad de tipos de datos.
* Normalización de expresiones: Reformatea condiciones WHERE en estructuras canónicas.
* Detección de operadores especiales: Identifica y procesa operadores extendidos como similitud multimedia.

## Procesamiento de Condiciones WHERE
En el SQLTransformer se analiza y estructura las condiciones de filtrado en representaciones normalizadas que permiten optimización durante la ejecución.
**Tipos de condiciones procesadas:**
* Comparaciones simples: Transforma expresiones como campo = valor en estructuras de comparación binaria.
* Consultas de rango: Convierte cláusulas BETWEEN en operaciones de intervalo optimizables.
* Consultas espaciales: Procesa expresiones IN con parámetros geométricos para búsqueda por proximidad.
* Consultas multimedia: Interpreta el operador <-> como búsqueda por similitud de contenido.
* Condiciones compuestas: Construye árboles lógicos para expresiones con AND/OR.

# Execution Plan

## Estructura de Datos del Plan
Sirve como contrato entre el parser y el executor, encapsulando toda la información necesaria para ejecutar una operación SQL sin ambigüedades.
**Componentes estructurales:**
* Identificador de operación: Especifica el tipo de comando (CREATE_TABLE, SELECT, etc.).
* Metadatos de tabla: Contiene nombre y propiedades estructurales de la tabla objetivo.
* Especificaciones de índice: Define la estrategia de indexación.
* Condiciones de filtrado: Almacena el árbol de condiciones WHERE en forma normalizada.
* Parámetros de limitación: Incluye valores para cláusulas LIMIT y paginación.

## Estrategias de indexación soportadas
* BTREE: Índice de árbol B+ para búsquedas ordenadas y consultas de rango.
* EXTENDIBLEHASH: Tabla hash extensible para búsquedas exactas de alto rendimiento.
* ISAM: Método de acceso secuencial indexado para datos semi-estáticos.
* SEQ: Almacenamiento secuencial simple sin estructura de índice.
* RTREE: Índice espacial para consultas geométricas y de proximidad.

