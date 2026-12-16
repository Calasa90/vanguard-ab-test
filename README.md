# Vanguard A/B Test

## Descripción del proyecto

Este proyecto analiza un test A/B realizado por Vanguard para evaluar si una nueva interfaz digital mejora la experiencia de los clientes y aumenta la tasa de finalización del proceso.

El experimento se desarrolló entre el 15 de marzo y el 20 de junio de 2017 y compara dos grupos:

- **Grupo de control (Control):** clientes que utilizaron el proceso online tradicional de Vanguard.
- **Grupo de prueba (Test):** clientes que utilizaron la nueva interfaz digital.

El objetivo principal es determinar si el nuevo diseño proporciona una mejor experiencia de usuario y consigue una mayor tasa de finalización.

Adicionalmente, se estudia si la efectividad de la nueva interfaz puede variar en función de las características demográficas, financieras y de comportamiento digital de los clientes.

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
- [x] 3. Métricas de rendimiento
- [ ] 4. Contraste de hipótesis
- [ ] 5. Evaluación del experimento
- [ ] 6. Presentación final
- [ ] 7. Mejora y finalización del proyecto

La fase de visualización mediante Tableau se ha excluido de los requisitos obligatorios por indicación del equipo docente, debido al tiempo disponible para desarrollar el proyecto.

## Estructura del repositorio

- `data/` - Datasets originales utilizados en el proyecto.
- `data/processed/` - Datasets limpios, integrados y analíticos en formato Parquet.
- `data/results/` - Tablas de resultados en formato CSV.
- `notebooks/` - Notebooks de Jupyter utilizados para el análisis.
- `src/` - Funciones reutilizables de Python, pendientes de consolidación.

## Notebooks

| Notebook | Contenido | Estado |
|---|---|---|
| `01_eda_data_cleaning.ipynb` | Digital Footprints | ✅ Completado |
| `02_eda_client_profiles.ipynb` | Client Profiles | ✅ Completado |
| `03_eda_experiment_clients.ipynb` | Experiment Roster | ✅ Completado |
| `04_data_integration.ipynb` | Data Integration | ✅ Completado |
| `05_performance_metrics.ipynb` | Performance Metrics | ✅ Completado |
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

El análisis de rendimiento permite estudiar esta diferencia mediante indicadores de finalización, tiempo y comportamiento durante la navegación.

### Validación final de la integración

- Clientes experimentales únicos: 50.500.
- Clientes duplicados: 0.
- Sesiones duplicadas: 0.
- Clientes sin sesiones: 0.
- Clientes sin interacciones: 0.
- Interacciones con sesiones no identificadas: 0.
- Asignaciones experimentales nulas: 0.
- Interacciones contabilizadas en las sesiones: 317.235.

## Performance Metrics

Se han definido y calculado los principales indicadores de rendimiento para comparar la interfaz tradicional con la nueva interfaz digital.

### Completion Rate

Se han analizado diferentes definiciones de finalización a nivel de sesión y cliente.

Una finalización válida requiere un evento `confirm` posterior a un evento `start` dentro de la misma sesión.

| Indicador | Control | Test |
|---|---:|---:|
| Sesiones totales | 32.243 | 37.204 |
| Sesiones con start | 30.962 | 33.219 |
| Sesiones con finalización válida | 14.925 | 17.941 |
| Clientes con finalización válida | 14.904 | 17.893 |
| Session Completion Rate | 48,20 % | 54,01 % |
| Started Client Completion Rate | 63,70 % | 67,07 % |
| Overall Client Completion Rate | 63,34 % | 66,35 % |

La tasa de finalización por sesión se calcula sobre las sesiones con registro de inicio.

La tasa global de finalización por cliente se calcula sobre todos los clientes asignados a cada grupo experimental.

#### Principales resultados

- Mejora de aproximadamente 5,80 puntos porcentuales en la tasa de finalización por sesión.
- Mejora de 3,01 puntos porcentuales en la tasa global de finalización por cliente.
- Mejora relativa de aproximadamente 4,76 % en la tasa global de finalización por cliente.

