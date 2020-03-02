Ejecutar una consulta contra una tabla de hechos con decenas de millones de registros puede ser costoso. Para resolver esta problemática es habitual crear **tablas agregadas** que contengan la misma información pero más agrupada (por ejemplo, además de tener las ventas tickets a tickets, podemos tener una tabla con las ventas diarias, o por producto...).

**Crono** es capaz de aprovechar la existencia de **tablas agregadas** escogiendo en cada ocasión la tabla más conveniente según la consulta del usuario.

Definir las tablas agregadas en Crono Metadata es muy sencillo:

1. Se tiene que definir el diagrama de la tabla de hechos agregada
2. Se tiene que indicar cuál es la tabla de hechos detallada de cada tabla agregada



### Diagrama de la tabla agregada



### Propiedades de la tabla agregada



