# Clase 3

## Sistemas de consultas de base de datos

Utilizando este tipo de sistemas es posibles realizar un analisis preliminar de los datos.

Se aplica el lenguaje de consulta estructurado simple, como SQL, al conjunto de datos para obtener una gran cantidad de informacion.

Nos funcionan para generar conocimiento, pero solamente utilizando informacion superficial, es decir informacion existente.

Sin embargo, con este tipo de sistemas solo se pueden descurbir los datos de poca profundidad, es decir, informacion facilmente accesible del conjunto de datos.

La informacion "escondidad" requiere de tecnicas mas avanzadas para poder encontrarla, y esta es la que se considera de vital importancia.

Los sistemas de consulta pueden producir informacion detallada de la estructura de los datos y esta informacion puede ser muy util para la investigacion u otros propositos.

Para que la informacion resultante sea de utilidad es recomendable utilizar ademas informacion estadistica que diga algo de los datos.

Estos sistemas son valiosos porque se pueden visualizar de manera muy rapida como esta el presente de la informacion, pero no se puede visualizar en el futuro. Las consultas pueden ser tan precisas como nosotros querramos, y nos devolvera lo que nosotros deseemos.

### Ejemplo

Una empresa dedicada a la publicacion de revistas de diferente giro puede obtener con un sistema de este tipo:

1. La edad promedio de sus clientes que compran revistas dedicadas exclusivamente a atuomoviles, deportes, musica, comics, etc.



## Sistemas informativos (Mineria de datos)

Los datos de este tipo incorporan tecnicas de mineria de datos, la cual tiene como objetivo analizar los datos para extraer conocimiento.

Conocimiento que puede ser de diversas formas:

- Relaciones
- Patrones o reglas
- Descripciones mas concisas

El conocimiento en estas formas constituyen el modelo de los datos analizados. Los modelos en DM pueden ser de dtos tipos:

- ### Predicitivos

  Pretenden estimar valores futuros o desconocidos de variables de interes

  Descubre variables, objetivo o dependiente usando variables predictivas o independientes.

  Ejemplo:

  Permite estimar la demanda de un nuevo producto en funcion del gasto en publicidad.

- ### Descriptivos

  Identifican patrones que explican o resumen los datos, es decir, sriven para explicar las propiedades de los datos examinados, no para predecir nuevos.

  Ejemplos:

  Una agencia de viajes desea identificar grupos de personas con unos mismos gustos, con el fin de organizar ofertas para cada grupo y poder remitirles esta informacion.

  Para cumplicar este objetivo, se analiza los viaes que han realizado sus clientes.

### Tecnicas de DM para producir modelos

#### Predictivos

Clasificacion y Regresion

#### Descriptivos

Agrupamiento, Reglas de asosiacion (Entre varias variables) y el Analisis correlacional (Entre dos variables).

### Problemas resueltos mediante modelo predictivo

#### Analisis de creditos - Clasificacion

Un banco por internet desea obtener reglas para predecir que personas de las que solicitan credito no lo devuelven. El banco tiene los datos de los creditos concedidos con anterioridad a sus clientes

#### Determinar las ventas de un producto - Regresion

Una cadena de las tiendas de electrodomesticos desea optimizar el funcionamiento de su almacen manteniendo un stock de cada producto suficiente para poder surtir rapidamente el material adquirido por sus clientes. Para ello, la empresa dispone de las ventas afectadas cada mes del ultimo años.

### Problemas resueltos mediante modelo descriptivo

La variable de tipo id no funcionan en mineria de datos ya que no tiene relaciones con nada por el tipo de funcionamiento, solo funcionan tareas de .



Para ello dispone de una db con todos los siguientes datos.

#### Reglas de asociacion

Una tienda quiere obtener informacion sobre comportamiento de compra

de esta forma puede mejorar el servicio que les ofrece: reubicacion de los productos que se suelen comprar junto, localizar el emplazamiento idnoneo para nuevos productos que se adquieren en un lugar especifico.

Tambien se puede analizar cuales de estas asosiaciones son frecuentes, porque una sociacion muy strecha puede ser poco comun, etc.

## Mineria de datos vs. Consultas en DB

### Cual es la diferencia entre sistema informativo y un ambiente de consulta normal?

Es importante enfatizar que estas herramientas son complementarias, una no reemplaza a la otra. Sin embargo, la mineria de dtos dentro del sistema informativo proporciona informacion

#### Ejemplo

Se tiene un archivo de gran tamaño que contiene millones de registros, los cuales describen las compras de sus clientes en los ultimos dies años.

Con consultas normales podria encontrar:

¿Quien compró tal producto en tal fecha?

¿Cual es la cifra promedio de ventas realizadas en determinada reginon den el mes de junio?

Informacion mas oculta e importante se puede encontrar usando tecnicas de DM

Cual seria una segmentacion optima de mis clientes?

Cuales son las tendencias mas importantes de mis clientes?

Cual sera el producto que mas se vendera la proxima temporada?