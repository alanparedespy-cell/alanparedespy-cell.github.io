# La página de Benja

## Cómo está ordenado

```
proyectos/
├── index.html              ← página de inicio
├── paginas/
│   └── jugadores.html      ← mis jugadores favoritos
├── css/
│   ├── base.css            ← colores, letra y barra de arriba (todo el sitio)
│   ├── fondo.css           ← fondo animado
│   ├── inicio.css          ← estilos de index.html
│   └── jugadores.css       ← estilos de jugadores.html
└── img/
    └── jugadores/          ← fotos de los jugadores
        ├── messi.jpg
        ├── yamal.jpeg
        ├── bellingham.jpg
        ├── neymar.jpg
        └── kaka.jpg
```

## Cómo agregar cosas

- **Otra foto de jugador:** guardarla en `img/jugadores/` y copiar un bloque `<li>` en `paginas/jugadores.html`.
- **Otra página:** crear el archivo dentro de `paginas/` y copiar el `<head>` de `jugadores.html`.
- **Cambiar colores:** editar `css/base.css` (arriba de todo, en `:root`).

## Reglas para los nombres de archivos

Usar siempre minúsculas, sin espacios ni tildes (`messi.jpg`, no `Messi.jpg`). En internet las mayúsculas importan y si no coinciden la foto no se ve.
