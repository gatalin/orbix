# Orbix · Design System · Tenpo

Sitio de documentación del sistema de diseño Orbix. Documenta foundations
(color, tipografía, estados de interacción, spacing, radius, elevation, grid)
y componentes (Container / Overlay, Container / Interactive, Loader, Radio,
Tabs).

## Ver el sitio

El sitio es estático: `index.html` es la aplicación de documentación completa,
con navegación lateral entre secciones. No requiere build.

- **Online:** publicado con GitHub Pages.
- **Local:** abre `index.html` en el navegador, o sirve la carpeta:

  ```bash
  npx serve -p 4200 .
  ```

  y visita `http://localhost:4200/`.

## Estructura

```
index.html          Aplicación de documentación (entry point)
typo/               Fuentes locales (Blatant, Open Sans)
README.md
```

Las fuentes se cargan vía `@font-face` desde `typo/`. DM Mono se carga desde
Google Fonts.

## Flujo de trabajo

La documentación se crea primero en HTML y luego se replica en Figma
(archivo de documentación de Orbix).
