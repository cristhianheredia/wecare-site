# WeCare — Design System

> ⚠️ **SUPERSEDIDO (2026-07-31).** Las secciones de Color y Typography de este documento (v0.3) quedaron obsoletas. La fuente de verdad actual es el **Manual de Identidad Corporativa v1.0** (`resources/figma-exports/Generate that code.pdf`), extraído a [`tokens.json`](tokens.json) y [`tokens.css`](tokens.css).
>
> `design_v4.html` en esta misma carpeta todavía usa la paleta vieja (`#2f6e4e` verde menta, `#c47b2b` ámbar, Atkinson Hyperlegible Next) — necesita rehacerse contra los tokens nuevos antes de usarse como referencia visual.
>
> Las secciones de Spacing, Border Radius y Shadow **siguen vigentes** (no están definidas en el manual nuevo, no hay conflicto).

**Estado:** En construcción  
**Versión:** 0.3 (color/tipografía superseded — ver nota arriba)  
**Última actualización:** 2026-05-14

---

## Archivo Figma

**URL:** https://www.figma.com/design/LFzas5TtloH94N44lLda0l/WeCare?node-id=0-1&t=VtYkKb5kG8DP8Ulr-1  
**File Key:** `LFzas5TtloH94N44lLda0l`

---

## Propósito

Este documento define los tokens y estilos base del sistema de diseño de WeCare para uso en Figma y en la implementación frontend. El objetivo es mantener coherencia visual entre el diseño en Figma y el código del sitio web.

---

## Tono visual

> Claro y cercano, pero con autoridad técnica de fondo.  
> Como un médico que explica el diagnóstico en palabras simples pero que claramente sabe lo que hace.

El sistema visual debe comunicar: **confianza, claridad y control** — sin ser frío ni corporativo.

---

## 1. Color Tokens

Estructura de 4 paletas con escala numérica (100–1000) + token de transparencia (10).  
El token `10` representa el color base con **10% de opacidad** — mismo hex que su referencia, aplicado con alpha en Figma Variables.

### Primario — Verde mint → bosque

Verde que comunica salud, confianza y claridad técnica. Paleta bien distribuida: los pasos son uniformes y el contraste entre 100 y 500 es suficiente para cubrir todos los contextos. ✅

| Token | Escala | Hex | Uso |
|-------|--------|-----|-----|
| `color.primary.100` | 100 | `#9cd5b8` | Fondos de sección suaves, hover de ghost buttons |
| `color.primary.200` | 200 | `#6bc094` | Badges, tags, ilustraciones |
| `color.primary.300` | 300 | `#44a071` | Íconos activos, borders de inputs en foco |
| `color.primary.400` | 400 | `#2f6e4e` | **Botón primario** — buen contraste sobre blanco (WCAG AA ✓) |
| `color.primary.500` | 500 | `#1a3d2b` | Texto sobre fondos claros, navbar, headers oscuros |
| `color.primary.10` | 10 | `#1a3d2b` @ 10% | Overlays suaves, fondos de tooltip |

> **Nota:** El botón CTA principal debe usar `primary.400` (`#2f6e4e`), no el 500 — el 500 es demasiado oscuro para un botón y el 300 tiene contraste insuficiente sobre blanco para texto pequeño. El `primary.500` funciona mejor como color de texto sobre fondos verdes claros o como fondo de navbar.

---

### Secundario — Ámbar → marrón cálido

Paleta cálida que contrasta bien con el verde. Se usará con moderación como acento — resaltar precios, badges de oferta, o elementos de urgencia. ✅ con un matiz:

| Token | Escala | Hex | Uso |
|-------|--------|-----|-----|
| `color.secondary.100` | 100 | `#efd3b5` | Fondo de banners de aviso suave |
| `color.secondary.200` | 200 | `#dea76b` | Íconos de acento, ilustraciones |
| `color.secondary.300` | 300 | `#c47b2b` | **Color base secundario** — highlights, tags de precio |
| `color.secondary.400` | 400 | `#986021` | Hover del secundario, texto sobre fondo ámbar claro |
| `color.secondary.500` | 500 | `#6c4418` | Texto sobre fondos secundarios claros |
| `color.secondary.10` | 10 | `#c47b2b` @ 10% | Fondos de badges de precio, banners |

> **Nota:** El salto del 100 (`#efd3b5` crema) al 200 (`#dea76b` ámbar dorado) es el más brusco de todas las paletas — casi parece otra familia. Funciona para uso decorativo pero evitar usar ambos juntos en contextos de datos (puede verse como escala incoherente). El token semántico útil empieza en el 200.

