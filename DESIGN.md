# DataMuni Perú · Sistema visual v9 (vigente) · rediseño con Hallmark

> 27/11/2026. Rediseño completo con la habilidad Hallmark v2.0.0, conservando la paleta v8 y las fuentes
> (Archivo + Inter). El sello y las excepciones están en las primeras líneas de `css/style.css`.

- **Sin etiquetas sobre los títulos** (ni «01 · …», ni mayúsculas pequeñas espaciadas): la información pasa al
  título o a la primera frase. Navegación, botones, pies y rótulos en la letra del texto, sin mayúsculas forzadas.
- **Monoespaciada solo para código y cifras de tabla** (`code`, `kbd`, columnas de códigos).
- **Sin puntos medios ni rayas** en textos propios: «2021 a 2026», «Fuente: INEI, Registro…», «Total (2026)».
  Los textos legales y de consentimiento no se tocan.
- **Campos lisos:** portada, cabeceras y banda de cifras en azul noche sin degradados ni texturas; las ondas
  de la portada son formas planas (pedidas por el autor).
- **Portada (Stage):** titular, una frase y dos acciones; el tutorial como enlace de texto; el mapa de las
  1 892 municipalidades es la firma visual.
- **Pie como mástil:** el nombre grande sobre los enlaces.
- **Colores:** todo color pasa por una variable de `:root` (también los que antes estaban sueltos, `--lit-*`).
- **Transiciones** solo de color, fondo, borde, sombra, opacidad y transformación; respetan `prefers-reduced-motion`.
- **Intocable:** el bloque de Power BI (iframe, reglas `.powerbi-*`, su texto).

---

# Histórico · Sistema visual v8 (sustituido por la v9)

> 26/11/2026. Paleta azul noche / teal / cian, más tecnológica y menos institucional, a partir de una
> imagen de referencia y una guía de diseño del autor. Sustituye a la v7. Estructura, tipografía y
> reglas de datos sin cambios; el bloque de Power BI no se toca.

- **Variables base** (`:root`): `--color-primary-dark #061B2D` (azul noche), `--color-primary #087E80`
  (teal), `--color-accent #32D6D9` (cian), `--color-background-light #F4F8FC` (blanco frío),
  `--color-highlight #F5C451` (dorado), `--color-secondary-accent #786BFF` (violeta).
- **Campos:** azul noche en portada, cabeceras y tarjetas destacadas, con degradados sutiles hacia el
  teal y textura de puntos; `#04121F` en la franja de aviso y el pie. Ondas decorativas solo en la portada.
- **Acción:** botón de descarga teal `#087E80` con texto blanco (hover `#06696B`, más oscuro para
  mantener 4,5:1). En la portada: principal blanco frío con texto azul noche; secundario con borde cian.
- **Cian** solo para etiquetas, la palabra «Perú» del título y la cifra destacada; nunca en párrafos ni
  sobre fondo claro. Menú activo: fondo `#DDF6F7` con texto `#06696B`.
- **Mapa:** puntos cian, blancos y algún violeta; marcadores en dorado; tarjetas azul noche con borde cian tenue.
- **Inicio (v8.1):** sin numeración 01/02/03; tarjetas sin contorno (separación por tono); «Cómo se organiza el país» como banda azul noche con cifras grandes; «Tres formas de consultar» como filas anchas sin icono (hover azul noche); banda de contacto en dos columnas.
- **Gráficos:** teal `#087E80`, violeta `#786BFF` y dorado oscuro `#B7791F` (el dorado suave no tiene
  contraste suficiente sobre blanco); años base `#9EE7E9`. Verde `#12805C` / rojo `#B42318` para aumento/disminución.

---

# Histórico · Sistema visual v7 (sustituido por la v8)

> Paleta renovada el 26/11/2026 para que el sitio se vea menos institucional y más actual, sin perder
> sobriedad. Sustituye a la v6 (índigo/violeta). Sigue evitando la terna azul/celeste del INEI y el
> rojo de gob.pe. Estructura, tipografía y reglas de datos sin cambios.

- **Marca:** logotipo con la silueta del Perú (`img/logo-datamuni.svg`, la misma del favicon) y el
  nombre «DataMuni Perú».
- **Campos:** petróleo `#0D2B2A` (hero, cabeceras, tarjetas destacadas); `#071C1C` en la franja de
  aviso y el pie. Lienzo blanco, superficie `#F4F8F7`, chip `#E3F2EF`.
