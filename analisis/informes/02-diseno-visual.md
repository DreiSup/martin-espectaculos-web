# 02 · Diseño visual y UI — martinespectaculos.com

> **Nota (16/12/2026):** Ysst decidió mantener los colores del sistema de diseño actual (negro `#000000` + oro `#D7A547` y sus tonos) con Roboto Slab y Open Sans. La alternativa «Gala» de este informe queda descartada; vale todo lo demás (auditoría, piezas, fotos, prioridades).

Revisé las 18 páginas clave en escritorio (1440 px) y en móvil (390 px), con el primer pantallazo y la página completa. También consulté el CSS en vivo (`/es/css/piel_oro.css`, `martine.css`, `cabecera.css`) y descargué una muestra de fotos para medir tamaños y proporciones. Todas las capturas citadas están en `analisis/capturas/`.

---

## 1. Resumen en 6 líneas

1. **La marca dorada es una capa reciente sobre una web pensada en magenta.** `martine.css` usa `#d70b7d` 61 veces. `piel_oro.css` (versión `20261126`) lo sustituye por oro, pero quedan restos magenta: triángulos de precio, «INCLUYE», «NOVEDAD 2025», subtítulos rosa y, sobre todo, el **logo magenta** de `/contactar` (captura 15).
2. **Hay tres sistemas de tarjeta distintos** (home/índices, asistente y review card), y el «+ info» se ve con tres opacidades diferentes.
3. **La fórmula visual es antigua:** textura de rejilla en el fondo, cajas blancas sobre negro, bandas con degradado negro→blanco, títulos en MAYÚSCULAS con Roboto Slab, cuerpo en Open Sans y texto centrado o justificado.
4. **Las fotos son el activo principal y hoy se tratan mal.** Las miniaturas `…p.jpg` son recortes cuadrados de 400×400. El 62 % de las fotos de artistas es vertical (muestra de 45: 28 verticales, 10 cuadradas, 7 horizontales). Algunas llevan texto o precios incrustados.
5. **En móvil cuesta encontrar el precio y el contacto.** En la ficha de una striper, el precio aparece después de todos los atributos (unos 1.500 px más abajo). El botón «WhatsApp» flotante tapa texto y tarjetas, y no lleva el logotipo.
6. **No hay nada pensado para el público familiar.** `/fiestas/cumpleanos` es un muro de texto sin una sola foto (captura 12), aunque el discobus y la limusina se venden para comuniones y cumpleaños.

---

## 2. Auditoría de lo que hay

### 2.1 Marca y paleta real (sacada del CSS, no estimada)

| Uso | Hex | Dónde |
|---|---|---|
| Negro de cabecera, pie y fondos | `#000000` | Todas |
| Oro principal (`--oro`) | `#D7A547` | Botones, barra bajo el menú, bandas de H2 |
| Oro oscuro (`--oro-oscuro`, `--oro-texto`) | `#98651E` | Enlaces en negrita sobre blanco y nombres de ciudad bajo las tarjetas |
| Oro hover | `#B88A2A` | Hover |
| Oro claro / brillo | `#E3BB62` / `#FFF0B3` | Degradado del texto del logo (`--oro-degradado`) |
| Magenta heredado | `#D70B7D` (muestreado `#D7127C`, `#B4267A`, `#952862`) | Triángulos de precio de packs, «INCLUYE», «NOVEDAD 2025», subtítulos de soltera y discobus, logo de `/contactar` |
| Estrellas | `#F0C55C` (hero), `#FBBC04` (tarjeta Google) | Dos amarillos distintos |
| Texto | `#171717`, `#666` | Cuerpo |

El propio CSS ya razona bien el contraste: `--texto-sobre-oro: #000` («el blanco no tiene contraste suficiente») y `--oro-texto: #98651E` para texto sobre blanco. Pero **el pie lo incumple**: los enlaces legales, «compra segura» y los créditos van en blanco sobre `#D7A547`, a unos **2,2:1** (captura 02, página completa, franja inferior). No pasa WCAG AA.

**Logo:** una «M» dentro de un rombo con degradado dorado y «MARTÍN / ESPECTÁCULOS» en dos líneas. Funciona sobre negro, pero a 130 px de ancho la palabra «ESPECTÁCULOS» se lee mal, sobre todo en móvil, donde ocupa unos 100 px (captura 01 móvil). **Existen dos versiones del logo**, oro sobre negro (cabecera) y magenta y negro sobre blanco (`/contactar`). Hay que preguntar cuál es la oficial (§9).

### 2.2 Tipografía

