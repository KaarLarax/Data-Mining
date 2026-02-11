# Clase 5

## Almacén de datos = Data-Warehouse

Ejemplo de Sistema de Procesamiento Analítico en Linea (OLAP)

Un almacén de datos es una gran colección de datos que recoge información de múltiples sistemas y cuya actividad se centra en la toma de decisiones en vez de es su captura.

Los sistemas que proveen de información al almacén son en su mayoría los sistemas OLTP de la institución.

Una vez reunidos los datos de los sistemas fuentes se guardan durante mucho tiempo, lo que permite el acceso a datos históricos. El tamaño del histórico lo determina la institución en dependencia de sus necesidades.

Los almacenes de datos proporcionan al usuario una interfaz consolidada única para los datos, lo que hace mas fácil escribir las consultas para la toma decisiones.

Esta interfaz consolidada, permite que todos los datos de entrada al almacén, no importando de que sistema de adquisición de datos provengan, sean homogeneizados y unificados en convenciones establecidas para el almacén.

Si datos que describen a una misma característica provienen de dos o mas fuentes con diferente formato, el almacén establece cual es el formato que prevalecerá.

### Ventajas de usar un DW

#### Alto retorno de inversión

el uso de un almacén permitiría mejorar los procesos de toma de decisiones en una institución, y por tanto habrá un crecimiento en desarrollo de la misma.

#### Ventajas competitivas derivadas de su utilización

La institución podrá se competitiva e incluso mejorar los procesos que se llevan a cabo en otras instituciones similares. Por lo anterior, habrá una ganancia palpable con su uso.

#### Mayor productividad de los responsables de la toma decisiones

El encargado de la toma de decisiones dentro de la institución podrá actuar de una forma objetiva, eficiente y eficaz en la solución de problemáticas reales y constantes.

### Desventajas de los recursos necesarios para la carga de datos.

Debido a que se tratan de proyectos de larga duración, ya que se usan para la solución de problemas complejos, puede existir una alta demanda de recursos que sobrepase los existentes.

#### Problemas ocultos de los sistemas origen

Un almacén de datos se nutre de información proveniente de diversas fuentes de información, por lo que puede haber problemas en ellos:

- No cuentan con los datos requeridos
- Hay una variación en los datos, por lo que requiere procesos de homogeneizacion
- Complejidad de integración
- Propiedad de los datos

#### Incremento de la demanda por parte de los usuarios finales

#### Altos costos de mantenimiento, debido a que se cuenta con grandes volúmenes de información.

### Diferencias entre DB y almacén de datos

| Base de datos             | Almacén de datos                   |
| ------------------------- | ---------------------------------- |
| Datos operacionales       | Datos del negocio para información |
| Orientado a la aplicación | Orientado al sujeto                |
| Datos actuales            | Datos actuales o históricos        |
| Detallada                 | Detallada y resumida               |
| Cambia constantemente     | Estable                            |

### Arquitectura DW

Para poder crear un almacén de datos, se considera una arquitectura que consta de cuatro módulos principales:

- Datos de origen
- Proceso ETL
- Almacén
- Herramientas de acceso

#### Datos de origen

Origen de datos para el componente de almacenamiento físico de Almacén de Datos, estos pueden ser:

- Datos operacionales - Sistemas OLTP
- Datos provenientes de Internet
- Archivos
- Datos provenientes de encuestas

Los mas comunes son los primero.

#### Proceso ETL (Extraction-Transformation-load)

##### Extraccion de datos:

Seleccion sistematica de datos operacionales usados para formar parte del alamcen de datos.

##### Transformación de datos:

Procesos para sumarizar y realizar cambios en los datos operacionales.

##### Carga de datos:

Inserción de datos en el almacén.

#### Almacén

Almacenamiento físico de datos de la arquitectura Data-Warehouse.

#### Herramientas de acceso:

Herramientas que tienen acceso a los datos para poder procesarlos y analizarlos.

### Diagrama de arquitectura

![data_warehouse](https://media.geeksforgeeks.org/wp-content/uploads/20250127161828904427/data_warehouse-660.webp)





