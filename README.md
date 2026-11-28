## BBVA Neto: análisis de sentimiento para BBVA. 

* Alumno: Daniel Roa Acosta 
* Escuela: Tecmilenio
* Máster en Inteligencia Artificial
* Fase III: Implementación de Inteligencia Artificial.

________________________________________________________________________________________________________________________________________________

## Resumen ejecutivo 

Este proyecto utiliza inteligencia artificial para analizar los comentarios de clientes sobre los servicios bancarios de clientes de BBVA, identificar palancas detractoras y promotoras con el objetivo de mejorar la experiencia de los clientes.

La solución busca transformar las opiniones de los clientes en información útil para la toma de decisiones.

__________________________________________________________________________________________________________________________________________________

## Estructura del modelo 

```BBVA Neto

├── Instalación de dependencias
├── Importación de librerías
├── Preparación de datos
│   ├── Generación de datos sintéticos
│   └── Exportación del dataset CSV
│
├── Implementación del modelo
│   ├── Carga de RoBERTuito
│   ├── SentimentModelWrapper
│   ├── Registro del modelo en MLflow
│   ├── Versionado del modelo
│   └── Inferencia de sentimientos
│
├── Pruebas automatizadas
│   ├── Integridad de datos
│   ├── Validación de inferencia
│   ├── Configuración de GitHub Actions
│   └── Generación de requirements.txt
│
├── Evaluación de calidad
│   ├── Accuracy
│   ├── Precision
│   ├── Recall
│   └── F1-Score
│
├── Benchmark de rendimiento
│   ├── Inferencia secuencial
│   ├── Inferencia por lotes
│   └── Comparación de latencia
│
├── Monitoreo y auditoría
│   ├── Simulación de nuevos comentarios
│   ├── Identificación de detractores
│   └── Generación de alertas
│
├── Mejora continua
│   ├── Motor de reglas de negocio
│   └── Acciones correctivas simuladas
│
├── Monitoreo avanzado
│   ├── Métricas operativas
│   ├── Registro de métricas en MLflow
│   └── Propuestas de mejora
│
└── Auditoría de sesgos
    ├── Extracción de sucursales
    ├── Cálculo de tasas de negatividad
    └── Evaluación del ratio de disparidad
```
_________________________________________________________________________________________________________________________________________________

## 1. Arquitectura utilizada 

El repositorio utilizado para este proyecto considera una solución de clasificación de sentimientos en español que combina procesamiento de lenguaje natural, servicios web y tokenización.

Los componentes principales de los que se compone son: 

| Capa | Tecnología | Función actual |
| :--- | :--- | :--- |
| **Infraestructura** | Google Colab | Entorno centralizado de ejecución. |
| **Datos** | CSV, Pandas y NumPy | Generación, almacenamiento y procesamiento de datos sintéticos. |
| **Inteligencia artificial** | RoBERTuito, Hugging Face Transformers y PyTorch | Clasificación de sentimientos en español. |
| **Gestión del modelo** | MLflow | Registro, versionado y trazabilidad del modelo. |
| **Inferencia** | MLflow PyFunc | Procesamiento de comentarios individuales y por lotes. |
| **Evaluación** | Scikit-learn | Medición del rendimiento del clasificador. |
| **Integración continua** | GitHub Actions y Pytest | Configuración de pruebas automatizadas. |
| **Observabilidad** | MLflow y Python | Monitoreo de métricas operativas y auditoría. |
| **Gobernanza** | Python y Pandas | Análisis de disparidad por sucursal. |
| **Lógica de negocio** | Reglas en Python | Generación de alertas y recomendaciones. |

__________________________________________________________________________________________________________________________________________________

### Requerimientos e instalación 

| Componente | Requerimiento |
| :--- | :--- |
| **Lenguaje de programación** | Python 3.10 (versión configurada en CI) |
| **Entorno de ejecución** | Google Colab o Jupyter Notebook |
| **Gestor de dependencias** | `pip` |
| **Procesamiento** | CPU o GPU |
| **Gestión de modelos** | MLflow |
| **Control de versiones** | Git y GitHub |
| **Integración continua** | GitHub Actions |

