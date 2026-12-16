# 05 · Experiencia móvil y comunicación por WhatsApp

Revisión del 16/12/2026. Fuentes: las 18 capturas móviles (390 px) de `analisis/capturas/`, el inventario y pruebas en vivo con Playwright (Chromium emulando un iPhone 13, 390 × 664 de ventana útil) en `/`, `/es/servicios/stripers`, `/es/servicios/stripers/valencia`, `/es/servicios/stripers/valencia/luna`, `/es/packs/packs-despedidas/sevilla/basic`, `/es/asistente` y `/es/mifiesta`. No se envió ningún mensaje ni formulario, y tampoco se aceptaron cookies: en todas las pruebas se pulsó «Rechazar opcionales», que es lo que hará buena parte del tráfico.

---

## 1. Resumen en 6 puntos

1. **El botón de WhatsApp no abre WhatsApp si el visitante rechaza las cookies.** El flotante es el SDK de un tercero (WidgetWhats, cuenta 18222, `s.widgetwhats.com/wwwa.js`) y necesita el permiso «Contenido externo opcional». Sin ese permiso, al tocar «WhatsApp» se abre el panel «CONFIGURAR COOKIES». En ninguna página hay un enlace `wa.me/<número>` directo: en las 2.073 URL rastreadas (`pages.json.gz`) no aparece ninguno. El código lo deja escrito: «Plan 20: sin bloque auxiliar de contacto» (`cookies_publico.js`). **Impacto alto:** es el canal principal del negocio y hoy depende del consentimiento.
2. **El aviso de cookies ocupa 412 de los 664 px visibles (62 %)** en la primera visita a todas las páginas (`SECTION#me-cookie-banner`, 366 × 412). Una persona que llega desde el grupo de WhatsApp ve primero un bloque de texto legal, no la artista.
3. **La ficha de una artista no se comparte bien en WhatsApp.** En `/es/servicios/stripers/valencia/luna` el `og:title` es solo «Luna» y el `og:image` es la última foto del carrusel en miniatura de 400 × 400 (`…valencia-deniap.jpeg`). El texto de «Compartir → WhatsApp» es `Luna\nhttps://…`, sin ciudad, servicio, precio ni gancho. `/es/asistente` y `/es/mifiesta` no tienen ninguna etiqueta Open Graph.
4. **Las fotos se ven en miniatura.** La galería muestra versiones `…p.jpeg` de 400 × 400 px a 320 px CSS: en una pantalla de 3x se ven borrosas. El original existe y es vertical: `…valencia-denia.jpeg` mide 1230 × 1496 px (650 KB). Todas las imágenes tienen `alt=""`.
5. **El precio está al final de la ficha y depende de un formulario con un desplegable de 271 localidades.** En la ficha de Luna, el precio (180,00 €) aparece hacia los 1.900 px, después de la galería, el texto, el vestuario y los atributos. Le sigue un `select` `frm_localidad` con 271 municipios de la provincia (Ademuz, Ador, Agullent…) y un campo de fecha de 14 px, que en iOS hace zoom al tocarlo.
6. **Hay 49 controles táctiles por debajo de 44 × 44 px solo en la ficha de Luna**: los botones de compartir (32 × 44), los enlaces del pie (21 px de alto), los teléfonos del pie (`tel:699513032`, 89 × 21), los puntos del carrusel (24 × 20) y el campo de fecha (100 × 32).

---

## 2. Estado actual en móvil, página a página

