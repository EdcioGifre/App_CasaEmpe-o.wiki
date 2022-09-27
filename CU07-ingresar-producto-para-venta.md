## Identificación

| Campo| Información|
| -----| ---- |
| Autor | FREDY USSA - 22/09/2022 |
| Nombre | INGRESAR PRODUCTO PARA VENTA |
| Descripción | La aplicación solicita al usuario el código del producto, nombre del producto y valor de venta para agregar productos para vender; los productos agregados se mostraran en una lista con la siguiente información, código del producto, nombre del producto, precio de venta; si el producto estaba en empeño y pasa a venta, el valor de vente de este es 2 veces el precio por el cual se empeño |
| Datos entrada| -Código producto -Nombre producto -Precio |
| Datos salida| mensaje de producto agregado |
| Actor | usuario|
| Precondiciones  | N/A |
| Postcondiciones | Mostrar lista de ventas |

## Flujo

| Actor | Sistema |
| -----| ---- |
| 1.ingresar código producto | |
| 2.ingresar nombre producto | |
| 3.ingresar precio | 4.validar código producto |
|  | 5.validar precio |
|  | 6.mostrar mensaje de producto agregado |
|  | 7.agregar producto a la lista de ventas |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 4.validar código producto | 4.1.digita el código incorrectamente(caracteres especiales y letras) |
| | 4.2.si el código ya existe, mostrar "Código invalido, ya existe un producto con este código" |
| 5.validar precio | 5.1.el precio solo deben ser números enteros, si no mostrar "Favor ingresar el precio correctamente" |
| 6.mostrar mensaje de producto agregado | 6.1.si por cualquier razón no se logro agregar el producto, mostrar "el producto no pudo ser agregado" |
| | 6.2.si se pudo agregar mostrar "el producto fue agregado correctamente" |