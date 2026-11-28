# NPP cripto: ingeniería y experimentos a cinco minutos

Construcción y análisis de un panel de criptomonedas para estudiar actividad, flujos, estructura competitiva y variables derivadas del principio de proporcionalidad anidada.

## Archivos de entrada

- [merge_y_limpieza_11_2024_12_2025.ipynb](merge_y_limpieza_11_2024_12_2025.ipynb): integración de archivos mensuales, limpieza y construcción de variables. Revisar el listado interno: también contiene enero de 2026, aunque el nombre sea anterior.
- [Ingeniería de datos](ID%28Ingenieria%20de%20Datos%2911/2024-01/2026.ipynb): desarrollo por bloques y checkpoints.
- [Analisis_Variables_BTC.ipynb](notebooks/Analisis_Variables_BTC.ipynb): análisis específico de BTC recuperado de Drive.

## Ramas experimentales

`EDA` conserva el EDA y los splits; `Experimentos-112024-012026` contiene experimentos BTC/BS y comparación de formulaciones; `ID_Bucle_sec7` y `Analisis-Variables-BTC` conservan desarrollos previos. Son variantes de investigación, no versiones que deban mezclarse automáticamente.

## Ejecución

1. Usar Colab y montar una cuenta con acceso a los Parquet mensuales.
2. Revisar rutas, meses y disponibilidad de memoria en las primeras celdas. El merge histórico carga varios DataFrames; dimensionar RAM antes de ejecutarlo.
3. Ejecutar ingeniería de datos y validar cronología, duplicados, columnas y cobertura antes de abrir el notebook de análisis.
4. En `Analisis_Variables_BTC`, revisar `ANALISIS_PRIMARIO`, `ANALISIS_SECUNDARIO` y `EJECUTAR_ANALISIS`: ambos análisis desactivados permiten cargar y preparar `df1` sin generar los informes.
5. Guardar resultados bajo una carpeta propia y mantener separados los datasets de diferentes frecuencias y períodos.

Paquetes: pandas, NumPy, PyArrow, SciPy, statsmodels, scikit-learn, numba, LightGBM y XGBoost, según el bloque. [Inventario](requirements.txt).

## Alcance

Las variables derivadas son hipótesis de investigación. Su asociación contemporánea con precio o volumen no demuestra capacidad de pronóstico. La evaluación debe respetar cortes temporales, disponibilidad de features y selección exclusivamente en desarrollo.

Esta publicación no vuelve a ejecutar el panel completo. El archivo recuperado y su hash están registrados en [el manifiesto](docs/source_manifest.json); los datasets permanecen externos.

## Verificación de esta publicación

[Informe estático por archivo](docs/validation.json). Valida estructura y sintaxis; no sustituye la ejecución con datos ni la evaluación de los modelos.
