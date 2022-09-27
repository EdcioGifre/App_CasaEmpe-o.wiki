## Identificación

| Campo| Información|
| -----| ---- |
| Autor | FREDY USSA - 22/09/2022 |
| Nombre | INGRESAR PRODUCTO POR EMPEÑO |
| Descripción | Para ingresar el producto al sistema se ingresa código del producto, nombre del producto, valor por el cual se empeño, fecha de empeño del producto, fecha final del empeño; el usuario debe ver en una lista, todos los productos que están en empeño, con todos los datos ingresados anteriormente mencionados; cuando el producto llegue al día final de empeño, inmediatamente al día siguiente el producto pasara a la lista de productos en venta |
| Datos entrada| -código del producto -nombre del producto -valor por el cual se empeño -fecha de empeño del producto -fecha final del empeño |
| Datos salida| mensaje de producto agregado |
| Actor | usuario|
| Precondiciones  | N/A |
| Postcondiciones | Mostrar lista de ventas |

## Flujo

| Actor | Sistema |
| -----| ---- |
| 1.ingresar código producto | |
|2.ingresar nombre producto | |
|3.ingresar valor por el cual se empeño | |
|4.ingresar fecha de empeño del producto | |
|5.ingresar fecha final del empeño | 6.validar código producto |
|| 7.validar valor de empeño |
|| 8.mostrar mensaje de producto agregado |
|| 9.agregar producto a la lista de ventas |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 6.validar código producto | 6.1.digita el código incorrectamente(caracteres especiales y letras) |
| | 6.2.si el código ya existe, mostrar "Código invalido, ya existe un producto con este código" |
| 7.validar valor de empeño | 7.1.el precio solo deben ser números enteros, si no mostrar "Favor ingresar el precio correctamente" |
| 8.mostrar mensaje de producto agregado | 8.1.si por cualquier razón no se logro agregar el producto, mostrar "el producto no pudo ser agregado" |
| | 8.2.si se pudo agregar mostrar "el producto fue agregado correctamente" |