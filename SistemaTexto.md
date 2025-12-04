# Mecanismo de construcción de índices invertidos en PostgreSQL

PostgreSQL implementa índices invertidos principalmente a través del tipo de índice GIN (Generalized Inverted Index), diseñado específicamente para manejar datos complejos como arreglos, documentos de texto (tsvector) y tipos JSON. Este índice es fundamental para operaciones de búsqueda full-text y consultas sobre datos semiestructurados, donde se necesita encontrar filas que contengan valores específicos dentro de columnas con múltiples elementos.

La construcción del índice GIN se realiza mediante un proceso por lotes que optimiza la creación inicial. PostgreSQL escanea la tabla completa, extrae los valores indexables (como tokens de texto en el caso de tsvector) y los organiza en una estructura de árbol B+ donde las claves son los valores individuales (por ejemplo, palabras o tokens). Para cada clave, el índice almacena una lista de punteros (posting list) que apuntan a todas las filas de la tabla donde aparece ese valor. Esta estructura invertida -de valor a filas, en lugar de fila a valores- es lo que permite búsquedas extremadamente rápidas de conjuntos de filas que contengan un elemento determinado.

Internamente, el índice GIN utiliza un árbol B+ comprimido para mayor eficiencia en el almacenamiento de las claves. Las listas de punteros (TID lists) también implementan compresión para reducir el espacio ocupado, usado casi siempre cuando un token aparece en muchas filas. Durante la inserción de datos nuevos, PostgreSQL actualiza el índice de manera diferida mediante una lista pendiente (pending list) que agrupa cambios para luego integrarlos de forma masiva al índice principal, minimizando así el impacto en el rendimiento operativo.

La efectividad de este mecanismo es particularmente notable en búsquedas de texto completo, donde una columna de tipo tsvector contiene tokens lexemáticos derivados del texto original. El índice GIN permite realizar consultas que utilizan operadores como @@ para buscar la presencia de términos, combinaciones de términos (AND, OR) y proximidad entre palabras, resolviéndolas mediante intersección y unión eficiente de las listas de punteros correspondientes a cada token consultado.


# Implementacion de Index SPIMI en nuestro sistema

## Explicación: 
El algoritmo SPIMI divide la construcción del índice en dos fases principales para evitar desbordar la memoria RAM cuando se procesan grandes volúmenes de texto.

### Fase 1: Generación de Bloques (Inversión en Memoria):
- Se leen los documentos uno a uno (flujo continuo).
- Se extraen pares (término, doc_id).
- Estos se acumulan en un diccionario en memoria RAM.
- Punto clave: Cuando la memoria (o un número límite de términos, max_terms_in_block) se llena, el diccionario se ordena alfabéticamente y se vuelca a disco como un archivo temporal (block_1.jsonl). 
- La memoria se limpia y se continúa con el siguiente bloque.

### Fase 2: Fusión de Bloques (Merge):
- Una vez leídos todos los documentos, tenemos múltiples archivos de bloques ordenados en disco.
- Se abren todos los bloques simultáneamente, pero leyendo solo una línea a la vez (usando punteros o generadores).
- Usando una estructura de Min-Heap (cola de prioridad), el algoritmo selecciona eficientemente el término alfabéticamente menor disponible entre todos los bloques.
- Se combinan las listas de ocurrencias de ese término, se calculan los pesos finales (TF-IDF) y se escribe la lista invertida final en el índice permanente.

### Ventaja del diseño: 
Este enfoque permite indexar colecciones que son mucho más grandes que la memoria RAM disponible, ya que en ningún momento el índice completo reside en memoria.

## Comparacion con GIN 

Característica | ts_rank (PostgreSQL) | (inverted_index_spimi.py) Search (limit = k)
-- | -- | --
Objetivo | Dar un puntaje (score) a cada documento. | Dar un puntaje (score) a cada documento.
Fórmula | Frecuencia de términos / Longitud. | Similitud Coseno (Vector Query ⋅ Vector Doc).
Normalización | Penaliza documentos largos (opcional). | Penaliza documentos largos (dividiendo por la Norma Euclidiana).

</div>


## Pruebas 

### Query 1:'colegio'

<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
k | postgres (GIN) | nuestro SPIMI
-- | -- | --
1 | 0,073 | 0,075
2 | 0,052 | 0,087
5 | 0,059 | 0,082
10 | 0,065 | 0,089



<img width="916" height="579" alt="image" src="https://github.com/user-attachments/assets/4c7a2875-cea8-4e8a-964b-4ea8b5fa0c8d" />


### Query 2: 'economía'

<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
k | postgres(GIN) | nuestro SPIMI
-- | -- | --
1 | 0,06 | 0,106
2 | 0,046 | 0,079
5 | 0,047 | 0,08
10 | 0,055 | 0,078
20 | 0,051 | 0,085
50 | 0,052 | 0,083



<img width="916" height="579" alt="image" src="https://github.com/user-attachments/assets/465254bb-c900-4583-bf8e-9c7dc759e8e8" />


### Query 3: 'comercio gestión'

<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
k | postgres(GIN) | nuestro SPIMI
-- | -- | --
1 | 0,079 | 0,087
2 | 0,061 | 0,081
5 | 0,059 | 0,081
10 | 0,066 | 0,077
20 | 0,056 | 0,077
40 | 0,067 | 0,096



<img width="916" height="579" alt="image" src="https://github.com/user-attachments/assets/e0315907-7dd0-4785-bb46-10bc5c101957" />



Excel de graficas y registro de tiempos: 
https://docs.google.com/spreadsheets/d/1p5fmxGeC2YK0kQIwK5jOi4QuOs9Y_uwps-XCzduqhs0/edit?usp=sharing