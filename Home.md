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
* GRANT: Asigna un privilegio
* REVOKE: Retira un privilegio asignado previamente
* DENI: Prohíbe el uso de un privilegio particular, aunque el mismo haya sido asignado directamente o por medio de un rol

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

![DIAGRAMA FINAL](https://user-images.githubusercontent.com/114361493/201536569-2f2a1f3d-59eb-4b68-b64b-c14f1b74614f.png)

## Entidades
![TABLA FINAL](https://user-images.githubusercontent.com/114361493/201536621-574fb6fc-bda5-40ff-8d46-55f5343914d9.jpeg)


## Diccionario de datos
![diccionario_cropped_01](https://user-images.githubusercontent.com/114361493/201536687-7b14076d-0018-4c0e-8149-0e60ab496b5c.jpeg)
![diccionario_cropped_02](https://user-images.githubusercontent.com/114361493/201536689-bc778813-c804-4ddc-a240-3c6e356d7a94.jpeg)
![diccionario_cropped_03](https://user-images.githubusercontent.com/114361493/201536692-0b54dcab-b894-4a00-89ef-971e62c350f4.jpeg)
![diccionario_cropped_04](https://user-images.githubusercontent.com/114361493/201536698-c06ca8b9-8a19-4ae3-9397-1ee733ef3945.jpeg)
![diccionario_cropped_05](https://user-images.githubusercontent.com/114361493/201536665-b3657e40-e2e4-49fd-ba76-a1f77c6ea4a3.jpeg)
![diccionario_cropped_06](https://user-images.githubusercontent.com/114361493/201536666-2a13a727-0912-454d-9c12-6c3485623dad.jpeg)
![diccionario_cropped_07](https://user-images.githubusercontent.com/114361493/201536670-7c46724b-3685-4cde-8c29-fc44e600c825.jpeg)
![diccionario_cropped_08](https://user-images.githubusercontent.com/114361493/201536680-add41c88-b359-49b4-a542-f623adaab0ef.jpeg)
![diccionario_cropped_09](https://user-images.githubusercontent.com/114361493/201536685-3a88bf37-b731-410e-92e4-7adc883623bb.jpeg)
![diccionario_cropped_10](https://user-images.githubusercontent.com/114361493/201537082-24bab952-5e3e-441f-946b-c03f317a3031.jpeg)
![diccionario_cropped_10](https://user-images.githubusercontent.com/114361493/201537082-24bab952-5e3e-441f-946b-c03f317a3031.jpeg)
![diccionario_cropped_11](https://user-images.githubusercontent.com/114361493/201536844-32cb62bf-cef5-46c4-870f-a933cbb477a0.jpeg)
![diccionario_cropped_12](https://user-images.githubusercontent.com/114361493/201536860-a47b716a-3a78-4c87-8632-c7cdab8bd296.jpeg)
![diccionario_cropped_13](https://user-images.githubusercontent.com/114361493/201536712-8547fe45-e26d-4d2b-8feb-8acfee18a3cf.jpeg)
![diccionario_cropped_14](https://user-images.githubusercontent.com/114361493/201536752-1a27f34f-c80b-42f2-a101-786a1d52048b.jpeg)



# CAPITULO V
# Conclusión
Después de realizar este trabajo pudimos concluir que las bases de datos son un pilar fundamental para el desarrollo de softwares y el desarrollo del presente trabajo permitió ampliar nuestro conocimiento sobre este tema que de gran importancia para lograr conseguir seguridad informática y mantener la integridad de los datos. Cabe mencionar que hubo ciertos inconvenientes vinculados a la organización del tiempo por cuestiones de horario entre los integrantes, el desarrollo del diagrama,  y el desarrollo de ciertas funciones del script, pero pudieron solventarse.

## Bibliografía
Andy Oppel, Robert Sheldon (2009), _Fundamentos de SQL_ 
<br>
Claudia Isabel Dedollado Amaya, Claudia Tovar Gonzales, David Rey Garcia Cedillo, Felipe Tijerina (2019), _Manual SQL Server - Transact SQL Básico/Avandado_ 
</br>

## Referencias
https://mockaroo.com/
<br>
https://docs.microsoft.com/es-es/sql/t-sql/statements/grant-object-permissions-transact-sql?view=sql-server-ver15
<br>
http://ing-sistemas.com/2017/05/04/transacciones-en-sql-server/ <br>
https://learn.microsoft.com/en-us/sql/t-sql/statements/create-procedure-transact-sql?view=sql-server-ver16 <br>
https://www.dataprix.com/es/forum/microsoft-sql-server/crear-sql-server-un-rol-adicional-ejecutar-stored-procedures
<br>
https://docs.microsoft.com/es-es/sql/relational-databases/security/authentication-access/database-level-roles?view=sql-server-ver15
<br>
https://docs.microsoft.com/es-es/sql/relational-databases/security/permissions-database-engine?view=sql-server-ver15

