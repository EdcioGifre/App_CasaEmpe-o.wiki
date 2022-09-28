## Identificación

| Campo| Información|
| -----| ---- |
| Autor | FREDY USSA - 22/09/2022 |
| Nombre | GENERAR RECIBO VENTA |
| Descripción | Al vender uno a mas productos se genera un recibo con nombre del producto, valor de venta, nombre y NIT de la casa de empeño, nombre y cedula del comprador. |
| Datos entrada| -Nombre comprador -Cedula comprador -productos |
| Datos salida| recibo |
| Actor | usuario |
| Precondiciones  | N/A |
| Postcondiciones | N/A |

## Flujo

| Actor | Sistema|
| -----| ---- |
| | 1.mostrar el formato del recibo(incluye por defecto el nombre de la casa de empeño y nit) |
| 2.ingresar nombre comprador | |
| 3.ingresar cedula comprador | |
| 4.ingresar productos vendidos | 5.validar los productos a vender |
| | 6.calcular total de la venta |
| | 7.generar recibo |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 4.ingresar productos vendidos | 4.1.debe haber mínimo un producto para vender |
| 5.validar los productos a vender | 5.1.al validar los productos, estos deben ser eliminados de la lista de productos en venta |
| 7.generar recibo | 7.1.si el recibo no se pudo generar, mostrar "error, no se pudo generar el recibo" |
| | 7.2.si el recibo se genero, mostrar "recibo generado y listo para imprimir" |