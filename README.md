#### Asistente inteligente para el análisis de sentimientos y la optimización de la experiencia del cliente

**Proyecto Fase III | Gestión de Proyectos de Inteligencia Artificial**
**Institución:** Universidad Tecmilenio
**Tecnologías:** Python · RoBERTuito · Hugging Face · PyTorch · MLflow · Pytest · Google Colab · GitHub
**Caso de uso:** Customer Experience (CX) en el sector financiero.
**Estado del proyecto:** Prueba de concepto funcional de inteligencia artificial con prácticas de MLOps. 

#### 1. Resumen ejecutivo

El presente proyecto tiene como objetivo desarrollar una solución de inteligencia artificial capaz de transformar los comentarios obtenidos mediante encuestas de servicio en información estratégica para mejorar la experiencia del cliente en el sector financiero, utilizando a BBVA como contexto de un caso de estudio académico. 

La solución emplea técnicas de procesamiento de lenguaje natural (NLP) mediante **RoBERTuito**, un modelo de lenguaje especializado en español que permite clasificar los comentarios de los clientes en sentimientos positivos, negativos y neutrales. 

La propuesta incorpora prácticas de *Machine Learning Operations* (MLOps), incluyendo el registro y versionado de modelos mediante **MLflow**, pruebas automatizadas, monitoreo de inferencias, métricas operacionales y generación de recomendaciones de negocio. 

Durante la experimentación se procesaron **200 comentarios sintéticos**, obteniendo los siguientes resultados: 

IndicadorResultado
**Comentarios procesados**
200
**Comentarios negativos identificados**
93
**Tasa de sentimiento negativo**
46.50%
**Confianza promedio del modelo**
92.13%
**Versión registrada del modelo**
1

Estos resultados permiten demostrar la viabilidad de utilizar inteligencia artificial para identificar oportunidades de mejora, priorizar recursos y facilitar la toma de decisiones basada en datos. 

La solución establece las bases para evolucionar hacia una plataforma empresarial escalable, automatizada, sostenible y alineada con los principios de inteligencia artificial responsable. 

#### 2. Problema y oportunidad de negocio

#### 2.1. Contexto del problema

Las instituciones financieras reciben continuamente comentarios de sus clientes a través de encuestas de satisfacción, aplicaciones móviles, sucursales y otros canales de atención. 

El análisis manual de esta información presenta diferentes desafíos: 

* Elevado volumen de información no estructurada.
* Dependencia de procesos manuales de clasificación.
* Demoras en la identificación de problemas recurrentes.
* Dificultad para priorizar incidencias.
* Limitaciones para escalar los procesos de análisis.
* Riesgo de introducir criterios subjetivos en la interpretación de comentarios.
* Dificultad para transformar la retroalimentación en acciones de negocio.

Estas limitaciones pueden afectar la capacidad de respuesta de las organizaciones y, potencialmente, sus indicadores de satisfacción, fidelización y recomendación. 

#### 2.2. Oportunidad de negocio

La inteligencia artificial representa una oportunidad para automatizar la interpretación de comentarios, identificar tendencias de insatisfacción y generar información accionable para los equipos responsables de mejorar la experiencia del cliente. 

El proyecto considera las siguientes palancas de servicio: 

PalancaDescripción
****Servicio al cliente****
Calidad de la atención proporcionada.
****Tiempo de espera****
Demoras durante la prestación del servicio.
****Cajeros automáticos****
Disponibilidad y funcionamiento de los cajeros.
****Aplicación móvil****
Experiencia de uso de los canales digitales.
****Otros****
Retroalimentación relacionada con trámites y servicios adicionales.

**Nota:** Las palancas se encuentran previamente etiquetadas en el conjunto de datos. El modelo identifica el sentimiento asociado con cada comentario, permitiendo consolidar y priorizar las categorías con mayor incidencia negativa. 

#### 2.3. Propuesta de valor

Transformar información textual no estructurada en indicadores y recomendaciones que permitan pasar de un enfoque reactivo de atención al cliente hacia un modelo de gestión preventiva, basado en datos y orientado a la mejora continua. 

#### 3. Objetivos de la solución

#### 3.1. Objetivo general

Desarrollar una solución de inteligencia artificial basada en procesamiento de lenguaje natural y prácticas de MLOps que permita clasificar los sentimientos expresados en encuestas de servicio, identificar palancas críticas de insatisfacción y generar recomendaciones estratégicas para mejorar la experiencia del cliente. 

