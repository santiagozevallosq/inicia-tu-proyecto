# Ejemplo: precios de laptops con web scraping

> Caso construido como ejemplo. Las tiendas y cifras son ilustrativas.

## Entrada

> Usa inicia-tu-proyecto-datos. Quiero comparar precios de laptops en tres tiendas online de Perú para saber dónde conviene comprar según el rango de precio. Pienso extraer los datos con web scraping en Python y publicar los gráficos en una página.

## Extracto de la especificación generada

**Pregunta principal**: ¿qué tienda ofrece mejores precios para laptops comparables y cómo cambia según el rango de precio?

| Pregunta de análisis | Cálculo | Gráfico |
| --- | --- | --- |
| ¿Qué tienda tiene el precio mediano más bajo? | Mediana de precio por tienda | Barras |
| ¿Cómo se distribuyen los precios en cada tienda? | Cuartiles y valores atípicos | Boxplot |
| ¿Cuánto descuento se ofrece realmente? | Diferencia entre precio regular y precio oferta | Histograma |

La primera versión extrae una sola vez las laptops de las tres tiendas, las limpia y publica tres gráficos con su interpretación. Quedan para después la actualización automática y la comparación de un mismo modelo entre tiendas.

| Etapa | Comprobación | Resultado esperado | Estado |
| --- | --- | --- | --- |
| Obtención | `robots.txt` y términos de cada tienda | El scraping de listados está permitido | Pendiente |
| Obtención | Filas extraídas por tienda | Al menos 50 por tienda, registradas en `datos.md` | Pendiente |
| Limpieza | Precio convertido a número | Sin "S/" ni comas; ningún precio menor o igual a 0 | Pendiente |
| Limpieza | Duplicados por tienda + nombre del producto | 0 duplicados en `data/clean/` | Pendiente |
| Visualización | Cada gráfico en `outputs/` | Con título, ejes, moneda y fuente | Pendiente |
| Publicación | URL pública | `docs/index.html` carga y muestra los tres gráficos | Pendiente |

La memoria inicial registra que la documentación está lista y que el próximo paso es revisar los términos de las tiendas y extraer una primera muestra.