---

### Complementario — Azul acero → navy

Azul sobrio y profesional. Ideal para estados informativos, links, y elementos de confianza técnica. Complementa el verde sin competir con él. ✅

| Token | Escala | Hex | Uso |
|-------|--------|-----|-----|
| `color.complementary.100` | 100 | `#a9c0d5` | Fondos informativos muy suaves |
| `color.complementary.200` | 200 | `#7ea0bf` | Íconos informativos, ilustraciones |
| `color.complementary.300` | 300 | `#5381a9` | Links, badges informativos |
| `color.complementary.400` | 400 | `#3e607e` | **Color base complementario** — estados info, borders activos |
| `color.complementary.500` | 500 | `#233748` | Texto sobre fondos azules claros, headers alternativos |
| `color.complementary.10` | 10 | `#3e607e` @ 10% | Fondos de banners informativos |

---

### Neutral — Blanco → gris carbón

Escala completa y bien distribuida. El 100 es blanco puro (`#ffffff`) — funciona como fondo base. Los pasos son equidistantes (~18px en luminosidad), lo que garantiza coherencia en uso de bordes, texto y fondos. ✅

| Token | Escala | Hex | Uso |
|-------|--------|-----|-----|
| `color.neutral.100` | 100 | `#ffffff` | Fondo base de página, cards sobre fondos grises |
| `color.neutral.200` | 200 | `#e8e8e8` | Fondo de secciones alternas, separadores |
| `color.neutral.300` | 300 | `#d2d2d2` | Bordes de inputs, separadores de tabla |
| `color.neutral.400` | 400 | `#bbbbbb` | Placeholder text, íconos deshabilitados |
| `color.neutral.500` | 500 | `#a4a4a4` | Texto de caption muy secundario |
| `color.neutral.600` | 600 | `#8e8e8e` | Texto secundario suave (WCAG AA en fondos blancos ✗ — solo decorativo) |
| `color.neutral.700` | 700 | `#777777` | Texto secundario (pasa AA en 18px+) |
| `color.neutral.800` | 800 | `#606060` | Texto de apoyo, labels |
| `color.neutral.900` | 900 | `#4a4a4a` | **Texto principal** — contraste WCAG AA ✓ |
| `color.neutral.1000` | 1000 | `#333333` | Texto de énfasis, headings oscuros |
| `color.neutral.10` | 10 | `#333333` @ 10% | Overlays suaves, fondos de tooltip oscuro |

> **Nota accesibilidad:** Para texto corporal usar mínimo `neutral.900` sobre blanco. `neutral.600` y `neutral.700` no pasan WCAG AA en tamaño normal — reservar para texto decorativo o grande (18px+).

---

### Tokens semánticos (mapeo recomendado)

| Token semántico | Referencia | Hex |
|-----------------|------------|-----|
| `color.bg.base` | neutral.100 | `#ffffff` |
| `color.bg.subtle` | neutral.200 | `#e8e8e8` |
| `color.text.primary` | neutral.1000 | `#333333` |
| `color.text.secondary` | neutral.900 | `#4a4a4a` |
| `color.text.muted` | neutral.700 | `#777777` |
| `color.border.default` | neutral.300 | `#d2d2d2` |
| `color.border.strong` | neutral.400 | `#bbbbbb` |
| `color.action.primary` | primary.400 | `#2f6e4e` |
| `color.action.primary.hover` | primary.500 | `#1a3d2b` |
| `color.action.primary.subtle` | primary.100 | `#9cd5b8` |
| `color.action.secondary` | secondary.300 | `#c47b2b` |
| `color.info` | complementary.400 | `#3e607e` |
| `color.info.subtle` | complementary.100 | `#a9c0d5` |

---

## 2. Typography Tokens

Dos familias tipográficas:
- **Atkinson Hyperlegible Next** → Display y Headings (claridad y legibilidad)
- **DM Sans** → Body y Buttons (neutral, funcional)

### Familias tipográficas

| Token | Familia | Uso |
|-------|---------|-----|
| `font.family.display` | Atkinson Hyperlegible Next | Display grandes |
| `font.family.heading` | Atkinson Hyperlegible Next | Títulos H1–H5 |
| `font.family.body` | DM Sans | Párrafos, labels, botones |

---

### Display — Atkinson Hyperlegible Next

