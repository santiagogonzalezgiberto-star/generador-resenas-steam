# Generador de Reseñas para Steam

Una app web local, en un solo archivo HTML, para escribir reseñas de Steam con estilo propio y exportarlas en **BBCode** listo para pegar. Sin instalaciones, sin cuentas, sin conexión: se abre con doble clic y todos tus datos quedan en tu navegador.

> **Probalo online:** https://santiagogonzalezgiberto-star.github.io/generador-resenas-steam/

![Vista de la app](captura.png)

## Qué hace

- **Bilingüe:** interfaz y reseñas en **español o inglés**, con un toggle ES/EN.
- **4 plantillas** con distinta personalidad: Deluxe, Ficha, Minimalista y Clásico.
- **Puntajes con sliders** de 0,25 en 0,25, con promedio **ponderado** a una nota sobre 100.
- **Sets por tipo de juego** (roguelike, souls-like, terror, RPG narrativo, estrategia, deckbuilder y 13 más): cada uno elige qué categorías entran y cuánto pesa cada una, porque la esencia de un juego no siempre está en los gráficos. El peso de cada categoría también se ajusta a mano (×0,5 a ×3).
- Más de 40 **categorías** agrupadas por tema, con una ayuda ⓘ que explica qué mide cada una, en dos modos: **nota** (suma al promedio) o **info** (dato con texto libre, no suma). Se reordenan arrastrándolas.
- **10 estilos** para mostrar los puntajes: barras, bloques, barra fina, cuadrados, diamantes, puntos, estrellas, corazones, porcentaje o sólo números.
- **Secciones extra** de texto libre (resumen de la historia, para quién es, rendimiento…) que podés reordenar.
- **Textos personalizables**: renombrá cada sección de la reseña a tu gusto.
- **Pros y contras**, frase de apertura, veredicto, consejo y recomendación.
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
