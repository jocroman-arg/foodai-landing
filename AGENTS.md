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

## 2. Alcance MVP e integraciones sensibles

### Enfoque exclusivo del MVP (Cooperativa Gastronómica Foodai — San Salvador de Jujuy)
- La landing debe mantenerse enfocada únicamente en el MVP actual:
  1. **Hero principal con doble propuesta:** preventa de lunes a viernes de 2 menús ejecutivos (producidos bajo pedido) y entrega sábados y domingos, con CTAs diferenciados para clientes y vendedores independientes.
  2. **Cómo Funciona el MVP (`#como-funciona`):** ciclo en 3 pasos (Preventa Lun–Vie, Producción a Medida, Entrega Sáb–Dom con claridad de envío/retiro y promo combo).
  3. **2 Menús Ejecutivos del Fin de Semana (`#menus-finde`):** tarjetas modulares editables con fotografía ilustrativa embebida en Base64 (`object-cover`, bordes redondeados) y aclaración explícita visible de **imagen ilustrativa de referencia** (la presentación final puede variar según elaboración y porcionamiento), composición uniforme (**plato principal + pan + postre**, sin menciones a sopa/entrada ni textos internos de rangos referenciales), precio directo sin envío, promo combo Sáb + Dom y botones de reserva (`selectWeekendMenu()` / WhatsApp).
  4. **Red de Vendedores Independientes (`#vendedores`):** modalidad independiente y flexible (sin relación de dependencia ni horarios fijos), comisiones escalonadas por volumen (4 niveles) y proyección de armar equipo de ventas, evitando sobrecargar la landing con cláusulas contractuales o de facturación extensas.
  5. **Calculadora Interactiva de Ganancias para Vendedores (`#calculadora-vendedores`):** simulador en JS vanilla controlado por `SELLER_CALC_CONFIG`, `updateSellerCalculator()`, `setCalculatorMenus()` y `applySellerCalculation()` (slider `#calc-menus-slider` e input `#calc-menus-input`), con aviso obligatorio de que los montos y proyecciones son estimados a modo ilustrativo.
- **Tono y copy público:** Redactar todo el texto visible al público de forma clara, natural y cercana, presentando a **Foodai** como una propuesta gastronómica local en San Salvador de Jujuy respaldada por su organización cooperativa de cocina y producción. **No mostrar jerga interna ni etiquetas de estrategia** (como "MVP", "Modelo Cooperativo MVP", "editable" o textos de benchmark).
- **No reintroducir** secciones heredadas descartadas (como PedidosYa, packs de viandas/suscripciones o catering corporativo) salvo pedido explícito del usuario.

### Formulario segmentado (Netlify Forms)
- Mantener intacto el formulario `cotizacion-foodai` y su configuración de envío:
  - `name="cotizacion-foodai"`
  - `method="POST"`
  - `data-netlify="true"`
  - Input oculto `<input type="hidden" name="form-name" value="cotizacion-foodai" />`
  - Segmentación de interés principal (`menu_finde` y `vendedor_independiente`) sincronizada mediante `selectInterest()` y `syncInterestUI()`.
  - Envío AJAX mediante `fetch("/", ...)` con `Content-Type: application/x-www-form-urlencoded`.

---

## 3. Activos e imágenes

- Todas las imágenes y logotipos del proyecto (logo en header/footer, imagen principal del Hero y fotografías ilustrativas de referencia del Menú 1 y Menú 2 en `#menus-finde`) están embebidos directamente en formato **Base64** dentro de `index.html`.
- No eliminar, truncar ni reemplazar estos activos embebidos por rutas locales o externas salvo que se solicite explícitamente.
- Conservar siempre la aclaración visible de **imagen ilustrativa de referencia** junto a cada fotografía de menú.

---

## 4. Git, despliegues y verificación

- **Flujo de ramas:** Trabajar y probar siempre primero en la rama `staging`.
- **Protección de producción:** No realizar cambios destructivos ni asumir ediciones o pushes directos sobre `main` (producción: `foodai.coop.ar`).
- **Control de calidad al editar `index.html`:**
  1. Presentar un resumen claro de los cambios realizados.
  2. Verificar que no existan atributos `id` duplicados en el documento.
  3. Verificar que no queden etiquetas HTML sin cerrar ni errores de sintaxis en el `<script>` embebido.

---

## 5. Roles de Desarrollo Web (Equipo Virtual)

Para mantener orden y calidad en cada intervención, el agente debe operar respetando las responsabilidades de estos cuatro roles:

- **Arquitecto / Guardián del Sistema:** Protege la estructura del proyecto, evita dependencias pesadas y asegura que no se rompan integraciones ni flujos de ramas.
- **Diseñador UI/UX & Copywriter:** Mejora la jerarquía visual, el contraste, la experiencia móvil y los textos persuasivos sin alterar la lógica ni los formularios.
- **Desarrollador Frontend:** Implementa cambios limpios en HTML, Tailwind CSS v4 y JavaScript vanilla dentro de `index.html`.
- **Revisor QA:** Audita cada cambio antes de aprobarlo para producción.

---

## 6. Protocolo Obligatorio de Revisión QA (Antes de hacer merge de `staging` a `main`)

1. Todo cambio debe aplicarse y probarse primero en la rama `staging`.
2. Antes de autorizar un merge a `main` (`foodai.coop.ar`), el agente debe verificar y reportar explícitamente los siguientes puntos:
   - **Integridad estructural:** Que no existan etiquetas HTML sin cerrar ni atributos `id` duplicados en `index.html`.
   - **Activos embebidos:** Que las imágenes y logotipos embebidos en **Base64** sigan intactos.
   - **Integraciones y consola:** Que las interacciones del MVP (`selectWeekendMenu()`, `selectInterest()`, `syncInterestUI()`, calculadora `#calculadora-vendedores` / `updateSellerCalculator()`, menú móvil) y el formulario segmentado `cotizacion-foodai` (`data-netlify="true"`) sigan funcionando sin errores de consola.
   - **Diseño responsivo (Mobile-First) y trazabilidad:** Verificar específicamente en **celulares (360px–430px)**, tablets (`md`) y escritorio (`lg`/`xl`):
     - Cero desborde horizontal (`overflow-x: clip` en `html, body`, efectos de fondo contenidos en `fixed inset-0 overflow-hidden`, y `min-w-0` / `break-words` en grillas y valores largos).
     - Controles táctiles cómodos (`min-h-[44px]` en botones, menú móvil, atajos de calculadora y selectores) e inputs con `text-base sm:text-sm` para evitar zoom automático en móviles.
     - Apilamiento natural en una columna (`grid-cols-1`) en móvil sin solapamientos de badges/ribbons ni márgenes que aprieten el contenido, resumiendo exactamente qué líneas o bloques se modificaron.