- **Roboto Slab** (28 + 9 + 4 + 3 declaraciones) en títulos, menú, tarjetas y pie. **Open Sans** (60 + 20…) en el cuerpo, a veces declarada como `serif` por error. **Arial** en piezas sueltas, como el botón «WhatsApp».
- Los H1 van en MAYÚSCULAS con Roboto Slab Light y una raya dorada de 50 px debajo, en todas las páginas. Es correcto pero genérico, y en móvil los H1 largos parten en 3 líneas («PACKS PARA DESPEDIDAS Y FIESTAS», captura 08 móvil).
- La jerarquía cambia de una página a otra: en limusinas los H2 son bandas doradas en Roboto Slab Light (captura 07), en soltera son texto magenta en Open Sans Regular (captura 13) y en el pack son etiquetas magenta con fondo (captura 10).
- Hay texto **centrado línea a línea** en párrafos largos (stripers índice, discobus) y **justificado** en soltera, con ríos de espacio. Ambos empeoran la lectura.

### 2.3 Componentes repetidos

| Componente | Problema |
|---|---|
| **Banda «Nuestros servicios» / «Packs destacados» / «Preguntas frecuentes»** | Degradado negro → gris → blanco con una pestaña dorada a la izquierda. Sobre fondo blanco, el final se funde y parece un error de render. Es lo más anticuado de la web. |
| **Tarjeta de índice** (home, índices, ciudades) | Foto cuadrada, píldora «+ info» con degradado dorado→transparente y título en barra negra con degradado. Una tarjeta encima de otra. El «+ info» es redundante (toda la tarjeta ya es enlace) y su opacidad cambia: sólida en índices (captura 02), casi invisible en las páginas por ciudad (capturas 03, 06, 16). El degradado del título queda gris sucio sobre fotos de fondo blanco («Giovanna», «Luna»). |
| **Tarjeta del asistente** (captura 11) | Otro sistema: título centrado en MAYÚSCULAS y un chip de precio («250,00 €») que en las páginas de ciudad no existe. |
| **Tarjeta «Mis Fiestas»** (captura 07) | Un tercer estilo (blanca, sombra, estrellas de Google), con una sola tarjeta huérfana fechada «7 de julio 2019». |
| **Caja de precio de la ficha** (04, 10) | Bloque oro con un icono de calculadora de Font Awesome 4. «1050,00 €» parte el «€» en otra línea (captura 10). La fecha es una píldora gris sin etiqueta dentro. El botón «AÑADIR A MI FIESTA» lleva un icono de carrito. |
| **Fondo con textura de rejilla** | Está en todas las páginas interiores. Da ruido detrás de las fotos y fecha la web hacia 2015. |
| **Caja blanca de contenido sobre negro** | Stripers, cumple, soltera, ficha y contactar. Deja grandes vacíos blancos: la ficha de Luna tiene unos 800 px en blanco a la derecha de los atributos (captura 04). |
| **Barra «Comparte»** (7 botones) | Sale en todas las páginas, también en listados y en «Contactar». Es ruido. |
| **Pie** | Tres columnas de enlaces en MAYÚSCULAS y un mini formulario «Te llamamos». Debajo, una franja oro con logos de pago en color (Redsys, ServiRed, Visa…) y texto blanco ilegible. |

### 2.4 Problemas por captura

- **01 Home.**
  - El hero muestra una foto de fiesta en barco con un buscador blanco «Dónde / Qué buscas» que ocupa media pantalla y aporta poco. Afirma «+25 años» y «4,7/5,0 y +500 reseñas en Google» (dato del cliente, a verificar).
  - Las 15 categorías salen en rejilla 4×4 con una celda vacía. En móvil van **una por fila a ancho completo: 11.277 px de página** (captura 01 móvil).
  - En «Packs destacados», los precios en triángulo magenta parecen incrustados en la imagen (ver 08). Hay mezcla de tipografías dentro de las imágenes, como «DIA Y NOCHE TOTAL» en el propio JPG.
  - El banner de cookies (captura `-con-banner`) es correcto en lo esencial: tres botones del mismo peso y enlace a la política. Pero es una caja crema con borde oro que no pertenece a la marca y en escritorio tapa media rejilla.
- **02 Stripers, índice.**
  - El H1 va sobre una foto muy recortada (un primer plano de labios) que no se entiende a ese alto.
  - La lista de ciudades está en una caja blanca con scroll interno y un «Ver más» dentro de otro «Ver más».
  - El fondo de las fotos de portada es muy irregular (estudio blanco, exteriores, interiores oscuros), así que la rejilla parece desordenada.
  - Hay fotos de portada con desnudo implícito (por ejemplo «Anais»): más abajo propongo una regla de portada.
  - Debajo, un bloque de texto centrado que dice «Nos avalan **18** años de experiencia», mientras la home dice «+25» y soltera «20» (captura 13). Hay que preguntar la cifra.
