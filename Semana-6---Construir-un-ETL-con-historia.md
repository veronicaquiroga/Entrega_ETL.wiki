## 1. Nueva versión del modelo multidimensional con historia

### 1.1 Modelo multidimensional propuesto

En la imagen adjunta se muestra el modelo multidimensional con manejo de historia en la dimensión aeropuertos que fue propuesto. Para manejar la historia de los datos de la dimensión Aeropuerto, se propone la forma **Tipo 2**. Está propuesta está basada en el hecho que se hace entrega de datos nuevos cada año para cada aeropuerto, por lo tanto solo al año los datos van cambiar por lo tanto  también su tamaño, por lo que añadir nuevas filas no va a significar un problema de rendimiento.

![Diagrama](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/modelo_semana7.jfif?raw=true)


### 1.2 Descripción del modelo propuesto 

Debido a la actualización en los datos de infraestructura visible, se modifica el modelo anteriormente propuesto aplicando la forma **Tipo 2**, con lo cual es necesario modificar la dimensión aeropuertos para guardar la historia de los cambios de esta dimensión. La dimensión HistoriaAeropuerto ahora contiene 3 columnas nuevas, dos columnas de fecha para indicar inicio de la vigencia y el fin de la vigencia y una tercera en la que indica si el dato es el activo o no. El dato se va considerar actual si la tiene el año más actual de todos los datos que se tienen. Con lo anterior se va asegurar de guardar los datos históricos y permite trabajar con los datos actuales. 

El proceso de construcción de este modelo se presenta a continuación con el proceso de **ETL con Historia**, que tuvo como base el análisis anterior y los nuevos datos entregados.


### 1.3 Scripts de creación de las tablas 

El archivo **SQL** con la creación de las tablas se encuentra a continuación: [SQL](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/modelo.sql) 

## 2. Proceso ETL 

### 2.1 Descripción y justificación del ETL 

Para el proceso de ETL con historia, como se mencionó anteriormente, se decidió trabajar un manejo de historia tipo 2, en el que se agregan 3 columnas, dos de ellas para indicar el inicio y el fin de la vigencia y una tercera que nos indica si el dato es el dato actual o no. Para esto se crearon las columnas "InicioVigencia", "FinalVigencia" y "Actual". Se trabajó de esta forma debido a la naturaleza de los datos, en los que estos son actualizados una vez cada año. 

En la siguiente imagen se muestra el diagrama del proceso de ETL realizado. 
![diagrama_ETL](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/Diagrama%20de%20ETL.PNG)

A pesar de que para el manejo de los datos en este caso no se vio necesario de una función que analizara el cambio de cada atributo en una nueva versión (puesto que únicamente se encontraban cambios en 3 de ellos), esta función fue creada a manera de ejemplo de un proceso que podría ser necesario en otros casos para realizar un proceso de ETL con historia. Esta función permite actualizar una base de datos, realizando una comparación entre la base de datos antigua y los datos nuevos, en el proceso, la función crea una columna que tendrá valor de 0 si la fila es igual a la anterior, 1 si la llave natural ya existía y alguno de sus atributos cambió y -1 si la llave no existía previamente. Posterior a esto la función elimina los datos que se agregaron pero no tuvieron un cambio con respecto a la base de datos anterior, crea los registros nuevos si estos existen y actualiza los registros existentes. 

En el notebook adjunto se encuentran el ETL que manejamos para este proyecto, y la función creada. 

### 2.2 Estadísticas sobre filas y columnas 

En el notebook asociado se muestran las estadísticas creadas sobre la tabla de hechos, puesto que es la tabla que contiene la mayor cantidad de información. Estas estadísticas se pueden observar en el item "Ejecutamos lo construido", en el cual se llama la función ETL y con ella se imprimen algunas caracteristicas sobre las dimensiones como el tamaño de estas y las columnas que contienen.

### 2.3 Código del ETL 

En el siguiente link se encuentra el notebook con el código de ETL creado. 

[ETL](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/ETL%20con%20Historia%20Final.ipynb)

## Evaluación de pares 

Se realizó la evaluación al grupo #20. En el siguiente link se adjunta el análisis OLAP realizado por este grupo. 

[OLAP](https://github.com/veronicaquiroga/Entrega_ETL/wiki/Semana-6---Construir-un-ETL-con-historia/_edit)

1. Claridad de los análisis realizados (35 / 40 )
Buen trabajo. Se baja un poco la calificación por que las graficas utilizadas al tener tanta información, se hacen dificiles de leer. No se ve la necesidad de incluir el mes en una tabla de lugares porque de esta forma empieza a haber un exceso de barras. 

2. Relevancia de los actores beneficiados con los análisis (30 / 30) 
Excelente. Los análisis propuestos evidencian los actores y se considera pertinente. 

3.  Claridad y utilidad de las acciones o decisiones que pueden tomar esos actores con el análisis propuesto (30 / 30)
Excelente. Los análisis propuestos evidencian las acciones que se pueden tomar y se considera pertinentes. 

A continuación se adjunta la evidencia de la calificación realizada. 

![calificacion](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/calificaci%C3%B3n.PNG)