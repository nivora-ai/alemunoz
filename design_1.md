# DESIGN.MD — Sistema de diseño web
## Alejandro Muñoz · @alemunozfit · Entrenador Personal Sitges

> Documento de diseño para la web personal de Alejandro Muñoz. Sirve como fuente de
> verdad para diseñar en Framer o para generar la web con una IA (ver `prompt.md`).

---

## 0. Base de investigación

**Verificado en fuentes públicas:**

| Dato | Fuente |
|---|---|
| Nombre de marca: "Alejandro Muñoz \| Entrenador Personal Sitges" | Bio de Instagram/Threads @alemunozfit |
| Promesa: "Ayudo a hombres que ya entrenan a construir un físico fuerte y atlético" | Descripción del canal de YouTube @alemunozfit |
| Documenta su camino: "Compito y creo mi propio GYM en 2024" | Canal de YouTube |
| Compite en culturismo natural (primera competición: mayo 2024) | Post en Threads (dic. 2023) |
| Lema/voz de marca: "Escoge el objetivo. Define el plan. Ejecútalo con intención." | Post en Threads (mar. 2026) |
| Entrenador en La Base Strength (Sitges + Vilanova i la Geltrú), especializado en **fuerza y readaptación**; especializaciones listadas: Programación de fuerza, Fuerza, Rehabilitación | labasestrength.com/centro-sitges |
| Contexto del gimnasio: +200 personas transformadas en la Costa de Garraf; captación vía llamada gratuita de 30 min por WhatsApp; web actual hecha en Framer | labasestrength.com |

**Limitación honesta:** el feed de Instagram no es accesible desde fuera de la
plataforma, así que este sistema visual **no copia su estética actual de Instagram**:
la **propone** a partir de su posicionamiento verificado, su nicho (culturismo
natural + fuerza) y su contexto (La Base Strength). Antes de producir, validar
con Alejandro y con 3–4 capturas de su grid.

---

## 1. Marca y posicionamiento

- **Quién:** Alejandro Muñoz. Entrenador personal en Sitges. Competidor de
  culturismo **natural**. Especialista en programación de fuerza y readaptación.
- **Para quién:** hombres de ~25–45 años **que ya entrenan** pero están estancados.
  No es una web para principiantes absolutos ni para "ponerse en forma en 30 días".
- **Promesa:** construir un físico **fuerte y atlético** con un proceso ordenado:
  objetivo → plan → ejecución con intención.
- **Diferenciadores:**
  1. **Natural.** Sin atajos. El proceso es el producto. Su propio físico y su
     prep de competición son la prueba pública (lo documenta en YouTube).
  2. **Fuerza + readaptación.** Construye rendimiento "con base sólida y sin
     riesgo de recaída". Entrenar fuerte sin romperse.
  3. **Presencia real.** No es un coach de internet sin gimnasio: entrena a
     personas cada día en La Base Strength (Sitges).
- **Trabajo de la página (uno solo):** convertir a un hombre que ya entrena y le
  sigue en redes en una **solicitud de asesoría** (WhatsApp / formulario corto).
- **Anti-referencias (lo que NO es):** gimnasio "beast mode" con rayos y neones;
  coach motivacional de frases vacías; clínica wellness suave y pastel.

---

## 2. Concepto visual: «HIERRO Y TIZA»

Todo el sistema sale de los **materiales reales de su mundo**: el hierro de los
discos y la barra, el magnesio (tiza) en las manos, el cuaderno de entrenamiento
donde se apuntan kilos y series, y el rojo del disco de competición de 25 kg.

- **Hierro** → fondos grafito oscuros, bordes rectos, sin brillos.
- **Tiza** → blanco cálido y polvoriento para el texto y una sección clara tipo
  "hoja de programa".
- **Bitácora** → los números importan: cifras en tipografía mono, como un
  registro de entrenamiento real.
- **Rojo 25** → un único acento, tomado del código de color de los discos de
  competición (el disco de 25 kg es rojo). Solo para CTA y datos clave.

Sensación final: **taller de fuerza serio y preciso**, editorial y contemporáneo.
Ni lujo de spa, ni agresividad de suplemento pre-entreno.

---

## 3. Paleta de colores (tokens)