__________________________________________________________________________________________________________________________________________________

### Dependencias 

| Librería | Función dentro del proyecto |
| :--- | :--- |
| **transformers** | Carga del modelo RoBERTuito, tokenización e inferencia de sentimientos. |
| **torch** | Motor de procesamiento y ejecución del modelo de inteligencia artificial en CPU o GPU. |
| **mlflow** | Gestión de experimentos, registro, versionado y monitoreo del modelo. |
| **pandas** | Manipulación, transformación y almacenamiento de datos. |
| **numpy** | Operaciones numéricas, estadísticas y cálculo de latencia. |
| **scikit-learn** | Evaluación del modelo mediante Accuracy, Precision, Recall y F1-Score. |
| **datasets** | Gestión de conjuntos de datos de Hugging Face; instalada, pero sin uso directo en el código revisado. |
| **pytest** | Ejecución de pruebas automatizadas e integración continua. |
| **deepeval** | Framework de evaluación de IA; instalado, pero sin uso directo en el código revisado. |
| **setuptools** | Proporciona `pkg_resources` en versiones compatibles, utilizado para identificar las versiones instaladas. |
Usa el código con precaución.
Si tienes más tablas o secciones de tu proyecto de rediseño en la nube, pásamelas y te las entrego en código Markdown limpio.

__________________________________________________________________________________________________________________________________________________

## Ejecución 

<img width="2084" height="1672" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/d2747068-9fa6-4295-a0b5-4a040fd6e487" />

__________________________________________________________________________________________________________________________________________________

## Métricas definidas

### Calidad del modelo

| Métrica | Descripción | Rango |
| :--- | :--- | :---: |
| **Accuracy** | Proporción de predicciones correctas respecto al total de registros. | 0–1 |
| **Precision** | Precisión ponderada de las predicciones por clase. | 0–1 |
| **Recall** | Capacidad de identificar correctamente los registros de cada clase, ponderada por su frecuencia. | 0–1 |
| **F1-Score** | Media armónica entre precisión y recall por clase, ponderada por su frecuencia. | 0–1 |
| **Support** | Número de registros reales pertenecientes a cada clase. | Entero |

### Rendimiento 

| Métrica | Descripción | Unidad |
| :--- | :--- | :---: |
| **Latencia secuencial total** | Tiempo total de procesamiento secuencial de 30 registros. | Segundos |
| **Latencia secuencial promedio** | Tiempo promedio de inferencia individual. | ms/registro |
| **Latencia batch total** | Tiempo total de procesamiento de 200 registros mediante lotes de 32. | Segundos |
| **Latencia batch promedio** | Tiempo total de procesamiento por lotes dividido entre el número de registros. | ms/registro |

### Monitoreo 

| Métrica | Descripción | Unidad |
| :--- | :--- | :---: |
| **Volumen total procesado** | Cantidad de comentarios analizados. | Registros |
| **Total de detractores** | Cantidad de comentarios clasificados como negativos. | Registros |
| **Tasa de detractores** | Proporción de comentarios clasificados como negativos. | % |
| **Confianza promedio** | Promedio del score de las predicciones del modelo. | % |
| **Distribución de detractores por palanca** | Cantidad de comentarios negativos agrupados por categoría de servicio. | Registros |
| **Palanca crítica** | Categoría que concentra la mayor cantidad de detractores. | Categoría |

_________________________________________________________________________________________________________________________________________________

## Logs 

