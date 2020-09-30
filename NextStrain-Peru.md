Welcome to the peru_september wiki!

Este tutorial fue escrito por Pedro E. Romero ``pedro.romero(arroba)upch.pe``
Twitter: ``@quipupe``, 

Colaboración: Diego Cuicapuza (UPCH) y Luis Solis (UNMSM).

Citar como: ``Romero PE, Cuicapuza, D, Solis D. 2020. Nexstrain Peru. Disponible en: https://github.com/quipupe/peru_september/wiki/NextStrain-Peru``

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
### Preparando los datos en Linux
Usamos la terminal para poder eliminar ciertas características de los nombres. En particular borraremos información redundante como hCoV-19/Peru/ y estandarizamos que los nombres de las secuencias coincidan en el ``fasta`` y en el ``tsv``.

```
# Contar cuantas secuencias tenemos (227)
grep -c ">" gisaid_hcov-19_2020_09_23_19.fasta

#Los nombres de las secuencias son parecidos a este
>hCoV-19/Peru/LIM-010/2020|EPI_ISL_415787|2020-03-10

#Elminar todo lo que se encuentre después de la barra p pipe "|" en los nombres de las secuencias, hCoV-19/ y /2020
cat gisaid_hcov-19_2020_09_23_19.fasta | sed -r 's/\|.*//g' | sed 's/hCoV-19\/Peru\///g' | sed 's/\/2020//g' > sequences.fasta
#De esta manera llegamos al archivo sequences.fasta que se encuentra en la carpeta compartida
```

### Configurar directorios
Se debe crear cuatro carpetas
```
mkdir config
mkdir data
mkdir results
mkdir auspice
```
La metadata y las secuencias fasta van a ``data``, ``config`` debe tener el genoma de referencia ``coronavirus.gb`` y además se deben crear dos archivos ``colors.tsv`` y ``lat_longs.tsv``. En ``config`` también debe ir el archivo ``auspice_config.json``. Los archivos se encuentran en el Google Drive en la carpeta ``config``. 
```
#colors.tsv
region	Lima	#ffbfb5
region	Huanuco	#009e73
region	Ica	#0072b2
region	Arequipa	#cc79a7
region	Lambayeque	#0072b2
region	Loreto	#009e73
region	Cusco	#cc79a7
region	Ancash	#cc79a7
region	Junin	#cc79a7
region	La Libertad	#0072b2
region	Cajamarca	#cc79a7
region	Callao	#0072b2
region	Ucayali	#009e73

#lat_longs.tsv
region	Lima	-12.04318	-77.02824
region	Huanuco	-9.93062	-76.24223
region	Ica	-14.0639	-75.7292
region	Arequipa	-16.39889	-71.535
region	Lambayeque	-6.70111	-79.90611
region	Loreto	-3.75	-73.2444
region	Cusco	-13.52264	-71.96734
region	Ancash	-9.52779	-77.5277
region	Junin	-11.15895	-75.99304
region	La Libertad	-9.63306	-77.7417
region	Cajamarca	-7.15639	-78.5156
region	Callao	-12.0542	-77.1289
region	Ucayali	-8.37915	-74.55387
``` 

## Augur
Para instalar augur sigue los pasos en este enlace: https://nextstrain.org/docs/getting-started/local-installation#install-augur--auspice-with-conda-recommended o este enlace: https://docs.nextstrain.org/projects/augur/en/stable/installation/installation.html
o si estás en Linux, prueba:
```
curl http://data.nextstrain.org/nextstrain.yml --compressed -o nextstrain.yml
conda env create -f nextstrain.yml
conda activate nextstrain
npm install --global auspice

# Si están instalados correctamente, estos comandos deberían funcionar
augur -h
auspice -h

# Para salir del ambiente conda
conda deactivate
```
Es preferible usar el ambiente ``miniconda`` o ``conda``. También deberás tener instalado el programa ``mafft`` para realizar los alineamientos, usar las instrucciones en este enlace: https://mafft.cbrc.jp/alignment/software/source.html o este otro enlace: https://mafft.cbrc.jp/alignment/software/installation_without_root.html si no tienes permiso de administrador.

Para construir los árboles necesitaras ``IQ-TREE`` el cual puede ser obtenido desde aqui: http://www.iqtree.org/#download

