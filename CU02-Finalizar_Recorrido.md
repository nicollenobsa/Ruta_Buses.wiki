### Finalizar Recorrido
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Nicolle - 26/09/2022 |
| Nombre | Finalizar recorrido del conductor |
| Descripción | Para notificar que el conductor ya finalizo su recorrido, el conductor deberá digitar su número de cedula, para la identificación solo se aceptan números .  |
| Datos entrada| Identificación |
| Datos salida| Mensaje alerta: "Finalizo el recorrido, Gracias" |
| Requerimiento  base  | RQ02 |
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![Finalizar recorrido](https://user-images.githubusercontent.com/112134352/192402778-d02a17b0-9028-48fc-9fad-e8f5d4d4a8f8.png)


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digitar el dato de entrada |  |
| 2. Hacer clic sobre botón "Listo"| 3. Validar que los datos no estén vacíos  |
| | 4. Guardar la información |
| | 5. Generar un mensaje de: Ya Finalizo su recorrido" |


## Flujo Alterno

| Paso | Solución|
| -----| ---- |
| 3. Validar que los datos no estén vacíos  | 3.1. Si los datos están vacíos, no se almacena  |
|  | 3.2. Mensaje en pantalla "Los datos están vacíos, intente de nuevo"|
|  | 3.3. Volver a la pantalla de Finalizar recorrido|


## Excepciones 

| Excepciones | Solución |
| -----| ---- |
| Error en acción de persistencia | Mostrar en pantalla un mensaje al usuario final presentando la causa del error. |