```BBVA Neto

Librerías importadas con éxito.
Versión de MLflow: 3.18.0

Dataset expandido exitosamente con 200 registros.

2026/11/28 01:45:33 INFO mlflow.store.db.utils:
Creating initial MLflow database tables...

2026/11/28 01:45:34 INFO mlflow.store.db.utils:
Updating database tables

2026/11/28 01:45:38 INFO mlflow.tracking.fluent:
Experiment with name 'BBVA_Sentiment_Analysis' does not exist.
Creating a new experiment.

Successfully registered model 'BBVA_Sentiment_Classifier'.
Created version '1' of model 'BBVA_Sentiment_Classifier'.

Modelo registrado con éxito en MLflow
Run ID: caeb5f9cce72408c94f9f90324193b77

platform linux -- Python 3.13.18, pytest-8.4.2, pluggy-1.7.0
cachedir: .pytest_cache
rootdir: /content

collected 2 items

test_pipeline.py::test_data_integrity   PASSED [ 50%]
test_pipeline.py::test_model_inference  PASSED [100%]
```

__________________________________________________________________________________________________________________________________________________

## Practicas MLOPs

| Práctica MLOps | Tecnología | Implementación actual |
| :--- | :--- | :--- |
| **Experiment Tracking** | MLflow | Registro de experimentos, parámetros y métricas operativas. |
| **Model Registry** | MLflow | Registro centralizado del modelo `BBVA_Sentiment_Classifier`. |
| **Model Versioning** | MLflow | Versionado y recuperación del modelo mediante su identificador. |
| **Model Packaging** | MLflow PyFunc | Encapsulamiento del modelo RoBERTuito mediante `SentimentModelWrapper`. |
| **Data Validation** | Pytest, Pandas | Validación de estructura, columnas obligatorias y valores nulos en los textos. |
| **Automated Testing** | Pytest | Pruebas automatizadas de integridad de datos e inferencia. |
| **Continuous Integration (CI)** | GitHub Actions | Configuración de pruebas ante eventos `push` y `pull_request`. |
| **Reproducibility** | `pip`, `requirements.txt` | Registro de versiones de dependencias y generación reproducible de datos mediante `random.seed(42)`. |
| **Model Evaluation** | Scikit-learn | Evaluación mediante Accuracy, Precision, Recall y F1-Score. |
| **Model Monitoring** | MLflow, Pandas | Monitoreo de volumen, tasa de detractores y confianza promedio. |
| **Performance Benchmarking** | NumPy, Time | Comparación de latencia secuencial frente a procesamiento por lotes. |

__________________________________________________________________________________________________________________________________________________

## GitOps

| Práctica | Tecnología | Implementación actual |
| :--- | :--- | :--- |
| **Configuration as Code** | YAML | Definición declarativa del workflow `mlops_pipeline.yml`. |
| **Continuous Integration (CI)** | GitHub Actions | Configuración de la ejecución automática de pruebas. |
| **Event-Driven Automation** | GitHub Actions | Activación mediante eventos `push` y `pull_request`. |
| **Repository Checkout** | `actions/checkout@v3` | Recuperación del código fuente del repositorio. |
| **Environment Automation** | `actions/setup-python@v4` | Configuración automatizada de Python 3.10. |

__________________________________________________________________________________________________________________________________________________

## Integración continua del modelo 

| Componente | Configuración |
| :--- | :--- |
| **Herramienta de CI** | GitHub Actions |
| **Workflow** | `MLOps Sentiment Pipeline CI` |
| **Archivo de configuración** | `.github/workflows/mlops_pipeline.yml` |
| **Eventos de activación** | `push` y `pull_request` |
| **Ramas monitoreadas** | `main` y `master` |
| **Sistema operativo** | `ubuntu-latest` |
| **Lenguaje** | Python 3.10 |
| **Framework de pruebas** | Pytest |
| **Gestión del modelo** | MLflow |
| **Backend de seguimiento** | SQLite |
| **Job** | `build-and-test` |
| **Caché de dependencias** | `pip` |

_________________________________________________________________________________________________________________________________________________

## Pruebas automatizadas

| Prueba | Tipo | Objetivo |
| :--- | :--- | :--- |
| `test_data_integrity()` | Data Testing | Validar la integridad y estructura del dataset. |
| `test_model_inference()` | Model Testing / Integration Testing | Validar el funcionamiento del modelo registrado en MLflow y sus predicciones. |

__________________________________________________________________________________________________________________________________________________

## Versioandos del modelo 