### Nota importante
En general, debes ubicar la carpeta donde se encuentre el archivo ejecutable del programa, escribir ``pwd`` esa dirección, por ejemplo para mí normalmente es ``/home/quipu/carpeta_del_programa`` Esta dirección debe ser copiada luego abrir el archivo ``bashrc`` usando ``nano ~/.bashrc`` y al final de este archivo colocar este código ``export PATH=$PATH:/home/quipu/carpeta_del_programa`` que le dice a Linux donde está el ejecutable (PATH). Cada vez que se instale un programa nuevo se debería agregarlo al PATH. Finalmente para que pueda ser usado desde cualquier lugar, se ejecuta ``source ~/.bashrc``.

Los comandos de ``augur`` están acá
https://docs.nextstrain.org/projects/augur/en/stable/usage/cli/cli.html

### Paso 0. (opcional) Filtrar las secuencias por region
```
#Este comando no es necesario por ahora, solo servirá cuando tengamos más representación de genomas de Peru
augur filter   --sequences data/sequences.fasta   --metadata data/metadata.tsv   --output results/filtered.fasta   --group-by region year month --sequences-per-group 50  
```
### Paso 1. Alinear las secuencias
```
augur align   --sequences data/sequences.fasta   --reference-sequence config/coronavirus.gb   --output results/aligned.fasta   --fill-gaps  --nthreads 8

```
### Paso 2. Construir el árbol filogenético
```
augur tree   --alignment results/aligned.fasta   --output results/tree_raw.nwk   --nthreads 8 
```
### Paso 3. Calibrar el árbol
Este paso demora un poco más que los demás
```
augur refine   --tree results/tree_raw.nwk   --alignment results/aligned.fasta   --metadata data/metadata.tsv   --output-tree results/tree.nwk   --output-node-data results/branch_lengths.json   --timetree   --coalescent skyline --clock-rate 0.00074 --clock-std-dev 0.0004 --date-confidence   --date-inference marginal   --clock-filter-iqd 4
```
### Paso 4. Reconstruir características ancestrales
```
augur traits   --tree results/tree.nwk   --metadata data/metadata.tsv   --output results/traits.json   --columns region --confidence  
```
### Paso 5. Reconstruir secuencias ancestrales
```
augur ancestral   --tree results/tree.nwk   --alignment results/aligned.fasta   --output-node-data results/nt_muts.json   --inference joint
```
### Paso 6. Traducir las secuencias a amino ácidos
```
augur translate   --tree results/tree.nwk   --ancestral-sequences results/nt_muts.json   --reference-sequence config/coronavirus.gb   --output results/aa_muts.json
```
### Paso 7. Exportar usando Augur
```
augur export v2   --tree results/tree.nwk   --metadata data/metadata.tsv   --node-data results/branch_lengths.json               results/traits.json               results/nt_muts.json               results/aa_muts.json   --colors config/colors.tsv   --lat-longs config/lat_longs.tsv   --auspice-config config/auspice_config.json   --output auspice/coronavirus.json 
```
## Auspice
### Paso 8. Observar con Auspice
```
auspice.js view --datasetDir auspice/
```
Los resultados pueden verse localmente luego de correr ``auspice`` en esta dirección: http://localhost:4000 

o en esta web
https://nextstrain.org/community/quipupe/peru_september

## NextStrain
Al observar el portal NextStrain desde el enlace de arriba o localmente (generado por Augur/Auspice) podemos ver de varias maneras los datos.
Por fecha de muestreo:

![image](https://user-images.githubusercontent.com/65085733/94349277-95ece200-0008-11eb-8ab3-72df759494c3.png)

Por ubicación geográfica:

![image](https://user-images.githubusercontent.com/65085733/94349307-d64c6000-0008-11eb-8268-e94f60b3833e.png)

Por linaje (según la clasificación Pangolin)

![image](https://user-images.githubusercontent.com/65085733/94349318-03990e00-0009-11eb-8f8f-5eb0438c250a.png)

Incluso, es posible ver la distribución de mutaciones entre los linajes virales. Por ejemplo, la mutación D614G en la proteína Spike

![image](https://user-images.githubusercontent.com/65085733/94349342-25929080-0009-11eb-9d6a-766ef7443a65.png)

También es posible seguir la posible ruta de transmisión viral dentro del país

![image](https://user-images.githubusercontent.com/65085733/94349398-b0738b00-0009-11eb-911c-a1629fb551b3.png)

o ver la acumulación de mutaciones en distintos genes

![image](https://user-images.githubusercontent.com/65085733/94349420-e7e23780-0009-11eb-9bb1-832c0a15e6eb.png)

Además, se puede estimar la tasa de sustituciones en las muestras peruanas

![image](https://user-images.githubusercontent.com/65085733/94349647-211ba700-000c-11eb-8057-02ad88061bf6.png)
