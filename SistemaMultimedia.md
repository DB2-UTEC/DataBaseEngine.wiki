# Extracción de Características de Imagen
Se soportan dos enfoques complementarios para extraer representaciones numéricas de imágenes:
* Características Basadas en Aprendizaje Profundo: Extracción de características globales utilizando redes neuronales convolucionales preentrenadas (ResNet50) que producen vectores de dimensión fija representando imágenes completas. El proceso de extracción incluye preprocesamiento estandarizado con redimensionamiento de imágenes y normalización para coincidir con la distribución de entrenamiento del modelo preentrenado.
* Descriptores de Características Locales: Extracción de descriptores SIFT (Scale-Invariant Feature Transform) que capturan patrones locales de imágenes en puntos clave. El sistema limita el número de puntos clave por imagen para eficiencia y consistencia. Las capacidades de procesamiento por lotes permiten extraer características de conjuntos completos de imágenes.

# Marco de Bag of Visual Words (BOVW)
Se implementó un pipeline completo de BOVW para representar imágenes como histogramas de palabras visuales:
* Construcción del Vocabulario Visual: Se utiliza agrupamiento K-Means para construir un codebook visual a partir de descriptores SIFT del conjunto de datos, creando un vocabulario de patrones visuales representativos. El codebook puede actualizarse incrementalmente cuando se agregan nuevas imágenes al sistema.
* Generación de Histogramas: Las imágenes se convierten en histogramas de frecuencia asignando cada descriptor local a su palabra visual más cercana y normalizando por el número total de descriptores.
* Ponderación TF-IDF: El sistema aplica ponderación Term Frequency-Inverse Document Frequency a los histogramas, enfatizando palabras visuales distintivas mientras reduce la influencia de las comunes. La frecuencia de documento se calcula en todas las imágenes, y los pesos IDF se computan logarítmicamente.

# Mecanismos de Búsqueda y Recuperación
Existen múltiples estrategias de búsqueda con diferentes características de rendimiento:
* Búsqueda Secuencial de K-Vecinos Más Cercanos: Un enfoque de búsqueda de referencia que compara la consulta contra todas las entradas de la base de datos usando similitud de coseno. Emplea una optimización de min-heap para mantener eficientemente solo los resultados top-k durante el escaneo. Las imágenes de consulta se procesan extrayendo características SIFT, convirtiendo a histogramas y aplicando TF-IDF antes de la comparación.
* Búsqueda por Índice Invertido: Una estructura de recuperación optimizada que mapea palabras visuales a listas de posteo que contienen imágenes donde aparecen. Esto permite búsqueda eficiente examinando solo imágenes que comparten palabras visuales con la consulta. El proceso de búsqueda acumula puntajes de similitud atravesando listas de posteo solo para términos de consulta no cero, normalizados por normas de documento para similitud de coseno.
* Búsqueda por Índice de Vectores: Un mecanismo simple de búsqueda k-NN para vectores de características globales (como embeddings de ResNet) que realiza comparación exhaustiva usando similitud de coseno con gestión de resultados basada en heap.

# Métricas de Similitud
Se tienen estas medidas fundamentales de distancia y similitud:
* Similitud de Coseno: Mide el ángulo entre vectores, adecuada para comparar representaciones de características normalizadas.
* Distancia Euclidiana: Computa distancia L2 entre vectores para mediciones de proximidad geométrica.
* Cálculo TF-IDF: Proporciona funcionalidad básica de ponderación de términos.

# Impacto de la maldición de la dimensionalidad y estrategias para mitigarla
En el proyecto, se utilizaron descriptores locales SIFT (128 dimensiones por punto clave) para representar características de las imágenes. Sin embargo, trabajar en espacios de alta dimensión genera el problema conocido como maldición de la dimensionalidad, donde las distancias entre vectores pierden significado, aumenta el costo computacional y disminuye la eficiencia en tareas de búsqueda y agrupamiento.

Para mitigar este efecto, se aplicaron estrategias como la reducción de dimensionalidad mediante PCA, que permite conservar la mayor parte de la información reduciendo el tamaño de los vectores; y el uso de modelos de Bag of Visual Words (BoVW), que cuantizan los descriptores en un espacio compacto, facilitando la comparación entre imágenes. Estas técnicas mejoran la eficiencia y precisión del sistema sin comprometer significativamente la representatividad de las características.