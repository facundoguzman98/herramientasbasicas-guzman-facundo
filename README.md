# Análisis Histórico de Minerales y Precios Reales (USGS, 1900–2023)

- **Autor:** Facundo Leonel Guzmán
- **Curso:** Herramientas básicas para el Análisis de Datos — Centro de e-Learning UTN BA
- **Cohorte:** Comisión 186376
- **Modalidad:** Individual

## Objetivo

Analizar la evolución del precio real (USD constantes de 1998/t) y la producción mundial de minerales entre 1900 y 2023, e identificando sus principales tendencias.

## Preguntas de análisis

**Pregunta principal:** ¿Cómo evolucionaron los precios reales y la producción mundial de minerales entre 1900 y 2023, y cuáles experimentaron los mayores cambios?

**Subpreguntas:**
- ¿Qué minerales registraron los mayores abaratamientos y encarecimientos reales?
- ¿Cómo evolucionó la producción mundial de cobre y hierro?

## Dataset

Se utilizó *USGS Historical Statistics for Mineral and Material Commodities* (Data Series 140), [U.S. Geological Survey](https://github.com/datasets/us-mineral-statistics). `data/raw/mineral-statistics.csv` contiene 78.606 filas, 7 columnas, 84 minerales y 124 años. Los precios están en dólares constantes.

## Pasos Realizados

1. **Limpieza (pandas):** se auditaron tipos, duplicados y nulos. Se encontraron 0 duplicados exactos y 1.505 nulos en `value` (1,91%), explicados por los códigos oficiales de `flag`. Se añadieron `decada` y `tiene_valor` y se exportó la base procesada a `data/processed/mineria_usgs_limpio.csv`.
2. **Valores atípicos:** se aplicaron IQR y percentiles 1–99 a `Unit value (98$/t)`. Se conservaron los extremos asociados a metales preciosos y gemas.
3. **Exploración:** se crearon cuatro gráficos con Matplotlib y Seaborn: evolución de precios reales (base 100), mayores caídas porcentuales, producción de cobre y hierro, y registros por métrica. Notebook: `notebooks/01_analisis_mineria_usgs.ipynb`.
4. **Dashboard:** se desarrolló en Power BI con 3 KPIs (valor promedio, cantidad de minerales y años registrados), 3 visualizaciones (líneas, barras y tabla) y filtros por métrica, mineral y década. Archivo: `dashboard/tablero_mineria.pbix`.

## Dashboard en Power BI

![Dashboard de análisis de minerales](dashboard/dashboard.png)

## Hallazgos principales

Entre los minerales con al menos 20 años de registro, los mayores abaratamientos reales fueron diamante industrial (-99,9%), gemas (-99,8%) e indio (-98,8%). Los metales del grupo platino (+971,8%) y el silicio (+383,5%) lideraron las subas. La producción mundial de cobre y hierro se expandió sostenidamente.

## Fuentes

- U.S. Geological Survey (USGS), *Historical Statistics for Mineral and Material Commodities* (Data Series 140): https://github.com/datasets/us-mineral-statistics
- Gráficos elaborados con Python (Matplotlib y Seaborn) a partir de datos del USGS.
