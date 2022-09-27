## Identificación

| Campo| Información|
| -----| ---- |
| Autor | FREDY USSA - 22/09/2022 |
| Nombre | BUSCAR EN LISTA DE EMPEÑOS |
| Descripción |Se pedirá al usuario únicamente el código del producto, cuando se realice la búsqueda, el articulo encontrado debe mostrar cedula dueño, código del producto, nombre del producto, valor de empeño, fecha inicio y fin del empeño |
| Datos entrada| Código producto |
| Datos salida| Lista con los siguientes encabezados: cedula dueño, código del producto, nombre del producto, valor de empeño, fecha inicio y fin del empeño |
| Actor | usuario |
| Precondiciones  | N/A|
| Postcondiciones | N/A |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.digitar código |  |
| 2.click en botón buscar | 3.validar el código |
| | 4.buscar el producto |
| | 5.mostar el producto encontrado |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|