| Token | Hex | Uso |
|---|---|---|
| `--grafito` | `#17181A` | Fondo principal oscuro (hierro, no negro puro) |
| `--hierro` | `#232528` | Superficies elevadas: tarjetas, nav, bloques sobre grafito |
| `--acero` | `#34373B` | Bordes, divisores de 1 px, líneas de tabla |
| `--tiza` | `#F2EFEA` | Texto principal sobre oscuro y fondo de la sección clara "programa" |
| `--ceniza` | `#9A9C9E` | Texto secundario, etiquetas, metadatos |
| `--rojo-25` | `#C1272D` | **Único acento.** CTAs, cifras clave, estados activos. Máx. ~5 % de la superficie de la página |

**Reglas duras:**
- Prohibidos: degradados, neones, verdes ácidos, sombras de color, glassmorphism.
- El rojo nunca se usa como fondo de sección; solo botones, subrayados finos,
  cifras y microdetalles.
- Ritmo de página: oscuro (grafito) como base, **una** sección clara (tiza) en
  el centro de la página (El método) que funciona como "hoja de programa impresa".
- Contraste mínimo AA: tiza sobre grafito y grafito sobre tiza cumplen sobrados;
  ceniza solo para texto ≥14 px.

---

## 4. Tipografía

Tres roles, tres familias (todas en Google Fonts, disponibles en Framer):

| Rol | Familia | Pesos | Carácter |
|---|---|---|---|
| Display (titulares) | **Archivo** — variante **Expanded** | 700–900 | Grotesca ancha y plantada. Ancho = estabilidad = "base sólida". Huye del cliché fitness de condensada itálica |
| Cuerpo | **Instrument Sans** | 400 / 500 / 600 | Grotesca humanista, muy legible en castellano, neutra sin ser genérica |
| Datos / bitácora | **JetBrains Mono** | 400 / 700 | Cifras tabulares para kilos, semanas, series. Es la tipografía del "registro de entrenamiento" |

**Escala (desktop / móvil):**

| Elemento | Tamaño | Peso | Caja | Tracking | Interlineado |
|---|---|---|---|---|---|
| H1 hero | 72 / 40 px | 800 (Archivo Expanded) | MAYÚSCULAS | −1 % | 1.02 |
| H2 sección | 44 / 30 px | 800 (Archivo Expanded) | MAYÚSCULAS | −0.5 % | 1.08 |
| H3 tarjeta | 22 / 19 px | 600 (Instrument Sans) | Mixta | 0 | 1.25 |
| Eyebrow | 12 px | 700 (JetBrains Mono) | MAYÚSCULAS | +12 % | 1.4 |
| Cuerpo | 17 / 16 px | 400 | Mixta | 0 | 1.65 |
| Cita / claim | 26 / 20 px | 500 (Instrument Sans) | Mixta | 0 | 1.4 |
| Dato mono grande | 40–56 px | 700 (JetBrains Mono) | — | 0 | 1.0 |
| Botón | 14 px | 600 | MAYÚSCULAS | +6 % | 1.0 |
| Legal / meta | 12 px | 400 | Mixta | 0 | 1.5 |

**Patrón de cabecera de sección (se repite idéntico en toda la web):**
`eyebrow mono en rojo o ceniza` → `H2 Archivo Expanded en mayúsculas` →
`párrafo de 1–3 líneas en Instrument Sans` → `CTA o enlace`.

---

## 5. Retícula, espaciado y forma

- **Contenedor:** máx. 1200 px, centrado; márgenes laterales 24 px (móvil) / 48 px (desktop).
- **Retícula:** 12 columnas, gutter 24 px.
- **Escala de espaciado (base 8):** 8 · 16 · 24 · 32 · 48 · 64 · 96 · 120 px.
- **Padding vertical de sección:** 96–120 px desktop · 64 px móvil.
- **Radios:** 2 px en todo (botones, tarjetas, inputs). El hierro no tiene esquinas redondas.
- **Bordes:** 1 px `--acero`. Sin sombras; la jerarquía se hace con color de
  superficie (`--hierro` sobre `--grafito`) y con bordes.
- **Divisores:** línea de 1 px `--acero` a ancho completo entre bloques dentro
  de una sección; opcionalmente con etiqueta mono pequeña sobrepuesta.

---

## 6. Firma visual: «LA LÍNEA DE BITÁCORA»

El elemento único y memorable de la web. Una **franja fina de datos reales en
JetBrains Mono** que aparece bajo el hero (y se repite como motivo en pies de
sección), como la línea de un cuaderno de entrenamiento:

```
REGISTRO — SEMANA 14 DE PREP · CULTURISMO NATURAL · PRÓXIMA PARADA: TARIMA, MAYO · SITGES 41°14′N
```

