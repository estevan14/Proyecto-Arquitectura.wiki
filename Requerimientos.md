## Modulo de Información al Conductor  

**1. FR-001 Consultar espacios disponibles en los parquederos registrados** 

| Id. Requerimiento | FR-001 | 
| --- | --- | 
| Descripción | El portal web debe permitir consular los espacios disponibles de cualquier parqueadero | 
| Entradas | Ubicación del parqueadero | 
| Procesos| El conductor accederá al portal web al apartado de consultar espacios y proporcionará la ubicación del parqueadero del que está interesado | 
| Salidas| Resultados de los espacios disponibles | 
| Prioridad| Alta |  

**2. FR-002 Consultar el tiempo en que se demora en llegar a él parqueadero seleccionado** 

| Id. Requerimiento | FR-002 | 
| --- | --- | 
| Descripción | El portal web debe permitir consultar el rango de tiempo que se demorará al trasladarse al parqueadero seleccionado. | 
| Entradas | Ubicación del parqueadero, ubicación actual. | 
| Procesos| El conductor accederá al portal web al apartado consultar tiempo y proporcionará las 2 ubicaciones tanto la del parqueadero como la ubicación que se encuentra. | 
| Salidas| Visualización del tiempo de distancia | 
| Prioridad| Media |  

**3. FR-003 Consultar el tiempo en que se liberan los espacios del parqueo** 

| Id. Requerimiento | FR-003 | 
| --- | --- | 
| Descripción | El portal web debe permitir consultar el tiempo en el que los lugares que se encuentran ocupados pasen a disponibles | 
| Entradas | Espacios de lugares ocupados y tiempo de alquiler. | 
| Procesos| El conductor accederá al portal web al apartado de consulta límite de tiempo en el que se cargaran los datos que el parqueadero tiene reservados los lugares y el tiempo que los tiene alquilados o reservados y se realizara una operación que te retorna el tiempo.  | 
| Salidas| Visualización del tiempo de liberación de espacios disponibles. | 
| Prioridad| Media |  


**4. FR-004 Reservación del espacio de un parqueadero**

| Id. Requerimiento | FR-004 | 
| --- | --- | 
| Descripción | El portal web debe permitir realizar reservas de lugares en los parqueaderos que se encuentren registrados | 
| Entradas | Ubicación del parqueadero, tiempo de reserva, tarjeta socio. | 
| Procesos| El conductor accede al portal web al apartado de reservación de lugar donde elegirá el parqueadero donde quiere hacer la reserva y si se encuentra disponible un espacio se le asignará uno aleatoriamente.  | 
| Salidas| Visualización de reserva | 
| Prioridad| Alta |  

**5. FR-006 Consulta del saldo de tarjeta socio**

| Id. Requerimiento | FR-005 | 
| --- | --- | 
| Descripción | El portar web debe permitir realizará una operación a la tarjeta socio donde se informará el saldo que cuenta. | 
| Entradas | Tarjeta socio. | 
| Procesos| El conductor al realizar su reserva con la tarjeta socio el portal web realiza una operación donde se obtendrá el saldo con el que cuenta la tarjeta   | 
| Salidas| Visuzlización de saldo | 
| Prioridad| Alta | 

## Modulo de Gestión de parqueadero  

**1. FR-006 Registrar empresas (parqueaderos)** 
  
| Id. Requerimiento | FR-006 | 
| --- | --- | 
| Descripción | El portal web debe permitir a los dueños de parqueaderos registrar sus negocios de parqueo | 
| Entradas | Ubicación del parqueadero, espacios disponibles| 
| Procesos| Las empresas de parqueaderos podrán registrarse en un apartado del portal web donde se desplegará información que deben llenar para su registro como la ubicación espacios disponibles y precio por lugar de parqueo | 
| Salidas| Registro de empresa | 
| Prioridad| Alta | 

**2. FR-007 Disponibilidad de los espacios** 

