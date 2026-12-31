# Análisis Histórico de Minerales y Precios Reales (USGS, 1900–2023)

- **Autor:** Facundo Leonel Guzmán
- **Curso:** Herramientas básicas para el Análisis de Datos — Centro de e-Learning UTN BA
- **Cohorte:** Comisión 186376
- **Modalidad:** Individual

## Objetivo
Analizar la evolución del precio real (en dólares constantes de 1998 por tonelada métrica) y la producción mundial de minerales clave entre 1900 y 2023, identificando qué commodities se abarataron o encarecieron más en el largo plazo.

## Dataset

- **Definición de la pregunta:** ¿Cómo evolucionaron el precio real (USD constantes de 1998/t) y la producción mundial de los principales minerales entre 1900 y 2023, y cuáles se abarataron o encarecieron más en el largo plazo?
- **Elección:** *USGS Historical Statistics for Mineral and Material Commodities (Data Series 140)*, disponible en [datasets/us-mineral-statistics](https://github.com/datasets/us-mineral-statistics) y guardado en [data/raw/mineral-statistics.csv](data/raw/mineral-statistics.csv) (78.606 filas × 7 columnas, 84 minerales, 124 años).
- **Justificación:** es una fuente oficial histórica en dólares constantes (sin distorsiones por inflación) y cumple con el tamaño sugerido.

## Pasos realizados
1. **Auditoría y limpieza (`pandas`):** verificación de tipos, **0 duplicados exactos** y **1.505 nulos en `value`** (1,91%), explicados en su totalidad por los códigos oficiales en `flag` (`W`: 1.492, `E`: 9, `(2)`: 2, `< 100,000`: 2). Se añadieron las columnas `decada` y `tiene_valor` y se exportó la base limpia en UTF-8 a [data/processed/mineria_usgs_limpio.csv](data/processed/mineria_usgs_limpio.csv).
2. **Detección de outliers (IQR y p1–p99):** en `Unit value (98$/t)` (*n* = 10.253) se obtuvo mediana de $629/t y 1.786 valores sobre el límite superior IQR ($28.101,80/t), correspondientes a metales preciosos y gemas (no son errores de carga).
3. **Visualizaciones (`matplotlib`/`seaborn`):** cuatro gráficos guardados en `figs/` (evolución de precios reales base 100, top 10 caídas porcentuales, producción mundial de cobre y hierro, y registros por métrica) desde [notebooks/01_analisis_mineria_usgs.ipynb](notebooks/01_analisis_mineria_usgs.ipynb).
4. **Dashboard (Power BI):** construido en [dashboard/tablero_mineria.pbix](dashboard/tablero_mineria.pbix) con el CSV limpio, 3 KPIs (valor promedio, cantidad de minerales y años registrados), 3 visuales (líneas, barras y tabla) y filtros por métrica, mineral y década.

<h2>Dashboard y gráficos principales</h2>

<h3>Evolución de precios reales (1900–2023)</h3>
<img src="figs/01_evolucion_precios_reales.png" width="750">

<h3>Mayores caídas de precio real</h3>
<img src="figs/02_caidas_precio_real.png" width="750">

<h3>Producción mundial de cobre y hierro</h3>
<img src="figs/03_produccion_mundial_cobre_hierro.png" width="750">

<h3>Registros por métrica</h3>
<img src="figs/04_registros_por_metrica.png" width="750">

## Hallazgos principales
- Entre los minerales con al menos 20 años de registro, los mayores abaratamientos reales ocurrieron en diamante industrial (-99,9%), gemas (-99,8%) e indio (-98,8%), mientras que los metales del grupo platino (+971,8%) y el silicio (+383,5%) lideraron las subas.
- En producción mundial, tanto el cobre como el mineral de hierro muestran una expansión sostenida a lo largo del siglo XX y XXI.

## Citas y fuentes
- U.S. Geological Survey (USGS) — *Historical Statistics for Mineral and Material Commodities (Data Series 140)*. Repositorio: https://github.com/datasets/us-mineral-statistics
- Gráficos elaborados con Python (Matplotlib/Seaborn) a partir de los datos del USGS.
