Welcome to the peru_september wiki!

Este tutorial fue escrito por Pedro E. Romero ``pedro.romero(arroba)upch.pe``
Twitter: ``@quipupe``, y con la colaboración con Diego Cuicapuza (UPCH) y Luis Solis (UNMSM).

# Análisis de muestras de Perú al 23 de setiembre 2020
### Preparando los datos de GISAID en Excel y RStudio
Obtener las muestras de GISAID, al 23 de setiembre 2020, 227 genomas de buena calidad.
https://www.gisaid.org/
![image](https://user-images.githubusercontent.com/65085733/90904217-9acccf00-e394-11ea-9cdf-d46b6d0b5f8e.png)

Se deben descargar dos archivos, las secuencias en formato ``fasta`` y la metadata en formato ``tsv``.
Descargué los genomas completos excluyendo los que tienen baja cobertura y los que presentar algún aviso de error.
Los archivos a utilizar se encuentran en la carpeta ``NextStrain`` en este enlace:
https://drive.google.com/drive/folders/110AS1iIyerUmLieoIUVwDCK4BDjaWYRj?usp=sharing

El archivo original si lo descargas desde GISAID tiene estos headers de las columnas. 

``Virus name	Accession ID	Collection date	Location	Host	Additional location information	Gender	Patient age	Patient status	Passage	Specimen	Additional host information	Lineage	Clade
`` 
![image](https://user-images.githubusercontent.com/65085733/90907696-ebdec200-e398-11ea-9f0d-815ba6894721.png)

El archivo ``metadata.tsv`` modificado tiene estos headers ``strain	accession	date	location	country	city	town	host	gender	age	status	passage	specimen	additional_info	lineage	clade``

Preferimos usar R para que la modificación de la tabla sea más automática. Usaremos la versión RStudio.

```
# En RStudio, comenzar eligiendo el directorio de trabajo, la dirección depende de dónde guardaste el archivo en tu computador
setwd('../Desktop/coronavirus/tutorial/')
# Cargar estas bibliotecas, si no están instaladas, instalarlas primero.
library(dplyr)
library(tidyverse)
# Leer la tabla csv
input <- read.csv("metadata_original.csv", header = T)
attach(input)
head(input)

# output1 separara los nombres dentro de la variable virus.name y solo nos quedaremos con pais e ID
output1 <- input %>% separate(Virus.name, c("hcov", "pais", "ID", "year"), sep = "/") # Separar mediante "/"
output1 <-unite(output1, strain,c(2,3),  sep = "/") # Unir la dos primeras variables
output1<-output1[,-c(1,3)]
head(output1)