| Id. Requerimiento | FR-007 | 
| --- | --- | 
| Descripción | El portal web mostrara en qué estado se encuentren los espacios de los parqueaderos.| 
| Entradas | Estados de los espacios | 
| Procesos| El portal web se encargará de actualizar una vez que un espacio este alquilado, también realizará el mismo proceso al momento de que esté disponible.  Además, el administrador del parqueadero pondrá la disponibilidad de los espacios manualmente cuando estos estén deshabilitados por diferentes motivos. | 
| Salidas| Visualización del estado de los espacios | 
| Prioridad| Alta | 

**3. FR-008 Consulta de información sobre el uso de los espacios** 

| Id. Requerimiento | FR-008 | 
| --- | --- | 
| Descripción | El portal web permitirá obtener información sobre la demanda que han tenido los espacios del parqueadero. | 
| Entradas | Solicitud de consulta de la demanda de los espacios| 
| Procesos| El administrador del parqueadero accede a la opción ¿Información de uso?, en donde se mostrará información relevante sobre el alquiler de los espacios | 
| Salidas| Visualización del uso de los espacios| 
| Prioridad| Media | 

**4. FR-009 Establecer el precio de los espacios** 

| Id. Requerimiento | FR-009 | 
| --- | --- | 
| Descripción | El portal web ofrecerá la opción para establecer los precios de los espacios del parqueadero | 
| Entradas | Precio| 
| Procesos| El administrador del parqueo tendrá una opción ¿Establecer Precio?, en donde se encargará de establecer el precio al espacio según las condiciones que el contenga | 
| Salidas| Muestra el precio establecido | 
| Prioridad| Alta | 

**5. FR-010 Establecer políticas y promociones**

| Id. Requerimiento | FR-010 |
| --- | --- |
| Descripción | Enumera todos los archivos nuevos o modificados |
| Entradas | Muestra las diferencias de archivo que no han sido preparadas |
| Procesos| Muestra las diferencias de archivo que no han sido preparadas |
| Salidas| Muestra las diferencias de archivo que no han sido prepara |
| Prioridad| Muestra las diferencias de archivo que no han sido preparadas |
| Dependencias| Muestra las diferencias de archivo que no han sido preparadas |

## Modulo de Gestión del cobro

 **1. FR-011 Adquirir Tarjeta de socio**

| Id. Requerimiento | FR-011 |
| --- | --- |
| Descripción | Enumera todos los archivos nuevos o modificados |
| Entradas | Muestra las diferencias de archivo que no han sido preparadas |
| Procesos| Muestra las diferencias de archivo que no han sido preparadas |
| Salidas| Muestra las diferencias de archivo que no han sido prepara |
| Prioridad| Muestra las diferencias de archivo que no han sido preparadas |
| Dependencias| Muestra las diferencias de archivo que no han sido preparadas |

**2. FR-012 Recargar la tarjeta socio**

| Id. Requerimiento | FR-012 |
| --- | --- |
| Descripción | Enumera todos los archivos nuevos o modificados |
| Entradas | Muestra las diferencias de archivo que no han sido preparadas |
| Procesos| Muestra las diferencias de archivo que no han sido preparadas |
| Salidas| Muestra las diferencias de archivo que no han sido prepara |
| Prioridad| Muestra las diferencias de archivo que no han sido preparadas |
| Dependencias| Muestra las diferencias de archivo que no han sido preparadas |


**4. FR-013 Cobro del alquiler del espacio**

| Id. Requerimiento | FR-013 |
| --- | --- |
| Descripción | Enumera todos los archivos nuevos o modificados |
| Entradas | Muestra las diferencias de archivo que no han sido preparadas |
| Procesos| Muestra las diferencias de archivo que no han sido preparadas |
| Salidas| Muestra las diferencias de archivo que no han sido prepara |
| Prioridad| Muestra las diferencias de archivo que no han sido preparadas |
| Dependencias| Muestra las diferencias de archivo que no han sido preparadas |



