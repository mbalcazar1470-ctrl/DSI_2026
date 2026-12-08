# UI Kit - Sistema de Control de Rescate y Adopción

Librería de componentes visuales reutilizables desarrollada en **CSS3 puro** (sin frameworks) para mantener consistencia visual, accesibilidad y diseño adaptable en el Sistema de Control de Rescate y Adopción.

## 1. Paleta de Colores (`:root`)
- `--color-primario`: `#1e6091` (Identidad institucional y acciones principales)
- `--color-secundario`: `#52796f` (Acciones complementarias)
- `--color-exito`: `#2d6a4f` (Estados favorables / Urgencia baja)
- `--color-error`: `#c1121f` (Alertas críticas / Urgencia alta / Peligro)
- `--color-advertencia`: `#d97706` (Observación / Urgencia media)

## 2. Guía de Uso de Componentes

### Botones
Aplicar la clase base `.btn` combinada con su variante:
- `.btn .btn-primario`: Acción principal de guardado o envío.
- `.btn .btn-secundario`: Acciones alternativas o consultas.
- `.btn .btn-peligro`: Acciones destructivas o de cancelación.

### Formularios
- `.form-grupo`: Contenedor con espaciado inferior estándar.
- `.form-label`: Etiqueta accesible vinculada al campo.
- `.form-control`: Estilo unificado para etiquetas `<input>` y `<select>` con transición en `:focus`.

### Tarjetas (Cards)
- `.grid-cards`: Cuadrícula adaptable (`CSS Grid`) para mostrar múltiples fichas.
- `.card`: Contenedor con borde redondeado, sombra (`box-shadow`) y distribución interna.

### Alertas / Badges
Aplicar `.badge` junto con el nivel de urgencia:
- `.badge .badge-alta`: Urgencia médica crítica.
- `.badge .badge-media`: Atención veterinaria moderada.
- `.badge .badge-baja`: Estado estable o listo para adopción/liberación.
