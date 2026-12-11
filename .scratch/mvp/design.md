# Diseño elegido para la primera versión

Prototipo de referencia: rama `prototype/ui`, archivo `prototype/index.html`. Es código desechable: se reescribe en `frontend/`. En la misma rama, `variants.html` y `song-layouts.html` guardan las alternativas descartadas.

Base: variante C ("Biblioteca"), con estos cambios.

## Portada

- Estilo buscador: emoji de guitarra grande, "Cancionero" y buscador.
- Debajo, dos listas: "Las mejor puntuadas" y "Recién llegadas".
- Cada canción muestra título, Autor, nombre de usuario con "@" destacado y puntuación con estrella.

## Cabecera (resto de páginas)

- "Cancionero" (vuelve a la portada), buscador y botón "+ Nueva".

## Vista de canción

- Banda superior: título, Autor, Creador, descripción, media con número de votos y la puntuación del usuario.
- Tres columnas: tono ("Bajar" / "Subir") y acordes usados; letra; comentarios. Las laterales quedan fijas al hacer scroll.
- Debajo, "Te podrían interesar": primero la misma Etiqueta, luego el mismo Autor, luego las populares.
- En móvil, una sola columna.

## Puntuación

- 5 estrellas; se pulsa o arrastra sobre ellas para elegir con un decimal.

## Inicio de sesión

- Puntuar, comentar o dar "me gusta" sin sesión abre una ventana emergente, sin salir de la canción, y al entrar se completa la acción.
- "+ Nueva" sin sesión lleva a la pantalla de inicio de sesión.

## Nueva canción

- Etiqueta visible encima de cada campo: Título, Autor, Tono, Descripción (opcional), Letra y acordes.
- La letra viene rellenada con un ejemplo.
- Vista previa en paralelo y sugerencia de canciones existentes al escribir el título.

## Pendiente de decidir

- Cómo elige el Usuario su nombre de usuario (propuesta: la primera vez que entra, sin poder cambiarlo después).
