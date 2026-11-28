# EverPeak Retail Analysis – Sprint 6

Este repositorio contiene el análisis realizado durante el Sprint 6 del caso **EverPeak–SilverBasket**, enfocado en revisar la calidad de los datos, explorar patrones y tratar valores extremos en órdenes del sector *retail*.

El *dataset* `everpeak_retail` incluye 2,000 órdenes de clientes con valores faltantes, *sentinels*, *outliers* y problemas de calidad diseñados para simular datos reales del *retail*.

## Contenido del repositorio

- [`Everpeak Analysis.ipynb`](https://github.com/ginandreams03/Analysis---Everpeak/blob/main/Everpeak%20Analysis.ipynb)
  - Notebook principal desarrollado en **Jupyter Notebook**, con limpieza de datos, análisis exploratorio (EDA), distribuciones, detección y tratamiento de *outliers* y conclusiones.
- [`README.md`](https://github.com/ginandreams03/Analysis---Everpeak/blob/main/README.md)
  - Documentación general del proyecto, contenido del repositorio y pasos para reproducir el análisis.

## Cómo reproducir el análisis

1. Abre [`Everpeak Analysis.ipynb`](https://github.com/ginandreams03/Analysis---Everpeak/blob/main/Everpeak%20Analysis.ipynb) en **Jupyter Notebook** (o descarga el repositorio desde **[Analysis---Everpeak](https://github.com/ginandreams03/Analysis---Everpeak)** y ábrelo en tu entorno local).
2. Ejecuta las celdas en orden de arriba hacia abajo.
3. El notebook carga el *dataset* desde la ruta o enlace configurado en el proyecto antes de ejecutar los pasos de limpieza y análisis.

## Objetivo del análisis

- Identificar problemas de calidad de datos (valores faltantes, *sentinels* y *outliers*).
- Construir un *pipeline* de limpieza reproducible.
- Analizar comportamientos, distribuciones y *outliers*.
- Generar *insights* para el equipo de Estrategia e Integración de EverPeak.