### 2.1 Comunes a todas las páginas
| Elemento | Medición / evidencia | Problema | Impacto |
|---|---|---|---|
| Cabecera fija | 390 × 63 px (53 px compacta); logo 104 × 42 y tres iconos de 44 × 44: carrito «Ver Mi fiesta», usuario y menú | Carrito y usuario ocupan sitio con conceptos de e-commerce que en la web nueva desaparecen. No hay botón de llamar ni de WhatsApp en la cabecera | Medio |
| Flotante «WhatsApp» | `BUTTON#me-widget-request`, 116 × 53, en (262, 599): esquina inferior derecha | Solo funciona con el permiso de contenido externo (ver §1). Tapa contenido: el texto de la ficha («Años de experiencia destacan en ella…»), la cabecera «Packs disponibles» del asistente, el botón «AÑADIR MÁS A MI FIESTA» de `/es/mifiesta`, el captcha de `/contactar` y la lista de sugerencias del buscador «Dónde» (captura en vivo `h-donde.png`) | **Alto** |
| Aviso de cookies | 412 px de alto. Tres botones («Aceptar todas», «Rechazar opcionales», «Configurar») y dos párrafos sobre Google Analytics y Ads | Tapa el primer pantallazo. El texto es correcto, pero en móvil es demasiado largo | Alto |
| Menú hamburguesa | Desplegable de una columna: HOME, SERVICIOS ▾, FIESTAS ▾, CONTACTAR (este último con 23 px de alto). Se solapa con el hero sin fondo propio | Los 15 servicios quedan escondidos en un segundo nivel. No hay ciudad ni contacto directo en el menú | Medio |
| Pie | Unos 1.000 px de listas en mayúsculas (15 servicios, 5 tipos de fiesta), formulario «Te llamamos» (campo de 14 px y botón «ENVIAR»), logos de Redsys, tarjetas y Bizum | Largo y con objetivos de toque de 21 px. Los teléfonos solo están aquí | Medio |
| Rendimiento | TTFB de 0,36 a 1,5 s; LCP aproximado de 1,7 a 2,9 s en la red del entorno. Peso transferido: home 1,45 MB (900 KB de imágenes), ficha de pack 1,38 MB (menús de restaurante en JPG de 110–140 KB), asistente 1,86 MB (1,5 MB de imágenes), ficha de striper 0,6 MB. Solo CSS: 157–350 KB | Aceptable en 4G, mejorable. El hero de la home es un JPG de 191 KB (`Diapo_1_20200507194535.jpg`) pintado como fondo de sección, no como `<img>` con prioridad | Medio |

### 2.2 Home (`/`) — captura `01-home-movil-pantalla.jpg`
- **Primer pantallazo (sin cookies):** «+25 años organizando tus fiestas en toda España», las estrellas, «4,7/5,0 y +500 reseñas en Google» (en dorado sobre la foto, con poco contraste en «en Google») y un buscador de dos campos («Dónde» / «Qué buscas») con el botón «Buscar». El buscador es la mejor idea de la página.
- El campo «Dónde» autocompleta contra **todos los municipios de España**. Al escribir «Val» sale primero «Val — Pontevedra» y después «Valencia — Valencia», «Valladolid», «Vales — Lugo»… No se prioriza dónde hay servicio. La lista queda en parte tapada por el flotante.
- La página mide 11.277 px: 15 tarjetas de servicio a ancho completo (unos 370 px cada una) antes de llegar a los packs. Para encontrar «Discotecas» o «Gogos» hay que bajar unos 5.000 px.

### 2.3 Índice de categoría (`/es/servicios/stripers`) — `02-stripers-indice-movil*.jpg`
- Primer pantallazo: título, «¿Te las vas a perder…? Las mejores stripers de España están aquí.» y la caja «Elige ciudad». Al abrirla salen un campo «Escribe una ciudad» y una lista de enlaces de 36 px de alto (33 ciudades visibles más «Ver más» hasta 46).
- Debajo, 10 artistas mezcladas de varias ciudades (Bea · Sevilla, Anastasia · Madrid, Rosa · Toledo…) en tarjetas a ancho completo de unos 410 px, sin precio. Después, un bloque de texto centrado de unos 1.500 px, difícil de leer en móvil.

### 2.4 Ciudad de una categoría (`/es/servicios/stripers/valencia`) — `03-*`
- Primer pantallazo: «STRIPERS EN VALENCIA» y la primera artista (Luna) a ancho completo, con «+ info». **No se ve precio, duración ni ningún botón de contacto.** Para ver 5 artistas hay que bajar 5 pantallas.
- El `og:description` promete «precio al instante… en tan sólo 2 minutos», pero el listado no enseña ningún precio.

