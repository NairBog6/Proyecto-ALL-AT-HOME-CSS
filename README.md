# Proyecto ALL AT HOME
Sitio web desarrollado con HTML5 y Sass (SCSS) utilizando una arquitectura modular.
---
## 📁 Estructura del proyecto
El código Sass está organizado en la carpeta `scss/`:
```text
scss/
├── utilities/   # Variables y animaciones
├── base/        # Reset y tipografía
├── layout/      # Header, nav, secciones y footer
├── components/  # Cards, botones, formularios e imágenes
└── main.scss    # Archivo principal que importa todos los partials



## ⚙️ Flujo de compilación de estilos
Este proyecto utiliza Sass (SCSS) estructurado modularmente. El archivo raíz `scss/main.scss` importa todos los partials y compila en el archivo CSS final.
### Opción 1: Visual Studio Code (Live Sass Compiler)
1. Abrir la carpeta del proyecto en VS Code.
2. Asegurarse de tener instalada la extensión **Live Sass Compiler**.
3. Hacer clic en el botón **Watch Sass** en la barra de estado inferior.
4. Cada cambio guardado en cualquier archivo `.scss` regenerará automáticamente el archivo `scss/main.css`.
### Opción 2: Terminal / CLI de Dart Sass
Si se cuenta con Dart Sass instalado globalmente o vía Node.js:
```bash
# Compilación en tiempo real (modo watch)
sass --watch scss/main.scss:scss/main.css
# Compilación única para producción (comprimido)
sass scss/main.scss:scss/main.css --style compressed