También se ha realizado un análisis de sensibilidad utilizando la presencia de `confirm` como definición alternativa de finalización.

La magnitud de la mejora depende de la definición utilizada y de la unidad de análisis.

### Time Spent

Se ha analizado el tiempo transcurrido entre el primer registro de inicio y la primera confirmación posterior válida.

| Indicador | Control | Test |
|---|---:|---:|
| Mean Completion Time | 6,52 min | 6,24 min |
| Median Completion Time | 4,52 min | 3,95 min |

#### Principales resultados

- Reducción del tiempo medio: 4,23 %.
- Reducción del tiempo mediano: 12,55 %.
- Ahorro mediano de aproximadamente 34 segundos.
- Step 3 presenta el mayor ahorro medio de tiempo entre las transiciones consecutivas hacia delante.
- Step 1 presenta un incremento del tiempo de navegación.

Se ha realizado un análisis de sensibilidad mediante la identificación de valores atípicos utilizando el método IQR.

Los resultados mantienen una dirección favorable para Test tanto con los datos completos como con los datos filtrados.

### Error Rate & Navigation

Los retrocesos entre etapas se utilizan como indicador indirecto de posibles dificultades durante la navegación.

| Indicador | Control | Test |
|---|---:|---:|
| Backward Transition Rate | 8,85 % | 11,64 % |
| Session Backward Rate | 24,54 % | 31,67 % |
| Client Backward Rate | 29,09 % | 35,41 % |

Las tasas de retrocesos por sesión y cliente se calculan sobre las observaciones con transiciones disponibles.

#### Principales resultados

- Incremento de 2,79 puntos porcentuales en la tasa de transiciones hacia atrás.
- Incremento relativo del 31,52 %.
- Step 1 y Step 2 presentan los principales incrementos en la proporción de retrocesos.
- Step 3 presenta una reducción en la proporción de retrocesos.

Los retrocesos no constituyen necesariamente errores técnicos, ya que también pueden corresponder a revisiones, correcciones o reinicios del proceso.

### Additional Performance Indicators

| Indicador | Control | Test |
|---|---:|---:|
| Sessions per Client | 1,37 | 1,38 |
| Interactions per Client | 5,97 | 6,55 |
| Interactions per Session | 4,36 | 4,75 |
| Forward Transition Rate | 78,17 % | 74,14 % |
| Repeated Transition Rate | 12,63 % | 13,63 % |
| Skipped Transition Rate | 0,36 % | 0,59 % |

El grupo Test presenta un número similar de sesiones por cliente, pero una mayor cantidad de interacciones por sesión.

La distribución de las transiciones muestra una navegación menos lineal en la nueva interfaz.

Una mayor cantidad de interacciones no implica necesariamente una peor experiencia de usuario.

## Customer Segmentation

Se ha realizado un análisis exploratorio del rendimiento según seis dimensiones:

| Dimensión | Criterio de segmentación |
|---|---|
| Age | Rangos de edad |
| Client Tenure | Rangos de antigüedad |
| Account Balance | Cuartiles del saldo |
| Number of Accounts | Número de cuentas |
| Previous Digital Activity | Accesos durante los seis meses anteriores |
| Previous Phone Activity | Llamadas durante los seis meses anteriores |

Para cada dimensión se han comparado los siguientes indicadores:

- Tasa de finalización por cliente.
- Tiempo medio de finalización por cliente.
- Proporción de clientes con retrocesos.

### Age Segmentation

| Edad | Completion Control | Completion Test |
|---|---:|---:|
| 18-29 | 65,45 % | 71,68 % |
| 30-44 | 65,23 % | 67,79 % |
| 45-59 | 65,01 % | 66,43 % |
| 60-74 | 59,31 % | 62,33 % |
| 75-90 | 44,63 % | 48,51 % |

### Principales hallazgos

- La tasa de finalización mejora en todos los segmentos de edad analizados.
- Los clientes de 18 a 29 años presentan una mejora de 6,23 puntos porcentuales en la tasa de finalización.
- El incremento de retrocesos es progresivamente mayor conforme aumenta la edad.
- Los clientes de 75 a 90 años presentan un incremento del tiempo medio de finalización.
- Se observan diferencias en el rendimiento según la antigüedad, el número de cuentas y la actividad previa de los clientes.

