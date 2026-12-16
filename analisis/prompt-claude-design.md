# Encargo para Claude Design: rediseño de martinespectaculos.com

> **Cómo usarlo.** Pega este encargo en Claude Design junto con:
> 1. el «Brief para Claude Design (v2)» de kit (`kit/docs/brief-claude-design.md`): léelo entero; si choca con este encargo, **gana este encargo** solo donde lo diga explícitamente;
> 2. `datos/muestra-claude-design.json` (datos reales de muestra: fichas, precios y URL de fotos);
> 3. las capturas de la web actual que quieras enseñar (`capturas/`, sobre todo `01-home`, `04-striper-ficha`, `10-pack-ficha` y `11-asistente`).
>
> **Decisiones que aún tiene que confirmar Ysst** (el encargo va con la opción recomendada; si cambia alguna, se cambia aquí antes de pegarlo): D1 URL, D2 reserva, D3 barra móvil, D5 analítica (D4, colores, ya está decidida: los actuales). Están en el §12.

---

## 1. Qué es y qué se pide

**Martín Espectáculos** organiza fiestas en toda España desde hace más de 20 años (cifra exacta pendiente): **stripers, boys, gogós, animadores, bromas y actores, discobús, limusinas, restaurantes y restaurantes temáticos, discotecas, beach club y pool party, boat party, actividades, beauty party y spa, alojamientos**, más **packs de despedida** por ciudad y **tipos de fiesta** (despedida de soltera, de soltero, mixta, cumpleaños, cenas de empresa o de grupo). Tienen **4,7/5 y más de 500 reseñas en Google** (pendiente de confirmar).

