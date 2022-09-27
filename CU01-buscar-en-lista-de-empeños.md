## Identificación

| Campo| Información|
| -----| ---- |
| Autor | FREDY USSA - 22/09/2022 |
| Nombre | BUSCAR EN LISTA DE EMPEÑOS |
| Descripción |Se pedirá al usuario únicamente el código del producto, cuando se realice la búsqueda, el articulo encontrado debe mostrar cedula dueño, código del producto, nombre del producto, valor de empeño, fecha inicio y fin del empeño |
| Datos entrada| Código producto |
| Datos salida| Lista con los siguientes encabezados: cedula dueño, código del producto, nombre del producto, valor de empeño, fecha inicio y fin del empeño |
| Actor | usuario |
| Requerimiento  base  |
| Precondiciones  | N/A|
| Postcondiciones | N/A |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la fecha de nacimiento menor a hoy|
| | 5. Validar la fecha de cita sea mayor a hoy|
| | 6. Validar el tipo de fecha según la edad
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|