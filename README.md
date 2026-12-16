# Formulario de contacto · práctica UF1843

Construye un formulario de contacto parecido a las referencias de `design/mobile-design.jpg` y `design/desktop-design.jpg`. El objetivo principal es **elegir controles HTML adecuados y usar la validación nativa del navegador**. La maquetación puede ser aproximada: prioriza que se lea bien, se pueda usar con teclado y se adapte a móvil y escritorio.

## Qué está preparado

`index.html` incluye los textos del formulario y el aviso de éxito, pero todavía no tiene la estructura del formulario ni los controles. Debes crear también un `<title>` descriptivo en `<head>`. Las imágenes de los estados de validación y sus iconos se han retirado: no tienes que reproducir esos mensajes ni esos dibujos. En `assets/fonts/` está la fuente Karla.

## Lo que debes completar

1. Construye la estructura del formulario a partir del contenido: título, `<form>`, etiquetas, controles y botón. Elige el control HTML apropiado para nombre, apellidos, correo, tipo de consulta, mensaje y consentimiento. Asocia cada etiqueta con su control. Para las opciones de tipo de consulta, piensa cómo se agrupan y cómo se obliga a escoger una sola.
2. Usa la validación HTML5: marca los datos obligatorios y elige un tipo de control que compruebe el formato del correo. No escribas validación personalizada en JavaScript. Al enviar un formulario inválido, deja que el navegador indique qué falta o qué formato es incorrecto.
3. Maqueta el formulario con CSS para que los pares de campos u opciones puedan estar en fila cuando haya espacio y se apilen en móvil. Puedes usar Flexbox y una media query. Se admite una aproximación visual a las capturas.
4. Cuida los estados de foco y prueba el recorrido con Tab, las opciones con el teclado y el envío con Enter.
5. Haz que el aviso de éxito aparezca tras un envío válido, usando el pequeño código JavaScript descrito más abajo.

## Pistas de HTML y CSS

- Un `<label>` debe identificar su control. Puedes usar `for` e `id`, o envolver el control dentro de la etiqueta. Puedes repetir una misma clase en los contenedores de cada campo para aplicarles el mismo espaciado.
- Para un grupo de opciones relacionadas, puedes usar `<fieldset>` y `<legend>` para que el nombre del grupo se comunique junto con las opciones. No son obligatorios para que funcione la validación HTML5. Usa el mismo `name` en las opciones cuando solo se pueda elegir una.
- Para el consentimiento, piensa en un control que pueda estar marcado o desmarcado. Para un mensaje largo, piensa en un control de varias líneas.
- En CSS puedes seleccionar por tipo de control: `input[type="text"]`, `input[type="email"]`, `input[type="radio"]` o `input[type="checkbox"]`. Así no tienes que dar una clase distinta a cada uno.
- Las comprobaciones de `required` y del correo se hacen en el navegador. No necesitas crear textos de error propios.

## El aviso de éxito y el poco JavaScript necesario

El HTML ya contiene este aviso, oculto al empezar:

```html
<div id="success" role="status" hidden>
  <strong>Message Sent!</strong>
  <p>Thanks for completing the form. We'll be in touch soon!</p>
</div>
```

`hidden` lo mantiene fuera de la vista hasta que se envía el formulario. `role="status"` ayuda a anunciar el cambio a tecnologías de apoyo cuando aparezca.

Dale un identificador al formulario para localizarlo desde JavaScript. Asocia un `submit` al formulario con `addEventListener`. El navegador **comprueba primero la validación HTML5**: si falta un dato obligatorio o el correo no tiene formato válido, no se ejecuta tu manejador de `submit`. Cuando sí se ejecute, usa `event.preventDefault()` para impedir la recarga y cambia la propiedad `.hidden` del aviso para mostrarlo. Después puedes limpiar los campos con `form.reset()` y desplazar la vista hasta el aviso con `success.scrollIntoView()`. Este JavaScript no debe decidir si el formulario es válido ni mostrar errores propios. El aviso confirma la interacción de esta práctica; no se envían datos a ningún servidor.

## Guía visual

| Uso | Color |
| --- | --- |
| Fondo de la página | `hsl(148, 38%, 91%)` |
| Botón y acento verde | `hsl(169, 82%, 27%)` |
| Tarjeta y texto del botón | `hsl(0, 0%, 100%)` |
| Bordes | `hsl(186, 15%, 59%)` |
| Texto principal y aviso | `hsl(187, 24%, 22%)` |

Fuente: [Karla](https://fonts.google.com/specimen/Karla), pesos 400 y 700. Las etiquetas usan alrededor de 16 px. Los diseños de referencia tienen 375 px y 1440 px; comprueba también tamaños intermedios.

## Antes de entregar

Prueba estos casos: enviar sin rellenar, escribir un correo incorrecto, dejar el consentimiento sin marcar y completar todo correctamente. Comprueba que el aviso solo aparezca en el último caso. Recorre el formulario con teclado y revisa que no aparezca desplazamiento horizontal en móvil.

[Reto original en Frontend Mentor](https://www.frontendmentor.io/challenges/contact-form--G-hYlqKJj).


