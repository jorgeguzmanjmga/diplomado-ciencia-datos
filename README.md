# Diplomado en Ciencia de Datos · Módulo 1

**Fundamentos y Estrategia en Ciencia de Datos**
Facultad de Matemáticas, Universidad Autónoma de Yucatán · noviembre y diciembre de 2026
Instructor: Act. Jorge Miguel Guzmán Arjona

Este repositorio reúne el material de clase del Módulo 1: las diapositivas de cada sesión, los datos que usamos en los ejemplos y los notebooks. Puedes descargar cualquier archivo desde aquí; no necesitas clonar el repositorio.

## El diplomado

| Módulo | Horas | Temas |
| --- | --- | --- |
| **1. Fundamentos y Estrategia en Ciencia de Datos** | 30 | Introducción a la ciencia de datos, metodologías para proyectos de datos, comunicación y storytelling, visualización y BI, ética, privacidad y marco legal |
| 2. Gestión de datos con Python | 40 | Python, NumPy y Pandas, análisis exploratorio, visualización con Python, bases de datos relacionales y no relacionales |
| 3. Machine Learning y Modelado Predictivo | 40 | Fundamentos de ML, regresión, clasificación, aprendizaje no supervisado, introducción al deep learning |
| 4. Despliegue de modelos y tecnologías en la nube | 30 | MLOps y DevOps para datos, Docker, APIs para modelos de ML, cloud computing |

El plan completo del Módulo 1 está en [plan-de-clases.pdf](plan-de-clases.pdf).

## Sesiones del Módulo 1

| # | Fecha | Tema | Diapositivas |
| --- | --- | --- | --- |
| 0 | — | Bienvenida al módulo | [PDF](sesiones/sesion_0/sesion-00.pdf) |
| 1 | Sáb 14 nov | ¿Qué es la ciencia de datos? | [PDF](sesiones/sesion_1/sesion-01.pdf) |
| 2 | Sáb 14 nov | Pensamiento analítico | [PDF](sesiones/sesion_2/sesion-02.pdf) |
| 3 | Mar 17 nov | Ciclo de vida de un proyecto | [PDF](sesiones/sesion_3/sesion-03.pdf) |
| 4 | Jue 19 nov | Stack tecnológico y GitHub | [PDF](sesiones/sesion_4/sesion-04.pdf) · [Guía de instalación](sesiones/guia_instalacion_git_vscode/guia-instalacion.pdf) |
| 5 | Sáb 21 nov | Excel I: datos ordenados | [PDF](sesiones/sesion_5/sesion-05.pdf) |
| 6 | Sáb 21 nov | Excel II: funciones | [PDF](sesiones/sesion_6/sesion-06.pdf) |
| 7 | Mar 24 nov | Explorar con tablas dinámicas | [PDF](sesiones/sesion_7/sesion-07.pdf) |
| 8 | Jue 26 nov | Principios de visualización | [PDF](sesiones/sesion_8/sesion-08.pdf) |
| 9 | Sáb 28 nov | Storytelling con datos | [PDF](sesiones/sesion_9/sesion-09.pdf) |
| 10 | Sáb 28 nov | Introducción a Power BI | [PDF](sesiones/sesion_10/sesion-10.pdf) |
| 11 | Mar 1 dic | Dashboards interactivos | [PDF](sesiones/sesion_11/sesion-11.pdf) |
| 12 | Jue 3 dic | Ética, privacidad y marco legal | [PDF](sesiones/sesion_12/sesion-12.pdf) |
| 13 | Sáb 5 dic | Estado del arte en IA | [PDF](sesiones/sesion_13/sesion-13.pdf) |
| 14 | Sáb 5 dic | Del dashboard al modelo | [PDF](sesiones/sesion_14/sesion-14.pdf) · [Notebook](notebooks/sesion-14-del-dashboard-al-modelo.ipynb) |
| 15 | Mar 8 dic | Presentaciones y cierre | [PDF](sesiones/sesion_15/sesion-15.pdf) |

## Datos para descargar

Para descargar un CSV, ábrelo aquí en GitHub y usa el botón de descarga (*Download raw file*).

| Archivo | Sesiones | Qué contiene |
| --- | --- | --- |
| [formulario-respaldo.csv](sesiones/sesion_5/datos/formulario-respaldo.csv) | 5 | El formulario del café sin limpiar: 30 respuestas de ejemplo |
| [formulario-limpio.csv](sesiones/sesion_6/datos/formulario-limpio.csv) | 6 y 12 | El mismo formulario, ya limpio |
| [regiones.csv](sesiones/sesion_6/datos/regiones.csv) | 6 | Catálogo de municipios y regiones, para BUSCARV |
| [formulario-ampliado-crudo.csv](sesiones/sesion_7/datos/formulario-ampliado-crudo.csv) | 7 | 150 respuestas de ejemplo, sin limpiar |
| [formulario-ampliado.csv](sesiones/sesion_7/datos/formulario-ampliado.csv) | 7 y 14 | 150 respuestas de ejemplo, con Consumo y Región |
| [gapminder.csv](sesiones/sesion_8/datos/gapminder.csv) | 8 y 9 | Gapminder en español: 142 países, 1952–2007 (1704 filas) |
| [gapminder.csv](sesiones/sesion_10/datos/gapminder.csv) | 10, 11 y 14 | El mismo Gapminder con la columna Subregión |

Los formularios del café son **datos de ejemplo**, no respuestas reales del grupo. Gapminder viene del proyecto [Gapminder](https://www.gapminder.org/) (a través del paquete `gapminder`), traducido al español.

También hay archivos de Power BI: el tablero de la sesión 11 ([dashboard.pbix](sesiones/sesion_11/dashboard.pbix)) y el de prueba de la sesión 10 ([dashboard_prueba.pbix](sesiones/sesion_10/datos/dashboard_prueba.pbix)).

## Notebooks

Los notebooks de Google Colab están en [notebooks/](notebooks/).

## Estructura del repositorio

```
├── README.md                ← este archivo
├── plan-de-clases.pdf       ← plan completo del Módulo 1
├── sesiones/
│   ├── estilo/              ← estilo de las diapositivas (diplomado-cd.sty)
│   ├── guia_instalacion_git_vscode/
│   └── sesion_N/            ← diapositivas (.tex y .pdf) y datos/ de cada sesión
└── notebooks/               ← notebooks de Google Colab
```

## Para el instructor: compilar las diapositivas

Las diapositivas están hechas en Beamer y comparten el estilo `sesiones/estilo/diplomado-cd.sty`. Compila desde la carpeta de cada sesión, dos veces, para que salga la agenda:

```
cd sesiones/sesion_12
pdflatex sesion-12.tex
pdflatex sesion-12.tex
```

Las líneas `% NOTA:` del `.tex` son apuntes para el ponente y no aparecen en el PDF.
