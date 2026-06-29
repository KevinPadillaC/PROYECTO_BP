##### **Automatización de Análisis y Visualización de Datos Climáticos**

###### **Descripción del proyecto**



Este proyecto tiene como objetivo automatizar el análisis y la visualización de datos climáticos mediante Python. Se trabajó con una base de datos de 1.000.000 registros correspondientes a 10 ciudades de Estados Unidos, con información climática desde el 01/01/2024 hasta el 18/05/2024.



El análisis fue desarrollado en Jupyter Lab utilizando herramientas de programación para cargar, limpiar, transformar, analizar y visualizar los datos de forma ordenada y reproducible.



**Archivo utilizado**

Weather\_Data-1.csv: base de datos climáticos.

PROYECTOBP-Copy2.ipynb: notebook principal del proyecto.

Variables principales



La base contiene las siguientes variables:



**Location:** ciudad registrada.

**Date\_Time:** fecha y hora del registro.

**Temperature\_C:** temperatura en grados Celsius.

**Humidity\_pct:** humedad relativa en porcentaje.

**Precipitation\_mm:** precipitación en milímetros.

**Wind\_Speed\_kmh:** velocidad del viento en km/h.



###### **Metodología**



El flujo de trabajo incluyó:



Carga del archivo CSV con Pandas.

Revisión de valores nulos, fechas inválidas y duplicados.

Tratamiento de registros repetidos por ciudad y fecha/hora mediante agrupación y promedio.

Creación de columnas temporales: año, mes, día, hora, fecha y periodo mensual.

Cálculo de estadísticas descriptivas.

Creación de la variable derivada Sensacion\_Termica.

Aplicación de filtros avanzados con Pandas para identificar condiciones climáticas.

Generación automática de gráficos mediante funciones y bucles.

Visualización de resultados con Matplotlib y Seaborn.



**Librerías utilizadas**

Python

Pandas

NumPy

Matplotlib

Seaborn

###### 

###### **Resultados principales**

###### 

Después del tratamiento de registros repetidos, la base final quedó conformada por 786.469 registros únicos por ciudad y fecha/hora.



Entre los principales resultados se obtuvo:



**Temperatura promedio general:** 14,77 °C.

**Humedad promedio general**: 60,03 %.

**Precipitación promedio general:** 5,11 mm.

**Velocidad promedio del viento:** 15,00 km/h.

**Sensación térmica promedio:** 17,78.



También se identificaron condiciones climáticas mediante filtros exploratorios, como temperatura alta, temperatura bajo cero, humedad alta, precipitación baja, precipitación alta, viento alto y sensación térmica alta.



Phoenix presentó un comportamiento atípico dentro del dataset, debido a que registró la menor temperatura promedio y mayores porcentajes de temperatura bajo cero y precipitación alta.



###### **Visualizaciones generadas**



El notebook incluye gráficos como:



Tendencia mensual de temperatura promedio.

Precipitación promedio mensual.

Diagramas de caja por ciudad.

Gráfico de condiciones climáticas generales.

Mapa de calor de condiciones climáticas por ciudad.

Consideraciones



Los filtros aplicados en este proyecto tienen un enfoque exploratorio y no representan alertas meteorológicas oficiales.



Además, mayo debe interpretarse con precaución, ya que el conjunto de datos solo contiene registros hasta el 18/05/2024.



**Cómo ejecutar el proyecto**

Descargar o clonar el repositorio.

Abrir el notebook PROYECTOBP-final.ipynb en Jupyter Lab.

Verificar que el archivo Weather\_Data-1.csv esté en la misma carpeta.(Descargarlo desde el enlace de onedrive que se adjunta en la aula virtual, por tamaño del archivo no se pudo subirlo a GITHUB)

Ejecutar las celdas del notebook en orden.

Revisar las tablas y gráficos generados.



**Kevin Padilla**

Proyecto de Bases de Programación

Facultad de Ingeniería en Ciencias de la Tierra