Estos resultados permiten identificar perfiles prioritarios para investigar posibles dificultades de usabilidad.

La segmentación tiene carácter exploratorio. Las diferencias observadas deberán evaluarse mediante contrastes estadísticos antes de concluir que las características de los clientes modifican el efecto de la nueva interfaz.

## Performance Summary

| KPI | Control | Test | Resultado descriptivo |
|---|---:|---:|---|
| Session Completion Rate | 48,20 % | 54,01 % | Favorable |
| Overall Client Completion Rate | 63,34 % | 66,35 % | Favorable |
| Mean Completion Time | 6,52 min | 6,24 min | Favorable |
| Median Completion Time | 4,52 min | 3,95 min | Favorable |
| Backward Transition Rate | 8,85 % | 11,64 % | Posible dificultad |
| Session Backward Rate | 24,54 % | 31,67 % | Posible dificultad |
| Client Backward Rate | 29,09 % | 35,41 % | Posible dificultad |
| Sessions per Client | 1,37 | 1,38 | Estable |
| Interactions per Client | 5,97 | 6,55 | Mayor actividad |
| Interactions per Session | 4,36 | 4,75 | Mayor actividad |
| Forward Transition Rate | 78,17 % | 74,14 % | Menor proporción de avances |
| Repeated Transition Rate | 12,63 % | 13,63 % | Mayor repetición |
| Skipped Transition Rate | 0,36 % | 0,59 % | Mayor proporción de saltos |

### Preliminary Business Conclusion

La nueva interfaz presenta mejores tasas de finalización y menores tiempos entre las sesiones completadas.

Sin embargo, también presenta una mayor proporción de retrocesos, repeticiones y saltos entre etapas.

Los resultados sugieren oportunidades de mejora en el diseño, especialmente en las primeras etapas del proceso y para determinados perfiles de clientes.

Todavía no se dispone de evidencia estadística suficiente para recomendar una implementación definitiva.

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

### Performance Datasets

| Archivo | Registros | Granularidad |
|---|---:|---|
| `client_performance_ab.parquet` | 50.500 | Cliente |
| `session_performance_ab.parquet` | 69.447 | Sesión |
| `time_to_completion_ab.parquet` | 32.866 | Sesión completada |

Estos últimos datasets constituyen la base para los contrastes de hipótesis y la evaluación del experimento.

### Validación de los datasets de rendimiento

| Indicador | Resultado |
|---|---:|
| Clientes experimentales | 50.500 |
| Sesiones experimentales | 69.447 |
| Interacciones | 317.235 |
| Clientes con finalización válida | 32.797 |
| Sesiones con finalización válida | 32.866 |
| Registros de tiempo de finalización | 32.866 |
| Clientes duplicados | 0 |
| Sesiones duplicadas | 0 |
| Asignaciones experimentales nulas | 0 |
| Indicadores de finalización nulos | 0 |
| Indicadores de confirmación nulos | 0 |
| Indicadores de retrocesos nulos | 0 |
| Registros de finalización inconsistentes | 0 |
| Tiempos de finalización inconsistentes | 0 |

## Results

Las tablas de resultados se almacenan en formato CSV dentro de `data/results/`.

| Archivo | Contenido |
|---|---|
| `performance_summary.csv` | Resumen general de KPIs |
| `step_time_comparison.csv` | Comparación de tiempos por etapa |
| `backward_route_comparison.csv` | Comparación de rutas de retroceso |
| `segmentation_age_group.csv` | Segmentación por edad |
| `segmentation_tenure_group.csv` | Segmentación por antigüedad |
| `segmentation_balance_group.csv` | Segmentación por saldo |
| `segmentation_accounts_group.csv` | Segmentación por número de cuentas |
| `segmentation_digital_activity_group.csv` | Segmentación por actividad digital |
| `segmentation_phone_activity_group.csv` | Segmentación por actividad telefónica |

Estas tablas permiten reutilizar los resultados durante la elaboración de visualizaciones, documentación y presentación final.

