# CHANGELOG — Generador de Reseñas

## Diciembre 2026 — las plantillas se aplican al importarlas

- Al importar una plantilla (un archivo con un solo set y sin reseñas), el set se **aplica solo** y se cierra el Historial,
  así ves las categorías nuevas al toque. Antes solo quedaba guardado en ★ Mis sets y parecía que no pasaba nada.
- Nueva plantilla **Hellraiser: Revival** en `plantillas/hellraiser-revival.json`.

## Diciembre 2026 — tapar texto como spoiler

- En cualquier campo de texto (opinión, secciones, pros/contras, consejo, etc.) seleccionás un pedazo y aparece
  **🙈 Tapar como spoiler**: lo envuelve en `[spoiler]…[/spoiler]`, que Steam muestra tachado en negro.
  También con **Ctrl+Shift+S**. Si lo seleccionado ya es un spoiler, el mismo botón lo destapa. Ctrl+Z lo deshace.
- La vista previa ya mostraba los spoilers en negro (se ven al pasar el mouse). El botón «spoiler» de cada sección sigue
  tapando la sección entera.

## Diciembre 2026 — buscador de categorías, Acción y sigilo, 007 y comparar

- **Añadir categoría** ahora es un botón con buscador (busca por nombre y por la ayuda ⓘ, así «bugs» encuentra Estabilidad).
  Marca las que ya están en la reseña y, al agregar una, la muestra con un destello.
- Set de fábrica nuevo: **Acción y sigilo / espionaje** (007 First Light, Hitman, Dishonored, MGS V).
- **Plantilla para 007 First Light** en `plantillas/007-first-light.json`: Historial → Importar. Suma el set «007 First Light»
  a Mis sets (Gameplay dividido en sigilo, tiroteos, cuerpo a cuerpo, gadgets y persecuciones; Bond, secundarios y villanos;
  Espíritu Bond como categoría propia) y la categoría «Espíritu Bond» a Mis categorías.
- Botón **⚖️ Comparar** junto a Copiar: copia la reseña y abre la página «Mis reseñas de Steam», donde se pega en «Mi borrador»
  y se compara categoría por categoría con cualquier reseña publicada.

## Diciembre 2026 — subcategorías desde el catálogo y pesos finos

- **Agregar subcategoría** (botón «+ Subcategoría» o menú ⋯) abre un buscador en vez de crear una «Parte N» vacía:
  - **Parte en blanco**, como antes.
  - **De esta reseña**: mete adentro una categoría que ya está en la reseña (ej. Exploración dentro de Gameplay).
    Se saca de la lista principal y entra como subcategoría con su emoji, su nombre y su nota.
  - **Mis categorías** y todo el **catálogo** por grupos (sin las de tipo dato). No muestra las que ya son parte.
- **Sacar como categoría aparte** (botón ↰ en cada subcategoría): la vuelve categoría principal, justo debajo de su padre, con su nota.
- **Pesos de 0,25 en 0,25, de ×0 a ×10** (antes: ×0, ×.5, ×1, ×1.5, ×2, ×3 en ciclo). Al tocar el peso se abre un panel con
  − / +, un slider y atajos (×0, ×.5, ×1, ×1.5, ×2, ×3, ×4, ×6). Vale igual para categorías y subcategorías.
  Las reseñas, sets y plantillas guardados siguen andando igual (ya aceptaban cualquier peso de 0 a 10).
- Los menús flotantes ya no se cierran al scrollear adentro de ellos.

## Actualización grande (octubre 2026)

Trabajo hecho de forma autónoma, en etapas, con un commit por etapa en un repo git **local**
(ver "Decisiones" abajo). Antes de empezar se guardó `index.backup.html` con la versión anterior.

### Etapa 1 — Subcategorías genéricas con pesos

- Cualquier categoría puntuable puede tener subcategorías: `subs: [{id, label, emoji, v, w}]` (un solo nivel).
- Cada sub tiene slider de 0,25 en 0,25, su propio emoji y su propio peso (×0 a ×3, igual que las categorías).
- La nota de la categoría = **promedio ponderado** de sus subs, calculado solo. Un **candado** permite fijarla a mano;
  con el candado abierto el slider de la categoría se bloquea (porque la nota sale de las partes).
