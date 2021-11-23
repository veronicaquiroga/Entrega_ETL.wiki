## 1. Nueva versión del modelo multidimensional con historia

### 1.1 Modelo multidimensional propuesto

En la imagen adjunta se muestra el modelo multidimensional con manejo de historia en la dimensión aeropuertos que fue propuesto. 

![Diagrama](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/modelo.jpeg?raw=true)


### 1.2 Descripción del modelo propuesto 

La actualización en los datos de infraestructura visible, adiciona nueva información sobre la historia de los aeropuertos, por lo cual se tuvieron que realizar ajustes al modelo inicial propuesto. Se decidió dar un manejo de **tipo 2** a la historia de los aeropuertos, guardando las nuevas entradas para cada aeropuerto como nuevas filas, agregando 3 columnas, dos columnas de fecha para indicar inicio de la vigencia y el fin de la vigencia y una tercera en la que indica si el dato es el activo o no, de esta forma que permita conocer como estos han cambiado con los años. 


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