## Research Questions

### Rendimiento de la nueva interfaz

- ¿La nueva interfaz aumenta la tasa de finalización del proceso?
- ¿La mejora alcanza el umbral mínimo del 5 % planteado en el proyecto?
- ¿La nueva interfaz reduce el tiempo necesario para completar el proceso?
- ¿La nueva interfaz reduce los retrocesos durante la navegación?

### Segmentación de clientes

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

Las hipótesis estadísticas y los criterios de evaluación se documentarán antes de realizar los contrastes correspondientes.

Las hipótesis derivadas de los resultados exploratorios se identificarán como tales.

## Decisiones metodológicas

### Data Cleaning & Integration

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

### Performance Metrics

- Diferenciar las tasas de finalización por sesión y cliente.
- Utilizar el cliente como unidad principal para los contrastes estadísticos, al ser la unidad de asignación experimental.
- Definir una finalización válida mediante una confirmación posterior al inicio.
- Conservar definiciones alternativas de finalización para realizar análisis de sensibilidad.
- Calcular el tiempo de finalización únicamente cuando existe una finalización válida.
- Conservar los valores atípicos en el análisis principal.
- Utilizar el método IQR como análisis complementario de sensibilidad.
- Interpretar los retrocesos como posibles dificultades de navegación, no como errores técnicos confirmados.
- Aplicar criterios comunes de segmentación a los grupos Control y Test.
- Diferenciar los resultados descriptivos de los resultados estadísticamente significativos.

## Limitaciones del análisis

- Las sesiones de un mismo cliente no son necesariamente independientes.
- Existen diferencias entre los grupos en la proporción de sesiones sin registro de inicio.
- Una confirmación posterior al inicio no garantiza que todas las etapas intermedias estén registradas.
- Los tiempos registrados representan tiempo transcurrido, no necesariamente tiempo de actividad efectiva.
- El análisis de tiempos se limita a los clientes o sesiones con finalización válida.
- Los retrocesos pueden corresponder a diferentes comportamientos y no necesariamente a errores.
- Algunos segmentos presentan pocos registros o valores ausentes.
- Las características utilizadas para segmentar pueden estar relacionadas entre sí.
- La segmentación tiene carácter exploratorio.
- Los resultados descriptivos no permiten establecer por sí solos significación estadística ni causalidad.

## Tecnologías y herramientas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- PyArrow
- Apache Parquet
- CSV
- Jupyter Notebook
- Visual Studio Code
- Git & GitHub

## Estado actual

🚧 Proyecto en desarrollo.

### Fases completadas

- ✅ EDA & Data Cleaning
- ✅ Data Integration
- ✅ Performance Metrics
- ✅ Customer Segmentation
- ✅ Performance Data Export

Se ha completado la exploración, limpieza, integración y análisis descriptivo de los datasets, obteniendo una población experimental de 50.500 clientes, 69.447 sesiones y 317.235 interacciones.

Se han calculado los principales indicadores de rendimiento, realizado análisis de sensibilidad y estudiado seis dimensiones de segmentación.

### Próxima fase

🔄 Hypothesis Testing

- Definición de hipótesis nulas y alternativas.
- Selección de pruebas estadísticas.
- Evaluación de la tasa de finalización.
- Evaluación del umbral mínimo de mejora.
- Contraste de diferencias en los tiempos de finalización.
- Contraste de diferencias en los retrocesos.
- Evaluación de posibles diferencias entre segmentos.
- Cálculo de intervalos de confianza y tamaños del efecto.
- Interpretación estadística y empresarial de los resultados.

### Fases posteriores

- Experiment Evaluation.
- Final Business Recommendations.
- Presentación final.
- Consolidación de funciones reutilizables.
- Documentación de dependencias.
- Validación final de reproducibilidad.

## Recursos del proyecto

- Fuente de los datasets: pendiente de incorporar.
- Kanban Board: pendiente de incorporar.
- Presentación final: pendiente de elaboración.

## Contexto académico

Proyecto desarrollado como parte del Bootcamp de Data Analytics de Ironhack.
