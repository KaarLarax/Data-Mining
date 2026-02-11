# Clase 6

## Construcción de un DW

Un almacén de datos se construye tomando en cuenta dos tipos de estructuras:

- Lógica
- Física

### Construcción lógica - niveles

#### Metadatos

Describen la estructura de los datos contenidos en el almacén. Están en una dimensión distinta al resto de niveles.

Cada característica (variable) almacenada en el DW tiene sus propios metadatos, por ejemplo:

- La variable edad , sus metadatos pueden ser:

  Dominio numérico, rango de valores entre 0 y 110, valores enteros, positivos, no acepta valores nulos, etc.

- La variable escolaridad, sus metadatos pueden ser:

  Dominio categórico, sus posibles valores son (Preescolar, Básico, Medio Superior, Superior, Posgrado), no acepta valores nulos, valor único, etc.

#### Datos detallados actuales

Obtenidos directamente del procesado de los datos. Es decir, son los datos que entran al almacén de datos cuando es actualizado, son los provenientes del proceso ETL.

- Forman el nivel mas bajo de detalle.
- Ocupan mucho espacio.
- Se almacenan en disco, para facilitar el acceso.

#### Datos detallados historicos

Igual que los anteriores, pero con datos correspondientes al pasado.

Cuando los datos actuales en el almacén dejan de serlo (porque llega una nueva actualización), estos datos se trasladas al histórico de la información.

Se suele almacenar en un medio externo, ya que su acceso es poco frecuente.

#### Datos ligeramente resumidos

Primer nivel de la agregación de los datos detallados actuales.

- Corresponden a consultas habituales.
- Se almacenan en disco

Estos datos organizan la información a través de una característica (variable) en especifico.

#### Ejemplo:

1. Organizar los datos de alumnos de acuerdo al instituto o facultad donde estudian.
2. Organizar los datos de pacientes de acuerdo a sus patologías principales.

#### Datos muy resumidos

Son el nivel mas alto de agregación. Utilizan dos o mas variables para hacer el resumen.

- Corresponden a consultas que se realizan muy a menudo y que se deben obtener muy rápidamente.
- Suele estar separados del almacén de datos, formando Supermercados de datos (Data Marts).

Forma de organizar la información de una manera mas detallada.

Ejemplo: Organizar los productos de una tienda de acuerdo a:

 Departamento -> Tipo de producto -> Precio al publico

### Construcción física

Existen tres tipos de construcción física que se pueden considerar para diseñar el DW.

#### Arquitectura centralizada

Todo el almacén de datos se encuentra en un único servidor.

#### Arquitectura distribuida

Los datos del almacén se reparten entre varios servidores. Asignando cada servidor a uno o varios temas lógicos.

#### Arquitectura distribuida por niveles

Refleja la estructura lógica del almacén, asignando los servidores en función del nivel de agregación de los datos que contienen. Un servidor esta dedicado para los datos de datalle, otro para los resumidos y otro para los muy resumidos.

Cuando los datos muy resumidos se duplican en varios servidores para agilizar el acceso, se habla de supermercados de datos (Data Marts)

### Flujo de datos en un DW

Dentro de un almacén, los datos se mueven de un nivel lógico a otro. Este movimiento se lleva a cabo considerando un flujo especifico de la información:

- Entrada
- Ascendente
- Descendente
- Salida
- Metaflujo

#### Flujo de entrada

Constituido por los procesos asociados con la acción, limpieza y carga de los datos de los sistemas de origen en el almacén de datos.

#### Flujo ascendente

Constituido por los procesos asociados con la edición de valor a los datos de almacén, mediante los procesos de resumen, empaquetado y distribución de los datos.

#### Flujo descendente 

Son los procesos asociados con el archivado y realización de copias de seguridad de los datos en el almacén.

#### Flujo de salida

Procesos asociados con puesta de los datos a disponibilidad de los usarios finales.

#### Metaflujo

Procesos asociados con la gestión de los datos sobre los datos: metadatos