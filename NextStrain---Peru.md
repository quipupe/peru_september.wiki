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
Los archivos originales a utilizar se encuentran en la carpeta ``23set`` en este enlace:
https://drive.google.com/drive/folders/110AS1iIyerUmLieoIUVwDCK4BDjaWYRj?usp=sharing

El archivo original si lo descargas desde GISAID tiene estos headers de las columnas. 

``Virus name	Accession ID	Collection date	Location	Host	Additional location information	Gender	Patient age	Patient status	Passage	Specimen	Additional host information	Lineage	Clade
`` 
![image](https://user-images.githubusercontent.com/65085733/90907696-ebdec200-e398-11ea-9f0d-815ba6894721.png)

El archivo ``metadata.tsv`` modificado deberá tener estos headers ``strain	accession	date	location	country	city	town	host	gender	age	status	passage	specimen	additional_info	lineage	clade``

Preferimos usar R y RStudio para que la modificación de la tabla sea más automática.

```
# En RStudio, comenzar eligiendo el directorio de trabajo, la dirección depende de dónde guardaste el archivo en tu computador
setwd('../Desktop/coronavirus/tutorial/')
# Cargar estas bibliotecas, si no están instaladas, instalarlas primero.
# Cargar librerias a usar.
library(dplyr)
library(tidyverse) # pipe podra ser usado al ejecutar esta "%>%"
setwd('../Desktop/coronavirus/tutorial/')
# Cargar base de datos y renombra con input #
input<- read.table("gisaid_hcov-19_2020_09_23_19.tsv", header = T, sep = "\t")
attach(input)
head(input)

#ouput1 separara los nombres dentro de la variable virus.name y solo nos quedaremos con el ID
output1 <- input %>% separate(Virus.name, c("hcov", "pais", "ID", "year"), sep = "/") # Separar mediante "/"
output1 <-unite(output1, strain,3,  sep = "/") # Unir la dos primeras variables
output1<-output1[,-c(1,2,4)]
head(output1)

#output2 separa a las variables dentro de Location
output2 <- output1 %>% separate(Location, c("continent", "country", "region", "city"), sep = " / ") # Separar mediante "/"
output2<-output2[,-9]
names(output2)

#Reemplazar los nombres
names(output2) <- c("strain",	"accession",	"date",	"location",	"country",	"region", "city",	"host",	"gender",	"age",	"status",	"passage",	"specimen",	"additional_info",	"lineage",	"clade")
names(output2)

#Copiar output2 como ouput
output <- output2
head(output)
#View(output)

#Cambiar nombres incorrectos
#solo de ejemplo para otras ciudades, no utilizar en el caso de Peru
#output$region[output$region== "ParanÃ¡"] <- "Parana"
#output$region[output$region== "SÃ£o Paulo"] <- "Sao Paulo"
#output$region[output$region== "Amazonas State"] <- "Amazonas"
#output$region[output$region== "CearÃ¡"] <- "Ceara"
#output$region[output$region== "GoiÃ¡s"] <- "Goiais"
#output$region[output$region== "Ciudad Autonoma de Buenos Aires"] <- "Buenos Aires"
#output$region[output$region== "MaranhÃ£o"] <- "Maranhao"
#output$region[output$region== "Minas gerais"] <- "Minas Gerais"
#output$region[output$region== "Amazonas State"] <- "Amazonas"
#output$region[output$region== "Cienaga De Oro"] <- "Cienaga"

#Cambiar los nombres de otras variables
output$gender[output$gender== "male "] <- "Male"
output$gender[output$gender== "male"] <- "Male"
output$gender[output$gender== "Male "] <- "Male"
output$gender[output$gender== " Male"] <- "Male"
output$specimen[output$specimen== "Naso-pharyngeal swab"] <- "Nasopharyngeal swab"
output$specimen[output$specimen== "Nasopharingeal swab"] <- "Nasopharyngeal swab"
output$specimen[output$specimen== "nasopharyngeal swab"] <- "Nasopharyngeal swab"
output$specimen[output$specimen== "Oro-pharyngeal swab"] <- "Oropharyngeal swab"
output$status[output$status== "unknow"] <- "unknown"
output$host[output$host== " Human"] <- "Human"
output$passage[output$passage== "Original "] <- "Original"

# Definir variables categoricas para facilitar el trabajo 
output$city<-factor(output$city)
output$region<-factor(output$region)
output$gender<-factor(output$gender)
output$specimen<-factor(output$specimen)
output$lineage<-factor(output$lineage)
output$clade<-factor(output$clade)
output$status<-factor(output$status)
output$country<-factor(output$country)
output$host<-factor(output$host)
output$passage<-factor(output$passage)
str(output)

#Resumen de las variables
summary(output)

table(output$region)

#Guardar el output
write.table(output, file = 'metadata2.tsv', quote = F, row.names = F, sep = "\t")
```
