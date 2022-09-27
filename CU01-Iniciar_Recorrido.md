### Iniciar Recorrido
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Nicolle - 26/09/2022 |
| Nombre | Iniciar recorrido del conductor |
| Descripción | El conductor deberá digitar su nombre y número de cedula para poder iniciar el recorrido, para la identificación solo se aceptan números   .  |
| Datos entrada| Nombre y Cedula |
| Datos salida| Mensaje alerta: "Inicio el recorrido, que le vaya bien" |
| Requerimiento  base  | RQ02 |
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![Inicio recorrido](https://user-images.githubusercontent.com/112134352/192413055-15458ce8-7fea-4967-9dc7-e6c3dc54e060.png)


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digitar el dato de entrada |  |
| 2. Hacer clic sobre botón "Listo"| 3. Validar que los datos no estén vacíos  |
| | 4. Guardar la información |
| | 5. Generar un mensaje de: Inicio el recorrido, que le vaya bien" |


## Flujo Alterno

| Paso | Solución|
| -----| ---- |
| 3. Validar que los datos no estén vacíos  | 3.1. Si los datos están vacíos, no se almacena  |
|  | 3.2. Mensaje en pantalla "Los datos están vacíos, intente de nuevo"|
|  | 3.3. Volver a la pantalla de Iniciar recorrido|


## Excepciones 

| Excepciones | Solución |
| -----| ---- |
| Error en acción de persistencia | Mostrar en pantalla un mensaje al usuario final presentando la causa del error. |