# UI Kit - Sistema de Gestión de Rescates

Biblioteca de componentes reutilizables en **CSS3 puro** (sin frameworks).

## Archivos
- `style.css`: variables, reset, layout y componentes.
- `index.html`: página de demostración.

## Uso
Vincula la hoja de estilos y agrega el meta viewport en cada HTML:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="style.css">
```

## Variables (`:root`)
| Variable | Uso |
|---|---|
| `--color-primary` | Color corporativo, botón primario |
| `--color-secondary` | Botón secundario, textos de apoyo |
| `--color-success` / `--color-error` / `--color-warning` | Estados y urgencia |

Cambiar un valor en `:root` actualiza todo el sistema.

## Componentes

### Botones
```html
<button class="btn btn--primary">Guardar</button>
<button class="btn btn--secondary">Ver</button>
<button class="btn btn--danger">Eliminar</button>
```

### Formularios
```html
<div class="form__group">
  <label class="form__label" for="nombre">Nombre</label>
  <input class="form__control" id="nombre" type="text">
</div>
<select class="form__control">...</select>
```
Siempre asocia `label` con `for`/`id`.

### Tarjetas
```html
<article class="card">
  <div class="card__body">
    <h3 class="card__title">Luna</h3>
    <p class="card__meta">Perro · Portoviejo</p>
  </div>
  <div class="card__footer">...</div>
</article>
```
Colócalas dentro de `<div class="grid">` para una grilla adaptable.

### Badges
```html
<span class="badge badge--high">Alta</span>
<span class="badge badge--medium">Media</span>
<span class="badge badge--low">Baja</span>
<span class="badge badge--info">En proceso</span>
```

### Tabla responsive
```html
<div class="table-wrap"><table class="table">...</table></div>
```

### Navegación
Usa `.navbar`, `.navbar__inner`, `.navbar__menu`, `.navbar__link`. En pantallas menores a 768px el menú pasa a vertical.

## Accesibilidad
- Foco visible en botones, campos y enlaces.
- Los badges incluyen texto, no solo color.
- Contraste de color AA, `skip-link` y respeto de `prefers-reduced-motion`.

## Flujo Git
```bash
git checkout -b feature/ui-kit
git add index.html style.css README.md
git commit -m "feat: agrega UI Kit con botones, formularios, cards y badges"
git push -u origin feature/ui-kit
git checkout develop
git merge feature/ui-kit
git push origin develop
```

## Tecnologías utilizadas
- HTML5 semántico
- CSS3 puro: variables (`:root`), Flexbox, CSS Grid, pseudoclases (`:hover`, `:focus`, `:focus-visible`) y media queries
- Git y GitHub (Gitflow: `feature/ui-kit` → `develop`)
- Visual Studio Code
- Pruebas: Chrome DevTools (modo responsive) y W3C Validator (HTML y CSS)

## Problemas detectados (antes del UI Kit)
> Ajusta esta lista a lo que realmente observaste en tu Help Desk.
- Etiquetas HTML sin estilo: tabla, botones y formularios con apariencia inconsistente entre páginas.
- Sin diseño adaptable: en pantallas pequeñas la tabla y el formulario generaban scroll horizontal.
- Menú de navegación sin organización: enlaces en línea que no se adaptaban al móvil.
- Colores y espaciados repetidos o distintos en cada archivo.
- Poca visibilidad del foco del teclado.

## Justificación de las decisiones de diseño
- **Variables CSS:** un solo lugar para cambiar la línea gráfica y mantener consistencia.
- **Clases base + modificadores (`.btn` / `.btn--primary`):** evitan duplicar código y facilitan la reutilización.
- **Flexbox en la navbar y Grid en el dashboard:** Flexbox es ideal para una fila de enlaces; Grid para repartir tarjetas con `auto-fill`.
- **Breakpoint en 768px:** separa móviles de tablets y escritorio; el menú pasa a vertical y formularios y tablas ocupan el 100%.
- **Tabla dentro de `.table-wrap` con `overflow-x: auto`:** la tabla desliza dentro de su contenedor y la página no se desborda.
- **Badges con texto y color:** la urgencia no depende solo del color, mejora la accesibilidad.
- **Sin frameworks:** la actividad exige CSS3 puro.

## Pruebas y validación
- [ ] HTML validado en https://validator.w3.org/
- [ ] CSS validado en https://jigsaw.w3.org/css-validator/
- [ ] Probado en DevTools: 360px, 768px y 1280px
- [ ] Sin scroll horizontal en móvil

## Capturas antes y después
| Antes (sin UI Kit) | Después (con UI Kit) |
|---|---|
| ![Antes](capturas/antes.png) | ![Después](capturas/despues.png) |

> Crea la carpeta `capturas/` con tus imágenes y súbela al repositorio.
