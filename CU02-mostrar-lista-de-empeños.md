## Identificación

| Campo| Información|
| -----| ---- |
| Autor | FREDY USSA - 22/09/2022 |
| Nombre | MOSTRAR LISTA DE EMPEÑOS |
| Descripción |Se pedirá al usuario únicamente el código del producto, cuando se realice la búsqueda, el articulo encontrado debe mostrar cedula dueño, código del producto, nombre del producto, valor de empeño, fecha inicio y fin del empeño |
| Datos entrada| -código del producto -nombre del producto -valor por el cual se empeño -fecha de empeño del producto -fecha final del empeño |
| Datos salida| Lista con los siguientes encabezados: cedula dueño, código del producto, nombre del producto, valor de empeño, fecha inicio y fin del empeño |
| Actor | sistema |
| Precondiciones  | Ingresar producto para empeño(click en agregar) |
| Postcondiciones | N/A |

## Flujo

| Actor | Sistema |
| -----| ---- |
| 1.digitar código |  |
| 2.click en botón buscar | 3.validar el código |
| | 4.buscar el producto |
| | 5.mostar el producto encontrado |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3.validar el código | 3.1.digita el código incorrectamente(caracteres especiales y letras) |
| 4.buscar el producto | 4.1.si el producto no se encontró, mostrar "producto no encontrado" |
|  | 4.2.si la lista esta vacía y le dan buscar un producto, mostrar "la lista esta vacía, no se puede buscar"|