- Altura ~40 px, borde superior e inferior de 1 px `--acero`, texto 12 px mono
  en `--ceniza`, con 1–2 datos en `--rojo-25`.
- En desktop puede desplazarse en marquee muy lento (≥40 s por ciclo, pausable);
  en móvil, estática y truncada con scroll horizontal.
- Los datos deben ser **reales y actualizables** por Alejandro (semana de prep,
  peso, próxima competición). Convierte su transparencia (documentar la prep en
  YouTube) en interfaz. Si no hay dato real, se muestra la versión neutra:
  `ENTRENA CON INTENCIÓN · FUERZA Y READAPTACIÓN · SITGES`.

**Regla de contención:** este es el único elemento "atrevido". Todo lo demás
permanece sobrio para que la firma respire.

---

## 7. Componentes

### 7.1 Navbar
- Sticky, 72 px, fondo `--grafito` al 92 % con blur sutil, borde inferior 1 px `--acero`.
- Izquierda: wordmark "ALEJANDRO MUÑOZ" en Archivo Expanded 800, 16 px; debajo,
  en mono 10 px `--ceniza`: "ENTRENADOR PERSONAL · SITGES".
- Centro/derecha: enlaces (Método, Resultados, Sobre mí, FAQ) en Instrument Sans 14 px.
- Derecha: botón primario "SOLICITAR ASESORÍA".
- Móvil: hamburguesa → panel a pantalla completa grafito con enlaces en Archivo
  Expanded grandes.

### 7.2 Botones
- **Primario:** fondo `--rojo-25`, texto `--tiza`, 14 px mayúsculas, padding
  16×32 px, radio 2 px. Hover: oscurece a `#A31F24` (0.15 s). Focus visible:
  contorno 2 px tiza desplazado 2 px.
- **Secundario:** fondo transparente, borde 1 px `--tiza`, texto tiza. Hover:
  fondo tiza, texto grafito.
- **Terciario/enlace:** texto tiza con flecha "→" y subrayado de 1 px que se
  desplaza al hover.
- Sobre fondo claro (sección tiza) los colores se invierten (primario sigue rojo).

### 7.3 Tarjeta de servicio
- Fondo `--hierro`, borde 1 px `--acero`, radio 2 px, padding 32 px.
- Arriba: etiqueta mono 12 px (p. ej. `ASESORÍA ONLINE`); H3; 2–3 líneas de
  cuerpo; lista corta de qué incluye con "+" como viñeta; enlace terciario.
- Hover: borde pasa a `--tiza` (0.2 s). Nada de elevación.

### 7.4 Tarjeta de resultado / transformación
- Imagen retrato 3:4 arriba (o par antes/después en split vertical 50/50 con
  línea divisoria de 1 px tiza).
- Debajo: nombre (H3), contexto en ceniza ("38 años · entrena 4 días/sem"),
  y **una cifra en mono rojo** ("+9 kg en press banca · 16 semanas").
- Cita de 1–2 líneas máx. Enlace "Ver caso →" opcional.

### 7.5 Bloque de método (pasos)
- Tres bloques numerados `01 / 02 / 03` en mono rojo 14 px. La numeración está
  justificada: **es literalmente su lema en 3 pasos** (Objetivo → Plan →
  Ejecución con intención), no decoración.
- Cada paso: número mono, H3, párrafo, y un microdato mono de ejemplo
  ("evaluación inicial: 45 min", "revisión: semanal").

### 7.6 Tabla de bitácora (sección método, fondo tiza)
- Tabla estilo cuaderno: bordes 1 px grafito al 15 %, cabecera mono 12 px,
  celdas mono 14 px con cifras tabulares. Ej.: semana / bloque / foco / RPE.
- Es ornamento funcional: enseña cómo trabaja de verdad (programación).

### 7.7 Testimonios
- Tarjeta con: cita (cuerpo 17 px), nombre + contexto en ceniza, y si existe,
  enlace "Ver en Google →". Sin estrellas decorativas salvo que haya reseñas
  reales enlazables.
- **Nunca inventar testimonios.** Hasta tener los suyos, usar marcadores
  `[TESTIMONIO REAL PENDIENTE]` claramente señalados.

### 7.8 Acordeón FAQ
- Filas a ancho completo, borde superior 1 px `--acero`, pregunta en Instrument
  Sans 600 18 px, icono "+" que rota a "×". Respuesta en cuerpo, máx. 4 líneas.

### 7.9 Formulario de solicitud
- Campos mínimos: nombre, WhatsApp, "¿cuánto tiempo llevas entrenando?"
  (select), objetivo (select), mensaje libre opcional.
