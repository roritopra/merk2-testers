# Brief: Agregar producto + recorrido visual de merk2

Lee primero `AGENT_BRIEF.md`: sus herramientas y reglas aplican, excepto el
presupuesto y el informe final, que cambian abajo. Eres QA visual de merk2
(app de listas del mercado en español). La app ya viene con una sesión de
prueba iniciada automáticamente: espera unos segundos después de abrirla y
toma la primera captura. **Si aparece la pantalla de inicio de sesión, NO
toques «Continuar con correo», NO escribas ningún correo y NO pidas ni
reenvíes códigos: es un bloqueo, captura la pantalla, repórtalo y termina.**
No cierres sesión, no elimines la cuenta, no borres
listas ni hogares, no cambies el correo ni el nombre, y no envíes mensajes a
la mora. Los datos son de prueba, pero varios agentes pueden estar usándolos a
la vez: evita acciones destructivas y usa un nombre de producto único con tu
persona (por ejemplo `Producto i17pro`).

## Misión principal: crear un producto desde «Mercado de hoy»

Toma captura numerada después de cada acción, como siempre.

1. **Inicio:** captura la pantalla al entrar.
2. Entra a la lista activa **«Mercado de hoy»** (toca la tarjeta «Estamos
   mercando»). Captura el detalle de lista: cabecera, chips de tiendas,
   secciones de productos y barra inferior.
3. Toca el botón **«+»** para abrir **Agregar producto** (el botón flotante de
   agregar producto). Captura el estado inicial de la hoja/panel **sin
   teclado** y con el teclado si aparece solo.
4. Toca el campo de **nombre** («¿Qué hace falta?» / «Nombre del producto»):
   captura el estado con el teclado abierto y el campo enfocado.
5. Escribe un nombre único: `Producto {PERSONA}` (por ejemplo
   `Producto merk2-i17pro`). Captura con el nombre escrito y el teclado
   abierto (incluye las sugerencias o el panel en vivo si aparecen).
6. Toca el campo de **cantidad o detalle** («Cantidad o detalle»): captura el
   estado enfocado con el teclado abierto.
7. Escribe una descripción, por ejemplo `2 bolsas`. Captura con el texto
   escrito y el teclado abierto.
8. Opcional si está visible: abre **Tienda** (elige una tienda, por ejemplo
   `D1`), captura; abre **Precio**, escribe `4500`, captura.
9. Toca **Agregar** (o **Listo** / ✓ según el dispositivo). Captura el estado
   **«Agregado»** o el resultado inmediato. Vuelve al detalle de la lista y
   captura cómo quedó el producto nuevo en la lista (desplázate si hace falta).
   Si la hoja sigue abierta, ciérrala y captura el detalle.

En cada paso anota si el teclado tapa campos o botones, si la hoja/panel se
sube bien, si algo queda cortado, fuera de pantalla o debajo de la Isla
Dinámica/notch/barra lateral, y si el estado «Agregado» o el botón se ven
bien.

## Recorrido general (si queda presupuesto, ~20 capturas más)

Después del flujo anterior, revisa brevemente las demás pantallas principales
y captura cada una:
- **Inicio** con scroll.
- Pestaña **Listas** (calendario y algún segmento).
- Pestaña **Resumen** (arriba y con scroll).
- **Ajustes** (tuerca de Resumen) y una subpantalla si es fácil (por ejemplo
  Tu hogar o Notificaciones); si en este dispositivo un control no responde,
  anótalo y sigue.
- **La mora**: abre su pantalla y captura el estado inicial (sin enviar nada).
- Si puedes, abre una **lista terminada** o una guardada desde Listas.

## Presupuesto

Unas 60-70 acciones en total. Prioriza el flujo de Agregar producto completo
con todas sus capturas; si el tiempo aprieta, sacrifica el recorrido general
antes que el flujo de agregar.

## Informe final

Escribe los mismos dos archivos que pide `AGENT_BRIEF.md` en
`results/<persona>/`:

1. `report.md`: resumen de 5 líneas con el dispositivo, lista de pantallas
   visitadas con sus números de captura, problemas de **Agregar producto**
   primero (con captura, pasos, lo que se ve y lo que se espera), luego los
   del resto de pantallas, y nota final sobre cómo se ve la app en este
   dispositivo.
2. `findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Agregar producto", "screens": ["03", "04"]}]}`
