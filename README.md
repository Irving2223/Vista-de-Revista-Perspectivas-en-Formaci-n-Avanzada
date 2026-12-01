# Perspectivas en Formación Avanzada — Vista estática

Copia autónoma en HTML de la página de la revista *Perspectivas en Formación Avanzada* del
Fondo Editorial UPTAG. No usa PHP, base de datos ni el framework del proyecto: es un único
archivo HTML con sus estilos, fuentes e imágenes locales.

## Cómo verla

Abre `resources/views/editorial/revistas/perspectivas_en_formacion_avanzada.html` con doble clic,
o sírvela con cualquier servidor estático. No requiere instalación.


## Estructura

```
Vista-de-Revista-Perspectivas-en-Formaci-n-Avanzada/
├── resources/views/editorial/revistas/
│   └── perspectivas_en_formacion_avanzada.html   ← página completa
└── public/
    ├── assets/          logos, fondos e imagen de Creative Commons
    ├── css/             Tailwind, Boxicons, Animate.css y estilos del sitio
    ├── fonts/           Boxicons, Playfair Display e Inter
    ├── librerias/
    │   └── flowbite/    menú móvil
    └── uploads/normas/  PDF de normas de publicación
```

## Contenido

- Todo el texto, el equipo editorial y los logos están escritos en el HTML; se editan ahí mismo.
- La sección de publicaciones muestra el estado vacío, sin consultas a la base de datos.
- Los enlaces internos apuntan a `#`; los externos funcionan: bot de
  Telegram, licencia Creative Commons y correo de contacto excepto descarga de normas.
- Las rutas a los recursos son relativas, así que la carpeta puede moverse o publicarse tal cual.