### 2.5 Ficha de artista (`/es/servicios/stripers/valencia/luna`) — `04-*` y prueba en vivo
Orden actual en móvil: cabecera con foto (unos 180 px) → carrusel cuadrado de 11 fotos con 11 puntos → nombre → subtítulo → descripción → duración («15m a 20m», «30m aproximadamente») → VESTUARIO (6 líneas) → ALTURA → NACIONALIDAD → EDAD → **precio, unos 1.900 px más abajo** → formulario de fecha, hora (48 opciones), localidad (271 opciones) y el texto «Desplazamiento calculado: 0 km.» → «AÑADIR A MI FIESTA» → «VER MÁS STRIPERS DE VALENCIA» → «Comparte:» con 7 iconos de 32 px.
- Lo que funciona: toda la información que el cliente necesita está en la ficha. **Hay que conservarla íntegra** (requisito de Ysst): nombre, subtítulo, texto, vestuario, altura, nacionalidad, edad, duración, ciudades, precio por ciudad y las 11 fotos.
- Lo que falla en móvil: el precio llega tarde; la galería es cuadrada y en miniatura sobre originales verticales; la decisión («¿la reservamos?») pasa por un carrito y no por WhatsApp; y los atributos ocupan unos 800 px en vertical cuando caben en 4 «chips» de una línea.

### 2.6 Ficha de pack (`/es/packs/packs-despedidas/sevilla/basic` y la de «Día y noche total») — `10-*`
- El carrusel tiene 14 puntos que ocupan dos líneas. «INCLUYE» aparece en una etiqueta fucsia, seguido de una lista larga con horarios («11'30h a 13'00h - 16'30h a 18'00h…»).
- Precio total y por persona: «1050,00 € · Por persona: 105,00 €», con un selector «Participantes». **Es el dato que más se comenta en un grupo** («sale a 105 € por cabeza»), y hoy solo aparece tras unos 2.000 px de scroll.

### 2.7 Asistente (`/es/asistente`) — `11-*`
- Formulario de 5 campos: Ciudad, Fecha, Tipo de fiesta, Participantes y Presupuesto por persona, con un teclado numérico propio dibujado en la página («C 0 , 7 8 9…»). Después, un listado larguísimo: la página mide 18.993 px y pesa 1,86 MB. Mezcla packs, boys, discobus, limusinas, alojamientos y restaurantes, todos con precio.
- Es el mejor «buscador por presupuesto» del sitio, pero en móvil se convierte en un catálogo infinito sin filtros ni anclas.

### 2.8 Mi Fiesta (`/es/mifiesta`) — `14-*`
- Vacío: «No has añadido ningún servicio a tu fiesta.» y un botón tapado a medias por el flotante. No tiene Open Graph ni forma de compartir la selección. Aquí falta justo lo que más pide este público: **mandar «nuestra fiesta» al grupo para votarla.**

### 2.9 Contactar — `15-*`
- El formulario (Nombre, Correo, Teléfono, Comentario) tiene campos de unos 25 px de alto con el texto en cursiva y depende de reCAPTCHA. Solo muestra un teléfono (699 51 30 32); el pie muestra dos (699 51 30 32 y 615 82 78 61). No hay botón de WhatsApp directo.

### 2.10 Compartir (hoy)
`compartir.js` genera estos enlaces: `navigator.share` («Compartir…»), correo, `https://wa.me/?text=<title>\n<url>`, Facebook, X, Pinterest y «Copiar enlace». Es correcto técnicamente y no carga SDKs, pero:
- el texto es el `<title>` sin más («Luna»; en la home, «Empresa de organización de eventos en España | Martin Espectáculos»);
- son 7 iconos de 32 px al final de la página, donde casi nadie llega;
- la imagen de vista previa de las páginas de ciudad e índice es siempre el logo (`compartir-logo-dorado-20261031.png`, 1200 × 630). Al compartir «Stripers Valencia» en el grupo sale el logo, no las artistas.

---

## 3. Propuestas

### 3.1 Barra móvil fija — **impacto alto**
Las reglas de kit (`AGENTS.md` §7 y §10) dan dos opciones: **Llamar | WhatsApp** (urgencias y obra técnica), **WhatsApp | Llamar** (proyecto) y la combinada **Menú | Llamar | WhatsApp**, aprobada solo para urgencias.

Este negocio no es urgencias (nadie contrata un discobus en 5 minutos), pero tampoco es una pyme de 6 páginas. Es un catálogo nacional que se recorre en móvil y donde el menú pesa mucho.

**Recomendación (a confirmar por Ysst, porque sale de la regla de kit):** barra combinada de 3 huecos y **WhatsApp como botón principal**:

`[☰ Menú / Ciudad] [📞 Llamar] [WhatsApp — principal, más ancho y con el color de marca]`

