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
Una vista es una tabla derivada de otras. Estas otras tablas pueden ser tablas base o vistas definidas previamente. Una vista no necesariamente existe en forma física, se considera una tabla virtual, al contrario de las tablas base, donde las tuplas siempre están guardadas físicamente en la base de datos. Esto limita las posibles operaciones de actualización que pueden ser aplicadas a las vistas, pero no tiene ninguna limitación al consultar una vista.
Podemos decir que una vista es una manera de especificar una tabla a la que queremos referirnos frecuentemente, por más que no exista físicamente. Por ejemplo, si queremos obtener los datos de nuestra base datos CERRAJERIA, vamos a consultar frecuentemente por los datos de una Factura que también se relaciona con un Empleado y un Vehículo. En vez de especificar un JOIN de las tres tablas cada vez que queramos consultar los datos de las tres tablas, podemos definir una vista que traiga el resultado de estos JOINS. Entonces es posible consultar la vista que devuelve datos desde una sola tabla en vez de datos que se traen de tres tablas diferentes como fueran Empleado, Factura y Empleado.

## Permisos:
Los permisos de Motor de base de datos se administran en el nivel de servidor mediante inicios de sesión y roles de servidor, y en el nivel de base de datos mediante usuarios de base de datos y roles base de datos


# CAPITULO III
(metodología / herramientas)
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


# CAPITULO IV
(implementación)

## Diagrama del Modelo de datos
![Diagrama de Proyecto](https://user-images.githubusercontent.com/114361493/192177381-a58ccaad-3c78-40c1-bd33-1905cc595dbd.png)

## Entidades
![image](https://user-images.githubusercontent.com/83188201/192174429-f8acdf2f-253c-47b4-9bf9-96038725c713.png)
----------------------
![image](https://user-images.githubusercontent.com/83188201/192174443-7624d13b-1168-4509-96d5-8736f5dc20d8.png)
----------------------
![image](https://user-images.githubusercontent.com/83188201/192174458-d13f762b-89f0-40ce-89a9-d2f5637755f1.png)
----------------------
![image](https://user-images.githubusercontent.com/83188201/192174472-c8987810-d433-46b4-afbc-299208e94e81.png)
----------------------
![image](https://user-images.githubusercontent.com/83188201/192174482-5a2f0745-b0a7-4a08-a35d-23f12638280e.png)
----------------------
![image](https://user-images.githubusercontent.com/83188201/192843276-04fd2887-f351-4f9e-bc92-79aaa39cc230.png)
----------------------
![image](https://user-images.githubusercontent.com/83188201/192174513-30f72b5f-42d0-4640-8e5f-c2448e508bba.png)
----------------------
![image](https://user-images.githubusercontent.com/83188201/192174523-5f125e58-e3b3-4c29-8ab0-05ac2f29efa2.png)
----------------------
![image](https://user-images.githubusercontent.com/83188201/192174528-bda0edf4-470a-400c-8fd5-5e9b454a058e.png)
----------------------
![image](https://user-images.githubusercontent.com/83188201/192174540-4fb2e12a-35f2-4219-a602-a90410e8248c.png)
----------------------
![image](https://user-images.githubusercontent.com/83188201/192174557-3b1c0504-ef73-4a42-9bba-d63d87ae0fd8.png)
----------------------
![image](https://user-images.githubusercontent.com/83188201/192174567-990ebd27-dac1-4f67-916f-4d23eb412db5.png)
----------------------
![image](https://user-images.githubusercontent.com/83188201/192174574-cb5f0a22-7ab9-46c4-8629-4924358fc8b7.png)
---------------------
![image](https://user-images.githubusercontent.com/83188201/192174578-fa0ef482-fc93-46e0-89e9-29707a5447dc.png)

## Diccionario de datos
![1](https://user-images.githubusercontent.com/114363534/192174758-28487363-4440-4fa9-9550-4301d2e75a2d.jpeg)

![2](https://user-images.githubusercontent.com/114363534/192174767-4a00b9ee-9e75-4bad-b65f-899d6ac897cb.jpeg)

![3](https://user-images.githubusercontent.com/114363534/192174781-db80f3d3-1a2c-4ff8-9b35-90b70586eb0e.jpeg)

![4](https://user-images.githubusercontent.com/114363534/192174791-5ea130f5-84ca-424e-bfe8-237e93a12c7c.jpeg)

![5](https://user-images.githubusercontent.com/114361493/193357791-230f62e4-de20-4b8b-87e0-d6a4982d140e.png)

![6](https://user-images.githubusercontent.com/114363534/192174799-85f97b35-ce3f-4931-89a8-6c68e179258f.jpeg)

![7](https://user-images.githubusercontent.com/114363534/192174827-5d22fc9a-53aa-47bc-be0b-347cbfd55db8.jpeg)

![8](https://user-images.githubusercontent.com/114363534/192174829-59dafd43-18d8-4a13-afa8-198c08e4f048.jpeg)

![9](https://user-images.githubusercontent.com/114363534/192174834-3baa13b6-ffc1-4248-b156-d381c2ddd95d.jpeg)

![10](https://user-images.githubusercontent.com/114363534/192174839-afb5a8e5-07b0-4931-8b3c-b9b9ba4ccfcc.jpeg)

![11](https://user-images.githubusercontent.com/114363534/192174847-fe6956b9-946a-48a7-af6b-c7fc83ec4d60.jpeg)

![12](https://user-images.githubusercontent.com/114363534/192174856-31ba6b5d-8768-46e6-8841-3a9aa02f6e60.jpeg)


# CAPITULO V
(conclusiones / dificultades / desafíos o perspectivas)

# BIBLIOGRAFÍA
(material de lectura/consulta que se utilizó para el desarrollo del trabajo)

# ANEXO
## Videos
## Script SQL
## Documentación complementaria
