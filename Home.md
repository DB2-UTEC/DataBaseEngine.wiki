# Introducción 

## Dominio de datos
Este proyecto aborda la gestión y recuperación de información de datos multimodales, combinando datos estructurados textuales en formato CSV con contenido visual de imágenes en formato JPG,JPEG Y PNG. El dominio incluye:

* Datos textuales estructurados: Información organizada en tablas CSV que contiene atributos descriptivos, categorías y metadatos que requieren procesamiento y indexación avanzada para búsqueda semántica.
* Datos visuales: Imágenes de productos que contienen características visuales complejas que deben representarse mediante descriptores locales y globales para permitir búsquedas por similitud de contenido.

## Justificación de la Necesidad de una Base de Datos Multimodal
La implementación de una base de datos multimodal se justifica por tres limitaciones fundamentales de los sistemas tradicionales:

* 1. Superación de la Búsqueda por Metadatos Exclusiva
Las bases de datos tradicionales requieren metadatos textuales precisos para recuperar contenido multimedia. Un sistema multimodal permite búsquedas por similitud de contenido visual, donde una imagen de consulta encuentra resultados visualmente similares sin depender de descripciones textuales preexistentes.
* 2. Unificación de Sintaxis para Consultas Heterogéneas
Sistemas separados para texto, imágenes y datos espaciales obligan a los usuarios a aprender múltiples interfaces. La extensión SQL con operadores especializados (<->, IN) proporciona un lenguaje único para consultas que combinan criterios estructurados, similitud visual y proximidad geográfica.
* 3. Optimización Integrada para Patrones de Acceso Diversos
Diferentes tipos de datos requieren estructuras de indexación específicas para un rendimiento óptimo. Una base de datos multimodal integra múltiples estrategias de índice (B+Tree para texto, R-tree para datos espaciales, índices invertidos para características visuales) en un solo sistema, evitando la fragmentación y complejidad de mantener soluciones separadas.

Solo una base de datos diseñada específicamente para el contexto multimodal puede proporcionar el rendimiento escalable necesario para aplicaciones reales, donde las consultas deben ejecutarse en tiempo real sobre grandes volúmenes de datos heterogéneos.