Por qué:
- La decisión se toma en grupo y por escrito: el cliente reenvía lo que le contesta Martín. WhatsApp es el canal natural y el que menos fricción tiene.
- Con 15 servicios y 46 ciudades solo en stripers, el menú tiene que estar al alcance del pulgar. El primer hueco puede abrir un panel con «Tu ciudad: Valencia · Cambiar» arriba y los servicios debajo.
- Así desaparecen la cabecera con carrito y usuario y el flotante que tapa contenido (§2.1).
- Si Ysst prefiere no salir de la regla de kit: **WhatsApp | Llamar** (la de tipo proyecto), con el menú en la cabecera.

Reglas de la barra:
- 56–64 px de alto más `env(safe-area-inset-bottom)`; objetivos ≥ 48 px; `padding-bottom` en el `<body>` para no tapar nada; oculta solo cuando el teclado está abierto.
- **WhatsApp con `wa.me/<número>` directo, siempre**, con `BotonWhatsApp` y `LogoWhatsApp` de core. **Sin SDK de terceros y sin depender de cookies**: un enlace no instala nada y no necesita consentimiento (decisión de kit en §7: «Nada de iframes ni scripts de terceros sin consentimiento»). Esto arregla de raíz el problema nº 1.
- Llamar con `BotonLlamada`. **Pregunta para el cliente:** ¿qué número va en la barra (699 51 30 32 o 615 82 78 61)? ¿Son el mismo WhatsApp?

### 3.2 Primer pantallazo ideal por tipo de página — **impacto alto**
Supuesto: 390 × 664 útiles, barra inferior de 64 px y aviso de cookies compacto (§3.8).

| Página | Qué debe verse sin hacer scroll |
|---|---|
| **Home** | Una frase de valor («Despedidas y fiestas en 40+ ciudades desde 2000», con cifras a confirmar), la valoración «4,7 · +500 reseñas en Google» como texto legible y enlazada a la ficha, **un selector «¿Dónde lo celebráis?»** a ancho completo y 4–6 chips de servicio con icono (Stripers, Boys, Packs, Discobus, Limusinas, Más…), con scroll horizontal. Nada de bloques de 370 px por servicio |
| **Tipo de fiesta** (despedida de soltera, cumpleaños…) | Título con la ciudad, si la hay, «Cambiar ciudad», 3 packs destacados en carrusel horizontal con precio por persona y el chip «Arma la tuya por WhatsApp» |
| **Categoría · ciudad** (stripers en Valencia) | Título «Stripers en Valencia · N artistas», el chip de ciudad para cambiarla, una línea de condiciones (duración del show, desplazamiento incluido o no: a confirmar) y una **rejilla de 2 columnas** con foto vertical 4:5, nombre y **«desde X €»**. Se ven 4 artistas en lugar de media |
| **Ficha de artista** | Foto principal 4:5 a ancho completo (unos 60 % de la pantalla), el contador «1/11», nombre, chips «35 años · 1,74 m · Española · 15–20 min» y **precio en Valencia: 180 €** con la nota «+ desplazamiento fuera de Valencia» (texto a confirmar). La barra muestra «Pedir a Luna por WhatsApp» |
| **Ficha de pack** | Foto, nombre, **«105 €/persona · mínimo 10»** (datos del pack actual), las 3 primeras líneas de «Incluye» y «Ver todo» |
| **Mi Fiesta / «Tu plan»** | La lista de lo elegido con su precio y total, **«Enviar al grupo»** y «Reservar por WhatsApp» |

### 3.3 Flujo «Elige ciudad» en móvil — **impacto alto**
Hoy conviven tres selectores distintos: «Dónde» de la home (todos los municipios de España), «Elige ciudad» de cada índice (46 enlaces) y el desplegable `frm_localidad` de la ficha (271 municipios de Valencia).

