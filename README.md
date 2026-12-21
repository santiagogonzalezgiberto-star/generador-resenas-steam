# Generador de Reseñas para Steam

Una app web local, en un solo archivo HTML, para escribir reseñas de Steam con estilo propio y exportarlas en **BBCode** listo para pegar. Sin instalaciones, sin cuentas, sin conexión: se abre con doble clic y todos tus datos quedan en tu navegador.

> **Probalo online:** https://santiagogonzalezgiberto-star.github.io/generador-resenas-steam/

![Vista de la app](captura.png)

## Qué hace

- **Bilingüe:** interfaz y reseñas en **español o inglés**, con un toggle ES/EN.
- **4 plantillas** con distinta personalidad: Deluxe, Ficha, Minimalista y Clásico.
- **Puntajes con sliders** de 0,25 en 0,25, con promedio **ponderado** a una nota sobre 100.
- **Subcategorías**: dividí cualquier categoría en partes con su propio slider (ej. Historia → Inicio, Desarrollo, Final). La nota de la categoría es el promedio de las partes, o la pisás a mano. Al agregar una parte podés **elegirla del catálogo** o **meter adentro una categoría que ya tenés** (ej. Exploración dentro de Gameplay, con su nota), y sacarla de nuevo como categoría aparte con un toque.
- **Sets por tipo de juego** (decisiones / película interactiva, survival horror, souls-like, roguelike, friendslop y 18 más, ordenados por familias y con juegos de ejemplo): cada uno elige qué categorías entran y cuánto pesa cada una, porque la esencia de un juego no siempre está en los gráficos. El peso de cada categoría también se ajusta a mano, de **×0 a ×10 en pasos de 0,25** (con ×0 se muestra pero no cuenta).
- **Buscador de categorías**: «Añadir categoría» busca por nombre y por la ayuda de cada una.
- **Comparar**: el botón ⚖️ copia la reseña y abre tu página de reseñas para ponerla al lado de otra.
- **Plantillas listas** en `plantillas/` (007 First Light y Hellraiser: Revival): se cargan desde Historial → Importar.
- **Categorías propias y Mis sets**: creá tus categorías (nombre, emoji y ayuda) y guardá tu configuración entera como set para reusarla.
- **4 temas de color** (Steam, Carmesí, Esmeralda y Ámbar), nota final grande y animada, y diseño pensado también para el celular.
- Casi 80 **categorías** agrupadas por tema, con una ayuda ⓘ que explica qué mide cada una, en dos modos: **nota** (suma al promedio) o **info** (dato con texto libre, no suma). Se reordenan arrastrándolas.
- **No aplica (N/A)**: un botón por categoría la saca de la reseña y del promedio sin borrarla.
- **10 estilos** para mostrar los puntajes: barras, bloques, barra fina, cuadrados, diamantes, puntos, estrellas, corazones, porcentaje o sólo números.
- **Secciones extra** de texto libre (resumen de la historia, para quién es, rendimiento…) que podés reordenar y marcar como **spoiler**.
- **Tapar texto como spoiler**: seleccioná un pedazo de cualquier campo y tocá «🙈 Tapar como spoiler» (o Ctrl+Shift+S).
- **Textos personalizables**: renombrá cada sección de la reseña a tu gusto, y agregá una firma.
- **Opciones de formato** para que luzca en Steam: desglose en **tabla**, nota en palabras («Muy bueno»), recomendación en grande arriba y separadores decorativos.
- **Copiar sin formato** para pegar la reseña fuera de Steam, y **«Usar de base»** en el historial para reutilizar la estructura de una reseña en otro juego.
- **Pros y contras**, frase de apertura, opinión, consejo y recomendación (✅ / 🟡 / ❌ con tus propias palabras).
- **Vista previa en vivo** de cómo se va a ver la reseña en Steam.
- **Historial** de reseñas guardadas, con exportar / importar como backup `.json`.
- Contador de caracteres con el límite de 8.000 de Steam.

## Cómo usarlo

**En tu compu (local):** descargá el archivo `index.html` y abrilo con doble clic. Funciona en cualquier navegador moderno, incluso sin internet.

**Online:** una vez publicado con GitHub Pages, entrá al link de arriba desde cualquier dispositivo.

Cuando termines una reseña: completá el formulario, elegí una plantilla, tocá **Copiar** y pegá el BBCode en Steam (página del juego → «Escribir una reseña»).

## Privacidad

No hay servidor ni base de datos. Tus reseñas se guardan **solo en tu navegador** (localStorage). Si limpiás los datos del navegador, usá el botón **Exportar** del historial para tener un backup.

## Tecnología

HTML, CSS y JavaScript puro. Un único archivo, cero dependencias.

## Licencia

[MIT](LICENSE) — usalo, copialo y modificalo libremente.
