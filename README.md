# 🔐 Escape Rooms DAM

Colección de escape rooms en HTML y JavaScript para los alumnos de DAM. Cada sala es un único `index.html`, sin servidor ni dependencias.

## Salas

| Sala | Carpeta | Duración |
|------|---------|----------|
| 🖥️ Atrapados en el PC del profe | [`profeos-98/`](profeos-98/) | 45 min |
| 🛷 Operación Trineo (Navidad) | [`operacion-trineo/`](operacion-trineo/) | 45 min |

## Cómo añadir una sala nueva

1. Crea una carpeta con un nombre corto, sin espacios ni tildes (por ejemplo `nave-espacial`).
2. Mete dentro el `index.html` de la sala.
3. Añade una entrada a `rooms.json`, con el mismo `id` que la carpeta.
4. Sube los cambios. En un minuto aparece en la portada.

Cada sala tiene su propio enlace: `https://<usuario>.github.io/escape-rooms-dam/<carpeta>/`
