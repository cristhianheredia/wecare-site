# Hero v5 — Plan de diseño
**Estado:** ✅ Implementado en `design/design_v5.html` (2026-07-31)  

> **Nota de implementación:** se ejecutó con la paleta del Manual de Identidad v1.0
> (verde bosque + dorado, DM Serif Display), no con los tokens `--p-500`/`--s-200`
> que menciona este plan — esos pertenecen a la paleta anterior, ya superseded.
> Ver `design/tokens.json`.

**Contexto:** El hero v4 quedó genérico y "busy". Heading full-width con mesura, datos mejor distribuidos, mockup debajo del fold.

---

## Decisión de diseño

### Por qué no funcionó v4
- Layout de 2 columnas (copy | panel) genera demasiada competencia visual
- El panel verde con uptime graph + monitor card resulta "busy" — demasiados elementos compitiendo
- La columna izquierda con subtitle + 2 CTAs + microcopy + 3 trust items es demasiado para una sola columna
- El resultado se siente genérico: cualquier SaaS podría usar ese layout

### Dirección v5
Heading full-width como ancla visual dominante — pero con **mesura** (no 100px, no 3 líneas explosivas). La jerarquía narrativa manda: el H1 habla primero, el resto entra después con más calma.

---

## Layout propuesto

```
[ Navbar ]

[ eyebrow — pequeño, izquierda                        ]
[ H1 — full width, máx 2 líneas, font controlado      ]
[ — — — — — — — — — — — — — — — — — — — — — — — — — ]
[ Metrics 3 items    |  Subtitle + CTA primario        ]
[ — — — — — — — — — — — — — — — — — — — — — — — — — ]

[ Mockup / dashboard preview — arranca aquí, se corta ]
[ al final del viewport — no pasa nada si se recorta  ]
```

### Jerarquía de columnas (sección media)
- **Izquierda (40%):** 3 metrics grandes — 99.9% / <5 min / Día 5 — como bloque visual autónomo
- **Derecha (60%):** Subtitle (1-2 líneas) + CTA primario + microcopy. Sin trust items en el hero — van en la barra de confianza debajo

### Mockup
- Ocupa el ancho completo o casi completo del contenedor
- Arranca ~80-100px antes del bottom del viewport → se corta intencionalmente
- El corte funciona como "invitación a hacer scroll" — es un patrón validado (Kinsta, Linear)
- El card de actividad/monitor puede quedar en perspectiva leve (transform: perspective + rotateX) para darle profundidad

---

## Tokens a usar
- H1: `clamp(48px, 5.5vw, 76px)` — SemiBold, letter-spacing -0.03em, max 2 líneas
- H1 accent: `var(--s-200)` amber en "cuidamos" — mantener
- Metrics: números grandes `clamp(32px, 3.5vw, 44px)` — Bold
- Hero bg: `oklch(9% 0.025 152)` — mantener
- Panel/mockup: puede usar el `--p-500` o directamente `oklch(14% 0.04 152)` más neutro

---

## Referencia más cercana
Kinsta hero: heading domina, métricas debajo, screenshot del producto cortado al final.  
Agency Full (Dribbble, 8.5/10): heading editorial full-width, luego grid de 2 cols para proof.

---

## Lo que NO llevar a v5
- Panel verde lateral — demasiado busy y compite con el copy
- Trust items en el hero — saturan, mejor en trust bar debajo
- Floating badges en el hero — guardarlos para una sección de proof más adelante
- Más de 1 CTA en el hero — solo el diagnóstico gratuito, el secundario va en la trust bar o después

---

## Archivos de referencia para la próxima sesión
- `design/design_v4.html` — v4 que se descarta, útil como base de tokens/CSS
- `resources/references-analysis.md` — takeaways del análisis
- `design/design-system.md` — tokens de color y tipografía
- `content/content_v1.md` — copy aprobado del hero
