# Guía para publicar la Landing de Adviento 2026 en Wix

**Web destino:** `https://www.pastoraluniversitaria.es/adviento`  
**Estética:** Basada en la paleta oficial (`#002E5D`, `#0A3EBF`, `#FBB651`, `#30574E`) y tipografía (`Quicksand` + `Raleway`) de `pastoraluniversitaria.es`.

---

## 1. Archivos incluidos en esta carpeta

| Archivo | Para qué sirve |
| :--- | :--- |
| `index.html` | **Prototipo completo para revisar en tu ordenador.** Ábrelo con doble clic en cualquier navegador. Incluye una réplica de la cabecera y pie de página de `pastoraluniversitaria.es` y tiene activado por defecto el interruptor **"Vista previa (Equipo)"** para que podáis revisar los 24 días hoy mismo. |
| `wix-embed-calendario.html` | **Código listo para pegar en Wix.** Es idéntico al prototipo, pero **sin cabecera ni pie de página** (porque Wix ya los añade automáticamente en tu nueva página) y con el bloqueo real por fechas activado (`SHOW_PREVIEW_TOGGLE = false`). |
| `GUIA-WIX.md` | Esta guía paso a paso para publicarlo en Wix y coordinarlo con Instagram. |

---

## 2. Cómo añadir la landing en Wix (Opción recomendada — 5 minutos)

Esta es la forma más rápida, limpia y sin necesidad de programar en Velo:

### Paso 1: Crear la nueva página en Wix
1. Entra en el **Editor de Wix** de `pastoraluniversitaria.es`.
2. En el menú lateral izquierdo, ve a **Páginas y menú** → **Menú del sitio** → **+ Agregar página**.
3. Elige **Página en blanco** y llámala **`Adviento 2026`**.
4. Haz clic en los tres puntos (`···`) junto a la página → **Básicos de SEO**:
   - **Slug de la URL:** escribe `adviento` (quedará `https://www.pastoraluniversitaria.es/adviento`).
   - **Título para motores de búsqueda:** `Calendario de Adviento 2026 | Pastoral Universitaria`
   - **Descripción:** `24 días, 24 palabras y oraciones para preparar tu corazón en Adviento. Pastoral Universitaria de la Diócesis de Cartagena.`
   - En la pestaña **Compartir en redes**, sube una imagen bonita de Adviento para que se vea genial al compartir el enlace por WhatsApp e Instagram.

> **Nota:** Al crear una página estándar en Wix, **la cabecera (menú + logo) y el pie de página de `pastoraluniversitaria.es` se añaden automáticamente**.

### Paso 2: Insertar el código HTML del Calendario
1. En el editor de tu nueva página `Adviento 2026`, haz clic en **Agregar elementos (+)** en el panel izquierdo.
2. Ve a **Incrustar código** → **Incrustar HTML** (en inglés: *Embed Code > Embed HTML*).
3. Arrastra el recuadro HTML a la sección principal de la página.
4. En la barra flotante del elemento, pulsa el icono de **Estirar** (*Stretch*) y activa **Estirar a ancho completo** (*Full Width*) con márgenes `0`.
5. Haz clic en **Introducir código** → asegúrate de que está seleccionada la pestaña **Código**.
6. Abre el archivo **`wix-embed-calendario.html`** con el Bloc de notas o VS Code, selecciona todo (`Ctrl + A`), cópialo (`Ctrl + C`) y pégalo (`Ctrl + V`) en Wix. Pulsa **Actualizar**.
7. Ajusta la **altura** del bloque HTML en el editor de escritorio (recomendado aprox. **`2150 px`**) para que no aparezca una barra de scroll interna doble.

### Paso 3: Revisar la versión móvil en Wix (¡muy importante!)
1. En la barra superior del Editor de Wix, cambia a la **Vista Móvil** (icono de teléfono).
2. Selecciona el bloque HTML del calendario y ajusta su altura en móvil (aprox. **`3600 px`** en móvil, ya que las 24 casillas se colocan en 2 columnas y el buzón de intenciones se apila debajo).
3. Pulsa **Vista previa** para comprobar tanto en escritorio como en móvil que se abre bien cualquier casilla y el modal de oración se lee cómodo.
4. Cuando esté listo, pulsa **Publicar**.

