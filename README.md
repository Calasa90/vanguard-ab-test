# Vanguard A/B Test

## Descripción del proyecto

Este proyecto analiza un test A/B realizado por Vanguard para evaluar si una nueva interfaz digital mejora la experiencia de los clientes y aumenta la tasa de finalización del proceso.

El experimento se desarrolló entre el 15 de marzo y el 20 de junio de 2017 y compara dos grupos:

- **Grupo de control (Control):** clientes que utilizaron el proceso online tradicional de Vanguard.
- **Grupo de prueba (Test):** clientes que utilizaron la nueva interfaz digital.

El objetivo principal es determinar si el nuevo diseño proporciona una mejor experiencia de usuario y consigue una mayor tasa de finalización.

Adicionalmente, se estudiará si la efectividad de la nueva interfaz puede variar en función de las características demográficas, financieras y de comportamiento digital de los clientes.

## Datasets

El proyecto utiliza tres fuentes de información:

| Dataset | Descripción | Registros originales |
|---|---|---:|
| Digital Footprints | Interacciones de los clientes con la plataforma digital | 755.405 |
| Client Profiles | Información demográfica y financiera de los clientes | 70.609 |
| Experiment Roster | Asignación de los clientes a los grupos experimentales | 70.609 |

Digital Footprints se encuentra originalmente dividido en dos archivos, que se han unificado para su análisis.

## Fases del proyecto

- [x] 1. EDA y limpieza de datos
- [x] 2. Integración de datos
- [ ] 3. Métricas de rendimiento
- [ ] 4. Contraste de hipótesis
- [ ] 5. Evaluación del experimento
- [ ] 6. Presentación final
- [ ] 7. Mejora y finalización del proyecto

La fase de visualización mediante Tableau se ha excluido de los requisitos obligatorios por indicación del equipo docente, debido al tiempo disponible para desarrollar el proyecto.

## Estructura del repositorio

- `data/` - Datasets originales utilizados en el proyecto.
- `data/processed/` - Datasets limpios e integrados en formato Parquet.
- `notebooks/` - Notebooks de Jupyter utilizados para el análisis.
- `src/` - Funciones de Python.

## Notebooks

| Notebook | Contenido | Estado |
|---|---|---|
| `01_eda_data_cleaning.ipynb` | Digital Footprints | ✅ Completado |
| `02_eda_client_profiles.ipynb` | Client Profiles | ✅ Completado |
| `03_eda_experiment_clients.ipynb` | Experiment Roster | ✅ Completado |
| `04_data_integration.ipynb` | Data Integration | ✅ Completado |
| `05_performance_metrics.ipynb` | Performance Metrics | ⏳ Pendiente |
| `06_hypothesis_testing.ipynb` | Hypothesis Testing | ⏳ Pendiente |
| `07_experiment_evaluation.ipynb` | Experiment Evaluation | ⏳ Pendiente |

## EDA & Data Cleaning

### Digital Footprints

- Registros originales: 755.405.
- Duplicados exactos eliminados: 10.764 (1,42 %).
- Registros finales: 744.641.
- Clientes únicos: 120.157.
- Sesiones identificadas: 159.112.
- Conversión y validación de fechas.
- Creación de un identificador compuesto de sesión.
- Análisis de secuencias de navegación.
- Identificación de retrocesos, repeticiones y saltos entre etapas.
- Análisis de duración y detección de valores atípicos.
- Creación de un DataFrame resumen por sesión.

### Client Profiles

- Registros originales y finales: 70.609.
- Perfiles sin información: 14.
- Clientes sin edad informada: 15.
- Discrepancias de antigüedad: 46.
- Edades extremas identificadas: 415.
- Saldos atípicos identificados: 8.018.
- Creación de seis indicadores de calidad.
- Optimización de tipos de datos.
- Conservación de los registros y valores nulos originales.

### Experiment Roster