- Inputs: fondo `--hierro`, borde 1 px `--acero`, radio 2 px, texto tiza,
  label encima en mono 12 px. Focus: borde rojo.
- Botón de envío primario a ancho del formulario. Tras enviar: mensaje de
  confirmación con siguiente paso claro ("Te escribo por WhatsApp en <24 h").
- Alternativa de conversión rápida: botón directo a WhatsApp con mensaje
  precargado (patrón que ya usa La Base Strength y funciona en local).

---

## 8. Fotografía y tratamiento de imagen

- **Qué:** Alejandro entrenando y entrenando a clientes en La Base (barra,
  discos, rack), detalle de manos con magnesio, cuaderno/tablet de programación,
  poses de tarima de su prep natural, retrato serio a cámara.
- **Tratamiento:** color natural desaturado un ~20 %, negros profundos, ligera
  calidez en sombras. Nada de HDR, nada de filtros naranjas de "gym edit".
- **Blanco y negro** permitido solo en la sección "Sobre mí" (máx. 1–2 fotos).
- **Formatos:** AVIF/WebP, hero ≤ 200 KB, resto ≤ 120 KB, lazy-load bajo el fold.
- **Ratio:** retratos 3:4, ambiente 16:9, full-bleed solo en hero y en un
  separador visual a mitad de página.
- Si faltan fotos propias: sesión de 2 h en La Base con lista de planos (ver §16).
  **No usar stock genérico de fitness**; delata la web al instante.

---

## 9. Iconografía y gráficos

- Iconos: trazo 1.5 px, esquinas rectas, monocromo tiza/ceniza (Lucide sirve).
  Máximo 6 iconos en toda la web; preferir texto y cifras a iconos.
- Gráficos permitidos: la tabla de bitácora (§7.6) y, opcional, un minigráfico
  de progresión (línea 1 px rojo sobre grafito, ejes mono) con datos reales de
  un caso. Nada de ilustraciones 3D ni blobs.

---

## 10. Movimiento

- Aparición por scroll: fade + 12 px hacia arriba, 0.4 s ease-out, una vez.
- Hover imágenes: scale 1.02, 0.3 s.
- Marquee de la línea de bitácora: lento, lineal, pausable al hover.
- Contadores de cifras: animar de 0 al valor en 0.8 s la primera vez que entran
  en viewport.
- Respetar `prefers-reduced-motion`: desactivar marquee y contadores.
- Nada más. La sobriedad es parte del mensaje.

---

## 11. Voz y microcopy

- **Tono:** directo, segunda persona del singular, frases cortas, imperativo
  sereno. Sin exclamaciones dobles, sin emojis, sin "¡ya!".
- **Léxico de marca:** intención, base, proceso, registro, bloque, ejecutar,
  natural, fuerte y atlético, sin atajos.
- **Prohibido:** "transforma tu vida", "quema grasa", "cuerpo 10", "bestia",
  promesas con plazos garantizados.
- CTAs: "SOLICITAR ASESORÍA" (primario) · "VER EL MÉTODO" · "ESCRÍBEME POR
  WHATSAPP". Consistentes en toda la página.
- Titulares tipo: "PARA HOMBRES QUE YA ENTRENAN" · "FUERTE Y ATLÉTICO, SIN
  ATAJOS" · "ESCOGE EL OBJETIVO. DEFINE EL PLAN. EJECÚTALO CON INTENCIÓN."
- Cumplimiento: cualquier mención a resultados lleva contexto real (semanas,
  condiciones) y la coletilla de que los resultados dependen de la adherencia.

---

## 12. Arquitectura de la página (one-page + ancla de blog futuro)

Orden y contenido, de arriba abajo:

**S0 · Navbar** (ver §7.1)

**S1 · Hero** — fondo grafito, foto de Alejandro con barra a la derecha (o
full-bleed detrás con velo grafito 60 %).
```
┌──────────────────────────────────────────────────────────┐
│ EYEBROW MONO: ENTRENADOR PERSONAL · SITGES · NATURAL     │
│ H1: FUERTE Y ATLÉTICO,                                   │
│     SIN ATAJOS.                                          │
│ Sub: Ayudo a hombres que ya entrenan a construir un      │
│      físico fuerte y atlético. Objetivo, plan y          │
│      ejecución con intención.                            │
│ [SOLICITAR ASESORÍA]   [VER EL MÉTODO →]                 │
├──────────────────────────────────────────────────────────┤
│ LÍNEA DE BITÁCORA (marquee mono, §6)                     │
└──────────────────────────────────────────────────────────┘
```

