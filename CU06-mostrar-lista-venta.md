## Identificación

| Campo| Información|
| -----| ---- |
| Autor | FREDY USSA - 22/09/2022 |
| Nombre | MOSTRAR LISTA DE VENTAS |
| Descripción | Lista con la siguiente información, código del producto, nombre del producto, precio de venta |
| Datos entrada| -Código producto -Nombre producto -Precio |
| Datos salida| Lista con los siguientes encabezados: código del producto, nombre del producto y valor de venta. |
| Actor | sistema |
| Precondiciones  | Ingresar producto para venta (click en agregar) |
| Postcondiciones | N/A |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.click en botón agregar | 2.mostar código del producto, nombre del producto y valor de venta para cada producto |

## Excepciones

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3.validar el código | 3.1.digita el código incorrectamente(caracteres especiales y letras) |
| 4.buscar el producto | 4.1.si el producto no se encontró, mostrar "producto no encontrado" |
|  | 4.2.si la lista esta vacía y le dan buscar un producto, mostrar "la lista esta vacía, no se puede buscar"|