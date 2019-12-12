## Alcance

El Sistema de parqueadero automotor.  

Es un sistema web, se implementará como un sistema de visualización y manejo de lugares disponibles para parquear su vehículo automotor dentro de la ciudad de Loja. Un administrador utiliza el portal web con el fin de manejar el sistema y mantener la información exacta de lugares disponibles con diferentes opciones para el alquiler de los puestos. Los usuarios realizan las peticiones a través de una interfaz web médiate un ingreso al sistema sin necesidad de registrase para el uso del mismo, los dueños de parqueaderos deberán registrarse para que pueda utilizar el servicio y colocar la ubicación y espacios de lugares que tiene disponibles, se  podrá toma de decisiones de conceder la alternativa para el alquiler de lugar sea ya por mes o por horas  y poder observar  su disponibilidad de días hábiles, horas u otra opción disponible por parte de dueño del parqueadero, la opción de pago será en efectivo o por una tarjeta que se podrá recargar para su uso inmediato en cualquier parqueadero afiliado. 

## Actores que intervienen
| Nombre Actores | Descripción | 
| --- | --- | 
| Empresas Parqueaderos | Representante que se encargar de registrar su empresa en el sistema | 
| Conductor | Alguien que interactúa con el sistema | 


## Modulo de Información al Conductor  

**1. FR-001 Consultar espacios disponibles en los parquederos registrados** 

| Id. Requerimiento | FR-001 | 
| --- | --- | 
| Descripción | El sistema debe permitir consular los espacios disponibles de cualquier parqueadero | 
| Entradas | Ubicación del parqueadero | 
| Procesos| El conductor accederá al sistema y seleccionara el apartado de consultar espacios y proporcionará la ubicación del parqueadero del que está interesado | 
| Salidas| Resultados de los espacios disponibles | 
| Prioridad| Alta |  

**2. FR-002 Consultar el tiempo en que se demora en llegar a él parqueadero seleccionado** 

| Id. Requerimiento | FR-002 | 
| --- | --- | 
| Descripción | El sistema debe permitir consultar el rango de tiempo que se demorará al trasladarse al parqueadero seleccionado. | 
| Entradas | Ubicación del parqueadero, ubicación actual. | 
| Procesos| El conductor accederá al sistema y selecionará  el apartado consultar tiempo y proporcionará las 2 ubicaciones tanto la del parqueadero como la ubicación que se encuentra. | 
| Salidas| Visualización del tiempo de distancia | 
| Prioridad| Media |  

**3. FR-003 Consultar el tiempo en que se liberan los espacios del parqueo** 

| Id. Requerimiento | FR-003 | 
| --- | --- | 
| Descripción | El sistema debe permitir consultar el tiempo en el que los lugares que se encuentran ocupados pasen a disponibles | 
| Entradas | Espacios de lugares ocupados y tiempo de alquiler. | 
| Procesos| El conductor accederá al sistema y seleccionara el apartado de consulta límite de tiempo en el que se cargaran los datos que el parqueadero tiene reservados los lugares y el tiempo que los tiene alquilados o reservados y se realizara una operación que te retorna el tiempo.  | 
| Salidas| Visualización del tiempo de liberación de espacios disponibles. | 
| Prioridad| Media |  


**4. FR-004 Reservación del espacio de un parqueadero**

| Id. Requerimiento | FR-004 | 
| --- | --- | 
| Descripción | El sistema debe permitir realizar reservas de espacios en los parqueaderos que se encuentren registrados por medio de la tarjeta socio(tarjeta digital) | 
| Entradas | Ubicación del parqueadero, tiempo de reserva, tarjeta socio. | 
| Procesos| El conductor accede al sistema y seleccionara el apartado de ¿reservación de lugar? en donde elegirá uno de los espacios disponibles, en donde su reserva durara 10 minutos pasado este tiempo volverá el espacio a estar libre.| 
| Salidas| Visualización de reserva | 
| Prioridad| Alta |  

**5. FR-006 Consulta del saldo de tarjeta socio**

| Id. Requerimiento | FR-005 | 
| --- | --- | 
| Descripción | El portar web debe permitir realizará una operación a la tarjeta socio donde se informará el saldo que cuenta. | 
| Entradas | Tarjeta socio. | 
| Procesos| El conductor al realizar su reserva con la tarjeta socio el sistema realiza una operación donde se obtendrá el saldo con el que cuenta la tarjeta   | 
| Salidas| Visualización de saldo | 
| Prioridad| Alta | 

