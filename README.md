# Análisis del bullying escolar en Lima Metropolitana (2022–2026)

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fern4ndorojas/bullying-lima-ciencia-de-datos/blob/main/preprocesado_bullying.ipynb)

Trabajo final del curso **Introducción a la Ciencia de Datos** – Instituto IDAT, V ciclo.
Docente: Susan Palacios Guzman.

**Integrantes**
- Fernando Jair Rojas Ingaruca (Project Manager)
- Jhordie Sebastian Huanca Archi (Data Engineer · integración)
- Javier Peña Palacin (Data Engineer · calidad)
- Jhonnel Angel de la Cruz Zelaya (Data Scientist)
- Sebastian Segundo Palacios Saavedra (Data Analyst)

## Contenido

| Archivo | Descripción |
|---|---|
| `preprocesado_bullying.ipynb` | Notebook con todo el proceso: plan de trabajo, revisión y calidad de datos, limpieza, transformación, estadística descriptiva, correlaciones, visualizaciones e interpretación. |
| `datos/Bullying_Lima2.xlsx` | Base de datos usada (3 hojas). Los nombres de los estudiantes se reemplazaron por «Identidad reservada». |
| `datos/train_bullying.csv`, `datos/test_bullying.csv` | Conjuntos de entrenamiento y prueba que genera el notebook. |
| `docs/Informe_Final_Bullying_IDAT.pdf` | Informe final. |
| `docs/Exposicion_Bullying_Lima.pptx` | Presentación de la exposición. |

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook preprocesado_bullying.ipynb
```

El notebook lee `datos/Bullying_Lima2.xlsx`; ejecuta las celdas en orden.

**En Google Colab:** pulsa el botón «Abrir en Colab» y luego *Entorno de ejecución → Ejecutar todas*. La primera celda descarga el Excel automáticamente.

## Metodología

Seguimos el ciclo **CRISP-DM**: comprensión del problema, obtención y comprensión de los datos, preparación, análisis, visualización e interpretación, y evaluación y comunicación. Herramientas: Python, Pandas, NumPy, Matplotlib y Seaborn.

## Nota sobre los datos

Según la columna `TIPO DE REGISTRO`, 11 registros provienen de noticias publicadas y 1 989 son registros sintéticos para estudio. Los resultados describen esta base de estudio y no deben leerse como cifras oficiales del bullying en Lima.