Propuesta:
1. **Un solo selector**, en una hoja inferior (*bottom sheet*) a pantalla casi completa: campo de búsqueda con `font-size ≥ 16px` (para que iOS no haga zoom), «Ciudades más pedidas» arriba (Sevilla, Madrid, Valencia, Málaga, Barcelona, Cádiz…; el orden lo confirma el cliente) y debajo la lista A–Z **solo de ciudades con servicio**. Cada fila mide 48 px y muestra un contador («Valencia · 12 servicios»).
2. **Recordar la ciudad** (en `localStorage`, que es una preferencia del servicio y no necesita consentimiento) y mostrarla como chip en la cabecera o en el panel del menú: «📍 Valencia · Cambiar». Todos los enlaces del catálogo llevan entonces a la versión de esa ciudad.
3. **¿Mi pueblo no aparece?** Las 271 localidades (y el recargo por kilómetros calculado con Google Maps) se sustituyen por una pregunta en el asistente de WhatsApp: «¿En qué localidad es?». El mensaje sale con el municipio escrito y Martín contesta con el precio final. Si el cliente quiere seguir mostrando el recargo en la web, hace falta su tabla de recargos (pregunta).
4. URL de ciudad estable y compartible (`/stripers/valencia`), que es además la página de SEO.

### 3.4 Galería de fotos de artista — **impacto alto** (requisito: ninguna foto se pierde)
- Usar los **originales verticales** (p. ej. 1230 × 1496) con `next/image`, AVIF/WebP y `sizes="100vw"`, en proporción **4:5**, no en cuadrado. Hoy se pintan miniaturas de 400 px recortadas.
- Carrusel con **scroll-snap nativo** (sin librería) y deslizamiento 1:1, contador «3/11» en lugar de 11–14 puntos, y una tira de miniaturas debajo con scroll horizontal. Al tocar una foto se abre un visor a pantalla completa (deslizar entre fotos, deslizar hacia abajo para cerrar). Solo la primera foto se carga con prioridad; el resto en diferido.
- `alt` descriptivo y profesional por foto, generado desde los datos: «Luna, artista en Valencia, foto 3 de 11». Hoy todos están vacíos.
- Vídeos (el inventario tiene un campo «Vídeos YouTube»): miniatura con enlace a YouTube, nunca un iframe cargado de inicio (regla de kit).
- Al ser contenido +18, que la primera foto de cada ficha (la que sale en Open Graph y en los listados) sea **la más «compartible»**. Elegirla es criterio del cliente (pregunta), porque la vista previa se verá en grupos de WhatsApp.

### 3.5 Compartir una ficha o una fiesta en el grupo — **impacto alto**
Es el mecanismo de crecimiento de este negocio: una persona del grupo propone y el resto vota.

**Open Graph por página**, generado en el servidor:
| Página | `og:title` | `og:description` | `og:image` |
|---|---|---|---|
| Ficha de artista | «Luna · Striper en Valencia · 180 €» | «Show de 15–20 min · Bailarina, Catwoman, Colegiala… · 35 años · 1,74 m» | Imagen 1200 × 630 generada (`opengraph-image.tsx`): foto principal recortada, nombre, ciudad y precio sobre la franja de marca |
| Categoría · ciudad | «Stripers en Valencia · N artistas desde X €» | La línea de condiciones | Mosaico de 3–4 fotos principales |
| Pack | «Día y noche total · Sevilla · 105 €/persona» | Las 3 primeras líneas de «Incluye» | Foto del pack con el precio |
| «Nuestra fiesta» (Mi Fiesta) | «La despedida de Ana · Sevilla · 3 planes» | «Discobus + cena + show · aprox. X €/persona» | Collage |

**Botón «Compartir» visible**, no al pie: icono en la cabecera de la ficha y botón secundario junto al precio. Usa `navigator.share` cuando existe y, si no, `wa.me/?text=` con el texto completo. Texto propuesto:

> 👀 Mirad esta para la despe: *Luna* — striper en Valencia, show de 15–20 min, 180 €.
> https://…/stripers/valencia/luna
> ¿La pedimos? 🔥/👎

**«Nuestra fiesta» compartible (sustituye a Mi Fiesta):**
- Lista sin registro ni carrito. Se guarda en `localStorage` y se codifica en la URL (`/plan?i=stripers/valencia/luna,discobus/sevilla/rosa-20`) para que **el enlace reconstruya el plan en el móvil de otra persona**.
- Dos acciones: «Enviar al grupo» (`navigator.share` con el texto del plan y la URL) y «Reservar por WhatsApp» (`wa.me/<número>` con el plan desglosado; plantilla en §3.6).
- Sin backend ni datos personales, en línea con la decisión de kit de no usar formularios.