## Modulo de Gestión de parqueadero  

**1. FR-006 Registrar empresas (parqueaderos)** 
  
| Id. Requerimiento | FR-006 | 
| --- | --- | 
| Descripción | El sistema debe permitir a los dueños de parqueaderos registrar sus negocios de parqueo| 
| Entradas | Ubicación del parqueadero, espacios disponibles| 
| Procesos| Las empresas de parqueaderos podrán registrarse en un apartado del sistema donde se desplegará información que deben llenar para su registro como la ubicación espacios disponibles y precio por lugar de parqueo| 
| Salidas| Registro de empresa| 
| Prioridad| Alta | 

**2. FR-007 Disponibilidad de los espacios de los parqueaderos** 

| Id. Requerimiento | FR-007 | 
| --- | --- | 
| Descripción | El sistema mostrara en qué estado se encuentren los espacios de los parqueaderos.| 
| Entradas | Estados de los espacios | 
| Procesos| El sistema se encargará de actualizar una vez que un espacio este alquilado, también realizará el mismo proceso al momento de que esté disponible.  Además, el administrador del parqueadero pondrá la disponibilidad de los espacios manualmente cuando estos estén des-habilitados por diferentes motivos. | 
| Salidas| Visualización del estado de los espacios | 
| Prioridad| Alta | 

**3. FR-008 Consulta de información sobre el uso de los espacios** 

| Id. Requerimiento | FR-008 | 
| --- | --- | 
| Descripción | El sistema permitirá obtener información sobre la demanda que han tenido los espacios del parqueadero. | 
| Entradas | Solicitud de consulta de la demanda de los espacios| 
| Procesos| El administrador del parqueadero accede a la opción ¿Información de uso?, en donde se mostrará información relevante sobre el alquiler de los espacios | 
| Salidas| Visualización de la demanda de los espacios| 
| Prioridad| Media | 

**4. FR-009 Establecer el precio de los espacios** 

| Id. Requerimiento | FR-009 | 
| --- | --- | 
| Descripción | El sistema ofrecerá la opción para establecer los precios de los espacios del parqueadero| 
| Entradas | Precio| 
| Procesos| El administrador del parqueo tendrá una opción ¿Establecer Precio?, en donde se encargará de establecer el precio al espacio según las condiciones que el contenga | 
| Salidas| Muestra el precio establecido | 
| Prioridad| Alta | 

## Modulo de Gestión del cobro

 **1. FR-010 Adquirir Tarjeta de socio**

| Id. Requerimiento | FR-010 |
| --- | --- |
| Descripción | El conductor puede adquirir la tarjeta de socio (tarjeta digital) en el sistema|
| Entradas | Identificador de la tarjeta |
| Procesos| El conductor tendrá un la opción de ¿Ser socio?, la misma le permitirá adquirir una tarjeta digital que tendrá un  código único, que luego procederá a recargara cuando la comiences a utilizar.|
| Salidas| Adquisición de la tarjeta con su identificador |
| Prioridad| Media |

**2. FR-012 Recargar la tarjeta socio**

| Id. Requerimiento | FR-011 |
| --- | --- |
| Descripción | Recargar la tarjeta por medio |
| Entradas | Identificador de la tarjeta, información adicional  |
| Procesos| El conductor procede a realizar la recargar de la tarjeta de socio a través de pasarelas de pago |
| Salidas| Saldo disponible en la tarjeta|
| Prioridad| Muestra las diferencias de archivo que no han sido preparadas |

**4. FR-013 Cobro del alquiler del espacio**

| Id. Requerimiento | FR-012 |
| --- | --- |
| Descripción | Cobro del tiempo que estuvo reservado el espacio|
| Entradas | Fecha emisión, Hora inicio, Hora final, precio del espacio |
| Procesos| El sistema ser encarga de calcular el tiempo que estuvo alquilado el espacio para luego multiplicarlo con el precio de espacio establecido anteriormente por el administrador.|
| Salidas| Pago del alquiler|
| Prioridad| Alta |


## Diagrama de casos de usos

![Diagrama de casos de usos](https://i.imgur.com/301ka9M.jpg)

