# MOCKUP_SPEC — TuGiro Bolivia Landing Page

## 1. Viewport aproximado
- Desktop: ~1280–1440px de ancho
- Diseño de columnas de 12 o flexible con max-width ~1200px

---

## 2. Estructura general
```
Navbar (sticky, fondo blanco)
Hero (2 columnas: contenido izq + dashboard visual der)
  └─ floating card "Transferencia encriptada"
Features Bar (3 items centrados)
Stats Bar (card con borde, icono building + 4 stats)
Services (layout 2 cols: intro izq + 3 cards der)
Virtual Accounts (2 cols: texto izq + app mockup der)
Speed / Destinations (2 cols: texto izq + mapa + 4 dest-cards der)
Compliance (dark bg: escudo izq + checks + nota seguridad)
Testimonials (2 cols: título+flechas izq + 2 cards der)
CTA Banner (full-width purple gradient)
Partners (centered, carousel de logos)
Footer (5 cols en dark bg)
```

---

## 3. Secciones principales

| Sección | Descripción |
|---|---|
| Navbar | Logo izq, links centro, btn CTA der |
| Hero | H1 giant + 2 CTAs | Dashboard con datos bancarios |
| Features Bar | 3 iconos con texto |
| Stats | 1 card horizontal: building icon + 4 métricas + dividers |
| Services | Tag + H2 + descripción | 3 cards (importadores, exportadores, personas) |
| Virtual Accounts | Checklist izq + App dashboard mockup der |
| Speed | Texto + link orange izq | Mapa + 4 dest-cards |
| Compliance | Dark bg | Escudo SVG + lista 2 col + card de texto |
| Testimonials | Label + H2 + flechas izq | 2 testimonial cards der |
| CTA Banner | Purple gradient | H2 + texto + 2 botones |
| Partners | Icono handshake + título + desc + carousel arrows |
| Footer | TUGIRO Bolivia + socials | 4 cols de links | bottom bar |

---

## 4. Colores detectados

| Token | Valor | Uso |
|---|---|---|
| `--purple` | `#3D0FA3` | CTA primario, links activos, bullets |
| `--purple-mid` | `#5B21B6` | Gradientes |
| `--purple-dark` | `#1A0533` | Sidebar app |
| `--purple-deeper` | `#0D0326` | Footer bg, panel dashboard |
| `--orange` | `#FF5500` | Tags, stat numbers, subtítulos de cards, iconos featured |
| `--purple-light` | `#F5F0FF` | Fondos icon, account cards |
| `--text` | `#1A0533` | Texto principal |
| `--text-muted` | `#6B7280` | Texto secundario, labels |
| `--border` | `#E5E7EB` | Bordes de cards |
| Compliance bg | Gradiente oscuro purple-indigo | Sección compliance |
| Stats positive | `#34D399` | Movimientos positivos |
| Stats negative | `#F87171` | Movimientos negativos |

---

## 5. Tipografía

- **Familia**: Outfit (Google Fonts) — usado en todo el sitio
- **Fallback**: sans-serif

| Elemento | Tamaño | Peso |
|---|---|---|
| H1 hero | 34–52px (clamp) | 900 |
| H2 secciones | 26–36px (clamp) | 700 |
| Navbar links | 15px | 500/600 |
| Tags | 11px | 700 |
| Body text | 14–15px | 400 |
| Stat numbers | 22–32px (clamp) | 900 |
| Botones | 15px | 600 |
| Label muted | 10–12px | 400–600 |

---

## 6. Espaciados clave

| Contexto | Valor |
|---|---|
| Section padding vertical | 64–80px |
| Container padding lateral | 24px |
| Gap entre columnas hero | 48px |
| Gap cards services | 20px |
| Navbar height | 72px |
| Hero padding top | 72px |

---

## 7. Radios

| Elemento | Radio |
|---|---|
| Cards generales | 12px |
| Cards grandes / banner | 20–24px |
| Botones (pills) | 50px |
| Tags | 50px |
| Icon boxes | 10–12px |
| Badges (status) | 20px |

---

## 8. Sombras

| Elemento | Sombra |
|---|---|
| Hero dashboard | `drop-shadow(0 20px 40px rgba(61,15,163,0.12))` |
| App mockup | `0 20px 60px rgba(61,15,163,0.15)` |
| CTA encriptada | `0 4px 20px rgba(0,0,0,0.06)` |
| Service cards hover | `0 8px 32px rgba(61,15,163,0.1)` |

---

## 9. Botones

| Tipo | Descripción |
|---|---|
| `btn--primary` | Fondo purple, texto blanco, pill 50px, 12/28px padding |
| `btn--outline` | Borde purple, texto purple, bg transparente |
| `btn--white` | Fondo blanco, texto purple (dentro de banners dark) |
| `btn--outline-white` | Borde blanco semitransparente, texto blanco |
| Navbar CTA | `btn--primary` con icono chat |

---

## 10. Cards

| Card | Descripción |
|---|---|
| Dashboard (dash__main) | White bg, border 1.5px, radius 20px, padding 22px |
| Dashboard panel | Dark bg (`#0D0326`) + texture, texto blanco |
| Service cards | White bg, border 1.5px, radius 20px, padding 28/24px |
| Service card featured | Border naranja, shadow naranja |
| Testimonial | Fondo `#F5F0FF`, radius 20px, padding 32/28px |
| Dest-cards (speed) | White bg, border, radius 12px |
| App account cards | Fondo `#F5F0FF`, radius 12px |

---

## 11. Iconos

