# NPP cripto · panel a 5 minutos (nov-2024 → ene-2026)

Rama de [NPP_cripto_10min](https://github.com/Miguithub/NPP_cripto_10min/tree/main): construcción y análisis del panel de criptomonedas a **5 minutos**, con actividad, flujos, estructura competitiva y variables derivadas del principio de proporcionalidad anidada (NPP). Alimenta los experimentos a 10 minutos de la rama principal.

| Notebook | Función |
|---|---|
| [`notebooks/Merge_y_limpieza_11-2024_01-2026.ipynb`](notebooks/Merge_y_limpieza_11-2024_01-2026.ipynb) | Integración de los archivos mensuales, limpieza y construcción de variables |
| [`notebooks/Ingenieria_de_Datos_11-2024_01-2026.ipynb`](notebooks/Ingenieria_de_Datos_11-2024_01-2026.ipynb) | Ingeniería de datos por bloques con checkpoints |
| [`notebooks/Analisis_Variables_BTC.ipynb`](notebooks/Analisis_Variables_BTC.ipynb) | Análisis primario y secundario de las variables de BTC (switches `ANALISIS_PRIMARIO`, `ANALISIS_SECUNDARIO`, `EJECUTAR_ANALISIS`) |

## Ramas de esta frecuencia

| Rama | Contenido |
|---|---|
| `freq-5min` | Ingeniería, merge y análisis de variables (esta rama) |
| `freq-5min-eda` | EDA y splits cronológicos |
| `freq-5min-experimentos` | Experimentos BTC/BS y comparación de formulaciones |
| `freq-5min-id-bucle` | Ingeniería de datos en bucle (sección 7) |
| `freq-5min-analisis-btc` | Desarrollo del análisis de variables de BTC |

## Ejecución

1. Abrir en Colab y montar una cuenta con acceso a los Parquet mensuales.
2. `pip install -r requirements.txt`.
3. Revisar las rutas y los meses en las primeras celdas. El merge carga varios DataFrames, así que hay que dimensionar la RAM antes de ejecutarlo.
4. Correr la ingeniería de datos y validar cronología, duplicados y cobertura antes del análisis.

Las variables derivadas son hipótesis de investigación: su asociación contemporánea con precio o volumen no implica capacidad de pronóstico. Se evalúan con cortes temporales en la rama principal.