- **03 Stripers en Valencia.** Cuatro tarjetas sin precio, sin texto de la ciudad y sin contacto. Después, unos 100 px en blanco y el pie. Es la página que más debería convertir y está vacía.
- **04 Ficha de Luna.**
  - El carrusel enseña 3 fotos cuadradas en escritorio (4 puntos) y 1 en móvil (11 puntos), sin ampliar.
  - Los atributos van en vertical con H3 enormes («VESTUARIO», «ALTURA»…) y valores minúsculos.
  - La altura sale como «1'74 cm» (debería ser 1,74 m; es copy, el dato no se toca).
  - En móvil el precio sale después de todo y el «WhatsApp» flotante tapa el párrafo principal.
- **05 Boys.** Los mismos problemas que 02. Las fotos de portada mezclan torso, cara y cuerpo entero sin criterio.
- **06 Discobus Sevilla.** Dos tarjetas en una rejilla de 4, con medio ancho vacío. El titular «Diversión elevada a la máxima potencia» va en magenta. El texto está centrado línea a línea, con mayúsculas a gritos («REGALA DIVERSION») y el dato «hasta 21 plazas homologadas» perdido en el párrafo, cuando debería ser un chip.
- **07 Limusinas Sevilla.** El contenido SEO es bueno (bodas, comuniones, 15 y 18 cumpleaños, zonas, FAQ). Pero:
  - Las bandas doradas a ancho completo pesan.
  - Hay demasiadas negritas en `#98651E`.
  - La sección «¿Qué incluye un servicio de limusina en Sevilla?» **sale dos veces**.
  - La lista de datos para pedir presupuesto va en Roboto Slab dorado con subrayado punteado, como si fueran enlaces.
- **08–09 Packs.**
  - El precio va en un triángulo magenta con «desde», «por» o «Precio para 15 personas» y con tamaños distintos en cada imagen. En el asistente (captura 11) el pack «Discobus Party» lleva el triángulo «desde 16€» y a la vez el chip «48,50 €»: o el triángulo está incrustado en la imagen o son dos datos que no cuadran. Hay que preguntar.
  - En la home, la tarjeta «Dia y noche total» ya trae su título dentro de la foto.
- **10 Ficha de pack.**
  - Se rompe «1050,00 €».
  - Mezcla magenta («INCLUYE», «NOVEDAD 2025», «Paseo en Barco») con oro.
  - Los horarios van en cursiva como «11'30h».
  - El carrusel lleva 16 puntos en dos filas en móvil.
  - Quedan unos 250 px en blanco al final de la caja.
- **11 Asistente.**
  - El resumen de filtros usa cajas con una «pestaña» blanca y la fecha vacía.
  - Se lee «Presupuesto Pna.».
  - Hay un tercer estilo de tarjeta.
  - En escritorio caben 4 columnas, pero hay filas de 1–2 tarjetas con huecos enormes.
- **12 Cumpleaños.** Ni foto ni tarjetas: un H1 sobre negro liso y un muro de texto. Es la página que debería transmitir «apto para todos» y es la más pobre.
- **13 Despedidas de soltera.** Siete H2 como lista de enlaces sin imagen. Debajo, texto justificado con subtítulos magenta y erratas visibles («whastapp», «Porque contratar», «bollybood»).
- **14 Mi fiesta.** El estado vacío es solo texto gris y un botón a 300 px de distancia.
- **15 Contactar.** Lleva el **logo magenta**, «MARTIN» sin tilde, formulario con reCAPTCHA y texto de ayuda centrado.
- **16 Restaurantes Sevilla.** Los títulos llevan barras («Mama Carmen | zona centro las setas») sin jerarquía: la zona debería ser un chip. El «+ info» casi no se ve.
- **17 Actividades.** Fotos de calidad muy desigual: muchas son de cámara compacta de hace una década, con ruido y flash. Algunas tarjetas usan fotos genéricas (una cerradura para el escape room).
- **18 Boat party.**
  - «Fiesta en barco» va con letterbox: una foto horizontal dentro del cuadrado, con una franja negra encima.
  - «Boat Party» de Málaga es un cartel con texto y el año «2024» incrustado.
  - El hero es una multitud a sangre con la que el H1 compite.

### 2.5 Fotos: calidad y tratamiento

