# Ley TEJ de Colima comentada

Versión web de la Ley para la Transición Energética Justa del Estado de Colima, comentada para el taller de insumos al reglamento.

- `index.html` es la página. Funciona sin servidor ni base de datos.
- `Ley_TEJ_Colima_comentada.pdf` es la versión para imprimir.

## Publicar con GitHub Pages

1. En el repositorio, abran **Settings → Pages**.
2. En **Source**, elijan **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`. Guarden.
3. En uno o dos minutos la página queda en `https://volcanvivo.github.io/ley-tej-colima/`.
4. Para usar un dominio propio, escríbanlo en **Custom domain** y sigan las instrucciones de GitHub para su proveedor de dominio.

Cada vez que se sube una versión nueva de `index.html`, la página se actualiza sola.

## Conectar el formulario de propuestas

El botón **Proponer una remisión** abre un formulario de Google. Para activarlo:

1. Creen un formulario de Google con estas preguntas, en este orden:
   - Artículo (respuesta corta)
   - Parte del artículo (respuesta corta, opcional)
   - ¿Qué deja pendiente la ley? (párrafo, obligatoria)
   - ¿A quién deja fuera? (párrafo)
   - ¿Qué debería precisar el reglamento? (párrafo)
   - Nombre, seudónimo o colectivo (respuesta corta, opcional)
   - Municipio (respuesta corta, opcional)
   - Acepto que este nombre o colectivo aparezca como crédito si la propuesta se integra (casilla)
2. Agreguen en la descripción del formulario el aviso de privacidad y la indicación para menores de 18 años.
3. En el menú de tres puntos del formulario, elijan **Obtener enlace prellenado**, escriban `ARTICULO` en la pregunta Artículo y copien el enlace.
4. En `index.html`, busquen `const CONFIG` y llenen los dos valores:
   - `FORM_URL`: el enlace del formulario, hasta `viewform`.
   - `ENTRY_ARTICULO`: el texto `entry.123456789` que aparece antes de `=ARTICULO` en el enlace prellenado.

Así, cada botón abre el formulario con el artículo ya escrito. Las respuestas llegan a una hoja de cálculo que solo ve el equipo.

## Créditos y licencia

La licencia completa y la lista de cambios están en `LICENSE.md`.


Adaptación de la metodología *La ley que queremos*, de Faceta para la Acción Consciente, A.C. Licencia Creative Commons BY-NC-SA 4.0 para las notas y el diseño. El texto de la ley se reproduce sin cambios del Periódico Oficial *El Estado de Colima*, Núm. 119, Supl. 4, 21 de noviembre de 2026.