| Atributo | Valor |
| :--- | :--- |
| **Versión** | V1 |
| **Nombre registrado** | `BBVA_Sentiment_Classifier` |
| **Modelo base** | `pysentimiento/robertuito-sentiment-analysis` |
| **Arquitectura** | RoBERTuito (Transformer) |
| **Framework** | Hugging Face Transformers |
| **Formato** | MLflow PyFunc |
| **Artefacto** | `sentiment_model` |
| **Tipo de modelo** | Preentrenado |
| **Uso** | Inferencia y pruebas automatizadas |
| **URI** | `models:/BBVA_Sentiment_Classifier/1` |

__________________________________________________________________________________________________________________________________________________

## Etapas del monitoreo del modelo

| Etapa | Proceso | Tecnología |
| :---: | :--- | :--- |
| **1** | Recuperación de la versión 1 del modelo. | MLflow Model Registry |
| **2** | Procesamiento de comentarios de clientes. | RoBERTuito |
| **3** | Consolidación de sentimientos y puntuaciones de confianza. | Pandas |
| **4** | Cálculo de indicadores operativos. | Python |
| **5** | Registro de métricas de monitoreo. | MLflow Tracking |
| **6** | Identificación de palancas detractoras. | Pandas |
| **7** | Generación de alertas y recomendaciones. | Reglas de negocio |
| **8** | Auditoría de disparidades por sucursal. | Pandas y NumPy |

__________________________________________________________________________________________________________________________________________________

## Modelo de auditoria implementado 

| Etapa | Proceso | Herramienta |
| :---: | :--- | :--- |
| **1** | Consolidación de predicciones del modelo. | Pandas |
| **2** | Cálculo de métricas operativas. | Python |
| **3** | Registro de métricas de auditoría. | MLflow |
| **4** | Extracción de sucursales desde los comentarios. | Python |
| **5** | Agrupación de registros por sucursal. | Pandas |
| **6** | Cálculo de tasas de negatividad. | Pandas |
| **7** | Evaluación del ratio de disparidad. | Python |
| **8** | Validación del umbral de equidad. | Reglas de negocio |
| **9** | Generación de alertas y recomendaciones. | Python |

__________________________________________________________________________________________________________________________________________________

## Optimización del sistema 

| Estrategia | Tecnología | Objetivo |
| :--- | :--- | :--- |
| **Batch Inference** | Hugging Face Transformers | Procesar múltiples registros por lotes. |
| **Latency Benchmarking** | Time y NumPy | Comparar el rendimiento secuencial frente al procesamiento por lotes. |
| **Pretrained Model Reuse** | RoBERTuito | Aprovechar un modelo preentrenado sin incurrir en entrenamiento propio. |
| **Model Reusability** | MLflow PyFunc | Facilitar la reutilización del modelo registrado. |
| **Automated Testing** | Pytest | Automatizar las validaciones funcionales. |
| **Business Process Optimization** | Python y Pandas | Priorizar acciones correctivas a partir de comentarios negativos. |

_________________________________________________________________________________________________________________________________________________

## ConclusiONES

Con el desarrollo del proyecto **BBVA Neto** se logró integrar prácticas de **MLOps** y **GitOps** que facilitaron automatizar las pruebas, versionar el modelo y reducir los tiempos de procesamiento. Contar con esta estructura hizo mucho más sencillo detectar errores a tiempo, vigilar posibles sesgos y tomar decisiones respaldadas por datos reales.

El trabajo también dejó en evidencia lo necesario que es mantener una supervisión continua sobre cualquier sistema de inteligencia artificial, tanto para asegurar su rendimiento como para garantizar un uso responsable. Si bien la solución aún necesita madurar antes de operar en un entorno productivo real, sienta una base firme para escalar hacia lo que demanda la industria. El aprendizaje principal de esta práctica es que el impacto de la IA no depende solo de qué tan bueno sea el modelo, sino de toda la ingeniería y los procesos que lo sostienen para generar valor tangible al negocio y a sus clientes.

