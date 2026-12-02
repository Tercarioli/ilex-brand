# Yerbalia — Identidad visual

Base estática del manual de marca. La portada y la firma aprobada están incorporadas como referencia. El índice organiza las diez láminas del [plan de trabajo](PLAN-DE-TRABAJO.md).

Abrí `index.html` directamente o ejecutá `python3 -m http.server 4175` desde esta carpeta y abrí http://localhost:4175. No requiere instalación, compilación ni conexión.

- `index.html` contiene el índice y las secciones editables.
- `styles.css` contiene la retícula, la adaptación a móvil y los estilos de impresión.
- `assets/firma-aprobada.png` es una exportación recortada de la mesa de trabajo celeste del Illustrator aprobado. El archivo maestro de Illustrator se conserva en la carpeta de trabajo.

Las fuentes del navegador y los colores de la interfaz son provisionales. Los capítulos de trabajo se pueden completar directamente en HTML a medida que se validen los criterios.

Vercel usa `vercel.json` para copiar la página, la hoja de estilo y los recursos web a `dist/`.
