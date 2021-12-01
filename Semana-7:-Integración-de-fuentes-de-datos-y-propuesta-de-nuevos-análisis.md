# 1. Resultado de la búsqueda y selección de nuevas fuentes de datos para enriquecer los análisis.
A continuación se muestran las 3 fuentes de datos que se exploraron para integrarlas al trabajo previo del proyecto: 

## Fuente de datos 1 - OpenFlights - [Data](https://openflights.org/)
**OpenFlights** es un repositorio de código abierto de datos de las rutas que tiene cada aeropuerto alrededor del todo el mundo. Esta fuente de datos tiene la información característica de las rutas que se cubren en cada aeropuerto, esto es la duración de la ruta y la distancia que cubre cada ruta y si es una ruta directa o debe hacer paradas. Esta información junto con el trabajo previo se puede hacer un análisis de como el cambio de las pistas de los aeropuertos tienen un efecto en el número de rutas diferentes y su alcance.  

## Fuente de datos 2 - Aerocivil - [Data](https://www.aerocivil.gov.co/atencion/estadisticas-de-las-actividades-aeronauticas/bases-de-datos)
**Aerocivil** es el organismo estatal encargado del control y regulación de la aviación civil en la República de Colombia. Este organismo tiene a disipación libre el acceso de los datos de los vuelos por años, a diferencia de los datos entregados por **Infraestructura Visible**, se tiene información de vuelos internacionales. Esta información adicional puede completar los análisis anteriormente planteados.

## Fuente de datos 3 - DANE - [Data](https://www.dane.gov.co/39)
El Departamento Administrativo Nacional de Estadística de Colombia **DANE**, provee los datos de los censo hecho en 2018 y particularmente la información de la población colombiana por departamento y municipio, adicionalmente se tiene las proyecciones que se estiman para los años 2019 en adelante. Esta información es útil para analizar el crecimiento de los aeropuertos en comparación con el crecimiento de la población donde está ubicado el aeropuerto. 

Por aportar un valor de negocio más grande que las otras fuentes externas de información, se va a optar por añadir la base de datos del **DANE**:

# 2. Resultado del perfilamiento realizado a las fuentes seleccionadas para ser cargadas en la base de datos y extender los análisis.

El perfilamiento de los datos externos se encuentra en el siguiente link, se presta en formato notebook:

[Notebook](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/Perfilamiento%20de%20Datos%20.ipynb)

# 3. Diagrama y descripción del modelo multidimensional propuesto.

A continuación, se muestra el modelo de datos propuesto para esta fase del proyecto. Este modelo tiene en cuenta la historia de la dimensión Aeropuerto. Ahora para tener en cuenta la integración con una fuente externa, se crea la tabla de hechos **cobertura**, la cual contiene la información de cobertura junto con la de población de la fuente de externa y también se agregó la dimensión de **lugar**, la cual contiene información de los departamentos y los municipios:

![Diagrama](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/modelo_semana7.jfif?raw=true)

# 4. Diagrama y descripción del proceso de ETL propuesto.

Se adjunta el diagrama del proceso realizado. 

![etl](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/Diagrama%20de%20ETL.PNG)

Se realizó el proceso de ETL agregando las fuentes adicionales seleccionadas (demografico y divipol) las cuales contienen la información de la población y lo códigos divipol necesario para hacer la transformación de identificadores. En la base de datos demografica lo primero que se hizo fue filtrar los resultados para tener en cuenta únicamente los datos de interés para nuestro análisis (población hombres, población mujeres y población total). Posteriormente se cruzó con la base de datos Divipol para hacer la transformación desde códigos divipol hasta códigos de centros poblados. Se dividió la tabla resultante en la dimensión Lugar y la tabla de hechos Cobertura y se asignaron las llaves correspondientes (teniendo en cuenta el cruce con la dimensión aeropuertos). 

Se adjunta el notebook del ETL realizado 
[ETL](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/ETL%20Final.ipynb)

# 5. Ejemplos de las filas que tienen las dimensiones y tablas de hecho creadas
Las tablas y dimensiones resultantes del ETL anterior, se muestra en el siguiente archivo **SQL**:

[SQL](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/modelo_semana7.sql)

# 6. Documento que incluya el formato sugerido diligenciado para dos nuevos análisis

En la siguiente tabla se relacionan los análisis propuestos: 

![tabla](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/documentacion_analisis.PNG)

Estos análisis pueden ser de mucha utilidad para el ministerio de transporte y alcaldías municipales, ya que les permite conocer la población a la cual está llegando el aeropuerto, y el numero de vuelos que salen según la población que cubre. Con esto se puede definir si existen aeropuertos con mucha demanda, es decir un numero de vuelos muy elevado por cada mil habitantes, indicando que podría ser de utilidad ampliar las características físicas de este, de manera que permitiera un mayor número de vuelos.  

Adicionalmente se podrían tomar decisiones sobre la construcción de nuevos aeropuertos, en las zonas de alta población y donde el aeropuerto más cercano se encuentre a más 40km de distancia o cuente con un flujo muy alto de vuelos, superior al promedio.

Esta información es de gran utilidad, puesto que permite evidenciar necesidades en el transporte aéreo del país.