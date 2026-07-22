# Brief funcional — Sitio "Hilando / Entre Líneas"
**Portafolio editorial y universo narrativo de Gregorio Alexander**

> Este documento es la especificación funcional para construir el sitio. El copy completo está en `CONTENIDO.md` — usar ese texto literal, no reescribirlo ni generar placeholder. El brand book original (`BrandBook_Entre_Lineas.docx`) es la fuente de verdad conceptual.

---

## 1. Resumen del proyecto

Sitio web personal con lógica de **revista digital contemporánea**, no de landing de servicios ni portafolio corporativo. Tres capas de marca que conviven como un solo sistema:

| Capa | Rol |
|---|---|
| **Entre Líneas** | El universo / casa madre. Podcast, series, textos, exploraciones. |
| **Hilando** | La práctica profesional. Servicios, metodología, proyectos. |
| **Gregorio Alexander** | La firma. Voz humana que da continuidad al sistema. |

**Regla central del diseño:** primero lectura, después estética. Cualquier decisión visual que dificulte leer queda descartada.

**Anti-objetivos (lo que NO debe parecer):**
- Plantilla de portafolio
- Landing startup con bloques rígidos y botones invasivos
- Web de agencia con claims grandilocuentes
- Espacio puramente estético sin claridad funcional

---

## 2. Stack técnico recomendado

- **Framework:** Astro (sitio mayormente estático, contenido editorial, excelente performance) o Next.js si se prevé crecimiento dinámico. Si no hay preferencia, usar **Astro**.
- **Estilos:** CSS custom properties + utilidades propias. Evitar component libraries genéricas (shadcn, Bootstrap, MUI) — el brand book pide explícitamente que el sitio NO parezca "biblioteca de componentes visuales genéricos".
- **Tipografías:** Google Fonts — `Cormorant Garamond` (serif editorial) + `Inter` (sans UI). Cargar con `font-display: swap` y preload.
- **Contenido:** Markdown / colecciones de contenido para proyectos, episodios de podcast y notas (facilita que Gregorio agregue contenido sin tocar código).
- **Deploy objetivo:** Vercel o Netlify (estático).
- **Sin CMS en v1.** Contenido en archivos.

---

## 3. Design tokens

### 3.1 Color

```css
:root {
  --color-bg: #F6F1E8;        /* Marfil papel — fondo dominante */
  --color-ink: #1D1A17;       /* Tinta profunda — TODO el texto de lectura */
  --color-ink-soft: #6E665E;  /* Texto secundario: nav, captions, UI auxiliar */
  --color-accent: #A65E1E;    /* Mostaza oscuro — acento editorial */
  --color-paper: #DDD1C2;     /* Textura papel — bordes rasgados, materia sutil */
}
```

**Reglas no negociables del acento mostaza (`--color-accent`):**
- SÍ: palabras clave sueltas, subrayados finos, fondo de botones, micro-detalles de navegación.
- NO: fondos grandes, cajas completas, títulos enteros teñidos, bloques completos.
- Debe leerse como intervención editorial puntual, nunca como color de marca invasivo.

**Reglas de legibilidad (no negociables):**
- Cuerpo de texto SIEMPRE en `--color-ink` o equivalente de alto contraste.
- Prohibido cuerpo de texto en gris claro.
- La jerarquía depende de tamaño, peso y ritmo — nunca solo del color.

### 3.2 Tipografía

| Token | Fuente | Uso |
|---|---|---|
| `--font-serif` | Cormorant Garamond (o EB Garamond) | Titulares, manifiestos, frases con peso, bloque "Mirada" |
| `--font-sans` | Inter (o Work Sans) | Navegación, botones, descriptores, UI funcional |

Escala de desktop (orientativa, ajustar con `clamp()` para fluidez):

| Nivel | Tamaño | Uso |
|---|---|---|
| Hero / Manifiesto | 56–72 px | Frase de apertura |
| Titular de sección | 30–40 px | Bloques principales |
| Subtítulo / bajada | 18–24 px | Apoyo de hero y bloques clave |
| Cuerpo principal | 18–20 px | Lectura editorial (line-height generoso, ~1.6–1.7) |
| UI / navegación | 14–16 px | Interfaz, etiquetas |
| Notas / captions | 12–14 px | Metadatos |

