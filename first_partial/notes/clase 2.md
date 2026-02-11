# Clase 2

## Analisis Manual

Dentro de la institucion portadora de datos, se contaba con un experto en el contexto en el que se movia la informacion. Por ejemplo, un medico especialista en una instituicion medica.

## Sistemas operacionales

Existen dos tipos de sistemas operacionales:

### OLTP

On-line Transaction Processing -> Procesamiento de transaccion en linea.

Externo a la empresa.

### OLAP

On-line Analytical Processing -> Procesamiento analitico en linea.

Interno a la empresa.

Organizar la informacion de diferentes fuentes.

## Sistemas de consultas de DB

Este tipo de sistemas permite al usuario la administracion de su informacion mediante el amacenamiento, manipulacion y consulta de datos, los cuales se encuetran alojados en una base de datos organizada.

Estos sistemas pueden utilizar un meodelo relacional, un orientado a objetos o bien, un modelo hibrido.

## Sistemas informativos

Estos sistemas incorporan nuevas funcionalidades para poder porveer al usuario final 

### OLTP

Este tipo de sistemas trabajan sobre la base datos operacional, junto al procesamiento de transaccional en linea (OLTP) de aplicaciones de gestion.

Este tipo de sistemas permite crear aplicaciones dedicadas a tareas particulares, por lo cual suelen ser muy rapidas y efectivas en sus operaciones.

El analisis de los datos con este tipo de sistemas solo permite generar informacion resumida de una manera previamente establecida (generacion de reportes) y con diversas limitaciones, entre las que destacan:

Poca flexibilidad.

Poca escalibilidad a grandes volumenes de datos.

#### Caracteristicas de OLTP

El acceso a los datos esta optimizado para tareas frecuentes de lectura y escritura (por ejemplo, la enorme cantidad de transacciones que tienen que soportar las db de bancos o hipermercados diariamente).

Los datos se estructuran segun el nivel aplicacion, debido a que son las aplicaiones de gestion a medida, como por ejemplo sistemas de inforamcion departeamental.

Los formatos de los datos no son necesariamente uniformes en los diferentes departamentos (es comun la falta de compatibilidad). Cada departamento define sus campos, aun cuando sea la misma informacion.

Por ejemplo, un sistema define la edad como un campo numerico, mientras que otro sistema lo define como un campo categorico con los valores niño, joven, adulto, adulto mayor.

El historial de los datos suele limitarse a los datos actuales o recientes, con el fin de poder actuar en tiempo real, sin retrasos.

OLTP se caracteriza por tener un gran numero de transacciones "cortas", tales como INSERT, UPDATE, DELETE.

El principal objetivo para este tipo de sistemas es hacer un procesamiento rapido de estas consultas, manteniendo la integridad de los datos en ambientes de multi=acceso y la efectividad del numero de transacciones por segundo.

#### Ejemplo

Las operaciones del sistema en un cajero automatico de un banco son operaciones del tipo OLTP, ya que:

Para cada solicitud (consulta de saldo, retiro de efectivo, etc.) el sistema responde inmediatamente, acutlizando la db en tiempo real.

Trabaja sobre un ambiente multi-acceso, que asegura que el mismo saldo no puede ser usado en dos sitemas ala vez.

Este sistema de gestion, no solo se dedica a las operaciones propias del cajero, no puede realizar ningun otro proceso.

### OLAP

Con la finalidad de responder al reto de procesar grandes volumenes de datos, la tecnologia de bases de datos proporciona una nueva arquitectura:

#### Sistemas de tipo OLAP

Repositorio de fuentes heterogeneas de datos, integrados y organzidos bajo un esquema unificado para facilitar sus analisis y dar soporte a la toma de decisiones.

Esta nueva texnoligia incluye operaciones de procesamiento analitico en lines (OLAP).

Entre las tecnicas y tareas de analisis que pueden incorporar estos sistemas estan:

1. Resumen
2. Consolidacion o agregacion
3. Posibilidad de ver la informacion desde distintas perspectivas.

El acceso a los datos suele ser de lectura y poca escritura. Las acciones que puede implementar son:

1. Consulta, muy comun
2. Inserciones, actualizaciones o eliminaciones, poco comun.

Los datos se estructuran segun las areas de negocio, y los formatos de los datos estan integrados de manera uniforme en toda la organizacion.

El historial de datos es a largo plazo, es decir, se tiene un historico de la informacion.

Este historico depende de las necesidades de las institucion, pueden ser algunos años o bien, desde su apertura.

Las bases de datos OLAP se suelen alimentar de informacion procedente de los sistemas operacionales existentes (OLTP), mediante un proceso de extaccion, transformacion y carga (ETL - extaction, transformation, load).

Sin embargo, se pueden tener algunas otras fuentes de inforamcion quer nutran al OLAP, como: encuestas, informacion de internet, etc.

### Diferencias entre OLTP y OLAP

OLAP esta hecho para el analisis de la informacion mientras que los sistemas transaccionales (OLTP).





El diseño de un sistema OLAP es competramente distinto al de un sistem OLTP, por ejemplo en un OLAP se usan tipos de infices diferentes a los que se usan en los sistemas

