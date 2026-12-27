<p align="center"><img src="icon.svg" width="96" height="96" alt="Conception icon"></p>

# conception-reboot

[English](#english) · [Español](#español) · [Live Site](https://conception-v2.vercel.app)

---

<a id="english"></a>

## English

Website for **Conception** — graphic design and web development (my first business).

Philosophy: *we take care of the experience from hardware all the way to software*.

Static site built with plain HTML, CSS, and JavaScript. No build step, no frameworks, no dependencies.

**Live site:** <https://conception-v2.vercel.app>

### Design language: "Analog Minimalism"

Familiar UI/UX pieces with retro-futuristic touches, drawing from minimalism, Bauhaus, De Stijl, constructivism, and pop art.

- **Single typeface:** JetBrains Mono, from Thin to ExtraBold (optional language additions: Fira Code, Montserrat, Poppins).
- **Geometry:** wide-radius rectangles (`24px`), circles, and pills.
- **Palette:** white, black, blue `#1e9bf0`, sky `#5bc2f4`, orange `#f97316`, purple `#a855f7`, and grays — consistent across light and dark mode, driven by the system theme.
- **Visual resources:** IconScout / EOS Icons, Unsplash / Freepik.

### Structure

```text
index.html   · all content (hero, work, services, process,
               comparison, pricing, contact)
styles.css   · design tokens in :root; consumed by the rest of the sheet
app.js       · PROYECTOS (array generating the work cards),
               scroll reveals, mobile menu, ticker, and contact form
assets/      · project screenshots
```

### Adding a new project

Append an object to the `PROYECTOS` array in `app.js`:

```js
{
  titulo: 'Project name',
  tipo: 'e-commerce',
  desc: 'One sentence saying what it is.',
  tags: ['e-commerce', 'web'],
  url: 'https://…',
  img: 'assets/case-nombre.jpg',   // 16:10 screenshot; falls back to an initial circle if missing
  color: 'var(--azul)'             // fallback color
}
```

The card generates itself from a single template—no HTML edits needed.

### Decisions

- Still usable without JavaScript: `<noscript>` lists the projects.
- Accessible: skip-link, visible focus, `aria-live` on the form, `prefers-reduced-motion` respected, and WCAG AA contrast checked with Lighthouse.
- Hero background animated with pure CSS (accent mists + light band).
- The contact form doesn't submit anywhere yet: replace the demo handler in `app.js`.

### Local usage

```sh
python3 -m http.server 8000
```

License: **CC0-1.0**. Made by **Lott Campuzano**.

---

<a id="español"></a>

### Documentation & Help

- **Full manual (Getting Started → Troubleshooting):** [`docs/DOCUMENTACION.md`](docs/DOCUMENTACION.md)
- **Interactive Help page:** <https://conception-v2.vercel.app/ayuda.html>
- **Contact (only official channels):**
  - Open a GitHub Issue: <https://github.com/Lott-Campuzano/conception-reboot/issues/new>
  - Email: <mailto:lott-campuzano@proton.me> (`lott-campuzano@proton.me`)

## Español

Web de **Conception** — diseño gráfico y desarrollo web (mi primer negocio).

Filosofía: *aseguramos la experiencia de quien interactúa desde el hardware hasta el software*.

Sitio estático: HTML, CSS y JavaScript puro. Sin build, sin frameworks, sin dependencias.

**Sitio en vivo:** <https://conception-v2.vercel.app>

### Lenguaje de diseño: "Minimalismo analógico"

Elementos ya existentes de UI/UX con toques retro futuristas, tomando del minimalismo, Bauhaus, De Stijl, el constructivismo y el pop art.

- **Tipografía única:** JetBrains Mono, de fina a extra negrita (opcionales del lenguaje: Fira Code, Montserrat, Poppins).
- **Geometría:** rectángulos de radio amplio (24 px), círculos y cápsulas.
- **Paleta:** blanco, negro, azul `#1e9bf0`, celeste `#5bc2f4`, naranja `#f97316`, morado `#a855f7` y grises — igual en modo claro y modo oscuro; el tema lo decide el sistema.
- **Recursos del lenguaje:** IconScout / EOS Icons, Unsplash / Freepik.

### Estructura

```text
index.html   · todo el contenido (portada, trabajo, servicios, proceso,
               comparativa, precios, contacto)
styles.css   · tokens de diseño en :root; el resto del archivo los consume
app.js       · PROYECTOS (arreglo que genera las tarjetas de trabajo),
               reveals, menú móvil, ticker y formulario
assets/      · capturas de pantalla de los proyectos
```

### Añadir un proyecto nuevo

Añade un objeto al arreglo `PROYECTOS` en `app.js`:

```js
{
  titulo: 'Nombre del proyecto',
  tipo: 'e-commerce',
  desc: 'Una frase que diga qué es.',
  tags: ['e-commerce', 'web'],
  url: 'https://…',
  img: 'assets/case-nombre.jpg',   // captura 16:10; si falta, círculo con la inicial
  color: 'var(--azul)'             // color del respaldo
}
```

La tarjeta se genera sola: plantilla única, sin tocar el HTML.

### Decisiones

- Sin JS el sitio sigue siendo usable: `<noscript>` lista los proyectos.
- Accesible: skip-link, foco visible, `aria-live` en el formulario, `prefers-reduced-motion` respetado y contraste AA verificado con Lighthouse.
- Fondo de portada animado con CSS puro (nieblas de acento + banda de luz).
- El formulario no envía datos aún: sustituye el bloque de demo en `app.js`.

### Uso

```sh
python3 -m http.server 8000
```

Licencia **CC0-1.0**. Hecho por **Lott Campuzano**.

### Documentación y Ayuda

- **Manual completo (Getting Started → Problemas y soluciones):** [`docs/DOCUMENTACION.md`](docs/DOCUMENTACION.md)
- **Página de ayuda interactiva:** <https://conception-v2.vercel.app/ayuda.html>
- **Contacto (únicos medios oficiales):**
  - Abrir un Issue en GitHub: <https://github.com/Lott-Campuzano/conception-reboot/issues/new>
  - Correo electrónico: <mailto:lott-campuzano@proton.me> (`lott-campuzano@proton.me`)
