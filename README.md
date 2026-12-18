# Código utilizado en el TFM / Code for the Final Master Project

<p align="center">
  <img src="img/logo_uc3m.png" alt="logo Universidad Carlos III de Madrid">
</p>

:uk:
R code for my Master's Thesis *Children and young people’s perceptions of the natural environment in England* (García Sánchez, 2026). Submitted in July 2026 as the final project of the [Master in Statistics for Data Science](https://www.uc3m.es/master/statistics-data-science) at Charles III University of Madrid.

The code is divided into three parts for better organization. Section references correspond to the thesis document. The content of each part is described below:

1. **Preprocessing**: Code for the selection of rows and columns, recoding of variables and creation of new variables (Section 2.2).
2. **Indicators**: Code for the computation of the seven indicators (Section 2.3).
3. **Clusters**: Code for the computation of distances, selection of the number of clusters and application of the k-medoids algorithm (Section 2.4).

Data are not provided in this repository but may be obtained from the UK Data Service [here](http://doi.org/10.5255/UKDA-SN-9175-3).

:es:
Código en R para mi TFM *Children and young people’s perceptions of the natural environment in England* (García Sánchez, 2026). Presentado en 2026 como trabajo final del [Máster en Estadística para Ciencia de Datos](https://www.uc3m.es/master/estadistica-ciencia-datos) de la Universidad Carlos III de Madrid.

Se divide el código en tres partes para una mejor organización. Las referencias a secciones corresponden al documento del TFM. A continuación se describe el contenido de cada una:

1. **Preprocessing**: Código para la selección de filas y columnas, la recodificación de variables y la creación de nuevas variables (sección 2.2).
2. **Indicators**: Código para la construcción de los siete indicadores (sección 2.3).
3. **Clusters**: Código para el cómputo de las distancias, la selección del número de clústers y la aplicación del algoritmo k-medoids (sección 2.4).

El conjunto de datos no se provee en este repositorio pero puede descargarse desde el sitio de UK Data Service [aquí](http://doi.org/10.5255/UKDA-SN-9175-3).

<p align="center">
  <img src="img/logo_naturalengland.png" alt="logo Natural England" height="250">
  <img src="img/captura_ukdata.png" alt="captura UK Data Service" height="250">
</p>

## Herramientas / Tools
- [R](https://www.R-project.org/) (version 4.5.3) / [Quarto](https://quarto.org/)
- [Overleaf](https://www.overleaf.com/) / [LaTeX](https://www.latex-project.org/) / [BibTeX](https://www.bibtex.org/)

**R packages / Paquetes de R**
- [readxl](https://CRAN.R-project.org/package=readxl) / [tidyverse](https://www.tidyverse.org/) / [dlookr](https://CRAN.R-project.org/package=dlookr) / [naniar](https://CRAN.R-project.org/package=naniar) / [writexl](https://CRAN.R-project.org/package=writexl)
  - Data importing and transforming, exploratory data analysis / Importación y transformación de datos, análisis exploratorio de datos.
- [survey](https://CRAN.R-project.org/package=survey) / [ggsurvey](https://CRAN.R-project.org/package=ggsurvey) / [summarytools](https://CRAN.R-project.org/package=summarytools) / [jtools](https://CRAN.R-project.org/package=jtools)
  - Weighted descriptive statistics and plots / Estadísticas descriptivas ponderadas y gráficos.
<p align="center">
  <img src="img/grafico_ggsurvey.png" alt="grafico con ggsurvey" height="300">
  <img src="img/tabla_summarytools.png" alt="tabla con summarytools" height="300">
</p>

- [FactoMineR](https://CRAN.R-project.org/package=FactoMineR) / [factoextra](https://CRAN.R-project.org/package=factoextra)
  - Weighted PCA for the well-being indicator / ACP ponderado para el indicador de bienestar.
 <p align="center">
  <img src="img/grafico_factominer.png" alt="grafico con factominer" height="400">
</p>
  
- [dbrobust](https://CRAN.R-project.org/package=dbrobust)
  - Robust generalized Gower distance for mixed-type weighted data / Distancia de Gower generalizada robusta para datos mixtos ponderados.
- [WeightedCluster](https://CRAN.R-project.org/package=WeightedCluster)
  - Weighted k-medoids and average silhouette width / k-medoids ponderado y ancho medio de silueta.
  <p align="center">
  <img src="img/grafico_weightedcluster.png" alt="grafico con WeightedCluster" height="350">
</p>
  
- [sf](https://CRAN.R-project.org/package=sf) / [ggrepel](https://CRAN.R-project.org/package=ggrepel) / [ggnewscale](https://CRAN.R-project.org/package=ggnewscale) / [patchwork](https://CRAN.R-project.org/package=patchwork) / [pheatmap](https://CRAN.R-project.org/package=pheatmap)
  - Maps and figures / Mapas y figuras.
 <p align="center">
  <img src="img/grafico_sf.png" alt="grafico con sf" height="380">
  <img src="img/grafico_pheatmap.png" alt="grafico con pheatmap" height="380">
</p>

## How to cite / Cómo citar
> García Sánchez, S. (2026). *Children and young people's perceptions of the natural environment in England* [Master's thesis, Universidad Carlos III de Madrid].

```bibtex
@mastersthesis{garcia2026children,
  author = {García Sánchez, S.},
  title   = {Children and young people's perceptions of the natural environment in {E}ngland},
  school = {Universidad Carlos III de Madrid},
  address = {Madrid, Spain},
  year   = {2026},
  month   = jul
}
```