### 3.3 Espaciado y layout

- Flujo continuo: **sin líneas divisorias visibles entre secciones**. La separación se logra con espacio en blanco generoso.
- Alternar anchos de columna entre secciones para generar ritmo (ej.: hero ancho → bloque de texto a ~65ch → grid ligero → bloque angosto centrado).
- Ancho máximo de lectura para párrafos: ~65–72ch.
- No usar un grid rígido único en todo el sitio; el resultado debe sentirse *editado*, no ensamblado.

### 3.4 Botones / CTA

- Forma: siempre **ovalados / pill** (`border-radius: 999px`). Nunca cuadrados.
- Fondo `--color-accent`, texto blanco o muy claro.
- Sin sombras agresivas, sin volumen/gradientes.
- Integrados al flujo de lectura (no sticky, no flotantes, no banners de conversión).
- Hover: cambio sutil (oscurecer levemente el fondo o subrayado fino). Nada de motion agresivo.

### 3.5 Gestos materiales (huella autoral)

- **Manchas de tinta:** máximo 2–4 en TODA la homepage. Implementar como SVGs únicos (nunca el mismo repetido, nunca en patrón). Posicionadas como acentos en márgenes, baja opacidad, color `--color-ink` o `--color-accent` muy desaturado. `aria-hidden="true"`, sin interferir con la lectura.
- **Bordes rasgados de papel:** solo sugeridos en esquinas o extremos, en `--color-paper`, muy sutiles (SVG o clip-path).
- **Subrayados mostaza:** subrayado fino manual (pseudo-elemento o `text-decoration` con `text-decoration-thickness` fino) en palabras puntuales del copy donde se indique énfasis.
- Estos gestos son recordatorio de mano y proceso — si dominan el diseño, están mal implementados.

---

## 4. Arquitectura del sitio

```
/                  → Homepage (síntesis de todo el sistema)
/hilando           → Práctica profesional: servicios + metodología + proyectos
/hilando/[caso]    → Detalle de caso (opcional v1: anclas en la misma página)
/entre-lineas      → Universo editorial: podcast, series, notas
/sobre-mi          → Trayectoria interpretada
/contacto          → Contacto simple (puede ser sección/ancla en v1)
```

**Navegación:** Inicio · Hilando · Entre Líneas · Sobre mí · Contacto. Sans, 14–16px, sobria. Sin mega-menús ni hamburguesas elaboradas en desktop.

---

## 5. Especificación por página

### 5.1 Homepage (orden de secciones — respetar)

1. **Hero** — Manifiesto en serif grande + bajada expandida + CTA "Saber más". 2–3 líneas visibles sin saturar.
2. **Entre Líneas (universo)** — Presentación del ecosistema. CTA "Explorar el contenido" → `/entre-lineas`.
3. **Hilando (práctica)** — Definición de oficio y postura. CTA "Ver proyectos" → `/hilando`.
4. **Servicios** — Grid ligero de 4 servicios, una línea descriptiva por servicio. Sin tarjetas con bordes/sombras duras; preferir composición tipográfica.
5. **Proyectos seleccionados** — Entradas editoriales (titular + bajada de una línea), NO galería de thumbnails. Lista vertical o composición suelta.
6. **Mirada** — Bloque breve y autoral, casi manifiesto. Serif, tratamiento tipográfico destacado.
7. **Cierre / contacto** — Invitación a conversar + CTA "Escríbeme" (mailto o link a contacto).

### 5.2 Página Hilando

- Intro conceptual (copy en `CONTENIDO.md` §Hilando).
- **4 servicios completos**, cada uno con: descripción / qué incluye / qué problema resuelve / entregables. Estructura acordeón o secciones largas de lectura — preferir secciones abiertas de lectura continua (lógica revista), acordeón solo si la página se vuelve excesivamente larga en mobile.
- **Metodología** — 5 pasos numerados: Lectura del contexto → Orden narrativo → Construcción → Edición → Activación. Presentación tipográfica, no infografía.
- **Proyectos / casos** — 3 casos con estructura: Contexto → Reto → Enfoque → Desarrollo → Impacto/aprendizaje. Más texto que mockups; imagen de apoyo pequeña/mediana, no protagonista. Links externos de los casos (OneDrive, Instagram) abren en nueva pestaña.
- **Un solo CTA al final:** "Ver proyectos" o "Conversemos".

