# Clase 8

## Limpieza de datos

Las rutinas de limpieza y transformación de datos intentan resolver problemas que se pueden presentar en los datos, tales como:

- Valores faltantes
- Ruido
- Valores Atípicos
- Inconsistencias en los datos

### Estrategias para resolver el problema de valores faltantes

- Ignorar la tupla 
- Llenar el valor faltante manualmente
- Usar un valor constante para llenar los valores faltantes
- Usar la media de los valores del atributo considerando solo los objetos que pertenecen a la misma clase que el objeto donde esta el valor faltante
- Usar el valor mas probable para llenar el valor faltante (moda)

### Estrategias para resolver el problema de ruido / valores atípicos

#### Agrupamiento

Los objetos atípicos pueden ser detectados a trabes de esta técnica de minería de datos, donde los objetos semejantes son organizados en grupos, mientras que los objetos "alejados" de estros grupos pueden considerarse atípicos.

#### Inspección humano / computadora

Se puede hacer una combinación entre herramientas computacionales y el conocimiento de un experto.

#### Binning

Ayuda a eliminar el error en los datos. Los pasos a seguir son: ordenar los valores, agruparlos en porciones y "suavizar" cada porción.

Datos Ordenados: 4, 8, 15, 21, 21, 24, 25, 28, 34

División en tres porciones:

Bin1: 4, 8, 15; Bin2: 21, 21, 24; Bin3: 25, 28, 34;

Suavizar (sustituir cada valor por la media del bin)

Bin1: 9, 9, 9; Bin2: 22, 22, 22; Bin3: 29, 29, 29, 29

## Transformación de los Datos

Existen una serie de estrategias que permiten resolver las inconsistencias en los datos a procesar.

Estas estrategias ayudan ademas a poder homogeneizar los datos provenientes de diferentes fuentes de información.

- Normalizacion
- Discretizacion
- Numerizacion
- Estandarizacion

### Normalizacion

El dominio de una variable se especifica a través de un rango en especifico, que puede ser [0, 1].

Min - Max Normalización
$$
v' = (v - min) / (max - min) * (new max - new min) + new min
$$


### Discretizacion

Proceso de convertir atributos números en atributos categóricos. Se puede realizar:

- Participando el dominio en rangos iguales.
- De acuerdo al conocimiento del experto.

### Numerizacion

Operación inversa a la discretizacion. Convertir atributos categóricos en numéricos.

### Estandarizacion y Duplicacion

Toma en cuenta:

- Estandares y convenciones para el uso de abreviaciones
- Formatos especificos de datos
- Formatos de caracteres