__________________________________________________________________________________________________________________________________________________

## Uso de declaratoria de IA 

| Herramienta utilizada | Etapa de la actividad | Prompt utilizado | Resultado obtenido | Validación o modificación realizada por el estudiante |
| :--- | :--- | :--- | :--- | :--- |
| **Gemini** | Consulta de información | Deberás seleccionar un proyecto de inteligencia artificial chatbot de servicio al cliente. El objetivo de este chatbot es que todos los colaboradores de BBVA puedan resolver sus dudas sobre procesos operativos, normativas institucionales e incidencias que afectan su operativa diaria. | Asistente inteligente conversacional para colaboradores de BBVA, diseñado como punto único de consulta para resolver dudas sobre procesos operativos, normativa institucional e incidencias que impactan la operación diaria. | Validación de contenido |
| **ChatGPT** | Creación de mapas MIRO | Crea un mapa MIRO con la información | Creación de imágenes | Validación |
| **ChatGPT** | Creación de imágenes | Creación de imágenes y mapas de flujo | Creación de imágenes y mapas de flujo | Validación |
| **ChatGPT** | Creación de PPT | Creación de PPT con uso de IA | Creación de PPT | Validación |
| **ChatGPT** | Revisión | Simulación de revisión y retroalimentación del proyecto. | Revisión | Revisión |



_________________________________________________________________________________________________________________________________________________

## Referencias

* Abu, M., Indra, N., Rahman, A., Sapiee, N., y Ahmad, I. (2019). *A study on Image Classification based on Deep Learning and Tensorflow*. International Journal of Engineering Research and Technology, 12(4), 563–569. Recuperado de [https://www.ripublication.com/irph/ijert19/ijertv12n4_16.pdf](https://www.ripublication.com/irph/ijert19/ijertv12n4_16.pdf)
* BBVA México. (2026). *El banco número uno* (recuperado el 31 de mayo de 2026). Recuperado de [https://www.bbva.mx/](https://www.bbva.mx/)
* Brownlee, J. (2019). *How to Classify Photos of Dogs and Cats (with 97% accuracy)*. Recuperado de [https://machinelearningmastery.com/how-to-develop-a-convolutional-neural-network-to-classify-photos-of-dogs-and-cats/](https://machinelearningmastery.com/how-to-develop-a-convolutional-neural-network-to-classify-photos-of-dogs-and-cats/)
* Cazarez. (2026). *Riesgos y beneficios en proyectos de IA* (recuperado el 13 de septiembre de 2026).
* Google. (2025). *Google Suite* (recuperado el 15 de junio de 2025). Recuperado de [https://www.google.com/search?q=historia+Google](https://www.google.com/search?q=historia+Google)
* Interactive Chaos. (2024). *El sistema nervioso* (recuperado el 15 de mayo de 2026). Recuperado de [https://interactivechaos.com/en/node/2268](https://interactivechaos.com/en/node/2268)
* Navarra. (2025). *Neurona biológica y artificial* (recuperado el 15 de mayo de 2026). Recuperado de [https://www.cun.es/diccionario-medico/terminos/neurona](https://www.cun.es/diccionario-medico/terminos/neurona)
* Pino Diez, R. (2022). *Introducción a la Inteligencia Artificial*. Madrid: Oviedo Publicaciones.
* Rouhiainen, L. (2017). *Inteligencia Artificial: 101 cosas que debes saber hoy sobre nuestro futuro*. Madrid: Alienta Editorial.
* SA. (2025). *Inteligencia artificial: definición, historia, usos, peligros* (recuperado el 15 de mayo de 2026). Recuperado de [https://datascientest.com/es/inteligencia-artificial-definicion](https://datascientest.com/es/inteligencia-artificial-definicion)
* Sossa Azuela, H. (2021). *Inteligencia Artificial aplicada*. México: Marcombo.
* TensorFlow. (s.f.). *Clasificación de imágenes*. Recuperado de [https://www.tensorflow.org/tutorials/images/classification](https://www.tensorflow.org/tutorials/images/classification)