### Paso 4: Darle visibilidad en la Home
- **En el menú superior:** Al crear la página `Adviento 2026` ya aparecerá en el menú (puedes arrastrarla para colocarla junto a *Agenda* o *El Atrio*).
- **En la página principal (`Home`):** Añade una franja o botón destacado en la portada que diga *"✨ Calendario de Adviento 2026 · Abre la casilla de hoy"* enlazado a la página `/adviento`.

---

## 3. Buzón de Intenciones: ¿Cómo recibir las peticiones en vuestro email?

En el prototipo (`index.html` y `wix-embed-calendario.html`), el formulario de intenciones guarda la confirmación en el navegador del usuario (sin servidor propio). Para que las intenciones lleguen **directamente a `info@pastoraluniversitaria.es` y al Panel de Control de Wix**, tenéis dos opciones súper sencillas:

### Opción A (Sin código — Recomendada en Wix)
1. En el Editor de Wix, justo debajo del bloque HTML del calendario, añade una sección normal de Wix con **Agregar elementos (+) → Contacto y formularios → Formulario personalizado**.
2. Pon los mismos 3 campos: *Nombre (opcional)*, *Universidad (UMU / UPCT / UCAM / Otra)* y *¿Por qué te gustaría rezar este Adviento?*.
3. Configura en Wix Forms que notifique por correo a `info@pastoraluniversitaria.es`.
4. Si usas el formulario nativo de Wix, puedes borrar la etiqueta `<section class="community-section" ...>...</section>` de `wix-embed-calendario.html` (o dejar solo el aviso de Instagram) para no duplicar el formulario.

### Opción B (Mantener el formulario del HTML conectado a Formspree / Google Forms)
Si prefieres dejar el diseño exacto del formulario incluido en `wix-embed-calendario.html`, puedes conectarlo a un endpoint gratuito de **Formspree** (`https://formspree.io/`) apuntando a `info@pastoraluniversitaria.es` añadiendo `action="https://formspree.io/f/TU_ID" method="POST"` al `<form id="intentionForm">`.

---

## 4. Cómo editar las 24 oraciones o cambiar el bloqueo por fecha

Todo el contenido está centralizado en un único bloque fácil de editar al principio del `<script>` (tanto en `index.html` como en `wix-embed-calendario.html`):

1. **Bloqueo automático por fecha:**
   - El calendario desbloquea automáticamente cada día del **1 al 24 de diciembre** según la fecha real del dispositivo del usuario.
   - Si queréis probar las 24 casillas antes de su fecha dentro de Wix, cambiad la primera línea del script:
     ```js
     const SHOW_PREVIEW_TOGGLE = true; // false para ocultar el interruptor al público
     ```
2. **Editar palabras, versículos u oraciones:**
   - Buscad `const DAYS_DATA = [` y modificad directamente los campos `word`, `verse`, `ref`, `prayer` y `question` de cada día (del `day: 1` al `day: 24`).

---

## 5. Idea de coordinación Web ↔ Instagram (`@pastoraluniversitariadc`)

Para unir la web con la idea de Instagram que hablasteis en el grupo:
1. **Antes y durante Adviento:** Publicad Stories con el sticker de preguntas: *"¿Qué te vendría bien rezar este Adviento para preparar tu corazón?"*.
2. **Enlace diario en Stories:** Cada mañana del 1 al 24 de diciembre, subid una Story con la **Palabra del día** (ej. *Día 1 · VIGILIA*) y el sticker de enlace a `pastoraluniversitaria.es/adviento`.
3. **Efecto viral entre universitarios:** Cada oración del calendario tiene un botón **"Copiar para Stories"** que copia automáticamente la palabra, el versículo, la oración y la mención `@pastoraluniversitariadc #AdvientoPastoral` para que los jóvenes la compartan en sus redes o grupos de WhatsApp.
