# Matriz de pruebas manuales

Completa esta tabla con tus resultados reales.

| ID | Caso de prueba | Datos usados | Resultado esperado | Resultado obtenido | ¿Pasó? | Evidencia |
|---|---|---|---|---|---|---|
| P01 | Enviar formulario vacío | Sin datos | Debe mostrar errores en campos obligatorios | Se muestran errores en los campos obligatorios y no se guarda ningún registro | Sí | Captura del formulario con errores |
| P02 | Nombre inválido | `Ana 123` | Debe rechazar números en el nombre | Muestra el mensaje de que el nombre no debe contener números | Sí | Captura del error en nombre |
| P03 | Documento inválido | `12A` | Debe rechazar letras | Indica que el documento solo debe contener números, sin espacios ni símbolos | Sí | Captura del error en documento |
| P04 | Edad menor a 13 | `10` | Debe rechazar por edad mínima | Rechaza el dato y avisa que la edad mínima permitida es 13 años | Sí | Captura del error en edad |
| P05 | Celular con letras | `300abc` | Debe rechazar letras | Rechaza el campo y avisa que el celular no debe contener letras ni símbolos | Sí | Captura del error en celular |
| P06 | Celular corto | `300123` | Debe pedir 10 dígitos | Indica que el celular debe tener exactamente 10 dígitos | Sí | Captura del error en celular |
| P07 | Correo inválido | `correo.com` | Debe pedir formato válido | Muestra el mensaje de formato válido y no deja guardar | Sí | Captura del error en correo |
| P08 | Municipio con símbolos | `El@Progreso` | Debe pedir letras y espacios, sin símbolos | Rechaza el dato porque el municipio solo debe contener letras y espacios | Sí | Captura del error en municipio |
| P09 | Registro correcto | Datos completos válidos | Debe guardar en tabla | Guarda el registro, limpia el formulario y actualiza la tabla | Sí | Captura del registro correcto |
| P10 | Registro duplicado | Mismo documento/correo/celular | Debe rechazar duplicado | No guarda el segundo intento y muestra el error de duplicado | Sí | Captura del intento duplicado |
| P11 | Exportar JSON | Clic en exportar JSON | Debe descargar archivo JSON | Descarga el archivo JSON con los registros guardados | Sí | Captura de la exportación JSON |
| P12 | Exportar CSV | Clic en exportar CSV | Debe descargar archivo CSV | Descarga el archivo CSV para abrirlo en hoja de cálculo | Sí | Captura de la exportación CSV |

## Conclusión de pruebas

Escribe qué pruebas fallaron, qué corregiste y qué aprendiste.

Respuesta: Las pruebas que más me ayudaron fueron las de nombre, municipio y duplicados. Ahí confirmé que el sistema sí necesitaba mensajes más claros y una validación más estricta. Después de ajustar el código, el formulario quedó más confiable y más fácil de entender para quien lo usa.
