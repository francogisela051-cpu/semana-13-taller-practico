# Bitácora de aprendizaje

Completa esta bitácora mientras trabajas.

## Datos generales

- Nombre: Gisela Franco cañaveral 
- Fecha: 27 junio 2026
- Actividad: Semana 13 - Taller práctico de validación de formularios, integridad de datos y UX
- Integrantes, si aplica: Trabajo individual

## 1. Exploración inicial

¿Qué entendiste del propósito del proyecto?

Respuesta: Entendí que el proyecto simula un formulario real de inscripción a talleres comunitarios. La idea es validar los datos antes de guardarlos, evitar registros duplicados y mejorar la experiencia del usuario con mensajes claros y una interfaz fácil de usar.

## 2. Archivos revisados

Marca los archivos que abriste y escribe qué función cumplen.

| Archivo | Lo revisé | Qué entendí |
|---|---|---|
| `index.html` | Sí | Aquí está la estructura del formulario, los textos de ayuda, las secciones de resultados y los botones principales. |
| `css/styles.css` | Sí | Aquí está el diseño visual, los estados válidos e inválidos y los estilos responsive. |
| `js/data.js` | Sí | Aquí están los datos base, como talleres, municipios sugeridos, ejemplos y mensajes. |
| `js/validators.js` | Sí | Aquí están las reglas que aceptan o rechazan cada campo del formulario. |
| `js/storage.js` | Sí | Aquí se guarda, elimina y exporta la información usando `localStorage`. |
| `js/ui.js` | Sí | Aquí se actualiza lo que ve el usuario: errores, tabla, estadísticas, resumen y notificaciones. |
| `js/app.js` | Sí | Aquí se coordinan los eventos del formulario y se conecta toda la aplicación. |

## 3. Cambios realizados

| Cambio | Archivo | Por qué lo hice | Cómo lo probé |
|---|---|---|---|
| Mejoré la validación del nombre, del documento, del municipio y de los selects | `js/validators.js` | Quería que el sistema rechazara símbolos, opciones inválidas y datos poco claros. | Probé un formulario inválido y confirmé que aparecían mensajes más precisos. |
| Mejoré los estilos de error y de validación visual | `css/styles.css` | Quería que el usuario viera con más claridad dónde estaba el problema. | Envié datos incorrectos y revisé que los campos resaltaran mejor. |
| Agregué un nuevo taller y una nueva sugerencia de municipio | `js/data.js` | Quería ampliar las opciones disponibles y hacer más útil la lista sugerida. | Revisé el desplegable de talleres y el datalist de municipios en el navegador. |

## 4. Errores encontrados

| Error | Posible causa | Solución aplicada |
|---|---|---|
| El municipio aceptaba símbolos o datos poco claros | La validación era demasiado abierta. | Reforcé la regla para permitir solo letras y espacios. |
| Los mensajes de error se veían poco destacados | El estilo visual no hacía suficiente contraste. | Apliqué un diseño más visible para errores y estados inválidos. |

## 5. Reflexión final

¿Qué aprendiste sobre validación de formularios?

Respuesta: Aprendí que validar no es solo revisar si un campo tiene algo escrito, sino comprobar que el dato realmente sirve. También entendí que un mensaje claro ayuda más que un error genérico, porque orienta al usuario para corregirlo rápido.

¿Qué aprendiste sobre integridad de datos?

Respuesta: Aprendí que la integridad de datos evita que se guarden registros vacíos, duplicados o incoherentes. Eso hace que la información sea más confiable y útil cuando se consulta después.

¿Qué aprendiste sobre experiencia de usuario UX?

Respuesta: Aprendí que la UX no es solo diseño bonito. También depende de que el usuario entienda qué debe escribir, vea fácilmente qué falló y pueda corregirlo sin confundirse.
