# Vanguard A/B Test

## Descripción del proyecto

Este proyecto analiza un test A/B realizado por Vanguard para evaluar si una nueva interfaz digital mejora la experiencia de los clientes y aumenta la tasa de finalización del proceso.

El experimento se desarrolló entre el 15 de marzo y el 20 de junio de 2017 y compara dos grupos:

- **Grupo de control (Control):** clientes que utilizaron el proceso online tradicional de Vanguard.
- **Grupo de prueba (Test):** clientes que utilizaron la nueva interfaz digital.

El objetivo principal es determinar si el nuevo diseño proporciona una mejor experiencia de usuario y consigue una mayor tasa de finalización.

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
- [ ] 2. Integración de datos
- [ ] 3. Métricas de rendimiento
- [ ] 4. Contraste de hipótesis
- [ ] 5. Evaluación del experimento
- [ ] 6. Tableau
- [ ] 7. Mejora y finalización del proyecto

## Estructura del repositorio

- `data/` - Datasets utilizados en el proyecto.
- `notebooks/` - Notebooks de Jupyter utilizados para el análisis.
- `src/` - Funciones de Python.
- `tableau/` - Archivos y visualizaciones de Tableau.

## Notebooks

| Notebook | Contenido | Estado |
|---|---|---|
| `01_eda_data_cleaning.ipynb` | Digital Footprints | ✅ Completado |
| `02_eda_client_profiles.ipynb` | Client Profiles | ✅ Completado |
| `03_eda_experiment_clients.ipynb` | Experiment Roster | ✅ Completado |
| `04_data_integration.ipynb` | Data Integration | ⏳ Pendiente |
| `05_performance_metrics.ipynb` | Performance Metrics | ⏳ Pendiente |
| `06_hypothesis_testing.ipynb` | Hypothesis Testing | ⏳ Pendiente |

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

## Decisiones metodológicas

Durante la fase de exploración y limpieza se han establecido los siguientes criterios:

- Preservar los datasets originales.
- Eliminar únicamente duplicados exactos de Digital Footprints.
- Conservar los valores nulos cuando no exista una justificación para imputarlos.
- Identificar los valores atípicos mediante indicadores, sin eliminarlos automáticamente.
- Evitar modificaciones artificiales en la distribución de los grupos experimentales.
- Diferenciar entre clientes, sesiones e interacciones.
- Documentar las decisiones de limpieza para garantizar la trazabilidad del análisis.
- Validar la integridad de los datasets antes de su integración.

## Tecnologías y herramientas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code
- Git & GitHub
- Tableau (previsto)

## Estado actual

🚧 Proyecto en desarrollo.

### Fase completada

✅ EDA & Data Cleaning

Se ha completado la exploración, limpieza y validación de los tres datasets originales.

### Próxima fase

🔄 Data Integration

- Exportación de los datasets limpios.
- Validación de identificadores entre datasets.
- Integración de Client Profiles y Experiment Roster.
- Integración con Digital Footprints.
- Identificación de la población experimental con actividad digital registrada.
- Preparación de los datasets para el cálculo de métricas de rendimiento.

## Recursos del proyecto

- Fuente de los datasets: pendiente de incorporar.
- Kanban Board: pendiente de incorporar.
- Presentación final: pendiente de elaboración.

## Contexto académico

Proyecto desarrollado como parte del Bootcamp de Data Analytics de Ironhack.