- **Acción y datos:** verde azulado `#0B7A6E` (hover `#075E55`; 5,2:1 sobre blanco). Acento coral
  `#E8613C` solo como punto, borde o cifra que cambia. Menta `#8EF0D2` para etiquetas sobre petróleo.
- **Texto:** `#0F1F1E`, apoyo `#34484A`, notas `#4E6466`; sobre petróleo `#C5DCD8`.
- **Datos:** categórica de 3 series verde azulado `#0B7A6E`, violeta `#6D5BD0` y coral `#E8613C`;
  años base `#A8E9D9`; coroplético de población `#B5E8DE → #5CC6B4 → #159A89 → #0B6B60 → #063D38`.
  El verde `#12805C` y el rojo `#B42318` se reservan para aumento y disminución.
- **Atribución:** igual que en la v6.

---

# Histórico · Sistema visual v6 (sustituido por la v7)

> Identidad de **DataMuni Perú**, proyecto personal e independiente (17/11/2026). Sustituye la paleta de la
> v5: se abandona a propósito la terna azul/celeste del INEI para no reproducir su identidad gráfica, y
> se evita el rojo de gob.pe. La estructura, la tipografía y las reglas de datos siguen vigentes.

- **Marca:** logotipo con la silueta del Perú (`img/logo-datamuni.svg`, la misma del favicon) y el
  nombre «DataMuni Perú». Subtítulo: «Consulta y visualización de datos públicos del Registro Nacional
  de Municipalidades (RENAMU)».
- **Campos:** índigo `#1C1638` (hero, cabeceras, tarjetas destacadas); `#120E26` en la franja de aviso y
  el pie. Lienzo blanco, superficie `#F6F5FB`, chip `#EDE9FA`.
- **Acción y datos:** violeta `#5B3CC4` (hover `#45309A`, 7,3:1 sobre blanco). Acento ámbar `#E58A2B`
  solo como punto o cifra que cambia. Lila `#C4B5FD` para etiquetas sobre índigo.
- **Texto:** `#18142C`, apoyo `#3E3858`, notas `#565072`; sobre índigo `#D0C9E8`.
- **Datos:** categórica de 3 series violeta `#5B3CC4`, verde azulado `#0E9F8E` y ámbar `#E58A2B`;
  años base `#C9BDF5`; coroplético de población `#C7B9F2 → #9A82E3 → #6B4FD0 → #4A31A8 → #2A1B6B`.
  El verde `#12805C` y el rojo `#B42318` se reservan para aumento y disminución.
- **Atribución:** pie con el aviso de independencia y una línea «Fuente: INEI – Registro Nacional de
  Municipalidades (RENAMU). Procesamiento y visualización: proyecto independiente.» junto a cada
  tabla, gráfico o descarga.

---

# Histórico · Sistema visual v5 (sustituido por la v6)

> Versión aplicada desde el lienzo de Claude Design "RENAMU · Rediseño de páginas" (27/10/2026).
> Sustituye la paleta y la tipografía de la v3 descrita más abajo; las reglas de datos siguen vigentes
> salvo donde se indica.

- **Campos:** marino `#0A2540` con trama de puntos (hero, cabeceras de página, tarjetas destacadas);
  `#071B30` en la franja institucional y el pie. Lienzo blanco, superficie `#F4F7FB`, chip `#EAF2FA`.
- **Acción y datos:** azul `#2C55A2` (hover `#1F4282`). Acento naranja `#E8692E` solo como punto o
  cifra que cambia. Celeste `#8FCBF0` para etiquetas sobre marino.
- **Texto:** `#0B1F33`, apoyo `#33475C`, notas `#4A5D73`; sobre marino `#C4D3E2`.
- **Tipografía:** titulares en Archivo 700/800, texto en Inter, etiquetas en IBM Plex Mono mayúsculas
  (`01 · Organización territorial`). Todas alojadas en `fonts/`.
- **Formas:** botones en píldora sin mayúsculas, tarjetas con borde de 1 px y radio 14–22 px.
- **Datos:** serie consolidada `#2C55A2`, año que cambia `#E8692E`, años base `#A9CFEE` (con etiqueta
  de valor directa en cada barra, porque el celeste claro no llega a 3:1 sobre blanco). Coroplético de
  población sin cambios salvo el segundo rango (`#2C55A2`).
- **Se conservan:** el mapa del hero con la constelación y las municipalidades por departamento, y el
  mapa interactivo de población por distrito.

---

