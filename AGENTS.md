# Reglas del Repositorio — FOODAI (`foodai-web`)

Este archivo establece las reglas obligatorias para cualquier agente o colaborador que modifique este proyecto.

---

## 1. Stack y estética

- **Arquitectura:** Sitio estático puro contenido en `index.html`, utilizando **Tailwind CSS v4 vía CDN** (`@tailwindcss/browser@4`).
- **Estética visual:**
  - Fondo oscuro principal: `#09090b` (`--color-brand-dark`) y tarjetas en `#18181b` (`--color-brand-card`).
  - Tipografías de Google Fonts: **Outfit** (títulos/headings) e **Inter** (cuerpo/UI).
  - Colores de acento: **esmeralda** (`#10b981`, `--color-brand-emerald`) y **lima** (`#a3e635`, `--color-brand-lime`).
- **Restricción de dependencias:** No introducir frameworks pesados (React, Vue, Next.js, etc.), bundlers ni backend propio, salvo pedido explícito del usuario.

---

## 2. Integraciones sensibles

### Sincronización de precios con Google Sheets
- **NO modificar** `SHEET_URL` ni las funciones:
  - `initPricing()`
  - `renderPacks()`
  - `setPrepayment()`
  - `selectPack()`
  salvo indicación expresa.

### Formulario de cotización (Netlify Forms)
- Mantener intacto el formulario `cotizacion-foodai` y su configuración de envío:
  - `name="cotizacion-foodai"`
  - `method="POST"`
  - `data-netlify="true"`
  - Input oculto `<input type="hidden" name="form-name" value="cotizacion-foodai" />`
  - Envío AJAX mediante `fetch("/", ...)` con `Content-Type: application/x-www-form-urlencoded`.

### Simulador de catering corporativo
- Preservar el funcionamiento completo de la sección del simulador (`#simulador`), sus controles interactivos y el botón `#btn-aplicar-cotizacion` que importa los datos al formulario de contacto.

---

## 3. Activos e imágenes

- Todas las imágenes y logotipos del proyecto están embebidos directamente en formato **Base64** dentro de `index.html`.
- No eliminar, truncar ni reemplazar estos activos embebidos por rutas locales o externas salvo que se solicite explícitamente.

---

## 4. Git, despliegues y verificación

- **Flujo de ramas:** Trabajar y probar siempre primero en la rama `staging`.
- **Protección de producción:** No realizar cambios destructivos ni asumir ediciones o pushes directos sobre `main` (producción: `foodai.coop.ar`).
- **Control de calidad al editar `index.html`:**
  1. Presentar un resumen claro de los cambios realizados.
  2. Verificar que no existan atributos `id` duplicados en el documento.
  3. Verificar que no queden etiquetas HTML sin cerrar ni errores de sintaxis en el `<script>` embebido.
