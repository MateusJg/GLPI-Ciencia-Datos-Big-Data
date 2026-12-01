# 1. Título e integrantes

## Predicción de tiempos de resolución e incumplimiento de ANS en mesas de servicio TI — GLPI 2024–2026

ETITC · Facultad de Sistemas · Ciencia de Datos y Big Data · Docente: Karen Paola Martínez Orjuela.

Integrantes: Sara Milena Villacorte Pedraza, Brayan Stiven Sandoval Reyes y José Gregorio Mateus Malagón.

**Estado:** Ciencia de Datos y Big Data ejecutados en Windows; conteos y agregados verificados en la última ejecución disponible. Tablero definitivo generado; publicación web pendiente de verificación.

**Actualización:** 1 de diciembre de 2026.

### Acceso a los recursos técnicos

- [Abrir tablero interactivo GLPI](https://mateusjg.github.io/GLPI-Ciencia-Datos-Big-Data/Tablero_GLPI.html) (requiere GitHub Pages activo).
- [Notebook final: código y resultados](Proyecto_Final_GLPI.ipynb).
- [Código fuente del tablero](Tablero_GLPI.html).
- [Repositorio GitHub](https://github.com/MateusJg/GLPI-Ciencia-Datos-Big-Data).

El informe académico Word/PDF se entrega por separado, con nueve secciones y máximo cinco páginas incluidas las referencias. No forma parte de los archivos públicos.

## 2. Problema y contexto

La mesa de servicio TI necesita anticipar demoras y priorizar casos. El historial contiene 200.375 casos cerrados, de los cuales 40.449 superaron el plazo exportado (20,19 %). Beneficiarios: coordinadores, técnicos y usuarios. El estudio es retrospectivo y no representa todos los casos abiertos.

## 3. Justificación

El análisis facilita reconocer patrones de demanda, estimar tiempos y orientar revisiones de casos en riesgo. La utilidad se mide mediante errores predictivos, recall y F1 frente a líneas base. No se afirma una reducción efectiva de incumplimientos sin evaluación prospectiva.

## 4. Objetivos

**General:** desarrollar un prototipo reproducible de análisis y predicción de duración y riesgo ANS con procesamiento escalable.

- Integrar tres exportaciones y cuantificar errores y exclusiones.
- Generar indicadores y gráficas temporales, territoriales y de duración.
- Comparar modelos de regresión y clasificación con líneas base mediante validación temporal.
- Implementar ingesta, transformación y almacenamiento Parquet con Spark y comunicar resultados en un tablero.

## 5. Datos

Fuente: exportaciones institucionales reservadas de GLPI. Acceso local autorizado; actualización por lotes, frecuencia operativa y fecha exacta de descarga no documentadas. CSV UTF-8, separador `;`.

| Exportación |   Filas | Columnas | MB decimales |
| ------------ | ------: | -------: | -----------: |
| 2024         |  58.647 |        8 |        7,877 |
| 2025         |  83.709 |        8 |       11,567 |
| 2026         |  58.019 |        8 |        8,052 |
| Total        | 200.375 |        8 |       27,496 |

Campos: ID, Título, Departamento, Estado, Fecha de Apertura, Tipo, Fecha de solución y Tiempo de solución. La última columna es el plazo máximo, no una duración. Se calcula duración en horas calendario e incumplimiento cuando la solución supera el plazo. No se conocen calendarios hábiles ni excepciones institucionales.

La ejecución encontró cero nulos originales, IDs duplicados, fechas inválidas y duraciones negativas; quedaron 200.375 casos únicos y evaluables. El código controla estos errores, normaliza IDs y excluye títulos de las transformaciones analíticas. Los CSV y resultados individuales no deben publicarse. Confirmar autorización y revisar agregados antes de divulgar.

## 6. Componente de ciencia de datos

CRISP-DM: comprensión del negocio y datos, preparación, modelado, evaluación y comunicación. Variables: Departamento, Tipo, hora, día y mes de apertura. Se excluyen estado final, fecha real de solución, ID, título y plazo ANS (no se conoce su disponibilidad inicial).

### Resultados exploratorios ejecutados

- Requerimientos: 188.855 (94,25 %); incidencias: 11.520 (5,75 %). La demanda observada está concentrada en requerimientos.
- Mediana: 33,5 horas; percentil 90: 266,05 horas. La cola larga dificulta estimar la duración.
- Julio de 2025 fue el mes con más aperturas observadas entre los casos cerrados exportados.
- Incumplimientos: 40.449 de 200.375 (20,19 %). Las diferencias territoriales deben interpretarse considerando volumen y mezcla de casos.

El notebook contiene cuatro gráficas exploratorias y comparativas de métricas. El tablero definitivo amplía la comunicación de resultados.

### Tablero interactivo definitivo

[**Consultar tablero GLPI**](https://mateusjg.github.io/GLPI-Ciencia-Datos-Big-Data/Tablero_GLPI.html)

- Indicadores globales: 200.375 casos, 159.926 cumplimientos (79,81 %) y 40.449 incumplimientos (20,19 %).
- Tendencias mensuales, distribución por año real de apertura, departamento, día y hora; el año de exportación no equivale necesariamente al de apertura.
- Distribución de duración, percentiles, tasas ANS y comparación de modelos y umbrales.
- Matriz de confusión, métricas de rendimiento Big Data y calidad de datos.
- Filtros por año, departamento y tipo; exportación de consultas a CSV e impresión/guardado PDF.

El HTML es autónomo y puede abrirse localmente con `start "" "Tablero_GLPI.html"` desde CMD. No requiere Python ni Spark para visualizarlo. Los filtros operan sobre agregados; la exclusión de grupos con menos de 30 casos puede producir totales inferiores al global. Para publicarlo, habilitar Settings → Pages → Deploy from a branch → main → / (root). Verificar el enlace y la autorización institucional antes de divulgarlo.

### Evaluación temporal

Entrenamiento: 57.705 casos abiertos en 2024 y resueltos antes de 2025. Validación: 83.186 abiertos en 2025 y resueltos antes de 2026. Prueba: 56.593 abiertos en 2026. Selección mediante 2025 y reentrenamiento con entrenamiento y validación. La prueba 2026 ya se había utilizado en el avance anterior; no es una evaluación externa inédita.

| Regresión (validación 2025) |  MAE h | RMSE h |     R² |
| ----------------------------- | -----: | -----: | ------: |
| Mediana                       | 100,70 | 302,95 | -0,0545 |
| Ridge                         | 139,30 | 296,89 | -0,0127 |
| Bosque aleatorio              | 140,44 | 300,58 | -0,0381 |

La mediana gana por MAE. En prueba 2026 obtiene MAE 113,10 h, RMSE 323,38 h y R² -0,087. No se demuestra mejora de regresión.

| Clasificación (prueba 2026)  | Precisión | Recall |     F1 |
| ----------------------------- | ---------: | -----: | -----: |
| Mayoritaria                   |          0 |      0 |      0 |
| Bosque aleatorio, umbral 0,45 |     0,2317 | 0,8181 | 0,3612 |

El umbral se seleccionó en validación 2025. Matriz de confusión: VN 14.182, FP 30.986, FN 2.078, VP 9.347. El modelo detecta aproximadamente 82 de cada 100 incumplimientos, pero cerca del 77 % de sus alertas son falsas. El modelo detecta muchos incumplimientos, pero genera demasiadas alertas falsas; no se recomienda automatizar decisiones. Se requiere validación prospectiva.

## 7. Componente de big data

```mermaid
flowchart LR
 A[CSV GLPI / Bronze] --> B[Pandas: limpieza]
 A --> C[PySpark: limpieza]
 C --> D[Silver Parquet por año de apertura]
 D --> E[Gold: agregados por tipo]
 B --> F[EDA y modelos scikit-learn]
 F --> G[Tablero HTML]
 E --> H[Validación de equivalencia]
 B --> H
```

El flujo analítico y el tablero utilizan Pandas como referencia; Spark implementa un flujo paralelo de ingesta, transformación, almacenamiento y validación. Se ejecutó en modo local con dos hilos (`local[2]`), no en un clúster distribuido. El diseño permite escalar, aunque no se ha medido escalabilidad en un clúster.

### Evidencia de la última ejecución

| Indicador                      | Resultado |
| ------------------------------ | --------: |
| Spark                          |     3.5.3 |
| Hadoop                         |     3.3.4 |
| Pandas: ingesta y limpieza     |   1,296 s |
| Memoria DataFrame Pandas | 25,84 MB |
| Spark: ingesta y limpieza      |   8,336 s |
| Escritura Parquet              |  9,872 s |
| Lectura Parquet                |   2,828 s |
| CSV originales                 | 27,496 MB |
| Silver Parquet                 |  9,173 MB |
| Filas procesadas y recuperadas |   200.375 |

**Estado registrado:** Ejecutado correctamente: conteos y agregados verificados.

Parquet ocupa un 66,64 % menos que los CSV originales. La diferencia incluye cambios de esquema y eliminación de columnas, además de la codificación y compresión. Pandas fue más rápido para este volumen local. Los tiempos corresponden a una sola ejecución, no a un benchmark controlado; las diferencias entre ejecuciones no demuestran por sí mismas una optimización.

| Tipo          |   Casos | Incumplimientos |    Tasa |
| ------------- | ------: | --------------: | ------: |
| Requerimiento | 188.855 |          37.729 | 19,98 % |
| Incidencia    |  11.520 |           2.720 | 23,61 % |
| Total         | 200.375 |          40.449 | 20,19 % |

Las incidencias tienen una tasa de incumplimiento superior. Esto es descriptivo y no demuestra causalidad. La salida de Spark presenta los conteos e incumplimientos por tipo.

### Ejecución local

Entorno recomendado: Python 3.10 o 3.11, Java JDK 17, PySpark 3.5.3 y Hadoop 3.3.4. El notebook instala los paquetes Python faltantes en el entorno del kernel; no instala Java ni los binarios de Hadoop y no cambia versiones de paquetes ya instalados.

```powershell
python -m pip install notebook numpy pandas matplotlib scikit-learn pyarrow pyspark==3.5.3
java -version
```

Si falta Java en Windows, instalarlo según las políticas del equipo (por ejemplo, `winget install --id EclipseAdoptium.Temurin.17.JDK -e`). Usar únicamente binarios Hadoop compatibles y de procedencia confiable; no se distribuyen en este repositorio.

```text
GLPI-Ciencia-Datos-Big-Data/
├── .gitignore
├── README.md
├── Tablero_GLPI.html
├── Informe_Final_GLPI.docx       # local, entrega separada
├── Informe_Final_GLPI.pdf        # local, entrega separada
├── Proyecto_Final_GLPI.ipynb
├── GLPI-2024.csv                 # privado
├── GLPI-2025.csv                 # privado
├── GLPI-2026.csv                 # privado
├── hadoop/                      # local, solo Windows
│   └── bin/
│       ├── winutils.exe
│       └── hadoop.dll
└── resultados_glpi_privados/    # generado automáticamente
```

1. Abrir la carpeta del proyecto en VS Code y seleccionar el kernel Python correspondiente.
2. Colocar los CSV autorizados en el directorio de trabajo. Si se utiliza `GLPI_DATA_DIR`, este debe apuntar a la carpeta que contiene los CSV y, en Windows, la subcarpeta `hadoop`.
3. Reiniciar el kernel y ejecutar todas las celdas en orden. En Windows, la configuración Hadoop debe preceder al inicio de Spark.
4. Comprobar que el estado final Big Data sea exitoso y que los conteos coincidan. Si aparece un error, revisar el diagnóstico antes de aceptar la ejecución.
5. Guardar el notebook con las salidas visibles y revisar que no contengan rutas personales ni datos individuales.

### Archivos entregables

| Archivo o carpeta                                             | Función                                                                            |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `README.md`                                                 | Documentación de las nueve secciones e instrucciones                               |
| `Proyecto_Final_GLPI.ipynb`                        | Código comentado, gráficas, métricas y salidas ejecutadas                      |
| `Informe_Final_GLPI.docx`                                   | Informe académico actualizado; entrega separada, no publicar   |
| `Tablero_GLPI.html`                                         | Tablero definitivo de resultados agregados |
| `resultados_glpi_privados/tablero.html`                     | Tablero agregado generado por el notebook                                           |
| `resultados_glpi_privados/silver_parquet/`                  | Datos transformados, particionados por año; privados                               |
| `resultados_glpi_privados/gold_parquet/`                    | Agregados por tipo                                                                  |
| `resultados_glpi_privados/rendimiento_big_data.csv`         | Métricas de ejecución Spark y Parquet                                             |
| `resultados_glpi_privados/inventario.csv`                   | Inventario de las fuentes                                                           |
| `resultados_glpi_privados/metricas_validacion_duracion.csv` | Comparación de regresores                                                          |
| `resultados_glpi_privados/metricas_validacion_ans.csv`      | Comparación de clasificadores y umbrales                                           |
| `resultados_glpi_privados/metricas_prueba_duracion.csv`     | Evaluación retrospectiva de duración                                              |
| `resultados_glpi_privados/metricas_prueba_ans.csv`          | Evaluación retrospectiva ANS                                                       |
| `resultados_glpi_privados/resumen_ejecucion.json`           | Resumen de conteos, modelos y estado Big Data                                       |

Las exportaciones enumeradas corresponden a las salidas previstas del notebook; comprobar su existencia local. El CSV de rendimiento y las capas Parquet dependen de una ejecución Spark exitosa.

### Privacidad y publicación

Añadir a `.gitignore`:

```gitignore
GLPI-*.csv
hadoop/
resultados_glpi_privados/
.ipynb_checkpoints/
__pycache__/
.venv/
.vscode/
Avance_Proyecto_GLPI_Ciencia_Datos_Big_Data.ipynb
Informe_Final_GLPI*.docx
Informe_Final_GLPI*.pdf
```

No publicar CSV originales, binarios Hadoop ni registros individuales. `.gitignore` no retira archivos ya rastreados por Git. Publicar únicamente documentación y resultados agregados revisados y autorizados. El informe Word/PDF se conserva localmente. Si ya está rastreado, ejecutar `git rm --cached Informe_Final_GLPI.docx` antes de confirmar los cambios; esto no borra el archivo local ni elimina versiones del historial.

## 8. Plan de trabajo

| Semana | Entregable               | Responsable propuesto | Estado                                                         |
| ------ | ------------------------ | --------------------- | -------------------------------------------------------------- |
| 1      | Ingesta y calidad        | Brayan                | Ejecutado en Pandas                                            |
| 2      | EDA y Spark/Parquet      | Brayan y José        | EDA y Spark/Parquet verificados                    |
| 3      | Modelado y evaluación   | José                 | Ejecutado                                                      |
| 4      | Tablero y documentación | Sara y equipo         | Tablero e informe actualizados; verificar publicación |

Aportes: distribución de responsabilidades del anteproyecto, pendiente de confirmación individual. Riesgos: fuga temporal (cortes por fecha), desbalance (F1/recall), falsos positivos (revisión humana), privacidad (excluir títulos e IDs), dependencias Spark (instalación local), ANS sin calendario (horas calendario). Pendientes externos: autorización, fecha de extracción, calendario ANS y publicación del repositorio con permisos de lectura. La rúbrica de anteproyecto solicita además un PDF de máximo cinco páginas; estos archivos son entregables técnicos, no sustituyen ese informe.

**Conclusión:** el análisis y el tablero están operativos; la mediana sigue siendo la mejor referencia de duración y el bosque detecta riesgo con precisión limitada. El componente Big Data fue ejecutado y se verificaron 200.375 filas recuperadas. Queda comprobar la publicación del tablero y las exportaciones adicionales. No se recomienda desplegar los modelos sin evaluación prospectiva.

### Actualización del repositorio

```cmd
git add .gitignore README.md Proyecto_Final_GLPI.ipynb Tablero_GLPI.html
git commit -m "Actualizar documentacion y tablero GLPI"
git push origin main
git status
```

## 9. Referencias

Apache Software Foundation. (s. f.). *Apache Spark documentation*. https://spark.apache.org/docs/latest/

Chapman, P., Clinton, J., Kerber, R., Khabaza, T., Reinartz, T., Shearer, C., & Wirth, R. (2000). *CRISP-DM 1.0: Step-by-step data mining guide*. SPSS.

GLPI Project. (s. f.). *GLPI documentation*. https://glpi-project.org/documentation/

Scikit-learn developers. (s. f.). *User guide*. https://scikit-learn.org/stable/user_guide.html

Fuente institucional reservada. (2026). *Exportaciones anonimizadas de casos GLPI (2024–2026)* [Conjunto de datos no publicado].
