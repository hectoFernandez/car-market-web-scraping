Progamacion para Ciencia de Datos e Inteligencia Artificial – practica parte dos
La carpeta practica_2_grupo_02.zip   está estructurada en 1 carpeta y dos archivos:
+ Carpeta  código_python: la cual contiene los siguientes archivos:
1. codigo_python_parte_1_actualizado: esta carpeta contiene los scripts de la parte 1, los cuales han sido actualizados debido a que hemos ampliado el número de coches que buscamos para tener más datos y hemos extraído datos de una página adicional por falta de coches. Esta carpeta esta formada por dos archivos:

a. Script Programa_coches.py: este script es el main de la parte 1, el cual contiene la función que se encarga de transformar los datos a CSV y las llamadas a las funciones. Para su ejecución es necesario descomentar en el main las funciones que se quieran ejecutar.

b. Carpeta Pagina_coches: esta carpeta contiene tantos scripts como paginas hemos seleccionado, siendo cada script las funciones necesarias para realizar el web scrapping de dicha página. Hemos hecho uno por cada página debido a que el modo de extracción de datos varía según la página. Ahora voy a mencionar brevemente el contenido de esta carpeta, ya que esta sección solo es una actualización:

i. autocasion.py:  script que extrae los datos de la página de autocasion. Este script es la nueva página que hemos añadido.

ii. Autoscout24_francia.py:  script que extrae los datos de la pagina de Autoscout 24, especialmente de Francia.

iii. Autoscout24_holanda.py:  script que extrae los datos de la página de Autoscout 24, especialmente de Holanda.


iv. clicar.py: script que extrae los datos de la página de clicars

v. cochesmobile.py: script que extrae los datos de la página de cochesmobile.

vi. Flexicar.py: script que extrae los datos de la página de flexicar.

vii. Ocasion_plus_final.py: script que extrae los datos de la página de ocasionplus.

Por último, mencionar que hemos eliminado el script de olx por la falta de datos en esa página.


2. csv_generados: carpeta que contiene los csv generados al realizar el scrapeo de los datos a las páginas de coches.


3. transformación_y_análisis: carpeta que contiene todos los materiales que hemos utilizado para el desarrollo de la segunda entrega de la práctica. Esta carpeta contiene tanto los cvs utilizados como los notebooks donde elaborado las transformaciones y gráficas necesarias. A continuación, primero voy a mencionar todos los csv que se han utilizado al principio:
a. autocasion.csv
b. Autoscout24_francia.csv
c. Autoscout24_holanda.csv
d. clicar.csv
e. cochesmobile.csv
f. flexicar.csv
g. ocasionplus.csv
Ahora, mencionaré aquellos csv utilizados, pero que se han generado tras la limpieza de los anteriores, con sus transformaciones necesarias:
h. coches_alemania.csv : surge de la limpieza del csv cochesmobile.csv .
i. coches_holanda.csv: surge de la limpieza del csv Autoscout24_holanda.csv .
j. coches_españa.csv: surge de la limpieza y fusión de los csv autocasion.csv, clicar.csv, flexicar.csv y ocasionplus.csv
k. coches_francia.csv: surge de la limpieza del csv Autoscout24_francia.csv
Por último vamos a mencionar y comentar los diferentes notebooks de la carpeta:
l. Limpieza.ipynb: este notebook contiene el proceso de limpieza de los csv, donde inicialmente se leen los csv originales y en cada bloque de código se limpia el csv correspondiente y se guarda este nuevo csv  bajo un nombre nuevo (son los csv generados). Este notebook es el principal, ya que se encarga de preparar los datos para los siguientes.

m. año_pais.ipynb: este notebook  lee los nuevos csv y genera las graficas que corresponden a los años de matriculación de cada modelo según el país. Para llevar a cabo esto, se han hecho 4 subplot, uno por país, donde para obtener los datos necesarios para las gráficas hemos ido eligiendo la marca correspondiente y  agrupando por año.


n. kilometraje_precio.ipynb: este notebook lee los nuevos csv  y genera las gráficas  de la relación kilometraje precio de cada marca en el país que corresponde. Generamos 4 graficas divididas cada una en 2 subplot, agrupando en cada uno 3 marcas. Para obtener los datos el proceso que hemos realizado ha sido acceder en el csv correspondiente a las filas cuyo nombre correspondiese al de la marca, accedemos a las columnas kilometro y precio y eliminamos si hay algún dato igual para que la gráfica quede más clara. Por último, generamos la gráfica con ayuda del módulo seaborn. 

o. coches_paises.ipynb: este notebook lee los nuevos csv y  agrupa las mismas marcas de coche de cada país, añadiendo una columna para identificar de que país, esto con la finalidad de poder  hacer las gráficas que comparen la cantidad del mismo coche que se compra por país.

Para el desarrollo de la práctica 2 las dependencias utilizadas han sido:
+ selenium==4.25.0
+ webdriver-manager==4.0.2
+ matplotlib==3.9.2
+ pandas==2.2.3  
+ seaborn==0.13.2

+ presentación.pdf: presentación en formato pdf de la practica.

+ README.txt : archivo de texto plano que explica la estructura de la carpeta.