- La nota final /100 sigue siendo el promedio ponderado de las categorías principales con SUS pesos.
  Las subs nunca suman directo: solo a través de su categoría.
- Botón a la izquierda de cada categoría: **Dividir en partes** (sin subs) o **plegar/desplegar** (con subs).
- Plantillas de fábrica: Historia, Gameplay, Personajes, Gráficos, Sonido y música, Rendimiento.
  Cualquier otra categoría se divide en "Parte 1 / Parte 2".
- **Mi plantilla**: menú ⋯ → "Guardar estas partes como mi plantilla" (nombres, emojis y pesos). A partir de ahí
  esa categoría se divide así. "Volver a la plantilla de fábrica" la borra.
- Opción global **Mostrar subcategorías** (en Formato) y un **ojito** por categoría para ocultar sus subs del BBCode
  sin borrarlas.
- Menú **⋯** por categoría: dividir, agregar sub, guardar/borrar mi plantilla, quitar subs, pasar a nota/info,
  subir, bajar, borrar.
- Arrastrar para reordenar ahora usa *pointer events*: anda con mouse **y con el dedo en el celular**, y las subs
  se reordenan dentro de su categoría sin interferir con la lista de categorías.
- BBCode: subs debajo de su categoría, con sangría (espacios duros) y "└", con el mismo estilo de medidor y su emoji.
  En modo tabla, filas "└ nombre". En Ficha van entre paréntesis; en Minimalista no salen (no muestra puntajes).
- Cada categoría muestra **cuánto pesa en la nota final (%)**, y cada sub cuánto pesa a través de su categoría.
  (Esto era de la Etapa 2, pero va pegado al cálculo de pesos.)
- Protagonista y Antagonistas siguen existiendo como categorías sueltas (compatibilidad); su ayuda ⓘ ahora
  recomienda usarlas como subcategorías de Personajes.

**Migración:** las subs del formato del 8/10 (`{label, v}` + `subManual`) se convierten solas
(`subManual` → candado, sin emoji, peso ×1). Verificado: el BBCode de reseñas viejas sale idéntico.

### Etapa 2 — Hiperpersonalización

- **Categorías propias**: en "Añadir categoría…" → "Crear categoría propia…". Nombre, emoji (grilla para elegir
  o campo libre para pegar cualquiera), tipo Nota/Dato y su propia ayuda ⓘ.
- Quedan guardadas en **Mis categorías** para reusarlas en otras reseñas (aparecen arriba de todo en el menú de añadir).
  Desde el mismo diálogo se editan o se borran.
- Menú ⋯ de cada categoría → **"Editar nombre, emoji y ayuda…"**, sirve también para las de fábrica. Si tildás
  "Guardar también en Mis categorías", queda en la biblioteca.
- **Mis sets** (botón al lado de "Tipo de juego"): guardás la configuración actual (categorías, subcategorías,
  pesos, orden, ayudas) como un set con nombre. Aparecen en el selector bajo "★ Mis sets".
  Cada set propio se puede aplicar, actualizar con lo actual, renombrar o borrar.
  Los de fábrica no se borran, pero se pueden **duplicar** para tener tu versión editable.
- Al aplicar un set se conservan las notas y textos de las categorías (y subs) que ya tenías, por nombre.
- El % de peso real de cada categoría en la final ya se mostraba desde la Etapa 1.
- **Backup .json v2**: además de las reseñas, exporta tu biblioteca (mis categorías, mis sets y mis plantillas de
  subcategorías). Importar acepta el formato nuevo **y** el array viejo; no duplica lo que ya tenés.

### Etapa 3 — Rediseño

- **Identidad nueva**: consola oscura con detalles tipo HUD (esquinas cortadas en logo e íconos de cada tarjeta,
  grilla tenue en el fondo que se desvanece, brillo del color de acento arriba).