- Las URL que acaban en `…p.jpg`/`…p.jpeg` son **previsualizaciones cuadradas de 400×400**. La original existe sin la «p» (comprobado: `1692373564130_Atardecer-en-terrazap.jpg` = 400×400 frente a `…terraza.jpg` = 600×800). **La web nueva debe usar siempre la original** y dejar el recorte a `next/image`. Al migrar, quitar la «p» del nombre y comprobar que la original existe.
- Hay originales de artistas de entre 356×604 y 1504×1198 px; la mayoría ronda los 1000×1500 (2:3). Con un recorte **4:5** se conservan casi todas sin pixelar a 600 px de ancho de tarjeta. Las de menos de 600 px de ancho solo deberían usarse en miniatura.
- Hay fotos con texto incrustado (packs con precio, carteles de boat party, la marca de agua «ANAI»…). Hay que marcarlas para no usarlas como portada y no recortarlas por donde va el texto.
- Las fotos de exterior y las de estudio blanco conviven en la misma rejilla. Hay dos remedios que no tocan la foto: un **fondo de tarjeta uniforme** (`superficie`) y un **degradado inferior** siempre igual; y un `objectPosition` (foco) por foto en los datos para no cortar caras.

### 2.6 WhatsApp flotante

Es una píldora blanca con el texto «WhatsApp» en Arial, sin logotipo, con borde oro y sombra. En escritorio flota a media altura, a la derecha, encima del contenido (sobre el pie en captura 03). En móvil se coloca encima de nombres, precios y párrafos (capturas 01, 02 y 04 móvil). Incumple la regla de kit: todo botón de WhatsApp lleva `<LogoWhatsApp />`. Además, la cabecera móvil enseña carrito y usuario pero **no** teléfono ni WhatsApp.

---

## 3. Dirección visual nueva

**Cómo debe sentirse:** una noche de gala bien organizada: oscura, cálida y con brillo de oro, pero ordenada como un catálogo serio. «Premium nocturno» por la luz y los materiales (negro cálido, oro mate, fotos grandes), no por la provocación. La misma piel tiene que servir para una despedida con boys y para el cumpleaños de un niño en discobus. Lo consigue con **dos registros de imagen** (§5) y no con dos webs.

### Alternativa A (recomendada): «Gala» — negro cálido y oro del logo

Por qué la recomiendo:

- Conserva el oro del logo actual, que es la marca que la gente ya ve en la cabecera.
- Retira el magenta, que hoy es un resto y no una decisión.
- El negro **cálido** (no `#000`) y un oro mate con un brillo puntual dan lujo sin el brillo barato del degradado.
- Las fotos de artistas, muy diversas, ganan sobre un fondo neutro oscuro.

**Tokens comunes de kit (los 16, con nombre fijo):**

| Token | Valor | Nota |
|---|---|---|
| `--color-fondo` | `#0E0C0A` | Negro cálido |
| `--color-superficie` | `#1A1612` | Tarjetas y paneles |
| `--color-alterna` | `#14110E` | Secciones alternas (sin rejilla) |
| `--color-texto` | `#F3EDE2` | Marfil, para no usar blanco puro |
| `--color-texto-suave` | `#B5AA97` | Metadatos y ciudades (≈ 7:1 sobre el fondo) |
| `--color-borde` | `#3A3229` | |
| `--color-primario` | `#D7A547` | El `--oro` actual, sin cambios |
| `--color-sobre-primario` | `#111111` | Lo calcula `estiloMarca`; el texto sobre oro siempre es oscuro |
| `--color-acento` | `#F1D08A` | Oro claro para precios y detalles (sale del degradado del logo) |
| `--color-foco` | `#FFE7A3` | Anillo de foco visible sobre negro |
| `--font-titulo` | **Fraunces** (variable, `opsz`, peso 500–600, `SOFT` 50) | Serif con contraste y calidez; elegante sin ser Playfair; legible en mayúscula y en minúscula |
| `--font-texto` | **Manrope** (400/500/700, cifras tabulares) | Sans geométrica muy legible en móvil; precios alineados |
| `--radius-boton` | `999px` | Píldora: botones de contacto reconocibles |
| `--radius-tarjeta` | `16px` | |
| `--radius-foto` | `12px` | |
| `--text-display` | `clamp(2.5rem, 5.5vw + 1rem, 5.25rem)` | H1 en minúscula de frase, no en MAYÚSCULAS |

Tokens propios del template (se pueden añadir, no renombrar los comunes):

- `--color-oro-texto: #98651E`, solo si algún día hay un bloque claro.
- `--degradado-oro`: el `--oro-degradado` actual. Se usa **solo** en un filo de 1 px, en el subrayado del H1 y en el borde de la tarjeta destacada, nunca como fondo.
- `--sombra-foto: 0 20px 40px -20px rgb(0 0 0 / .8)`.
- `--velo-foto: linear-gradient(to top, rgb(14 12 10 / .92), rgb(14 12 10 / 0) 55%)`.

