# Misiones

App web para que los chavales recuerden y cumplan sus tareas diarias de mañana, tarde y noche. Funciona como un juego: cada tarea completada da estrellas, las estrellas suben de nivel y se canjean por premios en la tienda.

## Qué incluye

- **Inicio**: las misiones del día por franja (mañana, tarde y noche), con hora límite opcional.
- **Calendario**: historial de días y estrellas ganadas.
- **Tienda**: premios que se canjean con estrellas.
- **Zona de padres**: protegida con una pregunta de multiplicar. Desde ahí se editan tareas, premios y horarios de la "semana tipo", se aprueban canjes y se corrigen días pasados.

## Cómo usarla

Es un único archivo, `index.html`. Basta con abrirlo en el navegador del móvil o del ordenador, o publicarlo con GitHub Pages. El nombre que aparece en el título se pone (si se quiere) desde la zona de padres y solo se guarda en el dispositivo.

- Dentro de Claude se publica como artefacto y guarda los datos en su base de datos.
- Fuera de Claude guarda los datos en el `localStorage` del navegador (clave `misiones-v1`).

## Capturas

| Inicio | Calendario | Tienda |
|---|---|---|
| ![Inicio](capturas/1-inicio.png) | ![Calendario](capturas/2-calendario.png) | ![Tienda](capturas/3-tienda.png) |

| Zona de padres | Editar tareas |
|---|---|
| ![Zona de padres](capturas/4-zona-padres.png) | ![Editar tareas](capturas/5-editar-tareas.png) |
