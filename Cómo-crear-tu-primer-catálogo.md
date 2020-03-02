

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



En el artículo sobre [cómo crear un diagrama](Cómo-crear-un-diagrama) se muestra paso a paso con imágenes explicativas.

## Crear los objetos de negocio

Los objetos de negocio son las dimensiones, indicadores y filtros que forman el catálogo y que podrá utilizar el usuario para generar sus consultas e informes.

![image-20200302130450547](images/catalogo6.png)

Los pasos para crear los objetos de negocio son:

1. Ir a la _vista catálogo_ pulsando el botón "Catálogo" en la esquina inferior izquierda.
2. Arrastrando una tabla desde el diagrama a la _vista catálogo_ se crea una carpeta con una dimensión para cada uno de los campos de la tabla.
3. Si hay columnas que no quieres que aparezcan en el catálogo puedes eliminarlas desde el menú contextual (por ejemplo, campos _ID_ o campos de auditoría que sean irrelevantes al usuario). 
4. También se puede arrastrar una columna desde el _panel de columnas_ a la vista catálogo
5. Finalmente, puedes crear una carpeta o un objeto de negocio desde el menú contextual de la _vista catálogo_.
6. Desde el menú contextual puedes **Convertir en indicador** las columnas numéricas como "Ventas", "Unidades", "Cantidad", etc.
7. Desde el menú contextual puedes abrir las **Propiedades de objeto de negocio** para establecer el formato adecuado, las [listas de valores](Listas-de-valores) y otras propiedades de cada objeto de negocio.
8. Finalmente, puedes organizar los objetos del catálogo mediante _Drag & Drop_.

Es importante que los objetos tengan nombres reconocible por el usuario de negocio. También deben estar correctamente ordenados para facilitar su uso.

![image-20200302131304907](images/catalogo7.png)



#### Artículos relacionados

- Para ordenar correctamente los meses: [Listas de valores](Listas-de-valores) 
- Para definir indicadores como "Precio medio": [Campos calculados](Campos-calculados)
- Para definir filtros como "Año actual": [Filtros predefinidos](Filtros-predefinidos) 

## Validar el funcionamiento del catálogo

Una vez terminada la primera versión del catálogo, y antes de entregárselo al usuario, conviene verificar el correcto funcionamiento del mismo.

Sin salir de **Crono Metadata** podemos validar el catálogo haciendo clic en **"Probar catálogo"**. 

![image-20200302163939334](images/catalogo11.png)

Se nos abrirá el **editor de consultas** y podremos comprobar que el catálogo devuelve información y que genera correctamente las consultas.

Para ello, desde la **vista diseño** podemos arrastrar algunas columnas e incluir algún filtro:



![image-20200302163049724](images/catalogo8.png)

Desde la **vista SQL**  podemos ver el código SQL generado por Crono:

![image-20200302163446400](images/catalogo9.png)

Desde la **vista tabla** podemos ver los datos devueltos por la base de datos:

![image-20200302163734757](images/catalogo10.png)

Además de verificar el catálogo desde **Crono Metadata**, podemos probarlo ya también desde **Crono Análisis**. Para ello, los pasos a seguir son:

- Desde **Crono Metadata** guardamos el catálogo en una ubicación conocida (se generará un archivo con la extensión *.metadata*)
- Abrimos Crono Analysis, y hacemos clic en **Archivo**, **Nuevo documento**.
- Nos aparecerá la ventana **"Seleccionar catálogo"** y seleccionaremos el fichero .metadata desde la **vista "Catálogo local"**.

  

Al seleccionar el catálogo, se abrirá la ventana principal de Crono Analysis con un informe en blanco.

![image-20200302165950154](images/catalogo12.png)

Para probar el correcto funcionamiento del catálogo arrastraremos "Tienda" y "Unidades vendidas" al informe. También arrastraremos el valor "2012" de la lista de valores de año a la zona de filtros.

![image-20200302170643441](images/catalogo13.png)

Ahora podemos crear más consulta, o nuevas hojas, gráficos, o cualquier otra funcionalidad de **Crono Analysis**.

Si modificamos el catálogo desde **Crono Metadata** tendremos que hacer clic en **"Actualizar informe" ** para que se reflejen los cambios.

![image-20200302171056289](images/catalogo14.png)