Además: estrellas siempre en `--color-acento` (un único amarillo) y **adiós a la rejilla de fondo**. La textura, si se quiere, como un grano muy sutil (`opacity .04`) solo en el hero.

### Alternativa B: «Neón de feria» — berenjena y magenta

Recupera el magenta original de la marca (`#D70B7D`, el del logo de `/contactar`) como primario, sobre un fondo berenjena muy oscuro (`#120A14`; superficie `#1E1220`, texto `#F6EEF4`), con el oro `#D7A547` como acento. Tipografía: **Bricolage Grotesque** (títulos) + **DM Sans** (texto).

- **Ventajas:** es más festiva, casa con el discobus y la limusina rosas y con el público de cumpleaños, y el blanco sobre `#D70B7D` da ≈ 4,9:1.
- **Riesgos:** choca con el logo dorado que se ve hoy, se acerca al «ocio nocturno barato» y obliga a decidir qué logo es el oficial.

Solo la elegiría si el cliente confirma que su logo oficial es el magenta.

---

## 4. Piezas clave (para la alternativa A)

### 4.1 Cabecera

- **Escritorio:** una sola fila de 72 px sobre `fondo` con un filo `--degradado-oro` de 1 px abajo. Contiene:
  - el logo (mínimo 160 px de ancho);
  - el menú: **Servicios** (megamenú en 4 grupos con icono lucide: *Shows* stripers, boys, gogós, animadores, bromas y actores; *Transporte* discobus, limusinas; *Planes* boat party, beach club y pool party, actividades, beauty party, discotecas; *Comer y dormir* restaurantes, restaurantes temáticos, alojamientos), **Packs**, **Fiestas** (despedidas de soltera, soltero y mixta, cumpleaños, cenas de empresa) y **Contacto**;
  - a la derecha, un selector **«Tu ciudad: Sevilla ▾»** (píldora; recuerda la ciudad y reescribe los enlaces), `BotonLlamada` como píldora con borde y `BotonWhatsApp` como píldora rellena.
  
  «Mi fiesta» y «Acceder» desaparecen visualmente si se elimina el carrito (eso depende de la decisión de negocio de otro informe).
- **Al hacer scroll:** la cabecera pasa a translúcida (`backdrop-filter`) sin cambiar de alto.
- **Móvil:** logo y botón de ciudad arriba. Abajo, la **barra combinada [Menú] [Llamar] [WhatsApp]** de `registry/BarraMovil`, que sustituye al WhatsApp flotante y no tapa contenido. La ficha añade `padding-bottom` para la barra.

### 4.2 Cabecera de página (sustituye a la banda con foto + rejilla)

Migas, H1 en Fraunces (`text-display` reducido en interiores), una frase y **chips de ciudad** (las 8 más pedidas + «Todas las ciudades»). Foto opcional a la derecha en escritorio (4:5, `radius-foto`), nunca detrás del texto. En las páginas de ciudad, el H1 es «Stripers en Valencia» y bajo él un resumen: «4 artistas · desde X € · desplazamiento según localidad», con X sacado de los datos.

### 4.3 Tarjeta de artista (stripers, boys, gogós, animadores)

- Foto **4:5**, `object-cover` con un foco por foto (`objectPosition` en los datos) y `radius-foto`. El velo inferior siempre es el mismo, para unificar fondos blancos y oscuros.
- Sobre el velo: **nombre** en Fraunces 1,5 rem y, debajo, la ciudad o «Valencia · Castellón» en `texto-suave`.
- Bajo la foto, en `superficie`: chips con `duración 15–20 min`, `edad`, `altura` (dato tal cual), un chip de especialidad si el texto lo dice (fuego, burlesque) y **«desde 180 €»** en `acento` con cifras tabulares (el precio de la ciudad de la página).
- Sin «+ info»: toda la tarjeta es enlace. Hover (solo con puntero): la foto escala a 1,03 y aparece el filo oro. En móvil, rejilla de **2 columnas**.
- **Regla de portada:** la portada es la primera foto de la lista salvo que los datos marquen otra (`portada: n`). El cliente elige para el listado la foto más «de cartel» (cara o medio cuerpo, vestida). **La ficha mantiene todas las fotos**, sin perder ninguna.

### 4.4 Ficha de artista

