# WeCare — Brief de Dirección de Arte
**Versión 1.0 · Mayo 2026**

---

## 1. Posicionamiento visual en una frase

> **Experto de confianza, no corporativo frío.**
> Como un médico que te explica qué tiene tu sitio en palabras simples,
> pero que claramente sabe lo que hace.

---

## 2. Modo y atmósfera general

| Decisión | Valor |
|---|---|
| **Modo** | Claro (light mode) — modo oscuro fuera de scope v1 |
| **Registro** | Profesional accesible — entre SaaS de crecimiento y servicio local de confianza |
| **Temperatura emocional** | Calmado, seguro, resolutivo — el visitante llega con miedo (hackeo, caída) y sale sintiéndose en manos de alguien competente |
| **Lo que NO es** | Startup hype, tecno-frío, diseño de agencia creativa, estilo corporativo enterprise |

**Referencias de tono visual:** Gusto, Headway, Basecamp — profesional sin ser intimidante.

---

## 3. Paleta y uso por sección

La paleta ya está definida. Aquí el criterio de aplicación por zona de la página:

| Zona | Fondo | Uso de color |
|---|---|---|
| Navbar | Blanco o `primary.500` (verde bosque) con logo claro | Sticky, sombra suave al hacer scroll |
| Hero | Blanco o gradiente suavísimo blanco → `primary.100` (mint 10%) | Ilustración/mock a la derecha con verde como base |
| Barra confianza | `neutral.200` (gris muy claro) | Logos en escala de grises |
| Para quién | `complementary.100` (azul acero muy suave) o `neutral.200` | Sin color fuerte — es sección neutral |
| El Problema | Sección en `neutral.1000` / `#333` o fondo oscuro tipo `primary.500` | Texto claro — única zona de tensión visual |
| La Solución | Blanco con cards con borde `neutral.300` | Verde solo en íconos |
| Cómo funciona | `primary.100` (mint muy suave) o blanco | Numeración en `primary.400` |
| Precios | Blanco — tarjeta Pro con borde `primary.400` + badge verde | Precio en `neutral.1000`, feature en verde |
| Prueba social | `primary.500` o `neutral.1000` | Texto blanco, fondo verde bosque — sección premium |
| FAQ | Blanco | Acordeón con border sutil |
| CTA final | `primary.400` (verde bosque) fondo sólido | Bloque de color máximo — el único Hero verde de la página |
| Footer | `neutral.1000` (`#333`) | Texto claro, links en `primary.200` |

> **Regla de oro:** Solo dos secciones tienen fondo de color fuerte — La Solución de Problema (oscuro) y el CTA final (verde). El resto respira en blanco/neutros.

---

## 4. Tipografía — criterio de uso

Ya definida en el design system. Intención de cada familia:

**Atkinson Hyperlegible Next** → Titulares, H1–H3, display hero
- Transmite claridad sin esfuerzo — literalmente diseñada para máxima legibilidad
- Comunicación: "esto es fácil de entender, aunque sea técnico"
- Peso recomendado para impacto: SemiBold en display, Bold en H1 de secciones

**DM Sans** → Todo el cuerpo, labels, botones, microcopy
- Neutral, funcional, amigable — no llama la atención sobre sí misma
- Comunicación: "empresa real que habla claro"

> **No mezclar**: cada bloque de texto usa una sola familia. No usar Atkinson en párrafos largos — pierde legibilidad a tamaño cuerpo.

---

## 5. Imágenes y visuales — tipo por tipo

### 5a. Hero — el visual más importante

**Qué mostrar:** Mock del reporte de diagnóstico WeCare (el producto real).
- NO: foto de persona mirando una pantalla
- SÍ: ilustración o screenshot real del reporte (dashboard semáforo con los 7 checks)
- El visual prueba que el producto existe y funciona — es "proof of value" visual

**Estilo del mock:**
- Browser frame minimalista (Chrome/Safari outline en gris) o tablet/laptop en perspectiva suave
- Fondo del mock: blanco con sombra `shadow.md`
- Los colores del semáforo del reporte (rojo/amarillo/verde) pueden sobresalir levemente del frame
- Ligera inclinación 3D (isométrica suave) — da profundidad sin ser recargada

---

### 5b. Sección Problema — tensión visual

**Qué mostrar:** Iconografía de alerta, no fotografía.
- Íconos línea (stroke, no filled) en color `secondary.300` (ámbar) para los puntos de dolor
- Sin imágenes de hackers con capucha, candados rotos, ni clichés de ciberseguridad
- El fondo oscuro de la sección ya genera la tensión — los íconos refuerzan, no dramatizan

---

### 5c. Sección Solución — tarjetas de beneficio

**Qué mostrar:** Íconos funcionales, uno por beneficio.
- Librería recomendada: **Lucide Icons** o **Phosphor Icons** — trazo limpio, consistente, amigable
- Tamaño: 32–40px en color `primary.400`
- Sin ilustraciones en esta sección — los íconos son suficientes para no recargar

---