La web actual (https://www.martinespectaculos.com) es un e-commerce antiguo: 1.714 páginas vivas, 337 fichas únicas repetidas por ciudad, 2.115 fotos, carrito «Mi Fiesta» con registro, configurador «asistente», precio calculado por fecha, hora y localidad, y un widget de WhatsApp de terceros que **no abre WhatsApp si el visitante rechaza las cookies**.

**Diseña la web nueva completa**: sistema visual, plantillas de página y componentes, con **datos reales**, en escritorio (1440) y móvil (390).

**Requisito innegociable del cliente:** cada stripper, boy, vehículo, local, actividad y pack conserva **exactamente** su contenido: nombre, textos, atributos (altura, nacionalidad, edad, vestuario, plazas…), duración, ciudades, precios por ciudad y **todas sus fotos, en su orden**. El diseño mejora cómo se presentan; nunca quita un dato ni una foto. Si un dato no cabe en una tarjeta, va en la ficha.

---

## 2. Diferencias con un template normal de kit

Este encargo sigue la arquitectura de kit (Next.js + Tailwind, tokens comunes, piezas del registro, `BotonLlamada` y `BotonWhatsApp`, `MapaGoogle` y `AvisoCookies` de core, sin formularios), con cinco salvedades:

1. **No es una pyme local: es un catálogo nacional** (categoría × ciudad × ficha). Además del `site.config` de kit hay un **catálogo tipado** aparte (§9).
2. **El tipo de negocio no es urgencias ni proyecto.** El objetivo de conversión es uno: **que el visitante abra WhatsApp con la ficha, la ciudad y la fecha ya escritas** (o llame).
3. **Hay precio en casi todo**, por ciudad. El precio es protagonista en tarjetas y fichas, siempre sacado de los datos.
4. **Público adulto y familiar en la misma web.** Stripers, boys y gogós son +18; discobús y limusinas también se usan en cumpleaños y comuniones (§4.4).
5. **«Mi Fiesta» se mantiene como idea, sin carrito ni registro**: una lista que el visitante va llenando en su navegador y envía por WhatsApp (§6.9).

---

## 3. Cómo es el cliente final y qué teme

- **Quién busca:** sobre todo la persona que organiza una despedida (madrina, testigo, amiga del grupo), de 25 a 40 años, desde el **móvil**, con enlaces que se pasan por el **grupo de WhatsApp**. También grupos de amigos (cumpleaños), empresas (cenas) y familias (discobús infantil).
- **Búsquedas típicas:** «despedida de soltera Sevilla», «stripper despedida Valencia», «boys despedida Madrid», «discobus Sevilla precio», «limusina despedida», «pack despedida soltera Cádiz».
- **Qué valora:** ver fotos reales y el precio en su ciudad sin rodeos, saber que el artista va a donde estén (restaurante, casa, limusina, discobús), resolverlo todo en un sitio, respuesta rápida, buena pinta para enseñarlo al grupo.
- **Qué teme:** que el artista no llegue o sea otro, sorpresas en el precio (desplazamiento), poca discreción, que el show sea de mal gusto, tener que registrarse o rellenar formularios.

---

## 4. Dirección visual: la marca de siempre, renovada (decisión de Ysst, 16/12/2026)

**Regla de Ysst:** la web nueva usa **los mismos colores del sistema de diseño actual** (negro, el oro del logo y sus tonos). Tiene que sentirse **de la misma casa, pero más especial y renovada**. Quien ya conoce la web tiene que reconocerla al instante; lo que cambia es la ejecución: más aire, fotos grandes, mejor jerarquía, detalles de oro con intención y menos ruido.

**Cómo se siente:** una noche de gala bien organizada. Negro y oro como hoy, pero con el oro usado como joya (filos, subrayados, precios, el botón principal) y no como relleno de bandas. «Premium nocturno» por la luz y los materiales, **no por la provocación**. Logo actual: `/es/img/Logo_dorado.svg` (oro sobre negro).

### 4.1 Colores: los actuales, tal cual (sacados del CSS de la web)

| Color actual | Hex | Uso en la web nueva |
|---|---|---|
| Negro | `#000000` | Fondo principal, cabecera, pie, barra móvil |
| Oro (`--oro`) | `#D7A547` | Primario: botón principal, precios, filos, subrayado del H1, chip de ciudad |
| Oro oscuro (`--oro-texto`) | `#98651E` | Texto y enlaces en oro **sobre blanco** |
| Oro hover | `#B88A2A` | Hover y pulsado del oro |
| Oro claro / brillo | `#E3BB62` → `#FFF0B3` | El degradado del logo (`--oro-degradado`): **solo** en detalles (filo de 1 px, subrayado del H1, borde de la tarjeta destacada, estrellas). Nunca de fondo |
| Blanco | `#FFFFFF` | Zonas de lectura larga (fichas, guías, legales), como las cajas blancas de hoy pero integradas en el diseño |
| Texto sobre blanco | `#171717` / `#666666` | Cuerpo y texto secundario en las zonas claras |

**Tokens comunes de kit con esos colores:**

| Token | Valor | Nota |
|---|---|---|
| `--color-fondo` | `#000000` | |
| `--color-superficie` | `#141414` | Tarjetas sobre negro (un gris neutro, sin cambiar la paleta) |
| `--color-alterna` | `#0A0A0A` | Secciones alternas, **sin la rejilla de fondo actual** |
| `--color-texto` | `#FFFFFF` | Sobre negro |
| `--color-texto-suave` | `#B3B3B3` | Metadatos y ciudades sobre negro |
| `--color-borde` | `#2A2A2A` | |
| `--color-primario` | `#D7A547` | |
| `--color-sobre-primario` | `#000000` | **Sobre oro, siempre texto negro** (el propio CSS actual lo dice: el blanco no llega; 2,2:1) |
| `--color-acento` | `#E3BB62` | Oro claro: precios destacados y estrellas (un único amarillo) |
| `--color-foco` | `#FFF0B3` | Anillo de foco sobre negro |
| `--font-titulo` | **Roboto Slab** (variable 300–700) | La de hoy, para que se reconozca; renovada: minúscula de frase, peso 500–600 en titulares grandes, 300 solo en antetítulos |
| `--font-texto` | **Open Sans** (variable, cifras tabulares) | La de hoy, bien declarada (nunca `serif` ni Arial) |
| `--radius-boton` | `999px` | Píldora |
| `--radius-tarjeta` | `14px` | |
| `--radius-foto` | `10px` | |
| `--text-display` | `clamp(2.5rem, 5.5vw + 1rem, 5rem)` | |

**Zona clara** (clase `.claro`): en fichas, guías y legales el bloque de texto puede ir sobre blanco, redefiniendo en local `--color-texto: #171717`, `--color-texto-suave: #666666`, `--color-borde: #E5E5E5`, enlaces en `#98651E` y foco `#000000`. Así se conserva el contraste negro/blanco que ya tiene la web, pero sin cajas blancas sueltas con huecos vacíos.

**Lo que se renueva (no son colores nuevos, es cómo se usan):**
- Fuera la **rejilla de fondo**, las **bandas con degradado negro→blanco** y la píldora «+ info».
- Fuera el **magenta heredado** (`#D70B7D`) que queda en triángulos de precio, «INCLUYE» y «NOVEDAD 2025»: no es parte del sistema actual (el CSS vigente lo sustituyó por el oro). Si el cliente dice que el magenta es suyo, se recupera solo como acento.
- Títulos en minúscula de frase, no en MAYÚSCULAS. Nada de texto centrado ni justificado en párrafos.
- Nunca texto blanco sobre oro (hoy pasa en el pie).
- Tokens propios: `--oro-degradado: linear-gradient(135deg, #98651E, #D7A547 40%, #FFF0B3 60%, #D7A547 80%)`, `--sombra-foto: 0 20px 40px -20px rgb(0 0 0 / .85)`, `--velo-foto: linear-gradient(to top, rgb(0 0 0 / .9), rgb(0 0 0 / 0) 55%)`.
- **Lo «especial»**: brillo de oro que recorre el filo de la tarjeta destacada al pasar el puntero (solo `transform`/`opacity`, respetando «reducir movimiento»), fotos grandes con velo negro, el precio en oro como protagonista, el logo con su degradado bien grande en el hero y en el pie, y grano muy sutil (`opacity .04`) solo en el hero.

### 4.2 Fotos

- Se usan **los originales** (la URL sin la `p` final: `…_gogo-valencia.jpeg`, no `…_gogo-valenciap.jpeg`, que es una miniatura de 400×400).
- **Tarjeta de artista 4:5** (el 62 % de las fotos son verticales), **pack 16:10**, **vehículo y local 3:2**. Recorte con `object-position` por foto (campo de datos), nunca deformada.
- En la galería y en el visor la foto **no se recorta**.
- **Portada elegible**: cada ficha tiene `portada` (índice de foto) para tarjetas y Open Graph; si no hay, la primera. Ninguna foto se quita de la ficha.
- Hay fotos con precio o texto incrustado («desde 16 €», «NOVEDAD 2025») y alguna con franjas negras: nunca como portada; el precio sale siempre de los datos.

### 4.3 Tono de las imágenes

Elegante y sugerente, no explícito. En los listados, portadas «de cartel» (retrato, vestuario, luz de escenario). La web tiene que poder enseñarse en una pantalla de oficina sin incomodar.

### 4.4 Dos registros: noche y día

- **Noche** (despedidas, stripers, boys, gogós, discotecas, packs): negro y oro de §4.1.
- **Día y familia** (cumpleaños, comuniones, discobús infantil, boat party de día, actividades): mismos colores, más zonas claras (`.claro`) y fotos luminosas y **sin ninguna categoría +18** en esas páginas ni en sus sugerencias.
- En la home, los shows para adultos van en un bloque propio «Shows para adultos · +18».

---

## 5. Conversión: WhatsApp primero (D2, D3)

### 5.1 Reglas

- **Sin carrito, registro, login, formularios ni reCAPTCHA.** Sin widget de WhatsApp de terceros.
- Todo botón de WhatsApp es `BotonWhatsApp` de core con `LogoWhatsApp` y un **mensaje precargado según la página**. Todo botón de llamada es `BotonLlamada`.
- **Teléfonos:** 699 51 30 32 y 615 82 78 61. Cuál tiene WhatsApp está pendiente: diseña con uno para WhatsApp y otro para llamar, y que funcione igual si son el mismo.
- Junto a cada CTA principal, una **línea de confianza** con datos del config (ocultos si faltan): «★ 4,7 · +500 reseñas en Google», «IVA incluido», «Te contestamos en minutos» (pendiente de horario), «Sin registro».
- **Línea de horario** junto al WhatsApp con estado «fuera de horario» (texto distinto, el botón sigue activo).

### 5.2 Barra móvil fija (D3)

`[Menú] [WhatsApp] [Llamar]` en todas las páginas, con WhatsApp en el centro, más ancho y en oro. ≥ 48 px de alto, con `safe-area`. Es la barra combinada de kit (pieza `BarraMovil`, variante de 3). **En la ficha**, encima de la barra, una franja fina con «180 € · Valencia» y el botón cambia a «Pedir a Luna». Nunca la tapa el aviso de cookies.

### 5.3 Textos de botón y mensajes precargados

| Página | Botón WhatsApp | Mensaje precargado (ejemplo real) | Secundario |
|---|---|---|---|
| Home, cabecera, contacto | «Cuéntanos tu fiesta» | «Hola, os escribo desde la web. Organizo una [tipo] en [ciudad] para [nº] personas el [fecha].» | «Llamar» |
| Ficha de artista | «Pedir a Luna por WhatsApp» | «Hola, quiero a Luna (stripper) en Valencia el [fecha] a las [hora] en [localidad]. ¿Está disponible? Precio en web: 180 €.» | «Llamar · 699 51 30 32» |
| Ficha de vehículo/local | «Reservar el Discobus Rosa» | «Hola, quiero el Discobus Rosa 20 pax en Sevilla el [fecha] para [nº] personas.» | «Llamar» |
| Ficha de pack | «Reservar este pack» | «Hola, me interesa el pack Día y noche total en Sevilla para [nº] personas el [fecha].» | «Llamar» |
| Categoría en ciudad | «Ver precio para mi localidad» | «Hola, busco stripper en [localidad], Valencia, para el [fecha].» | «Llamar» |
| Ciudad sin oferta | «Buscamos para tu fecha» | «Hola, busco [categoría] en [ciudad] el [fecha].» | — |
| Mi Fiesta | «Enviar mi fiesta por WhatsApp» | Lista completa (§6.9) | «Compartir con el grupo» |
| 404 | «Escríbenos» | `MENSAJE_NO_ENCONTRADA` de core | «Llamar» |

`[fecha]`, `[hora]`, `[nº]` y `[localidad]` los rellena el mini-asistente; si el visitante no contesta, esa parte del mensaje desaparece. **Los mensajes compuestos pueden pasar de 200 caracteres** (el límite es solo para `mensajeWhatsapp` del config).

Fuera para siempre: «+ info», «Ver más», «CONTRATAR», «AÑADIR A MI FIESTA» en mayúsculas, «Acceder», «Te llamamos».

### 5.4 Precio

- Precio **de la ciudad elegida**, grande, con «IVA incluido». Sin ciudad elegida: «desde X €» (el mínimo de sus ciudades).
- Packs, restaurantes y barcos: **precio por persona** como cifra principal y el total para N personas al lado; un selector de nº de personas que solo recalcula en pantalla.
- Desplazamiento fuera de la capital: texto fijo junto al precio, «Fuera de [ciudad] se suma el desplazamiento: te lo confirmamos por WhatsApp» (sin mapa ni cálculo; tabla si el cliente la da).
- Si no hay cifra («Pendiente de calcular»): **«Consultar precio»** con botón de WhatsApp. Nunca una cifra inventada.
- Prueba con precios de 4 cifras («1.050,00 €») sin partir la línea.

---

## 6. Plantillas de página

Diseña cada una en **escritorio 1440 y móvil 390**, con el primer pantallazo cuidado (390 × 664: lo que se ve sin hacer scroll). Usa los datos de `muestra-claude-design.json`.

### 6.1 Cabecera y pie (todas las páginas)

- **Cabecera** (fija, 64 px escritorio / 56 móvil, fondo `--color-fondo` con filo de oro de 1 px abajo): logo, **chip de ciudad** «📍 Valencia · Cambiar» (o «Elige ciudad»), menú y, en escritorio, WhatsApp + «Llamar · 699 51 30 32». En móvil: logo, chip de ciudad y nada más (la barra hace el resto).
- **Menú escritorio:** «Servicios ▾» (megamenú de 4 grupos: *Espectáculos*: stripers, boys, gogós, animadores, bromas y actores · *Transporte*: discobús, limusinas · *Comer y salir*: restaurantes, restaurantes temáticos, discotecas, beach club · *Experiencias*: boat party, actividades, beauty party y spa, alojamientos), «Packs», «Tipos de fiesta ▾», «Ciudades», «Contacto». Cada grupo con miniatura.
- **Menú móvil:** pantalla completa (`MenuPopover` reestilado), selector de ciudad arriba, los 4 grupos y la pareja de CTAs.
- **Pie** en 4 columnas: servicios, tipos de fiesta y las guías de despedida por ciudad, contacto (teléfonos, email, horario), legales (`enlacesLegales` de core + «Condiciones de contratación» + «Configurar cookies»), redes y aviso «+18 · Algunos servicios son solo para mayores de edad». Contraste AA (nada de blanco sobre oro). Deja el hueco de la barra móvil.

### 6.2 Selector de ciudad

- Hoja inferior en móvil, panel en escritorio. Buscador con `label`, «Más pedidas» (6–8 chips), lista A–Z **solo con ciudades que tienen servicio**, y «Otra localidad → escríbenos» que abre WhatsApp.
- La ciudad elegida se recuerda (`localStorage`), **no cambia la URL**, filtra listados y cambia los precios mostrados.

### 6.3 Home `/`

1. **Hero** (foto o vídeo con póster de una fiesta real; `imagenesHero`): H1 «Tu despedida, resuelta en un WhatsApp» (alternativa: «Despedidas y fiestas en toda España, con el precio al momento»), subtítulo «Stripper o boy, cena, discobús, limusina, barco y noche: lo organizamos en tu ciudad.», dos selectores como navegación (¿Dónde? · ¿Qué celebráis?) + «Ver qué hay en mi ciudad», y la prueba social «★ 4,7/5 · +500 reseñas en Google». Todo visible sin scroll en móvil.
2. **«Elige por dónde empezar»:** las 15 categorías como tarjetas con foto y una línea (los 4 grupos del megamenú). Los +18 en su bloque.
3. **«Cómo funciona»** en 3 pasos: Elige ciudad y fecha → Mira el precio para tu ciudad → Confírmalo por WhatsApp.
4. **Packs destacados** de la ciudad elegida (Sevilla por defecto en la muestra), con precio por persona.
5. **«Por qué con nosotros»** (4 puntos sacados de la web actual): Lo organizamos todo · Presupuesto en minutos · El artista va a donde estéis · Trato personal.
6. **Reseñas de Google** (texto, sin estrellas inventadas ni marcado de reseñas).
7. **Asistente «Organiza tu fiesta»** (§6.10) y **FAQ** generales.
8. **CTA final** «Cuéntanos qué celebráis y te lo montamos».

### 6.4 Índice de categoría (ej.: Stripers)

H1 «Strippers para despedidas y fiestas» (la URL sigue diciendo `stripers`), subtítulo «Show de 15–20 min donde estéis: restaurante, casa, limusina o discobús.», chips de ciudad (filtran sin recargar), rejilla de tarjetas (2 columnas en móvil, 4 en escritorio), bloque común «Cómo es el show» (duración, fotos con el grupo, unos 30 min en total; texto actual), FAQ de la categoría y CTA. Categorías nacionales (alojamientos, gogós, bromas y actores, animadores): mensaje «Disponible en toda España» y tabla de precios por ciudad.

### 6.5 Categoría en ciudad (ej.: Stripers en Valencia)

Migas, H1 «Strippers en Valencia», subtítulo con cifras **calculadas** («4 disponibles · desde 180 €»), rejilla, «Completa la noche en Valencia» (packs y servicios de esa ciudad), localidades cercanas, un párrafo propio de la ciudad **solo si existe en los datos**, FAQ y CTA. **Estado vacío diseñado:** «Aún no tenemos strippers publicadas en Soria. Escríbenos y buscamos para tu fecha».

### 6.6 Ficha (la pieza más importante): artista, vehículo y local

Una sola plantilla con tres variantes. Ejemplo principal: **Luna** (11 fotos, Valencia 180 € y Castellón 250 €, 1'74 cm, española, 35 años, vestuario: Bailarina, Catwoman, Colegiala, Enfermera, Policía, Cabaret).

Orden en móvil:

1. **Galería** 4:5 con `scroll-snap`, contador «1/11» y visor a pantalla completa con todas las fotos sin recortar. Admite de **1 a 25 fotos**. Vídeo de YouTube, si lo hay, como miniatura con enlace «Ver su show en YouTube» (nunca iframe).
2. **H1** con el nombre + «Stripper en Valencia y Castellón» + botón Compartir.
3. **Caja de reserva** (en escritorio, columna lateral fija): precio de la ciudad elegida + «IVA incluido», mini-asistente de 3 preguntas con botones (fecha, franja horaria, ¿en la capital o en otro pueblo?) que enseña **la vista previa del mensaje** antes de abrir WhatsApp, botón principal, «Llamar», «+ Añadir a Mi Fiesta», nota de desplazamiento y la política de cancelación en un `<details>`.
4. **Ficha técnica** en `<dl>` o chips: altura, nacionalidad, edad, duración (15–20 min, unos 30 min en total). Cada campo aparece **solo si hay dato**.
5. **Vestuario a elegir** en chips (hasta 8) + «Dinos cuál prefieres al reservar».
6. **«Sobre Luna»:** su texto **literal**, un `<p>` por párrafo, sin la fecha «Publicado…» ni la meta description pegada delante.
7. **«Dónde y cuánto»:** tabla ciudad → precio (hasta 6 ciudades) con la ciudad elegida destacada.
8. **«Cómo reservar»** en 3 pasos + FAQ de la categoría.
9. **«Más strippers en Valencia»** (3–6 tarjetas) y los packs que la incluyen.

Variantes:
- **Vehículo** (discobús, limusina, barco): galería 3:2, chips de plazas y extras («hasta 20 plazas», «2000 W de sonido», «cava incluido»), duración, horarios. Ejemplos: Discobus Rosa 20 pax (Sevilla 250 €), Hummer Rosa 12 PAX.
- **Local** (restaurante, discoteca, beach club, alojamiento): precio por persona, zona, menú o qué incluye, y `MapaGoogle` con consentimiento. Ejemplos: Pilsen, Sensations.
- **Actividad** (paintball, gincana, tuppersex…): duración, mínimo de personas, qué incluye.

### 6.7 Packs: índice, packs de una ciudad y ficha de pack

- **Tarjeta de pack** 16:10: nombre partido en «nombre · qué incluye» (el título real es «Discobus Party | discobus + espectaculo»), iconos de lo que incluye, chip de precio por persona **de los datos** (nunca el de la foto).
- **Ficha de pack** (ej.: «Día y noche total», Sevilla, 105 €/persona, 630 € el total de 6): precio por persona y mínimo arriba, **«Incluye» como línea de tiempo** (paseo en barco 90 min → limusina o discobús 1 h → cena en sala con animaciones y espectáculo), horarios legibles, «Elige tu espectáculo» con enlaces a las fichas de esa ciudad, restaurantes a elegir, galería con contador (15 fotos) y CTA. Prueba con el título largo «premium | Cena + discobus o limusina + espectáculo + reservado vip disco».

### 6.8 Tipos de fiesta y guías de ciudad

- **Tipo de fiesta** (`/es/fiestas/cumpleanos`, despedida mixta, cenas de empresa, y los índices de despedida de soltera y soltero): H1 del tipo, categorías y packs que encajan, texto actual, FAQ y CTA. **Cumpleaños en registro de día** (§4.4).
- **Guía de ciudad** (`/es/despedidas-de-soltera/sevilla` y las otras 9): plantilla para **texto largo** existente: índice lateral en escritorio, H2, tablas de precios por persona, FAQ en `<details>`, y bloques de las categorías y packs de esa ciudad.

### 6.9 Mi Fiesta (sin carrito)

Página `/es/mifiesta` y contador en la cabecera. Lista editable de lo añadido (foto, nombre, ciudad, precio), fecha, nº de personas, **total orientativo** y precio por persona, y un solo botón «Enviar mi fiesta por WhatsApp» con **vista previa del mensaje**:

```
Hola, quiero organizar mi fiesta:
· Despedida de soltera en Sevilla, sábado 14 de marzo, 10 personas
· Pack Discobus Party (48,50 €/persona)
· Bea, stripper (180 €)
Total orientativo: 665 €. ¿Me confirmáis disponibilidad?
```

Segundo botón «Compartir con el grupo» (enlace con la lista en la URL, sin registro). Estado vacío útil: «Tu fiesta está vacía» + packs de la ciudad + asistente.

### 6.10 Asistente «Organiza tu fiesta» (sustituye a `/es/asistente`)

Componente cliente con aspecto de chat, 4 pasos con botones: ¿Dónde? (ciudad) → ¿Qué celebráis? → ¿Cuántos sois? → ¿Qué os apetece? (multiselección de categorías). Barra de progreso. Al final: packs y fichas filtrados de esa ciudad y «Pedir propuesta por WhatsApp» con el mensaje compuesto. Sin teclado numérico propio ni campos de texto (salvo el pueblo). Primera línea de las categorías +18: «Confirmo que todos somos mayores de edad».

### 6.11 Contacto, legales y 404

- **Contacto:** pareja grande de CTAs arriba, teléfonos como `BotonLlamada`, email, horario y `MapaGoogle`. Sin formulario.
- **Legales:** las de core (el `<h1>` lo pone core) + página «Condiciones de contratación» (texto del cliente, pendiente).
- **404:** con su diseño, enlaces a home, servicios y contacto y la pareja de CTAs.

---

## 7. Componentes que hay que entregar, con todos sus estados

Estados: reposo, hover, foco visible, pulsado; y con datos: sin precio, sin foto válida, nombre largo, 1 elemento, 2 elementos, 25 fotos.

- Tarjeta de artista 4:5 (foto, nombre, ciudad, «desde X €», toda la tarjeta enlaza; botón «+ Mi Fiesta» opcional).
- Tarjeta de pack 16:10 y tarjeta de vehículo o local 3:2 (con chips de plazas o zona).
- Selector de ciudad (chip + hoja).
- Megamenú y menú móvil.
- Barra móvil de 3 botones (y la variante de ficha con precio).
- Galería + visor (pieza nueva del registro: `Galeria` + `Lightbox`).
- Caja de reserva con mini-asistente y vista previa del mensaje.
- Tabla «Dónde y cuánto».
- Línea de tiempo «Incluye» (packs).
- Asistente «Organiza tu fiesta».
- Mi Fiesta (lista, total, vista previa).
- FAQ (`<details name>` del registro, reestilado).
- Aviso de cookies compacto (`AvisoCookies` de core reestilado: barra inferior ≤ 30 % de la pantalla, «Rechazar» y «Aceptar» del mismo tamaño, nunca encima de la barra de contacto).
- Imagen Open Graph 1200×630 por ficha, pack y ciudad (portada + nombre + ciudad + precio): se ve al compartir en el grupo de WhatsApp.

---

## 8. Copy

- Tono cercano, alegre y con seguridad; tuteo; sin dobles sentidos. Frases cortas.
- **Ortografía:** «stripper» en todos los textos (la URL sigue siendo `stripers`), «gogó», «discobús» en texto (URL `disco-bus`), «vatios».
- Titulares por categoría (H1 / subtítulo): Strippers para despedidas y fiestas · Boys para despedidas de soltera · Discobús: la discoteca que os lleva de fiesta · Alquiler de limusinas para despedidas y eventos · Restaurantes para despedidas con reservado · Boat party: vuestra fiesta en el mar · Actividades para despedidas · Beauty party y spa · Packs para despedidas: todo incluido, desde X €/persona.
- Los textos de las fichas son **datos**: van literales. El copy nuevo solo va **alrededor** (intros, bloques comunes, CTAs, FAQ).
- Ninguna cifra que no esté en los datos (años, reseñas, precios, «fotos reales», tiempos de respuesta): si no consta, el bloque no sale.

---

## 9. Datos (para que el diseño sea implementable)

El `site.config.ts` de kit se queda como está (negocio, contacto, legales, SEO, analítica, mapa). El catálogo va en archivos aparte validados con Zod:

- `ciudades[]`: `slug`, `nombre`, `provincia`, `alias`, `intro?`, `guiaDespedidaSoltera?`, `guiaDespedidaSoltero?`.
- `categorias[]`: `slug`, `nombre`, `grupo` (espectaculos · transporte · comer-y-salir · experiencias), `tipoFicha` (artista · vehiculo · local · actividad · servicio), `alcance` (por-ciudad · nacional), `intro`, `banner`, `preguntas`, `mas18`.
- `fichas[]`: `id`, `categorias`, `slug`, `nombre`, `resumen`, `contenido` (párrafos literales), `duracion?`, `atributos` (`altura?`, `nacionalidad?`, `edad?`, `vestuario?`, `plazas?`, `zona?`…), `imagenes[]` (todas, en orden, con `alt`), `portada?`, `videos[]`, `disponibilidad[]` = `{ ciudad, precio?: { importe, modo: total | por-persona }, precioTexto? }`, `urlsAntiguas[]`.
- `packs[]`: lo mismo + `incluye[]` (con enlace opcional a ficha), `precioPorPersona` por ciudad, `minimoPersonas?`.
- `tiposFiesta[]`: `slug`, `titulo`, `contenido`, `categoriasDestacadas`, `packsDestacados`, `preguntas`.

Volumen real: 40 stripers, 44 boys, 2 gogós, 3 animadores, 1 broma/actor, 9 discobuses, 46 limusinas, 37 restaurantes, 9 restaurantes temáticos, 20 discotecas, 8 beach clubs, 27 barcos, 53 actividades, 7 beauty party, 1 alojamiento, 30 packs; unas 60 ciudades con precio.

**Componentes cliente:** reciben los datos como props y solo importan **tipos** del catálogo y del config (si importan valores, meten zod en el navegador: ~300 KB).

---

## 10. URL y SEO (D1)

- **Se conservan las URL actuales** para no perder 25 años de posicionamiento: `/es/servicios/<categoria>`, `/es/servicios/<categoria>/<ciudad>`, `/es/servicios/<categoria>/<ciudad>/<ficha>`, `/es/packs/packs-despedidas[/<ciudad>[/<pack>]]`, `/es/fiestas/<tipo>`, `/es/despedidas-de-soltera[/<ciudad>]`, `/es/despedidas-de-soltero[/<ciudad>]`, `/es/web/contactar`. Legales con las rutas de kit (`/aviso-legal`, `/privacidad`, `/cookies`).
- **Una página por ficha**: la de su ciudad canónica (la que la web ya declara). Las copias en otras ciudades redirigen con 301 a esa; su precio aparece en la tabla «Dónde y cuánto».
- Página categoría × ciudad solo si hay fichas propias (2+ indexable; 1 con `noindex`; 0, redirige a la categoría).
- `/es/asistente/*` (390 páginas finas) y las categorías duplicadas redirigen a la guía o categoría equivalente.
- Un solo `<h1>` por página; migas visibles con `BreadcrumbList`; titles con plantilla («Luna, stripper en Valencia · desde 180 € | Martín Espectáculos»).
- Valoración de Google como texto con enlace; **nunca** `aggregateRating` ni estrellas por artista.

---

## 11. Accesibilidad, rendimiento y legal

- Contraste AA en todo; foco visible; objetivos ≥ 44 px (también los puntos de la galería); campos ≥ 16 px; `alt` en todas las fotos («Luna, stripper en Valencia, con vestuario de cabaret»); nada imprescindible solo en hover.
- **Aviso +18 no bloqueante** (pie, fichas +18 y primera pregunta del asistente). Nada de intersticial que tape el contenido.
- LCP ≤ 2,5 s en 4G; fotos con proporción fija (CLS 0); `next/image` AVIF/WebP; 2 familias tipográficas con `next/font`; carruseles con CSS `scroll-snap`, sin librería; ningún script de terceros al cargar.
- Sin iframes ni scripts de terceros sin consentimiento (regla de kit): YouTube como miniatura con enlace; mapa con `MapaGoogle` de core.
- Imágenes de IA nunca en fichas; como mucho en banners de categoría.

---

## 12. Decisiones pendientes de Ysst (opción recomendada en negrita)

| | Decisión | Opciones |
|---|---|---|
| D1 | URL | **Conservar las actuales + 301 solo de las copias** · rutas cortas nuevas (`/stripers/luna`) con ~2.070 redirecciones |
| D2 | Reserva | **WhatsApp + enlace de pago (Bizum/Redsys) que envía el gestor al confirmar** · enlace fijo «Pagar señal» por servicio · mantener carrito con pago online (fuera de kit) |
| D3 | Barra móvil | **[Menú] [WhatsApp] [Llamar]** · [WhatsApp] [Llamar] |
| D5 | Analítica | **Vercel Analytics sin cookies (kit)** · mantener Google Analytics/Ads (hace falta ampliar el aviso de cookies de core) |

---

## 13. Qué entregar

1. Ficha de tokens (con los colores actuales), comparativa «antes / después» de la home y la ficha de artista para comprobar que se reconoce la marca, y ficha de estilo fotográfico (registros noche/día).
2. Pantallas en 1440 y 390: home, índice de categoría (Stripers), categoría en ciudad (Stripers en Valencia), ficha de artista (Luna) y la de un boy (Dante), ficha de vehículo (Discobus Rosa 20 pax, Sevilla), ficha de local (Pilsen), índice de packs, ficha de pack (Día y noche total), tipo de fiesta Cumpleaños (registro de día), guía de ciudad (despedida de soltera en Sevilla), Mi Fiesta (vacía y con 3 elementos), asistente (los 4 pasos y el resultado), contacto y 404.
3. Todos los componentes del §7 con sus estados.
4. Mapa de CTAs (qué botón, dónde, con qué mensaje).
5. Lista de piezas del registro que se reestilan y de las nuevas (`Galeria`, `Lightbox`, caja de reserva, tabla de precios, línea de tiempo, selector de ciudad).

**Pruebas con datos extremos:** pack con el título largo de §6.7, una ciudad con 1 tarjeta, una artista con 1 foto y otra con 25, un precio de 4 cifras, una ficha sin atributos, una categoría nacional y una ciudad sin oferta.
