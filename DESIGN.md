# DESIGN.md — Design System Lock

## Objetivo visual
La interfaz debe replicar los mockups proporcionados. El estilo visual debe mantenerse consistente en todas las pantallas.

## Personalidad visual
- Moderna
- Limpia
- Profesional
- Con jerarquía clara
- Sin adornos innecesarios
- No usar estilo genérico si el mockup muestra una identidad concreta

## Tokens de diseño

### Colores
Extraer colores directamente del mockup cuando sea posible.

- Background principal: usar el color dominante del mockup.
- Surface/Card: usar el color de tarjetas o paneles del mockup.
- Texto principal: color del texto más importante.
- Texto secundario: color del texto de apoyo.
- Borde: color de líneas/divisores.
- Acción primaria: color del botón principal.
- Acción secundaria: color de botones secundarios o estados hover.

### Tipografía
- Identificar si el mockup usa fuente geométrica, humanista, grotesca o similar.
- Si no se conoce la fuente exacta, elegir la fuente web más cercana.
- Mantener pesos, tamaños y line-height según jerarquía visual.

### Espaciado
Usar escala consistente:
- 4px
- 8px
- 12px
- 16px
- 24px
- 32px
- 48px
- 64px

No usar espacios aleatorios.

### Bordes y radios
- Medir visualmente el radio de cards, inputs y botones.
- Mantener el mismo radio en componentes equivalentes.

### Sombras
- Usar sombras solo si existen en el mockup.
- No agregar glow, blur, glassmorphism o degradados si no están en la referencia.

### Iconografía
- Usar íconos equivalentes al mockup.
- Mantener tamaño, grosor y posición.
- No cambiar el significado visual del ícono.

## Regla de consistencia
Si una pantalla ya definió un patrón visual, las nuevas pantallas deben reutilizarlo.

## Actualización 2026-06-03
- El mockup financiero del hero debe conservarse en móvil, apilado debajo del contenido y sin overflow horizontal.
- Las referencias de alcance global deben usar `+100` / `más de 100 países`.
- El footer debe comunicar copyright desde 2026.
- La sección "El equipo" en Nosotros debe usar fotografías reales dentro de las tarjetas existentes, manteniendo cards blancas, borde sutil, radio amplio y jerarquía actual.
- Todo CTA textual "Abrir cuenta" debe dirigir al formulario de apertura: `https://forms.gle/eRLY9yRAp9YX1Z5z8`.

## Actualización legal 2026-06-03
- Los enlaces "Términos y condiciones" y "Política de privacidad" deben abrir una ventana emergente simple con texto legal plano.
- No se agrega diseño visual elaborado a estos modales; solo estructura mínima de lectura y cierre.
- Los modales legales deben verse profesionales y ser legibles en móvil: ancho máximo desktop, altura con scroll interno, backdrop discreto, botón de cierre claro y padding reducido en pantallas pequeñas.

## Cotizador público — 2026-09-20
Referencia: Portal del Cliente TuGiro aprobado por el propietario (captura del formulario y tarjetas moradas/naranjas). Se agrega una sección funcional después del hero, con acceso desde el menú; se conserva el resto de la landing. Contenedor existente `.container`, separación vertical de 64 px, borde y radios de 24 px. El cotizador reutiliza el servicio del portal mediante una ventana integrada de origen `clientes.tugirobolivia.com`; no duplica las fórmulas ni las tarifas en la landing.
Colores del portal: morado profundo #2b074a, naranja #ff7b24, superficies #faf8fc/blanco, borde #e8dff0. Tipografía de la sección externa: Outfit heredada. Controles grandes, etiquetas explícitas y comisión visible, sin pedir beneficiario ni iniciar sesión.
## Actualización 2026-10-19 (sustituye la sección Cotizador público)
- Retirar el cotizador integrado, enlace alternativo, listener de altura y entrada del menú.
- Hero seguido por Features Bar y Stats sin espacio reservado al cotizador.
- Métricas: +200M USD procesados y +300 clientes; conservar Outfit, naranja, tamaños, bordes, divisores y responsive existentes.
## Nosotros — actualización 2026-10-19
- Mantener diseño, retratos, descripciones y estilo responsive existentes.
- Métricas del hero: +200M USD procesados y +300 clientes, incluidos contadores animados.
- Julio César Zeballos: Presidente. Nicolás Zeballos: Director Ejecutivo. María Marleni Becerra conserva Gerente Comercial.


## Visibilidad temporal — 2026-11-30
- Ocultar las cifras, el carrusel de empresas y los enlaces de Nosotros en escritorio y móvil.
- Los bloques ocultos no deben dejar espacio en el inicio. La página Nosotros se conserva para su futura reactivación.
- El teléfono del pie y los botones «Hablar con un asesor» quedan ocultos en escritorio y móvil.
