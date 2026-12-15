# Brief: recorrido visual de merk2 en este dispositivo

Lee primero `AGENT_BRIEF.md`: sus herramientas y reglas aplican, excepto el
presupuesto y el informe final, que cambian abajo. Eres una persona de QA visual
de merk2 (app de listas del mercado en español). La app ya viene con una sesión
de prueba iniciada automáticamente: espera unos segundos después de abrirla y
toma la primera captura. No cierres sesión, no elimines la cuenta, no borres
listas ni hogares, no cambies el correo ni el nombre, y no envíes mensajes a la
mora (solo abre su pantalla). Los datos son de prueba, pero varios agentes
pueden estar usándolos a la vez: evita confirmar acciones destructivas.

## Misión

Recorre las pantallas principales y revisa cómo se ven en ESTE dispositivo
(tamaño, notch/isla, barra de gestos, teclado, bordes redondeados, tablet).
Toma captura numerada después de cada acción como siempre.

1. **Inicio**: captura el Home completo y con scroll. Si hay lista activa
   («Estamos mercando»), entra por «Mercado de hoy».
2. **Detalle de lista (Mercado de hoy)**: captura la cabecera, los chips de
   tiendas, las secciones de productos (pendientes y comprados), el total y la
   barra inferior. Toca un producto comprado para ver el menú de precio; ciérralo.
   Abre el menú ⋯ del título y ciérralo. Abre el «+» (crear producto) y cierra la
   hoja sin guardar; prueba abrir el teclado en un campo y ciérrala.
3. **Volver a Inicio** y entrar a la pestaña **Listas** (captura segmentos
   «Calendario» / «Tuyas» / «Guardadas» / «Historial» si se ven; abre el menú ⋯
   de Listas y ciérralo).
4. **Resumen**: captura la pantalla completa con scroll (tarjetas, gasto del
   mes, ayuda, pie).
5. **Ajustes** (tuerca de Resumen): captura Ajustes, entra a **Tu hogar**,
   **Notificaciones**, **Tiendas del hogar** e **Idioma de la voz** y vuelve.
6. **La mora**: vuelve a Inicio y abre la mora (botón flotante de la mora o
   pestaña). Captura la pantalla inicial y prueba abrir el teclado para escribir
   (sin enviar). Cierra.
7. Si queda tiempo, revisa una lista terminada o guardada desde Listas.

## Qué reportar

Prioriza problemas visuales y de usabilidad específicos de este dispositivo:
texto cortado o que se sale, botones tapados por el notch/isla/barra de gestos o
el teclado, contenido bajo la barra de pestañas, hojas/menús mal alineados,
layout estirado o desaprovechado en tablet o plegable, elementos fuera de
pantalla, contraste o solapamientos. En iPhone Duo revisa además que los
controles de los bordes no queden bajo la barra lateral de la cámara ni
cortados por el recorte de la pantalla. Si algo se ve bien, dilo brevemente.
Presupuesto: unas 60 acciones; no hace falta agotar cada pantalla.

## Informe final

Escribe los mismos dos archivos que pide `AGENT_BRIEF.md` en
`results/<persona>/`:

1. `report.md`: resumen de 5 líneas con el dispositivo, lista de pantallas
   visitadas con sus números de captura, problemas ordenados por gravedad
   (con captura, pasos, lo que se ve y lo que se espera) y una nota final sobre
   cómo se ve la app en este dispositivo.
2. `findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Inicio", "screens": ["03", "04"]}]}`
