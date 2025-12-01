El sistema implementa cinco estrategias de indexación distintas para la recuperación y gestión eficiente de datos en el motor de base de datos. Cada una optimizada para diferentes patrones de acceso y tipos de consulta.

# B+ Tree
El índice basado en árbol implementa un árbol de búsqueda multi-camino balanceado que mantiene datos ordenados y soporta consultas de rango eficientes. Utiliza un parámetro de orden para controlar la capacidad de los nodos y automáticamente divide nodos cuando exceden su capacidad. La estructura mantiene nodos hoja enlazados entre sí para recorridos secuenciales, permitiendo escaneos de rango eficientes.
Este índice soporta operaciones básicas que incluyen inserción con división automática de nodos, búsqueda con complejidad logarítmica, consultas de rango a través de nodos hoja enlazados y eliminación con rebalanceo de nodos. La capa de persistencia serializa toda la estructura del árbol utilizando formatos binarios y mantiene metadatos sobre identificadores de nodos y referencias raíz.

# Extendible Hash
El índice basado en hash utiliza hashing dinámico con duplicación de directorio para acomodar conjuntos de datos en crecimiento. Emplea buckets con capacidad configurable y maneja desbordamiento mediante encadenamiento cuando los buckets alcanzan su capacidad. La estructura del directorio se ajusta dinámicamente dividiendo buckets cuando la profundidad local lo permite o realizando rehashing global cuando es necesario.
El mecanismo de división redistribuye registros basándose en patrones de bits hash, mientras que el manejo de desbordamiento encadena buckets adicionales cuando la división no es factible. El rehashing ocurre cuando los buckets encadenados se llenan, duplicando el tamaño del directorio y reinsertando registros.

# Multilevel ISAM
El método de acceso secuencial indexado implementa una estructura de índice jerárquica de tres niveles para búsquedas eficientes en grandes conjuntos de datos. Mantiene un nivel base que contiene pares clave-posición ordenados, con niveles superiores que proporcionan navegación rápida a través de organización basada en bloques.
El índice utiliza búsqueda binaria en el nivel base y maneja claves duplicadas mediante un mecanismo de desbordamiento que mantiene posiciones adicionales separadas de las entradas base. Las búsquedas de rango recorren eficientemente la estructura base ordenada e incluyen entradas de desbordamiento para resultados completos.

# Sequential File
El índice de archivo secuencial mantiene datos físicamente ordenados con un archivo auxiliar separado para nuevas inserciones. Implementa una estrategia de reconstrucción por lotes que periódicamente fusiona el archivo auxiliar en el archivo principal ordenado cuando se alcanza un umbral.
Los nuevos registros se agregan al archivo auxiliar para inserción rápida, y el sistema activa una operación de fusión cuando el archivo auxiliar alcanza un umbral configurado. El proceso de reconstrucción realiza una fusión eficiente entre el archivo principal ordenado y los registros auxiliares ordenados, filtrando entradas eliminadas y produciendo un nuevo archivo consolidado ordenado.
Las operaciones de búsqueda utilizan búsqueda binaria en el archivo principal y búsqueda lineal en el archivo auxiliar.

# Spacial R Tree
El índice espacial implementa una estructura de árbol optimizada para datos multidimensionales, particularmente adecuada para consultas geométricas y basadas en ubicación. Los nodos mantienen cuadros delimitadores que encierran a todos sus hijos, y el árbol se adapta dinámicamente mediante división cuando los nodos exceden su capacidad.
La inserción elige nodos hoja basándose en la mínima ampliación del cuadro delimitador y la distancia más cercana para minimizar la superposición. El índice soporta consultas espaciales de rango dentro de áreas circulares, búsquedas de k-vecinos más cercanos y consultas de intersección de cuadros delimitadores.
La eliminación mantiene la estructura del árbol mediante manejo de subdesbordamiento y reinserción de subárboles cuando los nodos caen por debajo de umbrales mínimos de capacidad.

# Persistencia
Todas las estructuras de índice se integran con una capa de gestión de archivos que maneja el almacenamiento físico de registros en archivos de datos separados. Los índices almacenan únicamente mapeos clave-posición, mientras que los datos reales de los registros residen en archivos de datos dedicados gestionados a través de una interfaz genérica de gestor de archivos.
Las estructuras de índice soportan persistencia automática después de modificaciones, con operaciones de guardado y carga que serializan el estado interno al disco. Los mecanismos de persistencia utilizan formatos de serialización binaria optimizados para las características específicas de cada estructura.