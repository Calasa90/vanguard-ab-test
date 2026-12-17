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
- [x] 4. Contraste de hipótesis
- [x] 5. Evaluación del experimento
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
| `06_hypothesis_testing.ipynb` | Hypothesis Testing | ✅ Completado |
| `07_experiment_evaluation.ipynb` | Experiment Evaluation & Business Recommendations | ✅ Completado |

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

La segmentación tiene carácter exploratorio. Los contrastes de interacción posteriores se limitan a edad, antigüedad y actividad digital previa; las demás dimensiones permanecen como análisis descriptivos.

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

Los contrastes posteriores confirman mejoras en finalización y tiempo, pero no demuestran que se supere el umbral mínimo de mejora. La evaluación definitiva se desarrolla en el notebook 07 y recomienda optimizar y volver a evaluar la interfaz.

## Hypothesis Testing

Se han evaluado cinco bloques de hipótesis mediante ocho contrastes principales sobre la población experimental de 50.500 clientes. Se utiliza un nivel de significación de 0,05, el cliente como unidad de análisis y la corrección conjunta de Holm.

| Contraste | Método | P-value original | P-value ajustado | Decisión ajustada |
|---|---|---:|---:|---|
| H01 - Completion Rate | Z de proporciones | 7,15e-13 | 5,72e-12 | Rechazar H0 |
| H02 - Relative Threshold | Wald unilateral | 0,636471 | 1 | No rechazar H0 |
| H02 - Absolute Threshold | Wald unilateral | 0,999998 | 1 | No rechazar H0 |
| H03 - Completion Time | t de Welch | 0,000382 | 0,002677 | Rechazar H0 |
| H04 - Backward Navigation | Z de proporciones | 1 | 1 | No rechazar H0 |
| H05 - Age Group | Likelihood Ratio Test | 0,003404 | 0,020424 | Rechazar H0 |
| H05 - Tenure Group | Likelihood Ratio Test | 0,720482 | 1 | No rechazar H0 |
| H05 - Digital Activity | Likelihood Ratio Test | 0,756207 | 1 | No rechazar H0 |

### H01 - Completion Rate

La tasa global de finalización aumenta del 63,34 % al 66,35 %: +3,014 pp y +4,759 % relativo. El IC bilateral del 95 % de la diferencia es [2,179; 3,849] pp. Equivale a aproximadamente 30 finalizaciones adicionales por cada 1.000 clientes. La mejora mantiene su significación tras Holm.

### H02 - Cost-Effectiveness Threshold

Se evalúan dos interpretaciones del umbral de trabajo del 5 %: mejora relativa del 5 % y mejora absoluta de 5 pp. Ninguna queda demostrada. El IC del 95 % de la mejora relativa es [3,415; 6,120] %, mientras que el intervalo absoluto queda por debajo de 5 pp. La interpretación exacta del umbral debe confirmarse con el equipo docente. No se dispone de costes ni beneficios monetarios para calcular la rentabilidad real.

### H03 - Completion Time

Entre clientes con finalización válida, el tiempo medio por cliente pasa de 6,5208 a 6,2471 minutos. El ahorro medio es de 16,43 segundos (4,20 %), con IC del 95 % [6,86; 25,99] segundos. El resultado mantiene su significación tras Holm. Es una comparación condicionada a la finalización, no una estimación del efecto temporal para todos los clientes.

### H04 - Backward Navigation

Sobre todos los clientes asignados, la proporción con al menos un retroceso aumenta del 26,10 % al 33,41 % (+7,313 pp; +28,02 % relativo). El contraste unilateral de reducción no permite rechazar H0. El IC bilateral sin ajustar del 95 % [6,517; 8,107] pp aporta evidencia de aumento, no de equivalencia. Los retrocesos son un indicador indirecto de fricción.

### H05 - Customer Segmentation

Se comparan modelos de regresión logística con y sin interacción entre la interfaz y cada dimensión seleccionada. Los modelos de las tres comparaciones convergen. Se excluyen los valores ausentes por variable y las categorías vacías.

