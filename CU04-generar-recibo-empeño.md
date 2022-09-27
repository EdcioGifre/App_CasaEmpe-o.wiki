## Identificación

| Campo| Información|
| -----| ---- |
| Autor | FREDY USSA - 22/09/2022 |
| Nombre | GENERAR RECIBO EMPEÑO |
| Descripción | El recibo de empeño debe tener la siguiente información, nombre dueño, cedula dueño, código del producto, nombre del producto, valor de empeño, fecha inicio y fin del empeño, nombre y NIT de la casa de empeño. |
| Datos entrada| -nombre dueño -cedula dueño -código del producto -nombre del producto -valor de empeño -fecha inicio -fecha fin del empeño |
| Datos salida| recibo |
| Actor | sistema |
| Precondiciones  | Ingresar producto para empeño(click en agregar) |
| Postcondiciones | N/A |

## Flujo

| Actor | Sistema|
| -----| ---- |
|  | 1.mostrar el formato del recibo(incluye por defecto el nombre de la casa de empeño y nit) |
| 2.click en agregar | 3.validar el producto a empeñar |
|  | 4.generar recibo |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3.validar el producto a empeñar | 3.1.al validar el producto, este debe ser agregado a la lista de empeño |
| 4.generar recibo | 4.1.siel recibo no se pudo generar, mostrar "error, no se pudo generar el recibo" |
|  | 4.2.si el recibo se genero, mostrar "recibo generado y listo para imprimir" |