#### 3.2. Objetivos específicos

* Automatizar la clasificación de sentimientos en comentarios escritos en español.
* Identificar comentarios positivos, negativos y neutrales.
* Implementar un pipeline de inferencia basado en RoBERTuito.
* Gestionar el ciclo de vida y versionado del modelo mediante MLflow.
* Incorporar pruebas automatizadas para validar la integridad de los datos y el funcionamiento del modelo.
* Establecer métricas de monitoreo y mecanismos de trazabilidad.
* Identificar las principales palancas de insatisfacción.
* Generar recomendaciones correctivas basadas en los resultados.
* Establecer las bases para la integración continua y el despliegue de la solución.
* Promover una evolución tecnológica alineada con los principios de *Responsible AI* y eficiencia operativa.

#### 3.3. Alcance

El alcance de esta fase comprende el desarrollo de una prueba de concepto utilizando datos sintéticos, un modelo preentrenado y componentes de gestión del ciclo de vida de inteligencia artificial. 

La integración con sistemas bancarios reales, el procesamiento de información personal de clientes y el despliegue productivo forman parte de una posible evolución posterior. 

#### 4. Arquitectura tecnológica

#### 4.1. Componentes tecnológicos

La arquitectura integra herramientas de procesamiento de lenguaje natural, gestión del ciclo de vida de modelos, validación de software y análisis de datos. 

TecnologíaFunción
****Python****
Lenguaje principal de desarrollo.
****RoBERTuito****
Clasificación de sentimientos en español.
****Hugging Face Transformers****
Carga y utilización del modelo preentrenado.
****PyTorch****
Motor de procesamiento e inferencia.
****Pandas****
Manipulación y análisis de datos.
****MLflow****
Registro, versionado y trazabilidad del modelo y sus métricas.
****Pytest****
Validación automatizada de datos e inferencias.
****Google Colab****
Entorno de desarrollo y experimentación.
****GitHub****
Gestión y versionado del código fuente.
****GitHub Actions****
Tecnología propuesta para la integración continua.

#### 4.2. Arquitectura lógica

El flujo de información se organiza en las siguientes capas: 

Mostrar el código

Ocultar código

Descargar diagrama en formato SVG

ASCII

[ Capa de datos ]
  Generación e ingesta de comentarios sintéticos con etiquetas de sentimiento y palancas de servicio.
        │
        ▼
[ Capa de inteligencia artificial ]
  Procesamiento de lenguaje natural y clasificación mediante RoBERTuito.
        │
        ▼
[ Capa MLOps ]
  Registro, versionado y recuperación del modelo mediante MLflow, con validaciones automatizadas mediante Pytest.
        │
        ▼
[ Capa de inferencia ]
  Procesamiento de comentarios y generación de etiquetas de sentimiento y puntuaciones de confianza.
        │
        ▼
[ Capa de monitoreo y auditoría ]
  Consolidación de métricas operacionales, identificación de comentarios negativos y distribución de incidencias por palanca.
        │
        ▼
[ Capa de inteligencia de negocio ]
  Priorización de oportunidades de mejora y generación de recomendaciones correctivas.

Usa el código con precaución.

Copiar el texto del código en el portapapeles.

#### 4.3. Principios de diseño

La arquitectura se fundamenta en los siguientes principios: 

* **Modularidad:** separación lógica de las etapas del pipeline.
* **Reproducibilidad:** generación controlada de datos y gestión de versiones.
* **Trazabilidad:** seguimiento del modelo y de las métricas mediante MLflow.
* **Escalabilidad:** posibilidad de evolucionar hacia servicios independientes.
* **Automatización:** reducción de actividades manuales de clasificación y monitoreo.
* **Orientación al negocio:** generación de información accionable.
* **Responsabilidad:** reconocimiento de los riesgos y limitaciones del modelo.

#### 4.4. Arquitectura objetivo para producción

Como propuesta de evolución, se plantea incorporar **FastAPI**, **Docker** y **Google Cloud Run** para disponer de un servicio de inferencia independiente. 

Esta arquitectura permitiría integrar mecanismos de escalamiento horizontal, observabilidad, seguridad, gestión de... *(texto cortado en el mensaje original)*
