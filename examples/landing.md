# Ejemplo: landing page con formulario de contacto

## Entrada

> Usa inicia-tu-proyecto. Quiero una landing page para mi estudio de diseño. Necesito un hero, una sección de servicios, testimonios y un formulario de contacto. El formulario pide nombre, correo y mensaje. El correo debe tener un formato válido y el mensaje al menos 20 caracteres. Si todo es válido, muestro una confirmación; si no, señalo el campo con el error.

## Extracto de la especificación generada

La primera versión muestra el contenido de la landing y valida el formulario de contacto en el navegador. Todavía queda fuera el envío real del mensaje a un correo o backend.

| Caso | Entrada | Resultado esperado | Estado |
| --- | --- | --- | --- |
| Uso normal | Nombre, correo válido y mensaje de 20 caracteres o más | Oculta el formulario y muestra la confirmación. | Pendiente |
| Límite del mensaje | Mensaje de 19 caracteres | Bloquea el envío y marca el campo de mensaje. | Pendiente |
| Correo inválido | Correo sin "@" o sin dominio | Bloquea el envío y marca el campo de correo. | Pendiente |
| Campos vacíos | Formulario sin completar | Bloquea el envío y marca cada campo requerido. | Pendiente |

La memoria inicial registra que la documentación está lista y que aún queda implementar la validación y conectar el envío del formulario.
