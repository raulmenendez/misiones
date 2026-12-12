# Misiones

App web para que los chavales recuerden y cumplan sus tareas diarias de mañana, tarde y noche. Funciona como un juego: cada tarea completada da estrellas, las estrellas suben de nivel y se canjean por premios en la tienda.

## Qué incluye

- **Inicio**: las misiones del día por franja (mañana, tarde y noche), con hora límite opcional.
- **Calendario**: historial de días y estrellas ganadas.
- **Para qué sirve**: cada misión explica en una frase por qué es buena (por ejemplo, lavarse los dientes evita caries), para que no se haga solo por el premio. Al completarla aparece un mensaje flotante de "¡Propósito cumplido!" que lo recuerda.
- **Hábitos y racha**: las misiones con 0 estrellas son hábitos. No dan estrellas, pero cada día que se hacen todos sube la racha de días seguidos.
- **Premio sorpresa**: de vez en cuando, al completar una misión, caen de 1 a 3 estrellas extra. Los padres eligen con qué frecuencia (o lo desactivan).
- **Tienda**: premios que se canjean con estrellas.
- **Zona de padres**: protegida con una pregunta de multiplicar. Desde ahí se editan tareas, premios y horarios de la "semana tipo", se aprueban canjes y se corrigen días pasados.

## Cómo usarla

Es un único archivo, `index.html`. Basta con abrirlo en el navegador del móvil o del ordenador, o publicarlo con GitHub Pages. El nombre que aparece en el título se pone (si se quiere) desde la zona de padres y solo se guarda en el dispositivo.

- Dentro de Claude se publica como artefacto y guarda los datos en su base de datos.
- Fuera de Claude guarda los datos en el `localStorage` del navegador (clave `misiones-v1`).

## Instalarla como app

La web es instalable (PWA) y funciona sin conexión.

- **Android (Chrome):** abre la web, menú ⋮ y "Instalar aplicación".
- **iPad o iPhone (Safari):** botón Compartir y "Añadir a pantalla de inicio".

Si antes se añadió como acceso directo, conviene borrarlo primero de la pantalla de inicio.

## Capturas

| Inicio | Calendario | Tienda |
|---|---|---|
| ![Inicio](capturas/1-inicio.png) | ![Calendario](capturas/2-calendario.png) | ![Tienda](capturas/3-tienda.png) |

| Zona de padres | Editar tareas |
|---|---|
| ![Zona de padres](capturas/4-zona-padres.png) | ![Editar tareas](capturas/5-editar-tareas.png) |
