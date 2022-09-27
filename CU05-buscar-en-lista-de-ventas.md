## Identificación

| Campo| Información|
| -----| ---- |
| Autor | FREDY USSA - 22/09/2022 |
| Nombre | BUSCAR EN LISTA DE VENTAS |
| Descripción | Se pedirá al usuario únicamente el código del producto, cuando se realice la búsqueda, el articulo encontrado debe mostrar código del producto, nombre del producto, valor de venta. |
| Datos entrada| Código producto |
| Datos salida| Lista con los siguientes encabezados: código del producto, nombre del producto y valor de venta. |
| Actor | usuario |
| Precondiciones  | N/A|
| Postcondiciones | N/A |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.digitar código |  |
| 2.click en botón buscar | 3.validar el código |
|  | 4.buscar el producto |
|  | 5.mostar el producto encontrado |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3.validar el código | 3.1.digita el código incorrectamente(caracteres especiales y letras) |
| 4.buscar el producto | 4.1.si el producto no se encontró, mostrar "producto no encontrado" |
|  | 4.2.si la lista esta vacía y le dan buscar un producto, mostrar "la lista esta vacia, no se puede buscar" |