| Token | Variante | Peso | Tamaño | Line Height | Letter Spacing |
|-------|----------|------|--------|-------------|----------------|
| `text.display.xl` | Display XL | SemiBold | 64px | 74px | 0px |
| `text.display.l` | Display L | SemiBold | 48px | 56px | 0px |
| `text.display.m` | Display M | Regular | 40px | 48px | 0px |

### Headings — Atkinson Hyperlegible Next

| Token | Variante | Peso | Tamaño | Line Height | Letter Spacing |
|-------|----------|------|--------|-------------|----------------|
| `text.heading.xl` | Headings XL | Bold | 36px | 48px | 0px |
| `text.heading.l` | Headings L | Medium | 30px | 38px | 0px |
| `text.heading.m` | Headings M | Regular | 24px | 32px | 0px |
| `text.heading.s` | Headings S | Regular | 20px | 28px | 0px |
| `text.heading.xs` | Headings XS | Regular | 16px | 24px | 0px |

### Body — DM Sans

| Token | Variante | Peso | Tamaño | Line Height | Letter Spacing |
|-------|----------|------|--------|-------------|----------------|
| `text.body.1` | Body UB-1 | Regular | 18px | 28px | 0px |
| `text.body.2` | Body UB-2 | Regular | 16px | 24px | 1px |
| `text.body.3` | Body UB-3 | Regular | 14px | 22px | 0px |
| `text.body.4` | Body UB-4 | Regular | 12px | 20px | 0px |

### Button — DM Sans

| Token | Variante | Peso | Tamaño | Line Height | Letter Spacing |
|-------|----------|------|--------|-------------|----------------|
| `text.button.xl` | Button XL | Regular | 20px | 28px | 5px |
| `text.button.l` | Button L | Regular | 16px | 24px | 5px |
| `text.button.m` | Button M | Regular | 14px | 21px | 5px |
| `text.button.s` | Button S | Regular | 12px | 18px | 5px |

---

## 3. Spacing Tokens

Sistema basado en múltiplos de 4px.

| Token | Valor | Uso |
|-------|-------|-----|
| `spacing.1` | 4px | Micro gaps |
| `spacing.2` | 8px | Gaps internos pequeños |
| `spacing.3` | 12px | Padding compacto |
| `spacing.4` | 16px | Padding estándar |
| `spacing.6` | 24px | Separación entre elementos |
| `spacing.8` | 32px | Separación entre bloques |
| `spacing.12` | 48px | Secciones |
| `spacing.16` | 64px | Secciones grandes |
| `spacing.24` | 96px | Secciones hero |

---

## 4. Border Radius Tokens

| Token | Valor | Uso |
|-------|-------|-----|
| `radius.sm` | ⏳ | Inputs, chips |
| `radius.md` | ⏳ | Cards, botones |
| `radius.lg` | ⏳ | Modales, paneles |
| `radius.full` | 9999px | Badges, avatares, pills |

---

## 5. Shadow Tokens

| Token | Valor | Uso |
|-------|-------|-----|
| `shadow.sm` | ⏳ | Cards sutiles |
| `shadow.md` | ⏳ | Cards destacadas, dropdowns |
| `shadow.lg` | ⏳ | Modales, popovers |

---

## 6. Componentes base (scope Figma)

> ⏳ Pendiente — se agregarán una vez definidos los tokens de color y tipografía completos.

Componentes planificados para la librería de Figma:

- [ ] Button (Primary / Secondary / Ghost / Destructive)
- [ ] Badge / Tag
- [ ] Input / Textarea
- [ ] Card (Feature / Pricing / Testimonial)
- [ ] Navbar
- [ ] Hero section
- [ ] Pricing tier
- [ ] FAQ item (accordion)
- [ ] Footer

---

## 7. Íconos

> ⏳ Pendiente — definir librería de íconos a usar (ej. Lucide, Phosphor, Hero Icons).

---

## Notas de implementación

- Los tokens se implementarán como **variables en Figma** (modo claro por ahora; modo oscuro fuera de scope v1).
- En frontend, los tokens se exportarán como **CSS custom properties** (`--color-primary-500`, etc.) o como config de **Tailwind** según el stack definido.
- El sistema de diseño es **mínimo viable** — suficiente para el sitio de lanzamiento, no un design system completo.

---

## Pendientes

| # | Pendiente | Bloquea |
|---|-----------|---------|
| ✅ | Hex codes de las 4 paletas de color | — |
| ✅ | Tokens tipográficos completos | — |
| ⏳ | Valores de border radius | Componentes |
| ⏳ | Valores de shadow | Componentes |
| ⏳ | Selección de librería de íconos | Componentes |
