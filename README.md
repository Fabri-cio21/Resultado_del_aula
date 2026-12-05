# 🚦 Dashboard · Encuesta de satisfacción y comprensión

Dashboard interactivo con los resultados de la encuesta aplicada a estudiantes de 2.º de secundaria (sección A) sobre el simulador de semáforos peatonales.

**Incluye:** indicadores clave, satisfacción (escala de acuerdo), calificación general, comprensión de conceptos, ODS relacionados, temas de respuestas abiertas, filtro por género y modo claro/oscuro.

## Estructura
```
├── index.html          # Dashboard (HTML + CSS + JS, sin dependencias)
└── data/encuesta.csv   # Datos originales de Google Forms
```

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub y sube estos archivos.
2. Ve a **Settings → Pages**.
3. En **Source** elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y guarda.
4. En 1-2 minutos estará en `https://TU-USUARIO.github.io/NOMBRE-REPO/`.

## Nota
Los datos están incrustados en `index.html`, por lo que si actualizas el CSV debes regenerar el dashboard.
