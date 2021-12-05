## Entregable1. Diagrama definitivo de los modelos multidimensionales utilizados en el proyecto y descripción con la justificación de los últimos ajustes realizados.

A continuación, se muestra el modelo de datos final utilizado para el desarrollo del proyecto. Este modelo tiene en cuenta la historia de la dimensión Aeropuerto. Ahora para tener en cuenta la integración con una fuente externa, se tiene la tabla de hechos **cobertura**, la cual contiene la información de cobertura junto con la de población de la fuente de externa y también se tiene la dimensión de **lugar**, la cual contiene información de los departamentos y los municipios:

![Diagrama](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/modelo_semana7.jfif?raw=true)

## Entregable2. Análisis desarrollados durante la semana 7. 

Se incluye el tablero de Power Bi actualizado con los dos análisis que se realizaron en la semana anterior. Estos se pueden observar en la pagina de "Cobertura" y "Vuelos". Con estos tableros se pueden realizar análisis sobre la cobertura de los aeropuertos en relación con la población de los municipios que cubre, y la distancia promedio al aeropuerto más cercano. En el tablero de vuelos se pueden analizar la cantidad de vuelos salientes con respecto a la población que cubre. 

[Tablero](https://app.powerbi.com/view?r=eyJrIjoiYjVlYTViN2YtMDA4MS00ZDA1LTg1MjctODIxMWYxYTM1ZDY4IiwidCI6ImZhYmQwNDdjLWZmNDgtNDkyYS04YmJiLThmOThiOWZiOWNjYSIsImMiOjR9)

## Entregable3. Diagrama de arquitectura de componentes del proyecto y propuesta de metodología para realizar la última etapa del proyecto.


![arquitectura](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/Arquitectura.PNG)

Se adjunta la imagen de la arquitectura de solución. La cual como se puede observar consta de un Stagging area, donde realizamos el proceso de ETL de las fuentes de datos, se crean las tablas que harán parte del modelo multidimensional, que posteriormente será cargado en el Data Warehouse en SQL, en el cual se almacenarán los datos para finalmente ser visualizados a través de análisis OLAP o tableros de control.  

Para la última etapa del proyecto se propone incluir la información de vuelos internacionales para lograr un entendimiento global del numero de vuelos salientes y entrantes en los aeropuertos de Colombia, y así poder analizar como es el tráfico aéreo de forma completa. 

## Entregable4 

Se adjunta el link del Padlet donde se puede encontrar el video, junto a la imagen de evidencia de publicación. 

[link padlet](https://uniandes.padlet.org/miadvirtualmde/tk6fqm9rfqrygqu7)

El video se encuentra en el grupo C/Grupo 22

![evidencia](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/Padlet_video.PNG)

## Entregable5. Evaluación del video de otro grupo y su publicación en el padlet respectivo. La evaluación debe incluir comentarios y calificación asociados a los siguientes criterios.

Se realiza la evaluación
- **Claridad de los análisis realizados, los actores beneficiados con los análisis y las acciones o decisiones que pueden tomar esos actores con los análisis. (80/80)** 
La información está completa, se considera que los análisis realizados son claros y relevantes para el proyecto. 

- **Lenguaje utilizado, calidad de las imágenes y del sonido. (20/20)**
El lenguaje fue el adecuado y el video está en excelentes condiciones de audio y video. 

Se adjunta imagen de la evaluación del grupo.  

![calificaciom](https://github.com/veronicaquiroga/Entrega_ETL/blob/main/Calificacion_semana8.PNG)