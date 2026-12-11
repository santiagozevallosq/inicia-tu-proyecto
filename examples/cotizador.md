# Ejemplo: cotizador de impresión

## Entrada

> Usa inicia-tu-proyecto. Quiero una web para cotizar impresiones. Cada página cuesta S/ 0,50. La cantidad debe ser un entero de 1 a 500. A partir de 100 páginas se aplica un descuento del 10 %. Quiero ver subtotal, descuento y total.

## Extracto de la especificación generada

La primera versión cotiza un pedido a partir de la cantidad de páginas. Todavía quedan fuera los pagos y el registro de pedidos.

| Caso | Entrada | Resultado esperado | Estado |
| --- | --- | --- | --- |
| Uso normal | 20 páginas | Subtotal y total de S/ 10,00. | Pendiente |
| Justo por debajo del descuento | 99 páginas | Subtotal y total de S/ 49,50. | Pendiente |
| Umbral de descuento | 100 páginas | Subtotal de S/ 50,00, descuento de S/ 5,00 y total de S/ 45,00. | Pendiente |
| Cantidad inválida | 501 páginas | Mensaje que solicita un entero de 1 a 500. | Pendiente |

La memoria inicial registra que la documentación está lista y que aún queda implementar y comprobar el cálculo.