| Dimensión | Clientes | Estadístico LR | Grados de libertad | P-value ajustado |
|---|---:|---:|---:|---:|
| Edad | 50.390 | 15,7298 | 4 | 0,020424 |
| Antigüedad | 50.488 | 1,3365 | 3 | 1 |
| Actividad digital | 50.488 | 0,5589 | 2 | 1 |

Solo la edad presenta evidencia de interacción sobre las odds de finalización. No se encuentra evidencia suficiente de interacción para las otras dos dimensiones.

| Edad | Mejora absoluta (pp) | Mejora relativa (%) |
|---|---:|---:|
| 18-29 | 6,23 | 9,52 |
| 30-44 | 2,56 | 3,92 |
| 45-59 | 1,42 | 2,18 |
| 60-74 | 3,03 | 5,10 |
| 75-90 | 3,88 | 8,69 |

Las mejoras por segmento son descriptivas, no contrastes individuales. El grupo de mayor edad sigue presentando la menor tasa de finalización y constituye un perfil prioritario para investigar accesibilidad.

### Sensitivity Analysis

| Métrica alternativa | Control | Test | Diferencia Test - Control | P-value unilateral |
|---|---:|---:|---:|---:|
| Cualquier confirmación por cliente | 65,59 % | 69,29 % | +3,71 pp | 3,51e-19 |
| Tiempo medio por cliente sin sesiones outlier | 4,9984 min | 4,5558 min | -26,56 s | 4,68e-39 |
| Clientes con retrocesos entre quienes tienen transiciones | 29,09 % | 35,41 % | +6,33 pp | 1 |

Las tres comparaciones mantienen la dirección de los resultados principales. Los contrastes de sensibilidad son complementarios y no forman parte de la corrección Holm de los ocho contrastes principales.

### Validación y conclusión estadística

- 50.500 clientes únicos, sin duplicados.
- Cinco bloques de hipótesis, ocho contrastes principales y tres de sensibilidad.
- Tres contrastes significativos después de Holm.
- Ningún p-value ausente o fuera del intervalo [0, 1].
- Cuatro archivos de resultados exportados.

La nueva interfaz mejora la finalización y reduce el tiempo entre quienes completan, pero aumenta los retrocesos observados y no demuestra superar el umbral mínimo. La edad merece atención especial. La evaluación del diseño experimental y la recomendación de implementación se desarrollan en el notebook 07.

## Experiment Evaluation & Business Recommendations

El notebook 07 integra los resultados descriptivos y estadísticos para evaluar el diseño experimental, la experiencia del cliente y las implicaciones empresariales del rediseño.

### Experiment Design Evaluation

Los grupos Control (23.532 clientes) y Test (26.968 clientes) presentan tamaños diferentes. No se conoce la proporción de asignación prevista, por lo que esta diferencia no demuestra por sí sola un sesgo de asignación.

Se evalúa el equilibrio de seis variables numéricas mediante la diferencia de medias estandarizada (SMD), utilizando 0,10 como referencia orientativa.

| Variable | SMD absoluta Control vs Test | SMD absoluta participantes vs no participantes |
|---|---:|---:|
| Edad | 0,0216 | 0,1983 |
| Antigüedad en meses | 0,0147 | 0,0104 |
| Número de cuentas | 0,0187 | 0,0062 |
| Saldo | 0,0039 | 0,0241 |
| Llamadas | 0,0308 | 0,4636 |
| Accesos digitales | 0,0296 | 0,9115 |

Las seis variables presentan un equilibrio favorable entre Control y Test. Las distribuciones de género y los indicadores de calidad también muestran diferencias reducidas. Esto favorece la comparabilidad observada, pero no permite verificar el mecanismo de aleatorización.

### Population Representativeness

| Población de referencia | Clientes | Porcentaje |
|---|---:|---:|
| Experimental | 50.500 | 71,52 % |
| No experimental | 20.109 | 28,48 % |
| Total | 70.609 | 100 % |

Los participantes presentan una edad media superior (47,32 frente a 44,24 años), menos llamadas (3,09 frente a 4,11) y más accesos digitales (6,13 frente a 4,15). Las diferencias de actividad digital y telefónica son especialmente relevantes.