- Registros originales y finales: 70.609.
- Clientes asignados al experimento: 50.500.
- Clientes sin asignación experimental: 20.109.
- Creación de un indicador de asignación experimental.
- Creación de un subconjunto específico para el análisis A/B.

#### Distribución de los grupos experimentales

| Grupo | Clientes | Porcentaje |
|---|---:|---:|
| Test | 26.968 | 53,40 % |
| Control | 23.532 | 46,60 % |
| **Total** | **50.500** | **100 %** |

Los porcentajes se calculan sobre la población con asignación experimental.

## Data Integration

### Validación de claves

- Compatibilidad de los tipos de datos de los identificadores.
- Ausencia de duplicados en las claves de cliente y sesión.
- Coincidencia completa entre Client Profiles y Experiment Roster.
- Conservación del identificador compuesto `session_id`.

### Cobertura de los datasets

| Indicador | Clientes |
|---|---:|
| Clientes con actividad digital | 120.157 |
| Clientes con registro de perfil asociado | 70.609 |
| Clientes con actividad digital sin perfil asociado | 49.548 |
| Clientes con perfil sin actividad digital | 0 |
| Clientes asignados al experimento | 50.500 |
| Clientes asignados con actividad digital | 50.500 |
| Clientes asignados sin actividad digital | 0 |

La cobertura de la población experimental es del 100 %.

### Relaciones entre datasets

Se realizaron tres integraciones principales:

- Client Profiles y Experiment Roster: relación 1:1.
- Digital Footprints y datos consolidados de clientes: relación N:1.
- Session Summary y datos consolidados de clientes: relación N:1.

Se utilizaron LEFT JOIN y validaciones de cardinalidad para preservar los registros y evitar duplicaciones.

### Resultados de la integración

| Dataset integrado | Registros | Variables |
|---|---:|---:|
| Clients | 70.609 | 17 |
| Sessions Integrated | 159.112 | 34 |
| Digital Footprints Integrated | 744.641 | 30 |

No se produjeron pérdidas ni incrementos de registros durante las integraciones.

## Población experimental

Se seleccionaron exclusivamente los clientes asignados a los grupos Test y Control, manteniendo separados los tres niveles de granularidad del análisis.

### Distribución experimental

| Granularidad | Test | Control | Total |
|---|---:|---:|---:|
| Clientes | 26.968 | 23.532 | 50.500 |
| Sesiones | 37.204 | 32.243 | 69.447 |
| Interacciones | 176.699 | 140.536 | 317.235 |

### Distribución porcentual

| Granularidad | Test | Control |
|---|---:|---:|
| Clientes | 53,40 % | 46,60 % |
| Sesiones | 53,57 % | 46,43 % |
| Interacciones | 55,70 % | 44,30 % |

### Observaciones preliminares

El grupo Test presenta una mayor proporción de interacciones digitales respecto a su proporción de clientes.

Esta diferencia será investigada durante la fase de métricas de rendimiento para determinar si está relacionada con una mayor participación, una mejora de la finalización o posibles dificultades de navegación.

Todavía no se dispone de evidencia suficiente para concluir que la nueva interfaz mejora la experiencia de usuario.

### Validación final

- Clientes experimentales únicos: 50.500.
- Clientes duplicados: 0.
- Sesiones duplicadas: 0.
- Clientes sin sesiones: 0.
- Clientes sin interacciones: 0.
- Interacciones con sesiones no identificadas: 0.
- Asignaciones experimentales nulas: 0.
- Interacciones contabilizadas en las sesiones: 317.235.

## Processed Datasets

Los datasets procesados se generan en formato Parquet para preservar los tipos de datos, los valores nulos y los indicadores creados durante el análisis.

### Datasets limpios

| Archivo | Registros |
|---|---:|
| `digital_footprints_clean.parquet` | 744.641 |
| `session_summary.parquet` | 159.112 |
| `client_profiles_clean.parquet` | 70.609 |
| `experiment_roster_clean.parquet` | 70.609 |
| `experiment_assigned.parquet` | 50.500 |

