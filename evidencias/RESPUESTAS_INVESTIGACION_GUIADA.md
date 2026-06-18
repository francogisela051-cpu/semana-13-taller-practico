# Respuestas de investigación guiada

## Preguntas técnicas

1. ¿Qué diferencia hay entre validación del lado del cliente y validación del lado del servidor?

Yo lo veo así: la validación del cliente sirve para dar una respuesta rápida en el navegador, pero la del servidor es la que realmente protege los datos. La primera mejora la experiencia, pero la segunda es la que no se puede saltar.

2. ¿Por qué no es suficiente validar solo con HTML?

Porque HTML ayuda, pero se puede manipular fácil desde el navegador y además no cubre todas las reglas que uno necesita. JavaScript y el backend permiten revisar mejor formatos, relaciones entre campos y duplicados.

3. ¿Para qué sirve `localStorage`?

Sirve para guardar información en el navegador del usuario sin necesidad de una base de datos. En este proyecto me ayuda a conservar los registros mientras no se borren manualmente.

4. ¿Qué riesgos tiene guardar información sensible en `localStorage`?

El principal riesgo es que esa información queda en el navegador y puede ser leída o modificada por scripts del mismo sitio. También no es ideal para datos sensibles porque no tiene la seguridad de una base de datos protegida.

5. ¿Qué es una expresión regular?

Es una forma de escribir patrones para revisar texto. La uso, por ejemplo, para comprobar si un correo tiene el formato correcto o si un dato solo tiene letras y espacios.

6. ¿Qué significa UX?

UX significa experiencia de usuario. Para mí es todo lo que hace que una persona entienda la interfaz, sepa qué debe hacer y no se frustre al usarla.

7. ¿Qué es accesibilidad web?

Es hacer que una página pueda ser usada por más personas, incluyendo quienes usan teclado, lector de pantalla o tienen alguna limitación visual o motora. No es solo un extra, también hace la web más clara para todos.

8. ¿Por qué los mensajes de error deben ser claros?

Porque si el mensaje es genérico, el usuario no sabe qué corregir. Cuando el error explica el problema, la persona se equivoca menos y corrige más rápido.

9. ¿Qué es una prueba manual de software?

Es cuando una persona prueba el sistema paso a paso, como lo haría un usuario real, para verificar que todo funcione como se espera.

10. ¿Qué significa depurar código?

Depurar es revisar el código para encontrar y corregir fallos. Normalmente implica probar, leer mensajes de error, revisar la consola y aislar la parte que está fallando.

## Mini investigación aplicada

Formulario analizado: [Consumer Mediation Services - Mediation Request Form](https://www.nmvb.ca.gov/apps/consumer_program/MediationForm.aspx)

Lo elegí porque es un formulario público real y tiene varias secciones con validaciones visibles. No es solo un formulario corto de contacto, sino un flujo más completo.

### Qué campos solicita

Pide información de contacto, datos del vehículo, información del concesionario y detalles de la queja. También incluye una pantalla de revisión antes de enviar todo.

### Qué validaciones parece tener

En la página se ve que marca campos obligatorios con asterisco y muestra mensajes específicos como:

> "First Name is required"

> "Please enter a valid ZIP code"

> "Email addresses do not match"

> "Please select Purchase or Lease"

> "Please select Yes or No"

Eso me deja ver que no solo valida si un campo está vacío, sino también si el formato es correcto y si la selección sí corresponde a una opción válida.

### Qué mensajes de error muestra

Los mensajes son directos y dicen exactamente qué está mal. Eso ayuda bastante porque no obliga al usuario a adivinar. Además, algunos mensajes son muy concretos, como el de ZIP válido o el de correos que no coinciden.

### Qué mejoraría en su UX

Yo mejoraría todavía más la guía visual entre secciones para que el formulario no se sienta tan largo. También haría más visible el progreso del llenado y revisaría si todos los mensajes de error mantienen el mismo tono para no confundir.

### Qué datos podrían quedar mal si no se validan

Podrían quedar mal el nombre, el correo, el teléfono, el ZIP, los datos del vehículo y la información del concesionario. Si eso pasa, la entidad podría no poder responder bien, o incluso recibir una solicitud incompleta o incoherente.

### Referencia adicional

- Buenas prácticas sobre formularios: [Webform Best Practices](https://digitalcommons.nc.gov/webform-best-practices/open)
