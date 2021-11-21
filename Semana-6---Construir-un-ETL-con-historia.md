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

Teniendo en cuenta la naturaleza de los datos 