### 3.6 Plantillas de mensajes precargados — **impacto alto**
Todas con `BotonWhatsApp` y `mensaje`. Variables entre llaves; el mensaje se queda en menos de 200 caracteres cuando puede (límite de `mensajeWhatsapp` en el contrato de kit) y siempre lleva la URL para que Martín sepa desde dónde llega el contacto. La persona revisa el mensaje en WhatsApp antes de enviarlo.

| Página / servicio | Mensaje |
|---|---|
| General (barra en home y legales) | «Hola Martín 👋 Estoy organizando una {tipoFiesta?} en {ciudad?}. ¿Me ayudáis?» |
| Categoría · ciudad | «Hola, busco {servicio} en {ciudad} para el {fecha?}. ¿Qué tenéis disponible?» |
| **Striper / boy / gogó** | «Hola, me interesa *{nombre}* ({servicio} en {ciudad}, {precio}). Es para el {fecha} sobre las {hora} en {localidad}. ¿Está disponible? {url}» |
| Discobus / limusina | «Hola, quiero el *{vehículo}* ({plazas} plazas) en {ciudad} para el {fecha}. Somos {personas}. ¿Disponibilidad y recorrido? {url}» |
| Restaurante | «Hola, nos interesa *{restaurante}* ({ciudad}) con el menú de {precioMenu?}. Somos {personas}, el {fecha}. {url}» |
| Pack | «Hola, queremos el pack *{pack}* en {ciudad} ({precioPersona}/persona). Somos {personas}, el {fecha}. ¿Qué día tenéis libre? {url}» |
| Boat party / beach club / discoteca | «Hola, queremos *{nombre}* en {ciudad} el {fecha} para {personas}. ¿Entradas o reservado? {url}» |
| Actividades / beauty party | «Hola, nos interesa *{actividad}* en {ciudad} para {personas} el {fecha}. ¿Horarios? {url}» |
| Bromas / actores / animadores | «Hola, queremos *{nombre}* para una {tipoFiesta} en {ciudad}. Te cuento la idea: … {url}» |
| «Nuestra fiesta» | «Hola Martín, este es nuestro plan para la {tipoFiesta} en {ciudad} el {fecha} ({personas} personas):\n• {item1} — {precio1}\n• {item2} — {precio2}\nTotal aprox.: {total}\n{urlPlan}» |
| No encontrada (404) | `MENSAJE_NO_ENCONTRADA` de core |

**Asistente de WhatsApp** (pieza de kit: 2–3 preguntas con botones que solo componen el mensaje), en la ficha y en «Tu plan»: ① ¿Qué día? (fecha nativa, 16 px) ② ¿Cuántos sois? (chips 1–10 · 11–20 · 20+) ③ ¿Dónde? (ciudad recordada, más «otra localidad» con campo libre). Sustituye al formulario actual de fecha, hora y localidad con cálculo de kilómetros.

Si se mantiene la medición, el clic en `wa.me` y en `tel:` se cuenta con `<Analitica>` de core (eventos `whatsapp_click` y `phone_click`), sin SDK de terceros.

### 3.7 Horario y tiempo de respuesta — **impacto medio**
- La web no dice cuándo se contesta. Propuesta: línea fija bajo el botón de WhatsApp de la ficha y en «Tu plan»: «Respondemos por WhatsApp en {X} min · {horario}». Horario estructurado (`contacto.horario` de kit, `formatearHorario`). **Todo a confirmar con el cliente; no hay ningún dato en la web.**
- Fuera de horario: «Déjanos el mensaje y te respondemos a partir de las {hora}». Se calcula en el cliente con la hora del dispositivo, sin servidor.
- Aviso de antelación en fichas de artista y vehículos, a partir del texto actual del índice de stripers («Aconsejamos… llamar con antelación, sobre todo si es para una localidad más alejada»): «Fines de semana: reserva con antelación» (plazo a confirmar).

### 3.8 Cookies y consentimiento en móvil — **impacto alto**
- Con WhatsApp por enlace directo y sin WidgetWhats, Google Analytics o Google Ads, la web nueva podría usar **solo Vercel Web Analytics (sin cookies)**. En ese caso no hace falta banner, salvo por el mapa de Google de core.
- Si el cliente necesita Google Ads o GA4, que es probable porque hoy los usa (pregunta), el aviso tiene que ser **una barra inferior compacta** (≤ 30 % de la pantalla, unos 3 líneas): «Rechazar» y «Aceptar» del mismo tamaño y «Configurar» como enlace. Nunca debe bloquear el botón de WhatsApp. Es el patrón de `AvisoCookies` de core; habría que ampliarlo para Ads.

