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


Excel de graficas y registro de tiempos: 
https://docs.google.com/spreadsheets/d/1p5fmxGeC2YK0kQIwK5jOi4QuOs9Y_uwps-XCzduqhs0/edit?usp=sharing