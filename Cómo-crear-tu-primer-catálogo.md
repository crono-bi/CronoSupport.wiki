## Introducción

El catálogo es la capa semántica del entorno Business Intelligence. 

...

## Crear un catálogo

Es sencillo crear un catálogo siguiendo estos pasos:

1. Crear la conexión
2. Crear los diagramas (uno o varios)
3. Crear la objetos de negocio
4. Validar el funcionamiento del catálogo

### Crear la conexión

Al hacer clic en "Crear nuevo catálogo" aparece el formulario de "Configurar conexión"

![Configurar conexión](images/configurar-conexion.png)



Si la base de datos donde se encuentra tu información es **SQL Server**, simplemente completa la información de conexión (servidor, base de datos y usuario).

También puedes configurar una conexión a cualquier otra base de datos desde el panel de conexión "Genérica".

Una vez completado el formulario pulsa el  botón "Verificar conexión" para confirmar que todos los datos con correctos.

![Conexión correcta](images/conexion-correcta.png)



### Crear los diagramas 

Los diagramas -o copos de nieve- son una pieza fundamental del catálogo. **Crono** generará las consultas SQL a la base de datos en función de los diagramas definidos.

Cada diagrama esta formado por una tabla central -o tablas de hechos- y un conjunto de dimensiones. Las tablas están conectadas entre sí a través de las **relaciones**. 

Se debe crear un diagrama para cada _tabla de hechos_ del modelo.  

Para crear un diagrama siga los siguientes pasos:

1. Pulse el botón "Nuevo copo de nieve" y seleccione la tabla de hechos.
2. Arrastre una tabla de dimensión desde la vista "Base de datos" encima de la tabla de hechos.
3. Aparecerá el formulario de "Configurar relación" y deberá seleccionar los campos que definen la relación entre los dos campos. También debe especificar el tipo de relación (**INNER JOIN** o **LEFT JOIN**) 
4. Del mismo modo, repita los pasos 2 y 3 para cada una de las tablas que forman el diagrama.

En el artículo [cómo crear un diagrama](cómo-crear-un-diagrama.md) se muestra ese proceso paso a paso con imágenes explicativas.