### 3.9 Detalles de interacción móvil — **impacto medio**
- Todos los campos con `font-size ≥ 16px` (hoy `Cart_fecha` y `frmTelefono` tienen 14 px y provocan zoom en iOS).
- Objetivos de toque ≥ 44 × 44 px, también en el pie y en compartir (hoy, 49 controles por debajo en la ficha).
- `100dvh` y `safe-area` en la barra y en las hojas inferiores; `touch-action: manipulation`; nada de *hover* pegajoso en las tarjetas («+ info» es hoy un efecto de *hover*).
- Tarjetas enteras como enlace (hoy el área es «+ info» o la foto). Quitar «+ info» y poner precio y CTA en la tarjeta.
- Listados con anclas o chips por servicio en el asistente o buscador, en lugar de 19.000 px seguidos.
- Imágenes: AVIF/WebP, `sizes` correctos y LCP con `preload`. Objetivo: ficha < 300 KB en el primer pantallazo y LCP < 2,5 s en 4G.

### 3.10 WhatsApp Business (recomendación operativa para el cliente) — **impacto medio-alto**
No es código, pero decide si el embudo funciona:
- **Un único número de WhatsApp Business** para la web (el mismo de la barra), con perfil de empresa completo: logo dorado, descripción, web, email, horario y dirección o «Toda España».
- **Catálogo:** un artículo por pack y por servicio «estrella» de cada ciudad grande, con foto, precio «desde» y enlace a la ficha. En perfiles de artistas, con fotos aptas para un catálogo público: el contenido +18 explícito puede infringir las políticas de comercio de WhatsApp. **Validarlo con el cliente.**
- **Respuestas rápidas** (atajos con `/`): `/precio` (precio y desplazamiento), `/disponible` (confirmación con fecha y hora), `/señal` (forma de pago de la señal: Bizum o tarjeta, a confirmar), `/antelacion`, `/packs-{ciudad}` y `/gracias`.
- **Etiquetas:** «Nuevo lead», «Presupuesto enviado», «Señal pendiente», «Reservado», «Evento hecho / pedir reseña», y otras por tipo de fiesta (Soltera, Soltero, Cumple, Empresa).
- **Mensaje de bienvenida y de ausencia** con el horario real. Como el mensaje precargado ya incluye la URL de la ficha, el equipo sabe al instante qué ficha se miró y a qué precio.
- **Tras el evento:** mensaje con el enlace directo a dejar una reseña en Google, para mantener el «4,7 · +500 reseñas».
- Si el volumen lo pide: la API de WhatsApp Business con un proveedor, para varios agentes. Es una decisión del cliente, no de la web.

---

## 4. Adaptación a la estructura de kit (solo lo que toca a móvil y WhatsApp)
- `BotonWhatsApp` y `BotonLlamada` de core en barra, fichas y «Tu plan»; mensajes con `mensajeServicio`/`mensajeTrabajo`-like **por tipo de catálogo** (hacen falta ayudantes nuevos: `mensajeArtista`, `mensajePack`, `mensajePlan`).
- Un solo `contacto.whatsapp` en el config; **si el cliente usa números distintos por zona o servicio** (pregunta), el contrato necesita `whatsapp` opcional por ciudad o categoría.
- El catálogo (artistas, vehículos, packs × ciudad × precio) no cabe en un `site.config.ts` de pyme: el contrato debe soportar `catalogo[]` con `ciudades[{slug, precio}]` y `fotos[]` completas. Lo trata otro informe; desde móvil solo pido que **el precio por ciudad sea un dato de primera clase**, porque es lo que va en la tarjeta, en Open Graph y en el mensaje.
- Open Graph por ficha con `generateMetadata` + `opengraph-image.tsx` (amplía `metadatosServicio` de core).
- Sin WidgetWhats, Google Maps (cálculo de distancia), reCAPTCHA ni formularios: menos JS, menos cookies y un banner más pequeño.

---