El buen equilibrio interno no garantiza la representatividad respecto a los perfiles disponibles ni al conjunto de clientes de Vanguard.

### Navigation Data Quality

| Indicador | Control | Test |
|---|---:|---:|
| Sesiones sin inicio registrado | 1.281 | 3.985 |
| Proporción sobre todas las sesiones | 3,97 % | 10,71 % |
| Sesiones con confirmación sin inicio | 1.146 | 3.830 |
| Proporción sobre todas las sesiones | 3,55 % | 10,29 % |

La diferencia en los registros de inicio puede afectar a la definición estricta de finalización. No es posible determinar si se debe al registro de eventos, al comportamiento de los usuarios o al diseño de la interfaz. Los análisis de sensibilidad mantienen la dirección favorable de la mejora de finalización.

### Performance & Statistical Results Review

| Indicador principal | Resultado Test frente a Control | Interpretación |
|---|---:|---|
| Finalización por cliente | +3,01 pp (+4,76 % relativo) | Mejora significativa tras Holm |
| Tiempo medio por cliente que completa | -16,43 s | Mejora significativa tras Holm |
| Clientes con retrocesos (todos los asignados) | +7,31 pp | Aumento observado; no se demuestra una reducción |
| Umbral relativo del 5 % | No demostrado | Mejora próxima al objetivo de trabajo |
| Umbral absoluto de 5 pp | No demostrado | Mejora observada inferior al objetivo |
| Interacción con edad | p ajustado = 0,020424 | Evidencia de interacción sobre las odds de finalización |

### Customer Experience Evaluation

| Etapa | Ahorro medio en transiciones consecutivas hacia delante | Variación de la tasa de retrocesos (Test - Control) |
|---|---:|---:|
| Start | 6,57 s | No aplicable |
| Step 1 | -3,30 s | +8,46 pp |
| Step 2 | 0,63 s | +7,26 pp |
| Step 3 | 22,98 s | -1,16 pp |

Un ahorro negativo representa un incremento del tiempo. Step 1 y Step 2 son las prioridades de investigación. La ruta Step 1 → Start pasa del 9,56 % al 18,03 % de las transiciones con origen en Step 1. Step 3 mejora globalmente, aunque la ruta hacia Start aumenta. No se consideran los reinicios posteriores a Confirm como errores confirmados.

#### Experiencia por edad

| Edad | Mejora de finalización (pp) | Ahorro medio por cliente que completa (s) | Incremento de clientes con retrocesos (pp) |
|---|---:|---:|---:|
| 18-29 | 6,23 | 18,25 | 1,22 |
| 30-44 | 2,56 | 23,92 | 3,75 |
| 45-59 | 1,42 | 10,93 | 8,92 |
| 60-74 | 3,03 | 7,32 | 9,21 |
| 75-90 | 3,88 | -32,01 | 13,08 |

La finalización utiliza todos los clientes asignados de cada segmento; los retrocesos utilizan únicamente clientes con transiciones disponibles. Los resultados por segmento son descriptivos. El grupo de 75 a 90 años presenta la menor tasa de finalización, el mayor incremento de retrocesos y un aumento del tiempo medio. Se recomienda investigar la accesibilidad y la usabilidad, sin atribuir causalidad a la edad.

### Business Impact Assessment

Aplicando las tasas observadas a una población ilustrativa de 1.000 clientes asignados:

| Indicador | Control | Test | Diferencia |
|---|---:|---:|---:|
| Clientes que completan | 633,35 | 663,49 | +30,14 |
| Clientes con retrocesos | 261,01 | 334,14 | +73,13 |

Las categorías pueden solaparse y no deben restarse entre sí. Las cifras ilustran las tasas observadas, no constituyen una predicción garantizada.

| Umbral de trabajo | Tasa requerida | Tasa observada | Finalizaciones adicionales necesarias por 1.000 respecto a Test |
|---|---:|---:|---:|
| Mejora relativa del 5 % | 66,50 % | 66,35 % | 1,53 |
| Mejora absoluta de 5 pp | 68,34 % | 66,35 % | 19,86 |