- **Galería:**
  - Escritorio: mosaico con la foto principal 4:5 grande y 4 miniaturas, más un botón «Ver las 11 fotos».
  - Móvil: carrusel a ancho completo con `scroll-snap` y el contador «3/11» en lugar de 11 puntos.
  - **Lightbox** con `<dialog>` nativo, navegación con flechas y teclado, deslizamiento en móvil, sin librería. Las fotos van en su proporción original (sin recorte) sobre `fondo`.
- **Columna lateral fija** (en móvil, justo después de la galería, nunca al final):
  - nombre y titular;
  - **precio para la ciudad elegida** (selector de ciudad con los precios del inventario: Valencia 180 €, Castellón 250 €; solo datos existentes);
  - nota «Desplazamiento fuera de la capital, según km» (es texto suyo);
  - `BotonWhatsApp` con el mensaje «Hola, me interesa Luna en Valencia para el día …» y `BotonLlamada`.
- **Ficha técnica** como `dl` en una rejilla de 2–4 columnas (Altura · Nacionalidad · Edad · Duración) y el vestuario como **chips**.
- El texto, en una columna de 65 caracteres, alineado a la izquierda.
- Al final, «Otras artistas en Valencia» (carrusel horizontal de tarjetas).

### 4.5 Tarjeta de pack

- Foto **16:10** (no cuadrada: los packs son escenas de grupo).
- El **precio sale de los datos y nunca del JPG**: chip en `acento` arriba a la derecha, con su texto tal cual («desde 45 €», «105 € · mínimo 10 personas», «por 55 €»).
- Título en dos niveles: nombre del pack («Vip Limousine») y, en `texto-suave`, lo que incluye, partiendo por «|» y «+» («cena · espectáculo · limusina»). Los datos no se tocan; solo se presentan así.
- Ciudad como chip.
- Las imágenes de pack con precio o texto incrustado se marcan para sustituirlas por la foto limpia si el cliente la tiene (§9). Mientras tanto, recorte `object-contain` sobre `superficie`.
- **Ficha de pack:** la lista «Incluye» como **línea de tiempo** (barco 11:30 → limusina → cena 22:00), con los horarios en chips (`11:30–13:00`). Precio total y precio por persona en la columna lateral, con `white-space: nowrap`.

### 4.6 Tarjeta de vehículo y de local (discobus, limusinas, barcos, restaurantes, alojamientos)

- Foto **3:2** (los vehículos y locales son horizontales: así se acaba el letterbox de 18).
- Nombre y, debajo, chips de datos: **plazas** («20 pax», «8 plazas», «hasta 21 plazas homologadas»), **zona** («Triana», «Torre del Oro»: se separa del título por «|»), ciudad y «desde X €» si existe.
- Un icono lucide por tipo (bus, coche, barco, cubiertos, cama) a 16 px junto al tipo.
- Tarjeta horizontal (foto a la izquierda) en las listas de 1–2 elementos, para que no queden huecos como en 06 y 07.

### 4.7 Secciones y texto largo

- Las bandas con degradado se sustituyen por: **eyebrow** (versalitas en Manrope, `texto-suave`, tracking .12em), **H2** en Fraunces y un filo oro de 40 px.
- El contenido SEO largo (limusinas y soltera, que es bueno y hay que conservar) va en una columna de lectura con índice lateral en escritorio y FAQ con `registry/Preguntas`. Sin justificar, sin centrar y con las negritas reducidas a los datos clave.

### 4.8 Pie

Cuatro columnas sobre `alterna`: Servicios, Fiestas, Ciudades principales y Contacto (dos teléfonos, email, WhatsApp, redes con iconos lucide, sin el pájaro de Twitter de FA4). Enlaces en minúscula de frase. Debajo, `enlacesLegales` de core y «© Martín Espectáculos 2000–2026» en `texto-suave` sobre fondo oscuro (se acaba el blanco sobre oro). Los logos de pago solo si se sigue cobrando online, en monocromo `texto-suave`. Se quitan el mini formulario «Te llamamos» (kit no usa formularios) y la barra «Comparte», que pasa a un único icono de compartir en las fichas.

### 4.9 Cookies

Se usa `<AvisoCookies>` de core, que hereda los tokens: barra inferior oscura, «Rechazar» y «Aceptar» del mismo tamaño, sobre la barra móvil. Ojo: hoy la web carga Google Analytics y Google Ads con consentimiento (texto del banner), y el aviso de core solo cubre el mapa. O se renuncia a GA/Ads o core necesita ampliarse (decisión de Ysst; lo trata otro informe).

### 4.10 Público familiar sin web aparte

- **Dos registros de imagen:**
  - *Noche*: artistas, discotecas, packs de despedida.
  - *Día y familia*: discobus de día, limusina en comunión, cumpleaños, actividades. Fotos con luz cálida y grupos sonriendo.