## Qué debe pedir el prompt de Claude Design
1. **Barra móvil fija de 3 huecos** `[Menú/Ciudad] [Llamar] [WhatsApp principal]` (y la alternativa `WhatsApp | Llamar`), con `safe-area`, ≥ 48 px por botón, sin flotante de WhatsApp ni carrito o usuario en la cabecera.
2. **Primer pantallazo a 390 × 664** para home, tipo de fiesta, categoría·ciudad, ficha de artista, ficha de pack y «Tu plan», con el contenido de la tabla §3.2. El precio debe verse sin hacer scroll en fichas y tarjetas.
3. **Selector de ciudad en hoja inferior**: búsqueda, «más pedidas», lista A–Z solo con ciudades con servicio, chip «📍 Ciudad · Cambiar» persistente y opción «Otra localidad» que deriva a WhatsApp.
4. **Tarjeta de catálogo en rejilla de 2 columnas**: foto 4:5, nombre, ciudad y «desde X €», toda la tarjeta tocable, sin «+ info».
5. **Ficha de artista**: galería 4:5 con scroll-snap, contador y visor a pantalla completa; chips de atributos (edad, altura, nacionalidad, duración); vestuario como chips; precio por ciudad destacado; CTA «Pedir a {nombre} por WhatsApp» y botón Compartir arriba. **Sin quitar ningún dato ni foto del inventario.**
6. **Ficha de pack**: precio por persona y mínimo arriba, «Incluye» plegable, horarios legibles y galería con contador (no 14 puntos).
7. **Asistente de WhatsApp** de 3 pasos (fecha, nº de personas, localidad) que solo compone el mensaje, con aspecto de chat.
8. **«Nuestra fiesta / Tu plan»** sin registro: lista, total aproximado, «Enviar al grupo» (share) y «Reservar por WhatsApp»; estado vacío útil.
9. **Plantillas de mensaje y de compartir** por tipo de página (§3.5 y §3.6) como textos del template, con variables.
10. **Imágenes Open Graph generadas** por ficha, ciudad, pack y plan (1200 × 630, foto + nombre + ciudad + precio).
11. **Aviso de cookies compacto** (barra inferior ≤ 30 % de pantalla, Rechazar = Aceptar) que nunca tape la barra de contacto, o sin banner si se elige solo analítica sin cookies.
12. Línea de **tiempo de respuesta y horario** junto a cada CTA de WhatsApp, con estado «fuera de horario».
13. Accesibilidad móvil: campos ≥ 16 px, objetivos ≥ 44 px, `alt` en todas las fotos, contraste AA en la valoración sobre foto y sin estados *hover* imprescindibles.
14. Presupuesto de rendimiento: LCP < 2,5 s en 4G, ficha < 300 KB en el primer pantallazo y sin scripts de terceros al cargar.

## Preguntas para el cliente
1. ¿Qué número es el de WhatsApp Business: 699 51 30 32, 615 82 78 61 u otro? ¿Uno para todo o distintos por zona o servicio?
2. ¿Qué número va en «Llamar»? ¿Con qué horario se atiende el teléfono y con cuál WhatsApp? ¿Cuánto se tarda en contestar de media?
3. ¿Cómo se calcula hoy el recargo por desplazamiento fuera de la capital? ¿Hay una tabla (km o zonas) que podamos mostrar, o basta con «+ desplazamiento, te lo confirmamos por WhatsApp»?
4. ¿Con cuánta antelación recomendáis reservar (artistas, discobus, packs)? ¿Cómo se paga la señal (Bizum, tarjeta por Redsys)? ¿Seguiréis cobrando online?
5. ¿Qué foto principal queréis para cada artista? Será la que se vea al compartir en grupos de WhatsApp y en los listados.
6. ¿Usáis Google Ads o GA4 y queréis mantenerlos? Si no, la web puede ir sin banner de cookies.
7. ¿Usáis ya WhatsApp Business (catálogo, etiquetas, respuestas rápidas) o WidgetWhats con varios agentes? ¿Cuántas personas contestan?
8. ¿Cuáles son las 6–8 ciudades más pedidas, para ponerlas arriba en el selector?
9. ¿Os sirve recibir el «plan» del grupo como mensaje de WhatsApp desglosado en lugar del carrito «Mi Fiesta»? ¿Usa alguien hoy el registro de usuario?
10. ¿Se pueden mostrar los perfiles de artistas en el catálogo de WhatsApp Business, o preferís solo packs y servicios generales?