No se demuestra estadísticamente superar ninguno de los umbrales evaluados. La interpretación oficial del 5 % sigue pendiente de confirmación. Sin costes de implementación, valor económico de las finalizaciones ni información operativa adicional, no puede calcularse la rentabilidad real.

### Business Recommendations

**OPTIMIZE AND RETEST — Optimizar y volver a evaluar.**

No se recomienda descartar el rediseño ni proceder directamente a una implementación generalizada.

| Prioridad | Recomendación |
|---|---|
| Alta | Investigar las dificultades de Step 1 y Step 2 mediante pruebas de usabilidad. |
| Alta | Evaluar la accesibilidad para clientes de mayor edad. |
| Alta | Mejorar la trazabilidad de eventos de inicio, confirmación y navegación. |
| Alta | Realizar un nuevo A/B Test tras las modificaciones. |
| Media | Conservar las mejoras observadas en Start y Step 3. |
| Media | Incorporar costes y beneficios para evaluar la rentabilidad. |

Hoja de ruta: diagnóstico → optimización → validación de usabilidad → nuevo A/B Test → evaluación empresarial → implementación progresiva condicionada a los resultados → monitorización.

### Future Improvements

- Documentar el mecanismo de asignación y la proporción experimental prevista.
- Definir previamente las hipótesis, los KPIs, el umbral empresarial y el tamaño muestral necesario.
- Evaluar la estabilidad temporal de los resultados y la duración necesaria del experimento. El periodo observado no demuestra por sí solo que la duración sea suficiente.
- Mejorar los identificadores de intentos, el orden de eventos simultáneos y la monitorización de calidad por variante.
- Incorporar dispositivo, navegador, mensajes de error, feedback, solicitudes de soporte y tipo de operación.
- Investigar secuencias de navegación, abandono, representatividad y posibles interacciones adicionales.
- Incorporar información económica para un análisis coste-beneficio.

### Validación final

| Indicador | Resultado |
|---|---:|
| Clientes experimentales únicos | 50.500 |
| Sesiones experimentales | 69.447 |
| Clientes y sesiones duplicados | 0 |
| Asignaciones ausentes | 0 |
| Variables numéricas equilibradas entre grupos | 6 |
| Variables por encima del umbral SMD entre participantes y no participantes | 3 |
| Contrastes principales revisados | 8 |
| Contrastes significativos tras Holm | 3 |
| Análisis de sensibilidad revisados | 3 |
| Tablas de evaluación exportadas | 10 |

### Final Business Conclusion

La nueva interfaz consigue que más clientes completen el proceso y reduce el tiempo medio entre quienes lo completan. Sin embargo, aumenta los retrocesos observados, presenta diferencias de experiencia según la edad y no demuestra superar el umbral empresarial evaluado.

La recomendación final es conservar las mejoras, optimizar las áreas de dificultad y validar nuevamente el diseño antes de una implementación generalizada.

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
| `hypothesis_testing_summary.csv` | Ocho contrastes y corrección Holm |
| `segmentation_hypothesis_tests.csv` | Contrastes de interacción y p-values originales |
| `age_segment_effect.csv` | Mejoras descriptivas por edad |
| `hypothesis_sensitivity.csv` | Contrastes de sensibilidad |
| `experiment_group_distribution.csv` | Distribución experimental |
| `experiment_covariate_balance.csv` | Equilibrio de variables numéricas |
| `experiment_gender_comparison.csv` | Distribución de género por variante |
| `experiment_data_quality.csv` | Indicadores de calidad por variante |
| `population_coverage.csv` | Cobertura de la población de referencia |
| `population_representativeness.csv` | Comparación de participantes y no participantes |
| `navigation_data_quality.csv` | Sesiones sin inicio y confirmaciones sin inicio |
| `step_experience_summary.csv` | Tiempo y retrocesos por etapa |
| `business_impact_per_1000.csv` | Impacto ilustrativo por 1.000 clientes |
| `business_threshold_summary.csv` | Comparación de umbrales empresariales |

