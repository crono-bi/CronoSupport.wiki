Existen tres herramientas principales para validar la correcta definición del catálogo:

1. Probar catálogo desde **Crono Metadata**
2. Herramientas de verificación
3. Probar catálogo desde **Crono Analysis**



### Probar catálogo desde Crono Metadata

Sin salir de **Crono Metadata** podemos validar el catálogo haciendo clic en **"Probar catálogo"**. 

![image-20200302163939334](images/catalogo11.png)

Se nos abrirá el **editor de consultas** y podremos comprobar que el catálogo devuelve información y que genera correctamente las consultas.

Para ello, desde la **vista diseño** podemos arrastrar algunas columnas e incluir algún filtro:



![image-20200302163049724](images/catalogo8.png)

Desde la **vista SQL**  podemos ver el código SQL generado por Crono:

![image-20200302163446400](images/catalogo9.png)

Desde la **vista tabla** podemos ver los datos devueltos por la base de datos:

![image-20200302163734757](images/catalogo10.png)



### Herramienta de verificación de catálogo

![image-20200302212259847](images/catalogo17.png)



### Probar catálogo desde Crono Analysis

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