- Las páginas de **Fiestas → Cumpleaños** y **Comuniones** muestran solo servicios aptos (discobus, limusinas, animadores, restaurantes temáticos, actividades) y **nunca** tarjetas de stripers, boys ni gogós, ni en «relacionados» ni en el menú contextual.
- La home separa visualmente un bloque **«Shows para adultos · +18»** con portadas elegidas según §4.3.
- Si el cliente quiere un aviso +18 en la entrada de esas categorías, se diseña como banda informativa, no como muro (pregunta en §9).

---

## 5. Dirección de arte fotográfica (para el brief)

- **Proporciones fijas:** artistas 4:5, packs 16:10, vehículos y locales 3:2, héroes 16:9 (escritorio) / 4:5 (móvil).
- **Siempre la original**, nunca `…p.jpg`. Foco por foto en los datos y `alt` descriptivo y profesional («Luna, artista de espectáculo de fuego, en sesión de estudio»).
- Ninguna foto con texto o precio incrustado como portada; esas solo en la galería de la ficha.
- Las fotos de baja calidad (actividades antiguas) van en tarjeta pequeña. Se pide al cliente reemplazarlas, sin borrarlas hasta tener sustituta.
- No se aplican filtros de color a las fotos de artistas (cada una es como la artista quiere mostrarse). Sí un velo común y el fondo uniforme de tarjeta.

---

## 6. Prioridades

| # | Propuesta | Impacto | Por qué |
|---|---|---|---|
| 1 | Precio y contacto (WhatsApp y llamada) visibles en la primera pantalla de la ficha, también en móvil | Alto | Hoy el precio está a unos 1.500 px en móvil y el WhatsApp tapa contenido |
| 2 | Barra móvil combinada en lugar del flotante, con `LogoWhatsApp` | Alto | Regla de kit; el flotante tapa nombres y precios |
| 3 | Fotos originales con 4:5 / 16:10 / 3:2 y lightbox | Alto | El activo principal hoy se ve a 400×400 y cuadrado |
| 4 | Una sola tarjeta por tipo, sin «+ info» | Alto | Hay 3 sistemas incoherentes; móvil a 2 columnas reduce la home de 11.277 px a menos de la mitad |
| 5 | Páginas de ciudad con resumen, precios «desde» y texto | Alto | 03 y 06 son las que más convierten y están vacías |
| 6 | Paleta A, sin magenta ni rejilla | Medio | Coherencia de marca; el magenta es un resto |
| 7 | Fraunces + Manrope, sin MAYÚSCULAS ni texto centrado | Medio | Legibilidad y aspecto premium |
| 8 | Precio desde los datos, no del JPG | Medio | Hay conflictos (16 € frente a 48,50 €) e imágenes con años vencidos |
| 9 | Cumpleaños y comuniones con fotos y filtro de servicios aptos | Medio | Público familiar; hoy es un muro de texto |
| 10 | Pie con contraste AA | Bajo | Blanco sobre oro a unos 2,2:1 |

---

## 7. Cómo encaja con las 3 capas de kit

- **Core:** se usa tal cual (`BotonLlamada`, `BotonWhatsApp`, `LogoWhatsApp`, legales, SEO, `MapaGoogle`, `AvisoCookies`, `estiloMarca`). `colorPrimario` permite probar la alternativa B cambiando un dato.
- **Registro (se copia):** `BarraMovil` (variante `combinada`), `MenuPopover` (como base del megamenú), `Preguntas`, `Migas`, `MedioHero`, `aparecer.css`. Una pieza nueva candidata al registro: **`Galeria` + `Lightbox`** con `<dialog>` y `scroll-snap`, porque la necesitarán todas las fichas y otras webs de kit.
- **Template propio** (lo grande): tarjetas de artista, pack y vehículo; selector de ciudad; megamenú; ficha con columna lateral; listados por categoría × ciudad. El contrato `site.config` de kit no cubre un catálogo de unas 1.700 páginas: el catálogo debería ir en un archivo de datos tipado aparte (`catalogo.ts`/JSON validado con Zod), con `site.config` solo para los datos del negocio. El diseño asume esa separación; los detalles los cubre el informe de arquitectura.

---

## 8. Qué debe pedir el prompt de Claude Design

