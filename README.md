# 🎸 Retro Sound Festival — Landing Page

Landing page promocional de una sola vista para un festival ficticio de **Rock, Soul y R&B** de los años 60, 70 y 80. Desarrollada con **HTML5 semántico** y **CSS3 puro** bajo enfoque **Mobile First**.

🔗 **Web en producción (GitHub Pages):** https://hectorrg28.github.io/retro-sound-festival/
📁 **Repositorio:** https://github.com/HectorRG28/retro-sound-festival
👤 **Autor:** Héctor Reca García · CFGS DAW · Módulo 0615 Diseño de Interfaces

---

## 1. Ideación y Planificación (RA1, RA6)

### 1.1 Wireframes

Bocetos iniciales de la estructura antes de programar.

> 📸 **Inserta aquí tus capturas** (Figma, Balsamiq o foto de boceto a mano):
> `![Wireframe móvil](assets/wireframes/wireframe-movil.png)`
> `![Wireframe escritorio](assets/wireframes/wireframe-escritorio.png)`

**Estructura planificada:**

```
MÓVIL (1 columna)                 ESCRITORIO (multi-columna)
┌───────────────┐                 ┌───────────────────────────┐
│  LOGO    NAV  │                 │ LOGO   Cartel Galería ...  │
├───────────────┤                 ├───────────────────────────┤
│     HERO      │                 │           HERO            │
│  Título + CTA │                 │   Título grande + CTAs    │
├───────────────┤                 ├───────────────────────────┤
│  Acto 1       │                 │ [Acto1] [Acto2] [Acto3]   │
│  Acto 2       │                 ├───────────────────────────┤
│  Acto 3       │                 │ [Foto1] [Foto2] [Foto3]   │
├───────────────┤                 ├───────────────────────────┤
│  Foto 1/2/3   │                 │       [ Vídeo promo ]     │
├───────────────┤                 ├───────────────────────────┤
│ Vídeo promo   │                 │        ENTRADAS (CTA)     │
├───────────────┤                 └───────────────────────────┘
│  ENTRADAS CTA │
└───────────────┘
```

### 1.2 Guía de Estilos

**Paleta de color** (estética de póster de concierto vintage):

| Rol             | HEX       | Uso                                  |
|-----------------|-----------|--------------------------------------|
| Oxblood (fondo) | `#2B0A0F` | Fondo principal                      |
| Superficie      | `#3A1116` | Tarjetas sobre fondo oscuro          |
| Crema papel     | `#F5E9D4` | Texto y secciones claras             |
| Dorado mostaza  | `#E8A626` | Acento principal, botones, titulares |
| Naranja quemado | `#C8451E` | Acento secundario, sombras de texto  |
| Turquesa        | `#2A8E88` | Detalles y etiquetas                 |

**Tipografía:**

| Rol       | Fuente        | Por qué                                            |
|-----------|---------------|----------------------------------------------------|
| Titulares | **Anton**     | Condensada y rotunda, evoca el cartel de concierto |
| Texto     | **Work Sans** | Sans-serif legible y neutra para el cuerpo         |

Ambas se gestionan mediante **variables CSS** en `:root` (ver `style.css`).

### 1.3 Justificación de Usabilidad (RA6)

El diseño se apoya en principios establecidos de usabilidad y accesibilidad:

- **Jerarquía visual y reconocimiento sobre memoria.** El hero muestra de inmediato qué es, dónde y cuándo, y la acción principal ("Consigue tu entrada") destaca por color y tamaño. Esto sigue el principio de *reconocer antes que recordar* de las heurísticas de Nielsen [1].

- **Contraste y legibilidad.** La combinación crema (`#F5E9D4`) sobre oxblood (`#2B0A0F`) supera la ratio mínima de contraste 4.5:1 que exige la WCAG 2.1 para texto normal, garantizando una lectura cómoda también para personas con baja visión [2].

- **Tamaño de objetivos táctiles.** Botones y enlaces de navegación usan relleno generoso (≈ 44 px de alto) y forma de píldora, lo que facilita el toque en móvil y reduce errores, en línea con las recomendaciones sobre objetivos táctiles y la ley de Fitts [3].

