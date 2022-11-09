<div align="center">
<h1> PRESENTACIÓN </h1>
<h3> PROYECTO DE ESTUDIO BASES DE DATOS I </h3>
<h3> Licenciatura en Sistemas de Información </h3>
<h3> Universidad Nacional del Nordeste </h3>
<h3> Facultad de Ciencias Exactas y Naturales y Agrimensura </h3>
<h3> Año 2022 </h3>
<h3> Base de Datos de Cerrajeria Ctes</h3>
<h3> Cerrajeria Ctes </h3>
</div>

**Integrantes Grupo 19**

* Resoagli, Gaston
* Rios, Brisa Abigail
* Sanchez Duete, Osvaldo Mauricio
* Vallejos Salgado, Azul Maia

# CAPITULO I
## Descripción del Proyecto
<p align="justify">El presente proyecto pretende mostrar el funcionamiento de una base de datos de una aplicación de la empresa Cerrajeria Ctes. Trataremos de explicar las relaciones existentes entre el usuario y el programa así como las diferentes funcionalidades a la cuales tiene acceso mediante un registro previo de sus datos.
Esta aplicación busca agilizar la gestión de la empresa para la atenciones en sucursales, consultas de usuarios acerca de los diferentes servicios que ofrece la empresa , además de poder ver las facturas por servicios realizados.<p>


## Alcance del Proyecto
<p align="justify"> Se plantea que esta aplicación constara de un asistente virtual o también denominado chatbot que permitirá a los usuarios realizar reserva de turnos para atención, pudiendo elegir entre las diferentes horarios y sucursales disponibles, también podrán ver sus  facturas y realizar consultas sobre los diferentes servicios ofrecidos por la empresa, permitiendo a los clientes tener un conocimiento de los servicios que se ofrece, una descripción de los mismos y costos estimados para así poder brindar una mejor atención.</p>

# CAPITULO II
## Disparadores(Triggers)
Un trigger o disparador es una funcionalidad que la base de datos ejecuta de manera automática al realizar cualquier operación de tipo insert, update o delete en una tabla, vista o consulta SQL (sobre una tabla o vista). Para un disparador se puede definir el orden de activación, ya sea antes (BEFORE) o después (AFTER) del evento.

## Transacciones:
Las transacciones son un tipo de operación que permite agrupar un conjunto determinado de tareas en una sola unidad de ejecución. Cada transacción comienza con una tarea específica y sólo finaliza cuando todas las tareas contenidas en la sentencias agrupadas finalizan con éxito; en caso de fallar cualquier tarea, toda la transacción falla. Debido a esto es que las transacciones solo tienen dos resultados, éxito o fracaso.
Los objetivo principales de este tipo de operación son proporcionar secuencias de trabajo que sean fiables para de esa manera tener una rápida recuperación ante los errores y mantener una base de datos consistente incluso frente a los fallos que pueda sufrir el sistema. También permite un aislamiento entre programas accediendo a la base de datos.

## Vistas:
Las vistas (Views) son tablas derivada de otras. Es decir, tablas que no guardan ningún dato propiamente dentro de ellas. Solo muestran los datos
que están almacenados en otras tablas (que sin existen de forma física). Se consideran como tablas virtuales, al contrario de las tablas base, donde las tuplas siempre están guardadas físicamente en la base de datos. Esto limita las posibles operaciones de actualización que pueden ser aplicadas a las vistas, pero no tiene ninguna limitación al consultar una vista.

## Rutinas Almacenadas:
Las rutinas almacenadas son procedimiento y funciones. Estas facilitan la ejecución de varias sentencias SQL haciendo una unida llamada sin tener que teclear cada una de ellas. El uso de rutinas nos permite emplear elementos de programación avanzada, como bucles y condiciones.

## Permisos:
Los permisos de Motor de base de datos se administran en el nivel de servidor mediante inicios de sesión y roles de servidor, y en el nivel de base de datos mediante usuarios de base de datos y roles base de datos.

SQL server gestiona los privilegios con tres tipos de palabras clave: 
_ * GRANT: Asigna un privilegio_
_ * REVOKE: Retira un privilegio asignado previamente_ 
_ * DENI: Prohíbe el uso de un privilegio particular, aunque el mismo haya sido asignado directamente o por medio de un rol_

# CAPITULO III
La realización del proyecto se llevó a cabo en su mayor parte mediante comunicaciones virtuales tales como reuniones por meet para facilitar la disponibilidad de todos los integrantes del grupo, en estas reuniones es donde se dividieron y asignaron las partes del trabajo a los diferentes miembros del equipo tales como desarrollo de los diagramas, wiki, readme, script, correcciones de errores, entre otros casos, verificando control y cumplimiento de todo lo realizado. Los diversos medios de comunicación nos facilitaron el compartir y el desarrollo de la base de datos.

## Herramientas 
Para el desarrollo del presente proyecto se emplearon diversas herramientas que se detallarán a continuación. 

### Vertabelo: 
Es una herramienta de diseño de base de datos visual, solo admite el modelado de datos físicos. Ofrece generación de SQL, ingeniería inversa, soporte de trabajo en equipo, enlace público al modelo, control de versiones del modelo e importación / exportación en formato XML. Este programa fue empleado para diseñar el Diagrama de Modelo de Datos, así como para generar y exportar el diccionario de datos.

