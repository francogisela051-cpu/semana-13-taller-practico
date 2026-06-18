# Informe final de entrega

## 1. Descripción del proyecto

Explica brevemente qué hace el proyecto.

Respuesta: El proyecto es un formulario web de inscripción a talleres comunitarios. Permite validar datos personales, evitar duplicados, guardar registros en el navegador con `localStorage`, filtrar información, exportar datos en JSON o CSV y mostrar estadísticas básicas para revisar lo que se registró.

## 2. Cambios realizados

Describe mínimo tres cambios realizados en el código.

| Cambio | Archivo modificado | Explicación técnica |
|---|---|---|
| Reforcé la validación del nombre, del documento, del municipio y de los selects | `js/validators.js` | Agregué reglas más claras para rechazar símbolos, números y opciones inválidas. |
| Mejoré el contraste de errores y estados válidos | `css/styles.css` | Ajusté los estilos para que el usuario identifique más rápido qué campo necesita corrección. |
| Agregué un nuevo taller y una nueva sugerencia de municipio | `js/data.js` | Amplié los datos base para mejorar la experiencia y mantener la interfaz más útil. |

## 3. Validaciones revisadas o mejoradas

Explica qué validaciones probaste o modificaste.

Respuesta: Probé el formulario vacío, el nombre con números, el documento con letras, el celular con letras, el correo sin formato válido, el municipio con símbolos, un registro correcto y un registro duplicado. Además, dejé la validación de selects más estricta para que solo acepte opciones reales del sistema.

## 4. Mejoras de UX

Explica qué elemento visual, mensaje o interacción mejoraste.

Respuesta: Mejoré la forma en que se ven los errores en pantalla. Ahora los campos inválidos resaltan mejor y los mensajes tienen más contraste, así que el usuario entiende con más rapidez qué debe corregir.

## 5. Pruebas realizadas

Resume las pruebas más importantes.

Respuesta: Las pruebas más importantes fueron las de datos vacíos, los campos con formato incorrecto, el municipio con símbolos, el registro válido y el duplicado. También revisé la exportación de JSON y CSV para asegurarme de que los registros guardados sí se puedan descargar.

## 6. Evidencias anexas

Lista las capturas entregadas.

1. Proyecto abierto en VS Code.
2. Formulario ejecutándose en navegador.
3. Formulario con errores visibles.
4. Registro correcto guardado.
5. Tabla de registros y estadísticas funcionando.
6. Consola del navegador sin errores.
7. Código modificado en `js/validators.js`, `css/styles.css` y `js/data.js`.

## 7. Reflexión final

¿Qué harías para convertir este proyecto en una aplicación profesional con backend y base de datos?

Respuesta: Yo lo conectaría con una API para guardar los registros en una base de datos real, repetiría las validaciones en el backend, agregaría autenticación para controlar quién puede ver o editar la información y mejoraría el manejo de errores para que la app sea más segura y escalable.