- **Navegación sin fricciones.** Un único menú fijo (*sticky*) con anclas internas permite saltar a cualquier sección sin recargar, reforzando el principio de *control y libertad del usuario* [1]. El enlace "Saltar al contenido" y los estados de foco visibles facilitan el uso por teclado [2].

- **Claridad del lenguaje.** Los textos nombran acciones concretas ("Comprar abono", "Ver el cartel") en lugar de etiquetas genéricas, reduciendo la carga cognitiva del usuario [4].

#### Referencias (IEEE)

[1] J. Nielsen, «10 Usability Heuristics for User Interface Design», Nielsen Norman Group. Accedido: 12 de junio de 2026. [En línea]. Disponible en: https://www.nngroup.com/articles/ten-usability-heuristics/

[2] World Wide Web Consortium (W3C), «Web Content Accessibility Guidelines (WCAG) 2.1». Accedido: 12 de junio de 2026. [En línea]. Disponible en: https://www.w3.org/TR/WCAG21/

[3] Nielsen Norman Group, «Touch Targets on Touchscreens». Accedido: 12 de junio de 2026. [En línea]. Disponible en: https://www.nngroup.com/articles/touch-target-size/

[4] S. Krug, *Don't Make Me Think, Revisited: A Common Sense Approach to Web Usability*, 3.ª ed. Berkeley, CA, EE. UU.: New Riders, 2014.

---

## 2. Preparación Multimedia (RA3)

Recursos libres de derechos, optimizados antes de integrarlos en la web.

| Nombre del archivo   | Peso original        | Peso optimizado | Herramienta            |
|----------------------|----------------------|-----------------|------------------------|
| `guitarra.webp`      | 253 KB (.jpg)        | 60 KB           | ImageMagick → WebP     |
| `vinilo.webp`        | 26 KB (.avif)        | 26 KB           | ImageMagick → WebP     |
| `banda.webp`         | 3,48 MB (.jpg)       | 42 KB           | ImageMagick → WebP     |
| `promo.mp4`          | 7,59 MB              | 1,24 MB         | FFmpeg (720p, CRF 28)  |
| `video-poster.webp`  | —                    | 17 KB           | FFmpeg → WebP          |

**Fuentes de los recursos:**
- Guitarra — Pixabay (licencia libre, sin atribución obligatoria)
- Tocadiscos — Freepik (recurso libre; atribución recomendada)
- Banda — Pexels (licencia libre; foto de batería en directo)
- Vídeo promocional — Pexels (licencia libre)

---

## 3. Desarrollo e Integración (RA2, RA4)

- **HTML5 semántico:** `<header>`, `<nav>`, `<main>`, `<section>`, `<figure>`, `<footer>`.
- **CSS3 puro, Mobile First:** estilos base para móvil y `@media (min-width: 700px)` para escritorio.
- **Homogeneidad (RA2):** paleta y tipografías centralizadas en variables `:root`; layout con **CSS Grid** (cartel, galería) y **Flexbox** (cabecera, hero, botones).
- **Integración multimedia (RA4):** imágenes en `.webp` con atributo `alt`, y recurso `<video>` con **controles visibles**, póster ligero y **sin reproducción automática invasiva**.
- **Interactividad:** transiciones CSS en botones, tarjetas y galería (`:hover`).

---

## 4. Accesibilidad y Despliegue (RA5)

- Todas las imágenes incluyen atributo `alt` descriptivo.
- Estados de foco visibles y enlace "Saltar al contenido" para navegación por teclado.
- Respeto de `prefers-reduced-motion`.
- Contraste de color conforme a WCAG 2.1.
- Desplegada con **GitHub Pages** desde la rama `main`.

**Auditoría Lighthouse:**

> 📸 **Inserta tu captura** demostrando +90 en Accesibilidad:
> `![Lighthouse Accesibilidad](assets/wireframes/lighthouse.png)`

---

## 5. Estructura del proyecto

```
retro-sound-festival/
├── index.html
├── style.css
├── README.md
└── assets/
    ├── img/        (vinilo.webp, banda.webp, guitarra.webp, video-poster.webp)
    ├── audio/      (promo.mp4)
    └── wireframes/ (wireframe-movil.png, wireframe-escritorio.png, lighthouse.png)
```