### SQL Server Management Studio:
Es una aplicación de software lanzada por primera vez con Microsoft SQL Server 2005 que se utiliza para configurar, manejar, desplegar, actualizar y administrar una instancia SQL Server. Se empleo esta herramienta pata el diseño de la base de datos debido a su interfaz que cuenta con un diseño simple e instrucciones que son bastante amigable para el usuario.

### Microsoft SQL Server 2008 R2 SP2 - Express Edition: 
Es una edición gratuita y que cuanta con la mayoría de las características de SQL Server, admite una amplia variedad de aplicaciones de procesamiento de transacciones, inteligencia empresarial y análisis en entornos informáticos corporativos, resulta idónea para aprender, desarrollar y activar pequeñas aplicaciones de servidor, web y de escritorio, así como para su redistribución a través de ISV.

### Google Docs: 
Es un software informático orientado al procesamiento de textos, es una de las aplicaciones más utilizadas a la hora de trabajar con documentos digitales, este programa cuenta con funcionalidades que permiten trabajar sobre un mismo documento simultáneamente, y debido a esto es por lo cual se seleccionó para la elaboración de nuestro informe de trabajo.

### GitHub: 
Es un servicio basado en la nueve que aloja un sistema de control de versiones(VCS) llamados GIT. Lo que permite a los desarrolladores colaborar y realizar cambios en proyectos compartidos, a la vez que mantienen un seguimiento detallado de su progreso. Estas características destacadas fueron la razón por la se decidió usar este medio para el desarrollo de la wiki solicitada en el proyecto.

### Mockaroo: 
Es una herramienta web gratuita desde la que se pudimos generar una gran variedad de datos de prueba de manera realistas, una de las principales ventajas que ofrece esta herramienta es la de exportar estos datos generados en formato CSV, Tab-Delimited, JSON, SQL, Excel y DBUnit XML.


# CAPITULO IV

## Diagrama del Modelo de datos
![Diagrama ERS](https://user-images.githubusercontent.com/114361493/200949450-0ec3a164-1a0b-495b-bef0-acd402ebe239.png)

## Entidades


![Tablas_1](https://user-images.githubusercontent.com/114361493/200950949-e2f767f0-feef-459e-a01f-b18a127f13c5.jpeg)

   ![Tablas_2 ](https://user-images.githubusercontent.com/114361493/200952062-1a094c3b-cc5f-4f48-802b-c9f4ae260ce8.jpeg)

  
   ![Tablas_3 ](https://user-images.githubusercontent.com/114361493/200951974-d70c60a3-52b0-422d-a46b-b611067d454c.jpeg)



## Diccionario de datos
![Tablas (1)](https://user-images.githubusercontent.com/114361493/200949814-4b4082a4-d5e0-4f83-9f05-a9e29b9719ee.jpeg)
![Tablas (2)](https://user-images.githubusercontent.com/114361493/200949819-5e1dfcd8-3a4e-418e-84ee-3a7141e35173.jpeg)
![Tablas (3)](https://user-images.githubusercontent.com/114361493/200949824-fb31383b-e776-4b47-87e9-9fe436e7b835.jpeg)
![Tablas (4)](https://user-images.githubusercontent.com/114361493/200949826-690a49db-26f4-4b28-9e52-b81d48b569f0.jpeg)
![Tablas (5)](https://user-images.githubusercontent.com/114361493/200949831-ddbc1bf3-34a5-4e0b-9fde-460713cd9dd3.jpeg)
![Tablas (6)](https://user-images.githubusercontent.com/114361493/200949835-9befc935-dcbe-4ef4-8010-4eccd2191c50.jpeg)
![Tablas (7)](https://user-images.githubusercontent.com/114361493/200949837-92236c4e-e6cf-407f-a07a-6b25e4b393b8.jpeg)
![Tablas (8)](https://user-images.githubusercontent.com/114361493/200949840-9ec55157-f0f0-497c-aa2b-ee9e8e97aeee.jpeg)
![Tablas (9)](https://user-images.githubusercontent.com/114361493/200949844-581fe330-62f8-4585-89db-ee1d7db3fc68.jpeg)
![Tablas (10)](https://user-images.githubusercontent.com/114361493/200949793-832837e4-cd1e-4191-a5ba-054f33185090.jpeg)
![Tablas (11)](https://user-images.githubusercontent.com/114361493/200949798-a47675b7-8554-46f4-9b52-171b0d62c154.jpeg)
![Tablas (12)](https://user-images.githubusercontent.com/114361493/200949802-3f4ecfc4-d7a6-4df8-b2c6-7c6f7da1a078.jpeg)
![Tablas (13)](https://user-images.githubusercontent.com/114361493/200949805-1aa0d510-4631-4de7-9401-9f6eac717a75.jpeg)
![Table (14)](https://user-images.githubusercontent.com/114361493/200949810-b6cb8f02-1164-42dd-92a7-d353f06f0e18.jpeg)


# CAPITULO V
(conclusiones / dificultades / desafíos o perspectivas)

# BIBLIOGRAFÍA
(material de lectura/consulta que se utilizó para el desarrollo del trabajo)

# ANEXO
## Videos
## Script SQL
## Documentación complementaria