Estas tablas permiten reutilizar los resultados durante la elaboración de visualizaciones, documentación y presentación final.

## Research Questions

### Rendimiento de la nueva interfaz

- ¿La nueva interfaz aumenta la tasa de finalización del proceso?
- ¿La mejora supera el umbral de trabajo del 5 % (interpretación pendiente de confirmar)?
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

Las hipótesis estadísticas y los criterios de evaluación se han documentado en el notebook 06. No fueron prerregistrados y se formularon tras el análisis descriptivo.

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

### Hypothesis Testing

- Utilizar todos los clientes asignados como denominador principal para finalización y retrocesos.
- Aplicar contrastes unilaterales según la dirección de mejora planteada.
- Utilizar Welch para comparar tiempos medios por cliente y regresión logística para evaluar interacciones.
- Limitar los contrastes de segmentación a edad, antigüedad y actividad digital previa.
- Aplicar Holm conjuntamente a los ocho contrastes principales; conservar los intervalos bilaterales del 95 % sin ajustar.
- Mantener separados los contrastes principales y los análisis de sensibilidad.

### Experiment Evaluation

- Evaluar el equilibrio mediante SMD y utilizar 0,10 como referencia orientativa, no como prueba de aleatorización.
- Diferenciar comparabilidad interna y representatividad externa.
- Comparar la calidad de los registros por variante.
- Traducir las tasas observadas a escenarios ilustrativos por 1.000 clientes.
- Separar significación estadística, relevancia empresarial y rentabilidad económica.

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

- Las hipótesis no fueron prerregistradas; la corrección por multiplicidad no elimina el carácter exploratorio del análisis.
- La selección de clientes que finalizan o presentan transiciones puede depender de la interfaz.
- No se dispone de información económica suficiente para calcular la rentabilidad real.
- El equilibrio observado no verifica la aleatorización ni la proporción prevista de asignación.
- Los participantes difieren de los no participantes en edad y actividad digital y telefónica, lo que limita la generalización.
- No se ha evaluado formalmente la suficiencia de la duración ni la estabilidad temporal de los efectos.
- Los intervalos de confianza no están ajustados por comparaciones múltiples.

## Tecnologías y herramientas

- Python
- Pandas
- NumPy
- SciPy
- Statsmodels
- Matplotlib
- Seaborn
- PyArrow
- Apache Parquet
- CSV
- Jupyter Notebook
- Visual Studio Code
- Git & GitHub

## Estado actual

✅ Análisis completado (7 de 7 notebooks). Presentación y cierre técnico pendientes.

### Fases completadas

- ✅ EDA & Data Cleaning
- ✅ Data Integration
- ✅ Performance Metrics
- ✅ Customer Segmentation
- ✅ Performance Data Export
- ✅ Hypothesis Testing
- ✅ Multiple Testing Correction
- ✅ Statistical Results Export
- ✅ Experiment Evaluation
- ✅ Business Recommendations
- ✅ Evaluation Results Export

Se ha completado el análisis de 50.500 clientes, 69.447 sesiones y 317.235 interacciones experimentales, incluyendo seis dimensiones de segmentación, ocho contrastes principales, tres análisis de sensibilidad y la evaluación empresarial final.

Se han generado 23 tablas CSV de resultados (9 de rendimiento, 4 estadísticas y 10 de evaluación).

**Recomendación final: Optimize and Retest.**

### Próxima fase

🔄 Presentación final: guion, guía de diseño y selección de gráficos preparados; montaje visual, revisión y ensayo pendientes.

### Fases posteriores

- Consolidación de funciones reutilizables en archivos `.py`.
- Documentación de dependencias.
- Validación final de reproducibilidad.
- Incorporación de los enlaces pendientes del proyecto.

## Recursos del proyecto

- Fuente de los datasets: pendiente de incorporar.
- Kanban Board: pendiente de incorporar.
- Presentación final: en preparación; enlace pendiente de incorporar.

## Contexto académico

Proyecto desarrollado como parte del Bootcamp de Data Analytics de Ironhack.