### 5.3 Página Entre Líneas

- Atmósfera más abierta y contemplativa que Hilando. Menos estructura funcional, más respiración.
- **Podcast:** portada ligera + título del episodio + subtítulo/gancho + 2–3 líneas de contexto + CTA "Escuchar episodio".
- **Series:** nombre (*Sanando Entre Líneas*, *Amando Entre Líneas*) + una frase de territorio emocional/conceptual. No sobrecargar de cápsulas.
- **Notas / textos:** piezas en formato lectura limpia (título + extracto + leer más).
- Implementar como content collections para que sea fácil agregar episodios/notas.

### 5.4 Sobre mí

- Trayectoria interpretada, no CV cronológico. Texto base en `CONTENIDO.md` §Sobre mí.
- Foto opcional, tratamiento editorial (no avatar circular corporativo).

### 5.5 Contacto

- Simple y humano: texto sugerido + CTA "Escríbeme" (mailto). Sin formularios complejos en v1; si se incluye form, máximo 3 campos.

---

## 6. Responsive

**Desktop:** mucho aire, no compactar; hero con presencia tipográfica; alternancia de anchos.

**Mobile:**
- Conservar atmósfera editorial — no convertir todo en bloques apretados.
- Hero mantiene jerarquía aunque reduzca tamaño (`clamp()`).
- CTAs con espacio respirable (mín. 44px de target táctil).
- Reducir o eliminar gestos autorales (manchas, rasgados) si compiten con la lectura en pantalla chica.

---

## 7. Comportamiento e interacción

- Hover sutil en enlaces y botones (subrayado fino o cambio mínimo de color).
- Nada de motion agresivo, parallax, ni animaciones que distraigan de la lectura. Si hay reveal-on-scroll, que sea fade muy discreto y respete `prefers-reduced-motion`.
- Scroll nativo, sin scroll-jacking.

## 8. Requisitos técnicos transversales

- **Accesibilidad:** contraste AA mínimo en todo texto (los tokens ya cumplen: #1D1A17 sobre #F6F1E8). Headings semánticos jerárquicos, `alt` en imágenes, foco visible en CTAs, elementos decorativos con `aria-hidden`.
- **SEO básico:** title/description por página, Open Graph, sitemap, semántica correcta (`article` para casos y notas).
- **Performance:** Lighthouse ≥ 90 en todo. Fuentes con preload + swap. Imágenes optimizadas (formatos modernos, lazy-load fuera del viewport).
- **Idioma:** `lang="es"`. Todo el contenido en español.

---

## 9. Checklist de aceptación (validar antes de entregar)

- [ ] ¿Se siente como lectura y no como landing?
- [ ] ¿El contraste del texto es alto y cómodo?
- [ ] ¿El mostaza aparece poco pero con intención?
- [ ] ¿Los CTAs son ovalados, amables e integrados?
- [ ] ¿Hilando y Entre Líneas conviven con claridad como un solo sistema?
- [ ] ¿Los proyectos muestran proceso y criterio, no solo piezas?
- [ ] ¿Podcast/series/notas respiran y no parecen listado genérico?
- [ ] ¿Manchas y rasgados son sutiles (máx. 2–4 en homepage) y nunca decorativos/repetidos?
- [ ] ¿La versión móvil conserva aire y atmósfera editorial?
- [ ] ¿No hay líneas divisorias pesadas ni tarjetas con sombras duras en ninguna parte?
- [ ] ¿Se usó el copy de `CONTENIDO.md` literal, sin reescribir la voz?

---

## 10. Orden de trabajo sugerido para Claude Code

1. Scaffold del proyecto (Astro), tokens CSS, tipografías, layout base con nav y footer.
2. Homepage completa con copy real (sección por sección, en el orden del §5.1).
3. Página Hilando (servicios + metodología + 3 casos).
4. Página Entre Líneas (podcast, series, notas como content collections).
5. Sobre mí + Contacto.
6. Pase de gestos materiales (manchas SVG, rasgados, subrayados mostaza).
7. Responsive + accesibilidad + performance.
8. Validar contra checklist §9.
