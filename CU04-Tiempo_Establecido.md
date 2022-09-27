### Tiempo Establecido
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Nicolle - 26/09/2022 |
| Nombre | Estimar un tiempo establecido |
| Descripción | Cuando el conductor haya finalizado su recorrido, se le estimara un tiempo de 15 minutos donde el conductor deberá tomara un descanso, ya cuando se haya cumplido el tiempo, el conductor podrá nuevamente retomar su ruta ingresando nuevamente sus datos.  |
| Datos entrada| Nombre y número Cedula  |
| Datos salida| Mensaje alerta: "No ha tomado su tiempo de descanso" o Mensaje alerta: "Inicio el recorrido"  |
| Requerimiento  base  | RQ04 |
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![Tiempo estimado](https://user-images.githubusercontent.com/112134352/192409912-2ed6b5b8-dc80-4f2a-abde-b99af6d0539c.png)


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digitar el dato de entrada |  |
| 2. Hacer clic sobre botón "Listo"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que se haya cumplido el tiempo de descanso |
| | 5. Generar un mensaje de: No ha tomado su tiempo de descanso" o Generar un mensaje de: Inicio el recorrido" |


## Flujo Alterno

| Paso | Solución|
| -----| ---- |
| 3. Validar que los datos no estén vacíos  | 3.1. Si los datos están vacíos, no se almacena  |
|  | 3.2. Mensaje en pantalla "Los datos están vacíos, intente de nuevo"|

## Flujo Alterno

| Paso | Solución|
| -----| ---- |
| 4. Validar que se haya cumplido el tiempo de descanso  | 3.1. Si el tiempo no se ha cumplido, no puede iniciar una nueva ruta  |
|  | 3.2. Mensaje en pantalla "No ha tomado su tiempo de descanso"|


## Excepciones 

| Excepciones | Solución |
| -----| ---- |
| Error en acción de persistencia | Mostrar en pantalla un mensaje al usuario final presentando la causa del error. |