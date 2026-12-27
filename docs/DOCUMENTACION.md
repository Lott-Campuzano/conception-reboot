# Conception (Reboot) — Documentación completa (Getting Started → Problemas y soluciones)

> Manual de autoservicio para editar **Conception**, personalizar el arreglo `PROYECTOS` y la paleta de Minimalismo analógico, desplegar en **Vercel** y resolver fallos sin soporte externo.

- **Sitio web (Vercel):** <https://conception-v2.vercel.app>
- **Página de ayuda interactiva:** <https://conception-v2.vercel.app/ayuda.html>
- **Repositorio:** <https://github.com/Lott-Campuzano/conception-reboot>
- **Licencia:** CC0

---

## 1. Descripción y arquitectura

**Conception** es un sitio estático sin build ni frameworks con lenguaje de diseño *Minimalismo analógico* (`JetBrains Mono`, formas redondeadas y paleta azul/celeste/naranja/morado).

```text
conception-reboot/
├── index.html          # Portada principal (trabajo, servicios, proceso, precios, contacto)
├── ayuda.html          # Centro de ayuda interactivo (autoservicio)
├── styles.css          # Variables, modo claro/oscuro y estilos de ayuda (.cp-help-*)
├── app.js              # Tarjetas de PROYECTOS, menú móvil, formulario mailto y filtro de ayuda
├── icon.svg            # Icono de marca
└── docs/
    └── DOCUMENTACION.md# Este manual completo
```

---

## 2. Getting Started (Inicio rápido)

### Requisitos

- Navegador moderno.
- Sin instalación de paquetes ni paso de compilación.

### Ejecutar localmente

```bash
# 1. Clonar el repositorio
git clone https://github.com/Lott-Campuzano/conception-reboot.git
cd conception-reboot

# 2. Servir localmente
python3 -m http.server 4173
```

Abre `http://localhost:4173/index.html` y `http://localhost:4173/ayuda.html`.

---

## 3. Guía de edición rápida

- **Añadir un proyecto:** edita el arreglo `PROYECTOS` dentro de `app.js` y recarga.
- **Contacto:** el correo oficial es `lott-campuzano@proton.me` y los Issues técnicos se abren en `https://github.com/Lott-Campuzano/conception-reboot/issues/new`.
- **Despliegue:** cualquier push a `main` se publica automáticamente en Vercel.

---

## 4. Problemas comunes y soluciones (sin necesidad de soporte)

### 1. El formulario de brief no envía correo automáticamente
- **Causa:** Conception es un sitio 100% estático sin backend SMTP.
- **Solución:** Al enviar el formulario con datos válidos, se prepara un enlace `mailto:lott-campuzano@proton.me` con asunto y cuerpo precargados; haz clic en ese enlace para abrir tu cliente de correo, o abre un Issue en GitHub.

### 2. Las tarjetas del arreglo `PROYECTOS` no aparecen
- **Causa:** Falta una coma, llave o comilla dentro de `PROYECTOS` en `app.js`.
- **Solución:** Abre `F12 → Console` y revisa la línea exacta del `SyntaxError`, corrige `app.js` y recarga.

### 3. El menú móvil no se abre
- **Causa:** JS bloqueado o recarga con caché antigua.
- **Solución:** Haz recarga forzada (`Ctrl+Shift+R`) y confirma que JavaScript esté activo.

### 4. `JetBrains Mono` no carga offline
- **Causa:** Se carga desde Google Fonts en línea.
- **Solución:** El sitio usa fuentes monoespaciadas del sistema como respaldo limpio.

### 5. Deseas cambiar o desactivar el correo anterior (`hola@conception.mx`)
- **Estado:** Reemplazado por `lott-campuzano@proton.me` en toda la interfaz y documentación.

### Checklist de autodiagnóstico (5 pasos)
1. ¿Abriste el sitio desde `http://localhost:4173` o `https://conception-v2.vercel.app`?
2. ¿Validaste la sintaxis de `app.js` con `node --check app.js` tras editar `PROYECTOS`?
3. ¿Confirmaste que no haya errores en `F12 → Console`?
4. ¿Usaste `mailto:lott-campuzano@proton.me` o GitHub Issues si tu cliente de correo no se abre solo?
5. ¿Hiciste recarga forzada si acabas de actualizar `styles.css`?

---

## 5. Contacto oficial (únicos medios)

| Canal | Enlace / Dirección | Qué incluir |
| --- | --- | --- |
| **GitHub Issue** | <https://github.com/Lott-Campuzano/conception-reboot/issues/new> | Sección afectada, navegador y error de consola si existe |
| **Correo electrónico** | [lott-campuzano@proton.me](mailto:lott-campuzano@proton.me) | Asunto `[Conception] ...` con detalles de tu proyecto o consulta |

---

Hecho con <3 por [Lott Campuzano](https://lott-campuzano.vercel.app/)