- **Tipografía**: *Chakra Petch* (Google Fonts) para títulos, números y pestañas. Sin internet cae a
  *Bahnschrift* (viene con Windows) o Segoe UI, así que nunca se rompe.
- **4 temas de acento** (los puntitos de color de la cabecera, se recuerda la elección):
  **Steam** (azul), **Carmesí** (rojo y negro, estilo Hellblade), **Esmeralda** y **Ámbar**.
  El tema se aplica antes de pintar la página, así no parpadea.
- **Nota final en grande**: anillo con el número, que **cuenta** hasta la nota nueva; el color cambia por rango
  (rojo → naranja → amarillo → verde → turquesa en 95+, que además tiene un brillo que pasa).
  Al lado: la nota en palabras, las estrellas, de cuántas categorías sale y "Nota final a mano".
- Cuando la nota grande sale de la pantalla aparece una **mini nota en la cabecera**; tocándola volvés arriba.
- **Sliders** con el color de la nota (rojo → amarillo → verde), marcas cada punto, y el **número grande** al lado
  con el mismo color.
- **Subcategorías** anidadas con línea guía y conectores, fondo un toque distinto, y se **pliegan con animación**.
- Micro-animaciones: tarjetas al cargar, menú ⋯, diálogos, botón Guardar/Copiar que se pone verde con "Guardada" /
  "¡Copiado!", toasts con ícono según el tipo (ok / aviso / error). Todo se apaga si el sistema pide
  *reducir movimiento*.
- **Vista previa más fiel a Steam**: tipografía de Steam (Motiva Sans/Arial), títulos [h1]/[h2]/[h3] en el celeste
  de Steam, columna del usuario a la izquierda, caja del pulgar como en la tienda, spoilers negros que se revelan,
  citas, tablas y separadores con los colores de Steam. La vista previa **no** cambia con el tema (es Steam).
- **Contador de 8.000** con barra: se pone ámbar al 90% y rojo al pasarse. Si te pasás aparece un **aviso fijo**
  debajo del BBCode con ideas para recortar, un toast al cruzar el límite, y al copiar te avisa que se pasa.
- **Celular**: cabecera en dos renglones, las filas de categoría pasan a dos renglones (nombre y nota arriba,
  slider a todo lo ancho abajo), subcategorías igual; sin scroll horizontal (había un globo de ayuda invisible que
  empujaba el ancho).
- El título de la app y de la pestaña ahora también se traducen (Review Generator).

## Decisiones que tomé por mi cuenta

- **Git local**: la carpeta no era un repo y git no tenía identidad configurada. Creé un repo **solo local**
  (no toca tu GitHub) con nombre "Santiago" y el email anónimo de GitHub
  (`santiagogonzalezgiberto-star@users.noreply.github.com`) para no exponer tu gmail. `.claude/` queda ignorada.
- **El promedio de las subs se redondea a 0,25**, como los sliders, para que la nota de la categoría
  quede en la misma grilla (ej.: 8,44 → 8,5).
- **Candado cerrado = nota fijada a mano**. Con el candado abierto, el slider de la categoría queda bloqueado.
- **% de peso de una sub** = su parte dentro de la categoría × el peso de la categoría. Si la categoría está fijada
  a mano, sus subs muestran "—" porque no mueven la nota.
- Los sets de fábrica (Acción narrativa, Shooter de campaña) siguen usando Protagonista como categoría suelta,
  para no cambiar resultados de reseñas hechas con esos sets.
- **Mis categorías / Mis sets viven en el navegador** (localStorage, igual que el historial), por eso los metí
  dentro del backup .json: si exportás, viajan con tus reseñas.
- Guardar un set con un nombre que ya existe lo **actualiza** en vez de crear uno repetido. Lo mismo al guardar
  una categoría propia con un nombre que ya está en la biblioteca.
- Un set guarda la **estructura** (categorías, subs, pesos, orden, modo, ayuda), no las notas: un set es una
  plantilla para reseñas nuevas.