### Datasets experimentales integrados

| Archivo | Registros | Granularidad |
|---|---:|---|
| `clients_ab.parquet` | 50.500 | Cliente |
| `sessions_ab.parquet` | 69.447 | Sesión |
| `digital_footprints_ab.parquet` | 317.235 | Interacción |

Estos tres últimos archivos constituyen la base para las siguientes fases del análisis A/B.

## Research Questions

### Rendimiento de la nueva interfaz

- ¿La nueva interfaz aumenta la tasa de finalización del proceso?
- ¿La mejora alcanza el umbral mínimo del 5 % planteado en el proyecto?
- ¿La nueva interfaz reduce el tiempo necesario para completar el proceso?
- ¿La nueva interfaz reduce los retrocesos durante la navegación?

### Segmentación de clientes

Como posibles líneas adicionales de investigación, se estudiarán las siguientes preguntas:

- ¿La efectividad de la nueva interfaz varía según la edad del cliente?
- ¿La antigüedad como cliente está relacionada con la adaptación a la nueva interfaz?
- ¿La actividad digital previa influye en la efectividad de la nueva interfaz?
- ¿Existen diferencias de rendimiento según el saldo o el número de cuentas del cliente?
- ¿El uso previo del servicio telefónico está relacionado con las dificultades de navegación?

### Evaluación del experimento

- ¿Los grupos Test y Control presentan características comparables?
- ¿Existen posibles desequilibrios o sesgos en la población experimental?
- ¿Qué limitaciones presentan los datos y el diseño experimental?
- ¿Existe evidencia suficiente para recomendar la implementación de la nueva interfaz?

Las preguntas definitivas, las hipótesis estadísticas y los criterios de evaluación se establecerán antes de realizar los contrastes correspondientes.

## Decisiones metodológicas

Durante las fases de exploración, limpieza e integración se han establecido los siguientes criterios:

- Preservar los datasets originales.
- Eliminar únicamente duplicados exactos de Digital Footprints.
- Conservar los valores nulos cuando no exista una justificación para imputarlos.
- Identificar los valores atípicos mediante indicadores, sin eliminarlos automáticamente.
- Evitar modificaciones artificiales en la distribución de los grupos experimentales.
- Diferenciar entre clientes, sesiones e interacciones.
- Utilizar validaciones de cardinalidad durante las integraciones.
- Conservar los registros sin asignación experimental en los datasets completos.
- Generar subconjuntos específicos para el análisis A/B.
- Utilizar Parquet para preservar los tipos de datos y facilitar la reutilización de los datasets.
- Documentar las decisiones de limpieza e integración para garantizar la trazabilidad del análisis.

## Tecnologías y herramientas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- PyArrow
- Apache Parquet
- Jupyter Notebook
- Visual Studio Code
- Git & GitHub

## Estado actual

🚧 Proyecto en desarrollo.

### Fases completadas

- ✅ EDA & Data Cleaning
- ✅ Data Integration

Se ha completado la exploración, limpieza, integración y validación de los datasets, obteniendo una población experimental de 50.500 clientes, 69.447 sesiones y 317.235 interacciones.

### Próxima fase

🔄 Performance Metrics

- Definición de los criterios de finalización del proceso.
- Definición de las sesiones válidas para cada métrica.
- Cálculo de la tasa de finalización.
- Análisis de los tiempos de navegación.
- Análisis de retrocesos y posibles dificultades de navegación.
- Comparación de los indicadores entre Test y Control.
- Preparación de los datos para el contraste de hipótesis.

## Recursos del proyecto

- Fuente de los datasets: pendiente de incorporar.
- Kanban Board: pendiente de incorporar.
- Presentación final: pendiente de elaboración.

## Contexto académico

Proyecto desarrollado como parte del Bootcamp de Data Analytics de Ironhack.