1. **Brief v2 de kit como base, con dos salvedades:** es un catálogo nacional (categoría × ciudad × ficha), no una pyme. Además, la línea «tipo proyecto / urgencias» no aplica: el objetivo es «WhatsApp con la ficha y la ciudad ya escritas».
2. **Paleta A «Gala»** con los 16 tokens del §3 y sus valores exactos. Se prohíben el magenta, la rejilla de fondo, las bandas con degradado negro→blanco y el blanco sobre oro.
3. **Tipografías:** Fraunces (títulos, minúscula de frase) y Manrope (texto, cifras tabulares), con `next/font`.
4. **Diseñar estas pantallas en escritorio (1440) y móvil (390):** home, índice de categoría (stripers), categoría en ciudad (Stripers en Valencia), ficha de artista (Luna, con sus 11 fotos y sus precios por ciudad), índice de packs, ficha de pack (Día y noche total), listado de vehículos en ciudad (Discobus Sevilla), ficha de limusina con el texto SEO largo y FAQ, Fiestas → Cumpleaños (versión familiar), Contacto y 404.
5. **Componentes con todos sus estados** (normal, hover con puntero, foco visible, sin precio, sin foto válida, nombre largo, 1 elemento, 2 elementos):
   - tarjeta de artista 4:5;
   - tarjeta de pack 16:10 con chip de precio de datos;
   - tarjeta de vehículo o local 3:2 con chips (plazas, zona);
   - selector de ciudad;
   - megamenú de 4 grupos;
   - barra móvil combinada;
   - galería + lightbox;
   - columna lateral de precio y contacto;
   - línea de tiempo «Incluye».
6. **Ficha de artista:** precio para la ciudad y botones de contacto en la primera pantalla en móvil; ficha técnica en `dl`; vestuario en chips; **todas** las fotos accesibles; la galería no recorta en el lightbox.
7. **Reglas de foto:** originales (no `…p.jpg`), `objectPosition` por foto, velo común, portada elegible en los datos y nunca texto incrustado en una portada.
8. **Dos registros de imagen** (noche / día y familia). Las páginas de cumpleaños y comuniones nunca muestran categorías +18. En la home, un bloque «Shows para adultos · +18» separado.
9. **Botones de contacto:** solo `BotonLlamada` / `BotonWhatsApp` con `LogoWhatsApp` y mensaje precargado por página (artista + ciudad, pack + ciudad). Sin carrito, «Acceder» ni formularios (pendiente de la decisión de negocio).
10. **Pie** de 4 columnas con `enlacesLegales`, contraste AA y sin «Comparte» ni «Te llamamos».
11. **Probar con datos reales extremos:** un pack de título largo («premium | Cena + discobus o limusina + espectáculo + reservado vip disco»), una ciudad con 1 tarjeta, una artista con 1 foto y otra con más de 15, y un precio de 4 cifras («1.050,00 €» sin partir).
12. **Entrega:** ficha de tokens, ficha de estilo fotográfico y lista de piezas del registro que se reestilan o se crean (`Galeria`/`Lightbox`).

---

## 9. Preguntas para el cliente

1. **Logo oficial:** ¿el dorado sobre negro (cabecera) o el magenta y negro (página de contacto)? ¿Tienen el logo en vectorial (SVG/AI) y una versión horizontal de una línea?
2. **Años de experiencia:** la web dice «+25» (home), «18» (stripers) y «20» (soltera). ¿Cuál es la cifra correcta? ¿Desde 2000?
3. **Valoración:** ¿se mantiene «4,7/5 y +500 reseñas en Google»? ¿Nos dan el enlace a la ficha para comprobarlo?
4. **Precios de packs:** el triángulo de la foto dice «desde 16 €» y el asistente, 48,50 € para el mismo pack. ¿Cuál vale? ¿Tienen las fotos de los packs **sin** el precio ni el texto incrustados?
5. **Portadas de artistas:** ¿podemos elegir con cada artista (o con vosotros) una foto de portada «de cartel» para los listados, sin quitar ninguna foto de su ficha?
6. **Fotos originales:** ¿conserváis las originales a mayor resolución de las fotos de menos de 600 px y de las de actividades antiguas? ¿Hay fotos nuevas de discobus o limusina en cumpleaños y comuniones (luz de día, familias, con permiso)?
7. **Público familiar:** ¿queréis separar más las categorías +18 (por ejemplo, un aviso al entrar en stripers, boys y gogós) o basta con no mostrarlas en las páginas familiares?
8. **Carteles con fecha** («Boat Party Málaga 2024», «NOVEDAD 2025»): ¿se actualizan o se retiran?
9. **Pago online:** ¿seguís cobrando por Redsys/Bizum en la web? Si no, se quitan los logos de pago del pie.
10. **Marca de agua:** algunas fotos llevan el nombre de la artista incrustado («ANAI»). ¿Es un requisito de la artista o se puede usar una versión limpia?
