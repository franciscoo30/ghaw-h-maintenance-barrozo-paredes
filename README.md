# Mantenimiento de archivos Markdown en GitHub Agentic Workflows

Paquete de réplica de la Etapa 3 · Versión 1.0.1

**Francisco Barrozo y Antonia Paredes** · Universidad de La Frontera

Este estudio longitudinal compara la evolución del cuerpo de instrucciones, la configuración YAML y el archivo Markdown completo de los flujos de GitHub Agentic Workflows (GH-AW). Los resultados se agrupan por repositorio y por lenguaje principal.

## Artículo final

[PDF de entrega](paper/barrozo_paredes_etapa3.pdf) · [Fuente LaTeX](paper/barrozo_paredes_etapa3.tex) · [Método y controles](ANALISIS.md)

El artículo tiene cuatro páginas de contenido y una de referencias. El azul marca los cambios respecto del [fuente de la Etapa 2](paper/barrozo_paredes_etapa2.tex). El texto conservado volvió a negro. Se mantienen los archivos anteriores para facilitar la comparación.

Para compilar el artículo desde la raíz del proyecto se necesita pdfLaTeX con la clase IEEEtran y soporte para español.

```bash
cd paper
pdflatex -halt-on-error barrozo_paredes_etapa3.tex
pdflatex -halt-on-error barrozo_paredes_etapa3.tex
```

En Overleaf, cargue el fuente de la Etapa 3 y la carpeta `figuras/` junto a él. Seleccione ese fuente como documento principal. La bibliografía está incluida en el archivo.

## Replicar el análisis

Requisitos: Python 3.12, conexión para descargar inicialmente los cinco Parquet y aproximadamente 100 MB para los datos. Desde la raíz del repositorio:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python scripts/download_dataset.py --revision 9ccc840bd7e96fd90db3a16548d5482c2833c47d
python scripts/analyze.py
```

El dataset es [`pavtch/GHAW-H`](https://huggingface.co/datasets/pavtch/GHAW-H), fijado en la revisión indicada. `data/manifest.json` preserva las URLs, tamaños y SHA-256 de los cinco archivos. Los scripts verifican hashes, claves, relaciones entre tablas, secuencias y enlaces de versiones. No se necesitan credenciales para descargar el dataset público.

Para regenerar las imágenes PNG a 600 dpi:

```bash
python -m pip install -r requirements-plots.txt
python scripts/plot_results.py --output-dir paper/figuras
mv paper/figuras/boxplot_statistics.json results/
```

Los boxplots utilizan cuartiles de pandas con interpolación lineal y bigotes de Tukey a 1,5 IQR. Los círculos vacíos conservan los atípicos y sus repeticiones; el desplazamiento perpendicular al eje de valores es determinista y no altera las líneas. La figura de cambios incluye detalle de 0–80 líneas y rango completo. Las cajas con IQR cero se muestran como líneas.

## Contenido

- `scripts/`: descarga, análisis y figuras reproducibles.
- `data/`: manifiesto y documentación atribuida del dataset; los Parquet crudos se descargan localmente y están excluidos de Git.
- `results/`: métricas por versión, transición, historia y repositorio; resúmenes, sensibilidad sin Pulumi y evidencia de importaciones.
- `ANALISIS.md`: definiciones, procedimiento, controles y limitaciones.
- `paper/`: fuentes y PDF de las etapas 2 y 3, junto con las dos figuras compartidas.
- `CITATION.cff` y `.zenodo.json`: autores y metadatos de citación y archivo.

## Resultados principales

La revisión analizada contiene 262 repositorios, 604 historias, 2.820 versiones y 2.216 transiciones. Se observaron 954 transiciones con cambios efectivos del cuerpo, en 298 historias y 151 repositorios. La mediana de churn efectivo del cuerpo es 11 líneas; los 656 intervalos entre cambios sucesivos tienen mediana de 2,444 días. Al dar el mismo peso a cada una de las 188 historias con cambios repetidos, la mediana es de 4,911 días. Los resultados base están en `results/summary.json` y las comprobaciones de la Etapa 3 en `results/sensitivity.json`. Ambos se generan con `scripts/analyze.py`.

La incorporación inicial no se considera mantenimiento. Un cambio efectivo modifica listas de líneas físicas de `splitlines()`. Los repositorios sin cambios del cuerpo no se agregan como churn cero a la distribución de cambios efectivos; sus denominadores se informan por separado.

Los resultados son descriptivos. No estiman esfuerzo humano, calidad de ejecución ni efectos causales del lenguaje. La selección de adoptantes tempranos, ventanas temporales desiguales, dependencia organizacional, plantillas e importaciones limitan las comparaciones.

## Licencias y atribución

El código tiene licencia [MIT](LICENSE). El manuscrito, las figuras y los resultados propios tienen licencia [CC BY 4.0](LICENSE-DOCUMENTS.md). La documentación de GHAW-H y los contenidos originales conservan sus licencias y atribuciones; el paquete no los relicencia ni redistribuye los Parquet crudos.

Dataset original: P. Valenzuela-Toledo, T. Kehrer y S. Panichella, *GHAW-H: A Dataset of GitHub Agentic Workflow Histories*, v0.1.2, [DOI 10.5281/zenodo.22084012](https://doi.org/10.5281/zenodo.22084012). Ese DOI identifica el dataset original, no este paquete.

## Cómo citar el paquete

[![DOI general del paquete](https://zenodo.org/badge/DOI/10.5281/zenodo.23176469.svg)](https://doi.org/10.5281/zenodo.23176469)

F. Barrozo y A. Paredes, *Mantenimiento de archivos Markdown en GitHub Agentic Workflows: paquete de réplica de la Etapa 3*, versión 1.0.1, Universidad de La Frontera, 2026. [Repositorio en GitHub](https://github.com/franciscoo30/ghaw-h-maintenance-barrozo-paredes).

El [DOI general de Zenodo](https://doi.org/10.5281/zenodo.23176469) dirige a la última versión publicada. Para reproducir el artículo de la Etapa 3, utilice la versión `v1.0.1`. Si cita una versión archivada concreta, use el DOI que figura en su registro de Zenodo.

La [versión 0.1.0 de la Etapa 2](https://doi.org/10.5281/zenodo.23176470) conserva el análisis original. La [versión 1.0.0](https://doi.org/10.5281/zenodo.25342958) incorpora los análisis de [sensibilidad](results/sensitivity.json). La versión 1.0.1 actualiza el manuscrito en PDF y LaTeX y conserva los datos, los scripts y los resultados de la versión 1.0.0.