### 5d. Cómo funciona — los 3 pasos

**Qué mostrar:** Numeración grande + ícono por paso, con línea conectora entre ellos.
- Número: `text.display.l` (48px) en `primary.400`, peso SemiBold
- Ícono pequeño (24px) debajo del número
- Línea conectora: `border.default` (`neutral.300`), punteada o sólida
- Alternativa avanzada: mini-ilustración por paso (diagnóstico → elección → reporte)

---

### 5e. Prueba social — sección oscura

**Qué mostrar (estado actual sin testimonios):** Logos de tecnología en horizontal.
- AWS · Cloudflare · WordPress — en blanco con opacidad 70% sobre fondo verde bosque
- Cuando lleguen testimonios: foto circular pequeña (60px), texto en blanco, sin tarjeta con fondo — directo sobre el verde

---

### 5f. Reporte mensual como proof of value visual

El reporte mensual es uno de los diferenciadores más tangibles. Considerar incluir un mock/screenshot en la sección de beneficios o en prueba social:
- Puede ser una vista recortada del PDF del reporte (sin datos reales de clientes)
- O una ilustración stylizada de las métricas: uptime 99.9%, X actualizaciones aplicadas, Y backups completados

---

## 6. Fotografía — criterio general

**Usar fotografía solo para testimonios** (cuando existan).

Criterio para esas fotos:
- Personas reales, no stock — idealmente fotos enviadas por los clientes mismos
- Formato: circular, 60–80px en el contexto de la tarjeta
- Tono: natural, no producida, no corporativa posada

**Evitar absolutamente:**
- Servidores físicos o racks de data center
- Personas con auriculares frente a pantallas
- Manos escribiendo en teclado
- Imágenes de código en pantalla (terminal, IDE)
- Candados o escudos genéricos de seguridad
- Globos terráqueos con conexiones

---

## 7. Íconos — librería

**Recomendación: Lucide Icons**
- Open source, mantenida activamente
- Trazo consistente (1.5px stroke) — limpio y moderno sin ser frío
- Disponible como React component y SVG
- Alternativa: Phosphor Icons (más variedad de pesos, útil si se necesita jerarquía visual)

**Criterio de uso:**
- 1 sola librería en todo el sitio — no mezclar
- Tamaños: 20px (body/inline), 32px (cards beneficios), 40px (secciones grandes)
- Color: `primary.400` para íconos positivos/activos, `secondary.300` para alertas, `neutral.700` para neutros/deshabilitados

---

## 8. Fondos y texturas

**Principio:** Fondo limpio > textura decorativa.

Lo que sí puede usarse con criterio:
- **Gradiente muy suave** en hero: `#ffffff` → `primary.100` (mint 10%) — máximo 5% de diferencia visible
- **Separadores de sección**: no usar líneas — cambiar fondo es suficiente (`neutral.200` vs `#fff`)
- **Noise texture**: NO — no corresponde al tono de marca (es más craft/artesanal que profesional técnico)
- **Grid o dot pattern**: permitido como fondo muy sutil (5% opacidad) en la sección de precios si el diseñador lo considera — aporta estructura visual sin ruido

---

## 9. Espaciado y ritmo visual

Ya definido en design tokens. Criterio de intención:

- **Secciones**: `spacing.24` (96px) arriba y abajo — respirar entre bloques
- **Hero**: generoso — el usuario necesita detenerse ahí
- **Barra de confianza**: compacta — no es sección de contenido, es transición
- **FAQ**: apretado y escaneable — el usuario busca su pregunta rápido

---

## 10. Componentes con personalidad de marca

Estos 3 componentes comunican identidad más que los demás:

| Componente | Criterio |
|---|---|
| **Botón CTA principal** | `primary.400` fondo, texto blanco, `radius.md` — sólido, no gradient, no outline |
| **Badge "Más popular"** (plan Pro) | Fondo `primary.400`, texto blanco, `radius.full` — pequeño, no llamativo |
| **Promesa de marca** (bloque de cita) | Fondo `primary.500`, texto blanco, tipografía Atkinson SemiBold — el único momento de quote visual grande |

---

## 11. Lo que define el estilo en 5 palabras

> **Claro · Confiable · Técnico · Accesible · Ecuatoriano**

El último punto importa: este servicio es para negocios en Ecuador. El diseño no debe ser genérico global ni forzadamente "tech startup de Silicon Valley". Debe sentirse como una empresa local profesional que conoce el contexto del cliente.

---

## Entregables esperados del diseñador

- [ ] Figma con sistema de diseño actualizado (border radius, shadows, íconos seleccionados)
- [ ] Componentes base: Button, Badge, Card, Input, Navbar, Hero, Pricing, FAQ accordion, Footer
- [ ] Mock del reporte WeCare para usar en el Hero (puede ser ilustración)
- [ ] Diseño desktop + mobile de las 9 secciones
- [ ] Exportación de tokens a CSS custom properties o Tailwind config

---

*WeCare art-direction-brief.md · v1.0 · LATINOS Studio · Mayo 2026*