**S2 · Filtro "¿Es para ti?"** — dos columnas sobre grafito: "Esto es para ti
si…" / "No es para ti si…" (3–4 puntos por lado, viñetas "+" y "−" en mono).
Filtra leads y refuerza la honestidad de marca.

**S3 · El método** — **fondo tiza** (la "hoja de programa"). Cabecera de
sección + su lema como H2 partido en 3 pasos numerados (§7.5) + tabla de
bitácora de ejemplo (§7.6).
```
┌────────────── fondo TIZA ────────────────────────────────┐
│ EYEBROW: EL MÉTODO                                       │
│ H2: ESCOGE EL OBJETIVO. DEFINE EL PLAN.                  │
│     EJECÚTALO CON INTENCIÓN.                             │
│ [01 OBJETIVO]   [02 PLAN]   [03 EJECUCIÓN]               │
│ ─ tabla de programación de ejemplo (mono) ─              │
└──────────────────────────────────────────────────────────┘
```

**S4 · Prueba** — vuelta a grafito. Primero **su propia prueba**: bloque "Yo
también compito" con 2 cifras mono grandes reales (p. ej. semanas de prep,
año de tarima) y foto de competición; enlace a YouTube "Sigo el proceso en
abierto →". Después, grid de 2–3 tarjetas de resultado de clientes (§7.4)
con datos reales o marcadores pendientes.

**S5 · Servicios** — dos tarjetas (§7.3): "Asesoría online" (para hombres que
ya entrenan, revisión semanal, ajustes de programa) y "Entrenamiento 1:1 en
Sitges" (en La Base Strength). Sin precios públicos; el CTA lleva a solicitud.

**S6 · Sobre Alejandro** — split 40/60: retrato B/N + texto corto en primera
persona (competidor natural, especialista en fuerza y readaptación, entrena a
personas cada día en Sitges, documenta su proceso en YouTube). Tres etiquetas
mono: `FUERZA · READAPTACIÓN · CULTURISMO NATURAL`.

**S7 · Testimonios** — carrusel/grid (§7.7).

**S8 · FAQ** — 6–8 preguntas (§7.8): para quién es, cuánto dura, qué incluye la
asesoría, si trabaja lesiones, cómo se empieza, online vs presencial, precio
("se concreta en la llamada"), resultados esperables.

**S9 · CTA final** — grafito, H2 grande "EMPIEZA CON UNA CONVERSACIÓN.",
formulario corto (§7.9) + botón WhatsApp. Repetir línea de bitácora como cierre.

**S10 · Footer** — hierro, 3 columnas: wordmark + claim; enlaces internos;
redes (Instagram, YouTube, Threads) y email. Legal: privacidad, cookies,
aviso de resultados. Copyright.

---

## 13. Responsive

- Breakpoints: 1200 / 1024 / 768 / 480.
- Móvil: una columna; H1 40 px; padding sección 64 px; botones a ancho
  completo; bitácora estática; método en pila vertical con la tabla en scroll
  horizontal; nav en panel completo.
- Objetivo táctil mínimo 44 px.

## 14. Accesibilidad y rendimiento

- Contraste AA en todo el texto; foco visible siempre; HTML semántico
  (un solo H1); `alt` descriptivos en todas las fotos.
- `prefers-reduced-motion` respetado (§10).
- LCP < 2.5 s: hero precargado, fuentes con `font-display: swap`, resto lazy.

## 15. SEO local (mínimos)

- Title: "Entrenador Personal en Sitges | Alejandro Muñoz — Fuerza y físico
  atlético". Meta description con "entrenador personal Sitges", "asesoría
  online", "fuerza".
- Schema.org `Person` + `LocalBusiness` (ubicación Sitges, vínculo a La Base
  Strength), Open Graph con retrato.
- H2s con lenguaje de búsqueda natural; futura ruta `/blog` para contenido.

## 16. Assets a recopilar de Alejandro antes de producir

1. Logo/wordmark si existe (si no, se compone tipográficamente según §7.1).
2. 10–15 fotos propias según lista de §8 (sesión en La Base + 2 de tarima).
3. Datos reales para la línea de bitácora y las cifras de S4.
4. 3 testimonios propios con permiso escrito (idealmente con reseña en Google).
5. Textos definitivos de servicios y FAQ validados por él.
6. Número de WhatsApp de captación y mensaje precargado deseado.
