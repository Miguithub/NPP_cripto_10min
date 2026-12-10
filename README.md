# NPP cripto · frecuencia diaria y superiores (jul-2023 → jul-2026)

Rama de [NPP_cripto_10min](https://github.com/Miguithub/NPP_cripto_10min/tree/main): primera aproximación al principio de proporcionalidad anidada (NPP) y al índice de neguentropía sobre el mercado de Binance a **frecuencia diaria**, como validación de los conceptos antes de bajar a 5 y 10 minutos.

| Notebook | Función |
|---|---|
| [`notebooks/ID_(Ingenieria_de_Datos)07_2023_07_2026.ipynb`](notebooks/) | Ingeniería de datos del panel diario: recorte, construcción de variables y controles de período, frecuencia y unidades |

La rama `freq-diaria-id` conserva la versión de desarrollo de esa ingeniería.

## Ejecución

1. Abrir el notebook en Colab y revisar las celdas de configuración e importaciones.
2. `pip install -r requirements.txt`.
3. Proveer los archivos y rutas de Drive de cada bloque. Comprobar el período efectivo, la frecuencia del índice y las unidades antes de construir indicadores.
4. Mantener las salidas de esta frecuencia separadas de las de 5 y 10 minutos.