- **La app es oscura por diseño** (no agregué modo claro): la identidad pedida era oscura y la vista previa imita
  Steam, que también es oscuro. Los temas cambian el color de acento y el tinte del fondo.
- **Colores de la nota final por rango** con los mismos cortes que "Nota en palabras" (35/50/65/75/85/95), así el
  color y la palabra siempre coinciden.
- En el tema Ámbar, la etiqueta INFO pasa a violeta para no confundirse con el color de acento.
- Los colores de rojo→verde (sliders y nota final) son iguales en todos los temas: son información, no decoración.

## Sets por tipo de juego (noviembre 2026)

- **4 categorías nuevas**: Peso de las decisiones 🔀, Gestión de recursos 🎒, QTE / interacción ⌨️ y Variedad de enemigos 👾,
  con su ayuda ⓘ en ES y EN.
- **4 sets nuevos**: Decisiones / película interactiva, Survival horror, Narrativa experimental / meta y Hack and slash / acción.
  Los dos narrativos arrancan con Historia dividida en Inicio / Desarrollo / Final.
- **Sets modificados**: Terror pasa a Terror atmosférico / psicológico (Miedo ×3, Gameplay ×1), Party a Party / coop / friendslop
  (Humor ×2), Roguelike absorbe Deckbuilder (Balance ×2, Originalidad ×1,5) y Visual novel suma Peso de las decisiones ×2 y Finales ×1,5.
- **Sets quitados**: Shooter competitivo, Deportes / carreras y Deckbuilder / cartas.
- El desplegable va por **familias** (Narrativos, Terror, Acción, Habilidad, Otros) y debajo muestra **juegos de ejemplo** del set elegido.
- **Duración y Dificultad como dato** en los sets donde faltaban (campaña, souls, metroidvania, puzzle, terror, estrategia).
- **Botón N/A** en cada categoría (y en el menú ⋯): la saca de la reseña y del promedio sin borrarla. Se guarda con la reseña.
- Columna del editor un poco más ancha, para que entren los nombres largos.

**Migración:** las reseñas con Deckbuilder pasan a mostrar Roguelike; las de Shooter competitivo y Deportes pasan a Personalizado.
En todos los casos sus categorías, pesos y notas quedan intactos. Mis sets no se tocan.

### Decisiones

- **Finales y decisiones ahora se llama Finales múltiples** (EN: Multiple endings) y su emoji pasó a 🚪, porque 🔀 y "decisiones"
  ahora son de Peso de las decisiones. Las reseñas y sets viejos conservan su texto y se los sigue reconociendo (ayuda, traducción, nota).
- Los nombres de tus sets se resolvieron con categorías que ya existían: Miedo = Miedo y tensión, Finales = Finales múltiples,
  Voces = Doblaje, Guion/escritura = Guion, Música = Banda sonora, Sonido = Sonido y música, Puzzles = Diseño de puzzles.
- **Miedo ×1 "opcional"** en Narrativa experimental entra activo: si el juego no asusta, le das N/A.
- Shooter competitivo y Deportes van a Personalizado y no a otro set, porque ninguno se les parece de verdad.
- Si tenés una plantilla propia de partes para Historia, los sets nuevos usan esa en vez de Inicio / Desarrollo / Final.
- "Usar de base" no copia el N/A: lo que no aplicaba a un juego puede aplicar al siguiente.

## Estado al cortar (pendiente)

Se cortó la sesión por límite de uso. **Etapas 1, 2 y 3 terminadas, probadas y commiteadas.**
Falta:

- **Etapa 4**: panel "Mis stats" (+ "esta nota la pone #3 de tus N"), exportar tarjeta PNG, atajos
  (Ctrl+S, Ctrl+Shift+C, Ctrl+Z / Ctrl+Y con deshacer propio) con ayuda "?", búsqueda y filtros del historial,
  recordatorio de backup.
- **Etapa 5**: pasada de pruebas completa, actualizar el README y el resumen final.

Qué probar primero: dividir Gameplay en partes con pesos distintos, crear una categoría propia, guardar un set,
cambiar de tema con los puntitos de la cabecera y mirar la app en el celular.