---
version: 3
name: RENAMU (histórico, sustituido por la v6 DataMuni Perú)
description: "Portal estadístico del Registro Nacional de Municipalidades (INEI). Colores institucionales del INEI (azul, celeste y blanco) sobre la estructura del sistema 'constellation': titulares escultóricos en peso 400 a gran escala, texto de apoyo ligero, una sola acción rellena por vista y el mapa del Perú dibujado como constelación de partículas como figura de marca."

colors:
  brand: "#0055A2"         # Azul INEI · R0 G85 B162 · C95 M66 Y0 K0. Hero, cabeceras, pie, botón, títulos de tabla, enlaces
  brand-deep: "#00427F"    # hover del botón, pie de página
  celeste: "#5CB8E6"       # celeste suave (más bajo que el de referencia); vive sobre el azul: mapa, pines, series
  celeste-ref: "#008FD5"   # celeste de referencia INEI · R0 G143 B213 · C100 M16 Y0 K0; en la constelación
  white: "#FFFFFF"         # lienzo de todo el contenido y texto sobre azul
  on-brand: "#D7E6F4"      # texto secundario sobre azul
  ink: "#0F2A44"           # texto sobre blanco (azul casi negro)
  ink-soft: "#4E6178"      # notas, etiquetas de cifras, navegación inactiva
  surface: "#F1F6FB"       # paneles funcionales (filtros, tablas, formularios, mapa)

typography:
  family: "Inter (variable, alojada en /fonts)"
  features: '"ss01" on, tabular-nums'
  display: { size: "clamp(3rem, 7.6vw, 113px)", weight: 400, tracking: "-0.04em", leading: 0.95 }
  heading-lg: { size: "clamp(2.75rem, 6vw, 78px)", weight: 400, tracking: "-0.04em" }
  heading: { size: "clamp(2.25rem, 3.8vw, 52px)", weight: 400, tracking: "-0.035em" }
  stat: { size: "clamp(2.5rem, 4.4vw, 64px)", weight: 400, tracking: "-0.04em" }
  body: { size: 18px, weight: "300 sobre blanco, 200 sobre azul", leading: 1.5 }
  nav-label: { size: 14px, weight: 600, transform: uppercase, tracking: "0.025em" }

rounded: { buttons: 24px, logo: 10px, panels: 4px }
spacing: { section: "120px (80px en ≤768px)", container: "1160px, márgenes 28px (16px en móvil)" }
---

## Reglas

- **Campos azules, contenido en blanco.** El hero, las cabeceras de página, el pie y las tarjetas de
  series de Estadísticas son campos azul INEI con texto blanco; todo lo demás va sobre blanco con
  texto `ink`.
- **Celeste solo sobre azul.** Es el color de la constelación, los pines y las series de datos dentro
  de los campos azules. Sobre blanco no se usa para texto (no alcanza contraste); ahí manda el azul.
- **Una acción rellena por vista.** Píldora azul con texto blanco sobre fondo blanco; sobre el campo
  azul del hero se invierte (píldora blanca, texto azul). Lo secundario es texto sin contenedor.
- **Jerarquía por escala, no por peso.** Titulares en 400 con tracking negativo.
- **Un solo momento de movimiento:** la constelación del hero. Las secciones no tienen entradas animadas.
- **Datos (validados con el skill dataviz, `validate_palette.js`).** Los gráficos van sobre
  superficie clara, nunca sobre el campo azul (ahí los colores no pasan la banda de luminosidad).
  - Categórica, máximo 3 series: azul INEI `#0055A2`, naranja `#EB6834`, celeste de referencia
    `#008FD5`. Pasa todos los pares, protan/deutan (ΔE ≥ 17) y visión normal. El naranja queda en
    2,94:1 sobre `#F1F6FB`, por eso las barras llevan siempre su valor escrito.
  - Serie de padrón: base = celeste `#008FD5`, cambio = naranja, nivel consolidado = azul INEI.
  - Mapa de población (ordinal, 5 rangos): `#7FB8E6 → #4A97D6 → #1C74C0 → #0055A2 → #00396E`.
    El paso más claro mantiene 2,1:1 sobre blanco. Distrito seleccionado: trazo naranja.
  - El texto de los gráficos va en tinta (`ink`, `#2E4A5E`, `ink-soft`), nunca en el color de la serie.
  - Si hacen falta más de 3 series, se agrupan en "Otros" o se separan en gráficos pequeños; no se
    inventan colores nuevos.
