
# Bogotá 123 Analytics

## Análisis temporal de patrones de emergencias mediante Big Data

**Autor:** Daniel Alfredo Rubio Pedraza  
**Universidad:** Universidad de La Sabana  
**Programa:** Maestría en Analítica Aplicada  
**Asignatura:** Herramientas de Big Data  
**Año:** 2026  

## 1. Descripción del proyecto

Bogotá 123 Analytics es una solución de analítica aplicada orientada a identificar patrones temporales y territoriales en los registros de emergencias de Bogotá.

El proyecto implementa un pipeline de procesamiento de datos mediante Apache Spark, utilizando una arquitectura Medallion para garantizar la trazabilidad, calidad, transformación y disponibilidad de la información.

Los resultados se presentan mediante un dashboard interactivo que facilita la exploración de patrones y apoya la formulación de recomendaciones para la gestión operativa de emergencias.

## 2. Aplicación web

[Acceder a Bogotá 123 Analytics](https://drexcelcol-pixel.github.io/bogota-123-analytics/)

La aplicación cuenta con dos vistas:

- Vista general: análisis histórico y visualizaciones consolidadas.
- Exploración interactiva: segmentadores de periodo, dimensión y categoría, con indicadores dinámicos.

## 3. Objetivos

- Automatizar la ingesta de información desde fuentes públicas.
- Implementar una arquitectura de procesamiento escalable.
- Identificar patrones temporales y territoriales.
- Evaluar estrategias de optimización mediante PySpark.
- Comparar el rendimiento de Spark frente a Pandas.
- Generar visualizaciones que apoyen la toma de decisiones.

## 4. Fuente de información

Portal de Datos Abiertos de Bogotá.

Conjunto de datos: Llamadas de urgencias y emergencias que ingresan a través de la Línea 123.

https://datosabiertos.bogota.gov.co/

La ingesta se realizó mediante la API CKAN del portal.

Se descargaron 24 archivos mensuales correspondientes al periodo comprendido entre octubre de 2024 y septiembre de 2026.

Durante la validación se identificaron archivos duplicados y registros con fechas inválidas.

El periodo efectivo del análisis principal comprende 23 meses completos, desde noviembre de 2024 hasta septiembre de 2026.

## 5. Arquitectura de la solución

```mermaid
flowchart TD
    A[API Datos Abiertos Bogotá] --> B[Raw - CSV originales]
    B --> C[Bronze - Ingesta y trazabilidad]
    C --> D[Silver - Limpieza y normalización]
    D --> E[Gold - Agregaciones analíticas]
    C --> F[Logs y controles]
    D --> G[Cuarentena]
    D --> F
    E --> H[Dashboard interactivo Colab]
    E --> I[Agregaciones públicas]
    I --> J[GitHub Pages]
```

### Capa Raw

Almacenamiento de los archivos originales, controles de integridad y recuperación de descargas fallidas.

### Capa Bronze

Integración de archivos, homologación de esquemas y conservación de metadatos de origen.

### Capa Silver

Depuración, normalización de fechas, homologación de localidades, clasificación de incidentes y generación de variables temporales.

### Capa Gold

Agregación de información para consumo analítico y visualización.

## 6. Resultados del procesamiento

| Indicador | Resultado |
|---|---:|
| Archivos descargados | 24 |
| Registros originales | 245.661 |
| Registros excluidos por archivo duplicado | 11.159 |
| Registros enviados a cuarentena | 137 |
| Registros válidos Silver | 234.365 |
| Filas agregadas Gold | 205.163 |
| Registros analizados en el dashboard | 234.357 |
| Meses completos analizados | 23 |
| Días analizados | 699 |
| Categorías geográficas | 22 |
| Tipos de incidente normalizados | 27 |

Ocho registros correspondientes al 1 de octubre de 2026 se conservaron en Silver y Gold, pero fueron excluidos del dashboard para evitar comparaciones con un mes incompleto.

## 7. Optimización del procesamiento

Se implementaron las siguientes estrategias:

- Broadcast Hash Join para dimensiones pequeñas.
- Particionamiento temporal por año y mes.
- Proyección selectiva de columnas.
- Persistencia selectiva mediante MEMORY_AND_DISK.
- Liberación de memoria mediante unpersist.
- Almacenamiento en formato Parquet.
- Compresión Snappy.
- Adaptive Query Execution.
- Validación de integridad entre capas.
- Manejo de excepciones y recuperación de descargas.

### Reducción del almacenamiento

| Capa | Tamaño Parquet (MiB) |
|---|---:|
| Bronze | 4,663 |
| Silver | 7,052 |
| Gold | 0,577 |

La capa Gold presentó una reducción aproximada del 91,82 % en almacenamiento respecto a Silver.

## 8. Benchmark de rendimiento

### Spark frente a Pandas

| Tecnología | Tiempo promedio |
|---|---:|
| PySpark | 0,8729 segundos |
| Pandas | 0,2446 segundos |

Para el volumen de datos y el entorno evaluado, Pandas presentó un menor tiempo de ejecución.

Este resultado evidencia que el procesamiento distribuido no necesariamente representa una ventaja para conjuntos de datos pequeños.

### Optimización de joins

| Estrategia | Tiempo promedio |
|---|---:|
| Sort Merge Join | 0,9872 segundos |
| Broadcast Hash Join | 0,8072 segundos |

La estrategia Broadcast Hash Join redujo el tiempo promedio de ejecución aproximadamente un 18,23 %.

Los resultados de ambas estrategias fueron validados para comprobar su equivalencia.

### Pruebas de escalabilidad

| Periodo | Registros | Tiempo promedio |
|---|---:|---:|
| 3 meses | 33.298 | 0,2611 s |
| 6 meses | 66.129 | 0,2334 s |
| 12 meses | 129.507 | 0,4672 s |
| 23 meses | 234.357 | 0,6189 s |

El volumen aumentó aproximadamente siete veces, mientras que el tiempo promedio aumentó 2,37 veces.

Estas pruebas corresponden a escalabilidad respecto al volumen de datos en un entorno local de capacidad fija, no a escalabilidad horizontal en un clúster distribuido.

## 9. Principales hallazgos

- Promedio diario: 335,27 registros.
- Hora de mayor concentración: 10:00 a. m.
- La franja de la mañana concentra el 34,97 % de los registros.
- Kennedy, Engativá y Suba concentran aproximadamente el 34,44 %.
- Los heridos accidentales representan el 24,77 %.
- Entre enero y septiembre de 2026 se observó una disminución del 12,51 % frente al mismo periodo de 2025.

## 10. Recomendaciones de negocio

- Evaluar la capacidad operativa durante las franjas de mayor demanda.
- Priorizar el análisis territorial de las localidades con mayor concentración.
- Fortalecer las estrategias de prevención de lesiones accidentales.
- Complementar los resultados con indicadores poblacionales y tiempos de respuesta.
- Investigar las causas de la disminución interanual antes de atribuirla a una reducción real de las emergencias.

## 11. Tecnologías utilizadas

- Python
- Apache Spark 3.5.3
- PySpark
- Pandas
- Plotly
- Google Colab
- Google Drive
- Parquet
- HTML, CSS y JavaScript
- GitHub
- GitHub Pages

## 12. Organización del proyecto

Estructura de trabajo utilizada en Google Drive:

```text
Entrega_Actividad_5/
├── Data/
│   ├── Raw/
│   ├── Bronze/
│   ├── Silver/
│   └── Gold/
├── Cuarentena/
├── Logs/
├── Dashboard/
├── Evidencias/
├── Code/
├── Docs/
└── Presentacion/
```

El repositorio público contiene la aplicación web y su documentación. Los archivos originales y las capas detalladas se mantienen separados de la publicación pública.

## 13. Instrucciones de ejecución

1. Abrir el notebook del proyecto en Google Colab.
2. Montar Google Drive.
3. Instalar PySpark 3.5.3 y las dependencias requeridas.
4. Configurar las rutas de almacenamiento.
5. Ejecutar la ingesta de información.
6. Ejecutar las transformaciones Bronze, Silver y Gold.
7. Ejecutar las pruebas de rendimiento y calidad.
8. Generar el dashboard interactivo.

La aplicación publicada en GitHub Pages no requiere instalar Python ni Spark.

## 14. Limitaciones

- Los registros no representan necesariamente incidentes únicos.
- El análisis temporal utiliza la fecha de inicio del desplazamiento del móvil, no necesariamente la hora de recepción de la llamada.
- Se identificó una duplicidad entre los archivos de octubre y noviembre de 2024.
- Los benchmarks se realizaron en Google Colab con dos núcleos disponibles.
- La ejecución en Databricks está pendiente de validación.
- La versión pública utiliza agregaciones independientes y omite determinadas frecuencias pequeñas, por lo que sus resultados pueden diferir ligeramente del dashboard general.
- Los cruces completos de segmentadores se conservan en el notebook académico.
- Los resultados son descriptivos y no permiten establecer relaciones causales.

## 15. Trabajo futuro

- Automatización periódica del pipeline.
- Incorporación de nuevas fuentes de información.
- Análisis geoespacial.
- Modelos de pronóstico de demanda.
- Evaluación de modelos predictivos mediante validación temporal.
- Integración de indicadores de eficiencia operativa.

## Autor

**Daniel Alfredo Rubio Pedraza**

Profesional Senior de Business Intelligence  
Estudiante de Maestría en Analítica Aplicada  
Dr. Excel & BI

---

Proyecto académico independiente. No constituye una aplicación oficial de la Línea 123 ni de la Alcaldía de Bogotá.