- Todos son SVG inline de 16–40px
- Icon boxes: cuadrados con fondo `--purple-light` o `#FFF0E6` (naranja)
- Checkmarks en bullets: SVG embebido en background-image CSS
- Shield compliance: SVG custom con capas de transparencia

---

## 12. Estados visuales

- **Active nav link**: color `--purple`, font-weight 600, underline de 30px abajo
- **Hover buttons**: ligero oscurecimiento
- **Featured service card**: borde naranja permanente, shadow naranja
- **Partner logos**: grayscale 60% en reposo, a color en hover
- **Testimonial dots**: activo = purple, inactivo = border color

---

## 13. Diferencias desktop/mobile

| Elemento | Desktop | Mobile (<768px) |
|---|---|---|
| Navbar | Logo + links + CTA | Solo logo + hamburger |
| Hero | 2 columnas | 1 columna; contenido arriba y mockup financiero apilado debajo |
| Services | intro + 3 cards | 1 columna |
| Stats | fila horizontal | 2x2 grid |
| Virtual accounts | 2 cols | 1 col |
| Speed | 2 cols | 1 col |
| Compliance | 3 cols (escudo+content+note) | 1 col |
| Testimonials | 2 cols | 1 col |
| Footer | 5 cols | 2 cols → 1 col |

---

## DIFERENCIAS DETECTADAS (código actual vs mockup)

### CRÍTICAS
1. **Stat numbers color**: En el mockup son claramente NARANJA (`#FF5500`). En el CSS actual están en `var(--purple)`. → CAMBIAR a `var(--orange)`

2. **Partners section icon**: En el mockup el ícono sobre "Empresas que operan con nosotros" es un **handshake** (apretón de manos). En el código actual hay un ícono de personas/usuarios. → CAMBIAR SVG

### MENORES
3. El ícono de "Operaciones con contrato y factura" en el features bar debería ser un documento/contrato (ya está correcto en el código)
4. El ícono de "Procesos KYC/KYB" debería ser persona con checkmark (ya correcto)

---

## Actualización solicitada 2026-06-03

- En mobile (`<=768px`) el hero no oculta el mockup: las tarjetas del dashboard se reacomodan en una columna, debajo del copy y CTAs.
- La métrica de países disponibles queda en `+100`; todo texto comercial debe decir `más de 100 países`.
- Footer bottom: `© 2026 Tu Giro Bolivia. Todos los derechos reservados.`
- Sección Nosotros / Equipo: sustituir avatares SVG por las tres JPG recientes en `assets/images`, recortadas con `object-fit: cover` dentro de un contenedor circular para mantener el lenguaje de tarjeta actual.
- Los botones "Abrir cuenta" abren `https://forms.gle/eRLY9yRAp9YX1Z5z8` en pestaña nueva.

## Actualización legal 2026-06-03

- Footer legal: "Términos y condiciones" y "Política de privacidad" abren un modal nativo/simple con texto plano.
- El contenido legal se mantiene centralizado en JS compartido para `index.html` y `nosotros.html`.
- El modal usa una superficie blanca centrada, radio moderado, borde sutil, sombra suave, scroll interno y layout responsive para `<=480px`.

## Cotizador público — especificación 2026-09-20
- Nueva entrada «Cotizar envío» en el menú, ancla #cotizador.
- Ubicación: inmediatamente después del hero y antes de las secciones comerciales existentes.
- Marco: máximo 1200px como el sitio, fondo blanco, radio 24px, borde suave; 64px de margen vertical.
- Escritorio: formulario a la izquierda y resultado morado a la derecha; monto de 30px, total de 48px, etiquetas de 14px, botones redondeados naranja/morado. Debajo, cuatro condiciones (TC BOB y comisiones de las tres ciudades).
- Móvil: formulario, resultado y tarifas apiladas, sin desplazamiento horizontal; altura del marco adaptable al contenido comunicado por el cotizador con origen y ventana verificados.
- Estados: monto vacío, cálculo en curso, resultado vigente, vencido y referencia no disponible; nunca mostrar precio vencido como vigente.
- Link alternativo abre el cotizador directamente si el navegador no permite cargar el marco.
## Actualización 2026-10-19 (sustituye el cotizador público)
- Eliminar #cotizador, iframe, enlace alternativo, listener de altura y enlace del menú. Sin hueco entre Hero y Features Bar.
- Métricas: +200M USD / procesados y +300 / clientes; actualizar también data-count a 200 y 300.
- Conservar +100 países y +20 años, Outfit, naranja #FF5500, tarjeta blanca con borde, divisores y responsive existente.
## Nosotros — actualización 2026-10-19
- Hero oscuro: +200M USD / procesados y +300 / clientes, con data-count 200 y 300; +20 años se conserva.
- Tarjetas de equipo: Julio César Zeballos / Presidente; Nicolás Zeballos / Director Ejecutivo; María Marleni Becerra / Gerente Comercial.
- Mantener tamaño, Outfit, colores naranja/morado, retratos circulares, badges, espaciado y responsive existentes.


## Visibilidad temporal — 2026-11-30
- Las capturas identifican el bloque de cuatro cifras y el carrusel «Empresas que operan con nosotros».
- En el inicio, Servicios sigue a la franja de características y el pie sigue al banner final.
- El menú y la columna Empresa del pie ocultan el enlace Nosotros. Sus URL redirigen temporalmente al inicio.
- Ocultar la llamada directa del pie y los botones «Hablar con un asesor» del menú principal, el hero y el banner final donde existan. Los enlaces «Abrir cuenta» y el correo siguen visibles.
