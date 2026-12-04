# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Reglas de comunicación

- Responder siempre en español.
- Después de cada cambio de código, explicar brevemente qué se ha cambiado y por qué, como para alguien que hace 20 años que no programa: lenguaje sencillo, sin jerga moderna sin explicar (si aparece un término como `localStorage` o «listener», aclararlo en pocas palabras) y unas pocas frases, no un tutorial.

## Proyecto

Gestor de tareas web en español. Todo vive en un único archivo, `index.html`, con el CSS en un `<style>` y el JavaScript en un `<script>` al final del `<body>`. No hay dependencias, build, linter ni tests.

## Ejecutar

Abrir `index.html` directamente en el navegador (en Windows: `start index.html`). No hace falta servidor.

## Arquitectura (`index.html`)

- **Estado:** un array global `tasks` con objetos `{ id, title, priority, done, createdAt }` (`priority`: `'alta' | 'media' | 'baja'`; `load()` asigna `'media'` a tareas antiguas sin prioridad) y una variable `filter` (`'all' | 'pending' | 'done'`).
- **Persistencia:** `localStorage` bajo la clave `gestor-tareas`. `load()` lee y tolera JSON corrupto; `save()` serializa el array completo.
- **Flujo de datos:** toda mutación (`addTask`, `toggleTask`, `deleteTask`, «Borrar completadas») sigue el patrón *mutar `tasks` → `save()` → `render()`*. Mantener ese patrón al añadir funcionalidades.
- **Render:** `render()` reconstruye la lista entera con `replaceChildren` y actualiza el contador, el mensaje de lista vacía y la visibilidad de «Borrar completadas». Los listeners de cada tarea se crean dentro de `render()`.
- **Seguridad:** el texto de las tareas se inserta con `textContent`; no usar `innerHTML` con datos del usuario.
- **Tareas urgentes:** las de prioridad `alta` sin completar llevan la clase `urgent` (fondo parpadeante, fijo si `prefers-reduced-motion`) . Al completarlas dejan de parpadear.
- **Mensajes por prioridad:** `PRIORITY_MESSAGES` define el texto que se muestra bajo cada tarea sin completar (alta: «¡Corre muchísima prisa!», media: «Esto es poca cosa», baja: «Ni fu ni fa»).
- **Borrar todas:** pide confirmación, vacía `tasks` y activa `allCleared`, que hace que el mensaje de lista vacía muestre «¡Se acabó!» en grande hasta que se añade una tarea nueva (no se guarda; al recargar vuelve el mensaje normal).
- **Estilos:** colores definidos como variables CSS en `:root`, con variante oscura mediante `prefers-color-scheme: dark`. Usar esas variables en lugar de colores fijos.

## Convenciones

- Textos de la interfaz y `aria-label` en español.
- Los botones de filtro usan `data-filter` y reflejan el filtro activo con `aria-pressed`.
