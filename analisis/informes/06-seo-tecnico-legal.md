# 06 · SEO, técnico, accesibilidad y legal — martinespectaculos.com

> Fuentes: `datos/pages.json.gz` (1.714 páginas 200), `datos/urls-estado.json` (2.073 URL, 359 con 404), `sitemap1.xml`/`sitemap2.xml` y HTML descargados en vivo el 16/12/2026, PageSpeed Insights (móvil, API) sobre 4 páginas y capturas `01`, `04`. Las cifras son del rastreo; donde algo está sin comprobar, lo digo.

## 0. Resumen en 10 líneas

1. **El problema principal es el contenido duplicado, no el diseño.** 652 fichas son copias de 116 fichas que se repiten en varias ciudades, con un 99,5 % de texto idéntico (`sara` en 8 ciudades, `tuppersex` en 57). A esto se suman 390 páginas `/es/asistente/*-en-<ciudad>` casi vacías (~800 caracteres) que compiten con las guías de ciudad. **Impacto alto.**
2. **No hay `canonical` en ninguna página**, la web responde 200 a las URL en mayúsculas (`/es/servicios/STRIPERS`) y 404 con barra final (`/stripers/`), y `http://www` redirige con **302**. **Alto.**
3. **El sitemap está abandonado:** 1.524 URL con `lastmod` entre 2017-04-17 y 2022-10-01. 313 dan 404 (20,5 %) y unas 500 páginas vivas no aparecen. **Alto.**
4. **73 «404 blandos»** («No se encontraron resultados» con código 200); 22 están en la categoría duplicada `alquiler-limusinas`. **Alto.**
5. Títulos y descripciones: 110 títulos vacíos, 402 descripciones vacías, 951 descripciones duplicadas y 777 fichas con **dos `<h1>`**. **Medio-alto.**
6. Datos estructurados desiguales. Las fichas llevan `<html itemtype="http://schema.org/Blog">`, que es un tipo erróneo, y no tienen JSON-LD. La guía `/es/despedidas-de-soltera/sevilla` sí tiene un JSON-LD muy completo. **Sin `aggregateRating`, y así debe seguir.**
7. Rendimiento aceptable en campo (CrUX: LCP p75 1,8–2,0 s), pero **TTFB p75 de 1,1–1,4 s** (IIS). Además, `cache-control: no-store` en todo, las 4.479 imágenes están en JPG/PNG (ninguna WebP/AVIF) y el CLS de la ficha es 0,314. **Medio.**
8. Accesibilidad según Lighthouse: entre 66 (ficha) y 79. Texto blanco sobre dorado `#d7a547` = **2,24:1** en el pie, campos sin etiqueta, ninguna `<main>` y fotos de ficha sin `alt`. **Medio.**
9. El banner de cookies es bueno (rechazar con el mismo peso que aceptar y bloqueo previo). Lo legal flojea: aviso legal anterior al RGPD (habla de «cancelación», nombra a otra empresa, «Pentacion», y menciona cesiones fuera del EEE), domicilio incompleto, ningún control +18 y nada visible sobre el consentimiento de imagen de las artistas. **Alto (riesgo).**
10. **Recomendación de migración:** conservar 1:1 las URL indexables (patrón `/es/servicios/<categoría>/<ciudad>/<ficha>`) y aplicar 301 solo a duplicados, categorías gemelas, asistente y URL muertas. Es la migración con menos riesgo.

---

## 1. Diagnóstico SEO on-page

### 1.1 Titles, descriptions y encabezados

| Tipo de página (nº) | Título vacío | Descripción vacía | Otros problemas |
|---|---|---|---|
| Ficha (845) | 68 | 76 | 777 con dos `<h1>` iguales (`['Vanesa','Vanesa']`); título = solo el nombre («Patricia», «Fran» ×12) |
| Ciudad × categoría (431) | 36 | **319** | Patrón automático pobre: «Discobus para despedidas y fiestas - Badajoz», «- Algeciras» |
| Asistente (391) | 1 | 1 | Título = descripción = `h1` («Despedidas de soltero en Albacete») |
| Índices de categoría (18) | 1 | 1 | — |
| Otras (29) | 4 | 5 | Legales con `description` = «Aviso Legal» |

- **Títulos repetidos:** 113 grupos que suman 717 páginas («Tuppersex» ×59, «Gymkana de la risa» ×50, «Gogos» ×23). **Descripciones duplicadas:** 951.
- Longitudes: 92 títulos pasan de 60 caracteres (p. ej. «Discobus en Barcelona! La Mejor Fiesta Sobre Ruedas para Disfrutar de la Noche Catalana con Música…») y 1.059 bajan de 30. 216 descripciones pasan de 160.
- La descripción de la ficha Patricia es genérica («…la web mas actualizada de videos y book fotografico de stripers en Sevilla»), con faltas de ortografía. Las faltas también aparecen en ciudades: «bellisimas chicas !!», «fácil,sencillo».
- Los `<h2>` del pie («NUESTROS SERVICIOS», «SÍGUENOS EN», «Tu privacidad», «Configurar cookies») se repiten en todas las páginas y ensucian la jerarquía.

### 1.2 Canonical, hreflang, normalización de URL

- **Ningún `<link rel="canonical">`** en las 9 páginas revisadas en vivo (home, índice, ciudad, ficha, asistente, guía, legales).
- `hreflang`: solo en el sitemap (`hreflang="es"` apuntando a sí misma) y nunca en el HTML. La web tiene un único idioma, así que **no hace falta hreflang** en la nueva.
- Normalización (curl, 16/12):
  - `/es/servicios/STRIPERS` → 200: duplicado por mayúsculas.
  - `/es/servicios/stripers/` → 404: la barra final rompe.
  - `/es/web/Aviso-Legal` y `/es/web/aviso-legal` → los dos 200.
  - `http://www…/stripers` → **302** (debería ser 301).
  - `http://martinespectaculos.com/` → 301 a `https://martinespectaculos.com/`, y esa conexión **se cortó** desde nuestro entorno. *Hay que comprobarlo desde fuera: si el certificado no cubre el dominio sin www, se pierde todo enlace sin www.*
  - `/es/index` → 301 a `/`, correcto.
- El servidor es **Microsoft-IIS/10.0** y manda `cache-control: no-store, Private` en todo, incluidas las imágenes y las fuentes (PSI: «cache lifetime 0»).

### 1.3 Contenido duplicado y fino (lo más grave)

- **Fichas repetidas por ciudad:** 845 fichas y solo 309 slugs distintos. **116 slugs aparecen en más de una ciudad y suman 652 páginas.** Ejemplos:
  - `stripers/sara`: Ávila, Cáceres, Madrid, Palencia, Salamanca, Segovia, Zamora y Valladolid, con un 99,5 % de similitud.
  - `stripers/ari`: 6 ciudades.
  - `actividades/tuppersex`: 57 ciudades, con un 99,9 % de similitud.

  Google elegirá una al azar como canónica y las demás no posicionarán.
- **Asistente:** 6 tipos × 65 ciudades = 390 páginas más el índice. Texto mediano de ~800–900 caracteres y similitud de 0,7 a 0,98 entre ciudades del mismo tipo (muestra aleatoria). Además **canibalizan** las guías buenas: `/es/asistente/despedidas-de-soltera-en-sevilla` («Despedidas de soltera en Sevilla | Despedidas Sevilla») compite con `/es/despedidas-de-soltera/sevilla`, la guía con FAQ y JSON-LD.
- **Categorías gemelas:** `alquiler-limusinas` (23 ciudades, 0 fichas, todas «No se encontraron resultados»; el índice da 404; 100 de sus 128 URL dan 404) frente a `alquiler-de-limusinas`. También `alojamientos` frente a `alojamientos-para-despedidas`, `packs-para-despedidas` frente a `packs-despedidas`, y `packs/bromas-actores` y `packs/discotecas` (vacías) frente a sus versiones en `servicios/`.
- **404 blandos:** 73 páginas de ciudad con 200 y «No se encontraron resultados». Por categoría: limusinas 22+7, stripers 13, boys 7, discobus 7 y otras.
- Lo **mejor** que hay: las 7+4 guías de despedidas por ciudad (`/es/despedidas-de-soltero/cadiz` tiene 680 palabras; `…/soltera/malaga`, 773). Son el activo SEO que hay que conservar tal cual.

### 1.4 Sitemap, robots y 404

- `sitemap.xml` es un índice de dos archivos:
  - `sitemap1.xml`: 1.445 URL, `changefreq weekly` falso, último `lastmod` 2022-10-01.
  - `sitemap2.xml`: 83 URL, con `<expires>2011-01-01</expires>` y la categoría muerta `alquiler-limusinas`.
- De las 1.524 URL únicas: **1.210 dan 200, 313 dan 404** y 5 no se rastrearon. Como el rastreo encontró 1.714 páginas 200, unas **500 páginas vivas no están en el sitemap**.
- Enlaces internos a 404: casi ninguno. Solo `/es/servicios/discotecas/sevilla/ocean-occo`, enlazada 2 veces. Los 404 vienen del sitemap y de enlaces externos o históricos, no de la navegación.
- La página 404 responde con el código correcto, pero lleva `<meta name="robots" content="index,follow">` y `description` vacía. Hay que poner `noindex`.
- `robots.txt`: correcto y mínimo (bloquea `/bakof/`, `/stat/`… y a `ia_archiver`; enlaza el sitemap).

### 1.5 Datos estructurados

- **Fichas, ciudades y 404:** `<html … itemscope itemtype="http://schema.org/Blog">`. Es el tipo equivocado, sin propiedades y sin JSON-LD. **Hay que quitarlo.**
- **Guía `/es/despedidas-de-soltera/sevilla`:** `Organization`+`LocalBusiness`+`EntertainmentBusiness`, `WebSite`, `WebPage`, `Service` con `Offer`/`PriceSpecification`, `BreadcrumbList`, `FAQPage` e `ImageObject`. Está bien hecho. Nota: desde 2023 Google solo muestra los resultados enriquecidos de FAQ a webs de gobierno y salud. El marcado no molesta, pero no aportará estrellas ni desplegables.
- **No hay `aggregateRating`** en ninguna página revisada. Correcto (ver §4).

### 1.6 Open Graph (crítico en este negocio: las fichas se comparten por WhatsApp en grupos)

- La home, los índices y las ciudades usan `og:image` = logo dorado (`compartir-logo-dorado-20261031.png`, 1200×630).
- La ficha usa la primera foto (miniatura 400×400 `…Stripper-Sevilla-p.jpeg`): pequeña y recortada en la vista previa.
- Según el rastreo, 538 páginas no tienen `og:image` (las 391 del asistente y 68 fichas).
- **Propuesta:** en cada ficha, una portada elegida a mano, **no explícita** y en 1200×630, porque esa vista previa aparece en un grupo de WhatsApp con la familia de la novia.

## 2. Rendimiento e imágenes

PageSpeed Insights, móvil (16/12/2026):

| Página | Perf. | A11y | SEO | LCP lab | CLS | Peso | Peticiones | Imágenes |
|---|---|---|---|---|---|---|---|---|
| `/` | 86 | 74 | 92 | 4,0 s | 0 | 1.387 KiB | 46 | 1.060 KiB |
| `/es/servicios/stripers/sevilla` | 98 | 78 | 92 | 2,0 s | 0 | 477 KiB | 45 | 149 KiB |
| `/es/servicios/stripers/sevilla/patricia` | 81 | **66** | 85 | 2,3 s | **0,314** | 687 KiB | 62 | 318 KiB |
| `/es/despedidas-de-soltera/sevilla` | 91 | 79 | 92 | 3,2 s | 0,07 | 918 KiB | 51 | 581 KiB |

- **Campo (CrUX, 28 días):** LCP p75 1,8–2,0 s (bueno), CLS 0 e INP 97 ms (bueno), pero **TTFB p75 1.070–1.401 ms**, que es malo (umbral 800 ms). Lo que pesa es el servidor, no el navegador.
- 152 KiB de fuentes en cada página. jQuery, Bootstrap 3, Font Awesome 4 y 7 scripts de cookies bloquean el render (ahorro estimado: 580–740 ms).
- **Imágenes:** 4.479 únicas (2.827 `.jpg`, 1.556 `.jpeg`, 96 `.png`) y **ninguna WebP/AVIF**. Las de ficha son miniaturas de 400×400 con sufijo `p` («Serves images with low resolution»). Las tarjetas de la home pesan 121–155 KB cada una y se podrían ahorrar 80–93 KB por tarjeta.
- Sin caché: cada visita repetida descarga todo otra vez (ahorro estimado: 1.170 KiB en la home).

**Presupuesto para la web nueva (impacto medio, fácil con Next):**

| Métrica (móvil, p75) | Objetivo |
|---|---|
| LCP | ≤ 2,0 s (máximo 2,5) |
| CLS | ≤ 0,05 |
| INP | ≤ 200 ms |
| TTFB | ≤ 400 ms (estático en CDN) |
| JS por página | ≤ ~550 KB sin comprimir, la referencia de kit; los carruseles de ficha, sin librería o como isla mínima |
| Peso total, listado de ciudad | ≤ 600 KB en la primera carga |
| Peso total, ficha | ≤ 900 KB en la primera carga |
| Fuentes | 2 familias como mucho, `next/font`, subconjunto latino, ≤ 80 KB |

**Imágenes:**

| Uso | Tamaños | Notas |
|---|---|---|
| Tarjeta | 400 px (srcset 200/400/800) | Proporción fija 4:5 o 1:1 |
| Galería de ficha | 1200 px como máximo | |
| Hero | 1600 px | |
| Open Graph | 1200×630 JPG | |

- Formatos: AVIF con WebP de respaldo y calidad 60–70.
- Siempre con `width`/`height` o `aspect-ratio`; así se evita el CLS de 0,314 del carrusel actual.
- `loading="lazy"` en todo salvo la foto LCP.
- **Ojo con el coste:** con ~4.500 fotos, la optimización de imágenes bajo demanda de Vercel puede salir cara. Recomiendo **generar AVIF/WebP en el build** (sharp) y servirlas como estáticos, o usar un CDN de imágenes con tarifa plana.
- **Hay que pedir al cliente los originales en alta resolución:** las de 400 px no sirven para una galería grande.

## 3. Accesibilidad

- **Contraste:** blanco sobre dorado `#d7a547` = **2,24:1** (pie, copyright, «Configurar cookies»), y suspende. El dorado sobre negro (~9,4:1) y el **negro sobre dorado (~9,4:1)** sí pasan, así que la regla para la paleta nueva es: el dorado se usa como texto sobre negro o como fondo con texto negro, nunca con texto blanco.
- PSI marca además:
  - campos sin `<label>` (buscador «Dónde / Qué buscas», `select` del configurador);
  - botones y enlaces sin nombre accesible;
  - ninguna región `<main>`;
  - listas mal formadas;
  - `iframe` sin `title`;
  - imágenes sin `alt` en la ficha.
- El `alt` actual de las fotos de artista es solo el nombre («Patricia», «Laura»). **Propuesta:** un `alt` descriptivo y profesional por foto, por ejemplo «Patricia, stripper en Sevilla, con vestuario de azafata». Supone redactar ~310 textos solo en stripers. Se pueden generar a partir del atributo «vestuario» y revisarlos a mano.
- Tamaños: las estrellas y el texto «+ info» sobre la foto en la home quedan pequeños y de bajo contraste (captura `01-home-escritorio-con-banner.jpg`). Objetivos táctiles de 44×44 px como mínimo en la barra móvil y en los puntos del carrusel (captura `04-striper-ficha-movil-pantalla.jpg`: los puntos miden ~10 px).
- **Ley 11/2023 (Acta Europea de Accesibilidad):** desde el 28/06/2025 obliga a los servicios de comercio electrónico, salvo a las microempresas. *Pregunta: plantilla y facturación.* En cualquier caso, el objetivo es WCAG 2.2 AA.

## 4. Reseñas (4,7/5 y +500 en Google)

- Hoy la home muestra «★★★★★ 4,7/5,0 y +500 reseñas en Google» en el hero, sin marcado: correcto.
- **Web nueva, como hace kit (`valoracion: {media, total}`):**
  - mostrar la cifra con enlace a la ficha de Google y la fecha de actualización («4,7 de 5 en Google · 5xx reseñas · dic. 2026»);
  - mostrar reseñas destacadas copiadas con permiso o solo enlazadas;
  - **sin `aggregateRating` ni `Review` en el JSON-LD.** Google no admite reseñas «propias» de `LocalBusiness`/`Organization` y las de terceros (Google) no se pueden volver a marcar.
- No inventar ni redondear: *pedir al cliente la URL de la ficha de Google y la cifra exacta*. Las reseñas por artista, si las hay, deben ser reales y con su fuente.

## 5. Cookies (lo actual está bien hecho)

Banner, captura `01-home-escritorio-con-banner.jpg`:

- Primera capa con «Aceptar todas», «Rechazar opcionales» y «Configurar», los tres del mismo peso, más el enlace a la política. Dice que «Seguir navegando no supone aceptar».
- Google Analytics y Ads comparten etiqueta y **solo se cargan si se aceptan analítica y publicidad juntas**.
- La elección se guarda 180 días (`MEConsent`).
- YouTube, Vimeo, Instagram, Maps y el asistente WidgetWhats quedan bloqueados hasta permitir el contenido externo.
- «Configurar cookies» en el pie de todas las páginas.

La política (`/es/web/politica-de-cookies`, actualizada el 24/10/2026) enumera nombre, finalidad y plazo (`ASPSESSIONID`, `CARTFIESTA`, `FIESTA`, `_ga`, `_ga_1FEVRDZF8N`, `_gcl_au`, `_gcl_ls`, `_GRECAPTCHA`). Cumple la guía de la AEPD.

**Para la web nueva:**

- Sin carrito ni registro, desaparecen `ASPSESSIONID`, `ST_*`/`VF_*`, `CARTFIESTA` y `FIESTA`.
- Si el cliente **sigue invirtiendo en Google Ads** (lo indican `_gcl_au` y `_gcl_ls`), necesita medir conversiones con consentimiento. El `AvisoCookies` de core solo cubre el mapa; el plan «Pro» de kit (GA4/Ads con consentimiento) sigue siendo provisional. Hay dos opciones:
  - **(A, recomendada si hay Ads)** ampliar core con un consentimiento de analítica y publicidad y Consent Mode v2 antes de este proyecto;
  - **(B)** Vercel Web Analytics sin cookies y sin Ads.

  *Es una pregunta para el cliente.*
- Clics de contacto: `phone_click`/`whatsapp_click` como eventos (core `Analitica`), sin cookies.

## 6. Legal (riesgo alto: público adulto e imagen de personas)

### 6.1 Lo que hay hoy

- **Aviso legal** (`/es/web/aviso-legal`, duplicado en `/Aviso-Legal`):
  - El titular es una persona física, con NIF publicado, pero el domicilio dice solo «sede social en Sevilla». **El art. 10 de la LSSI exige la dirección completa.**
  - Mezcla aviso legal, privacidad y cookies en un solo texto anterior al RGPD: derechos «ARCO» con «cancelación», «comunicaciones comerciales sobre … noticias de **Pentacion**» (nombre de otra empresa: plantilla copiada), cesión a un «Grupo MARTIN ESPECTACULOS» que no consta y transferencias «fuera del EEE … sin un nivel de protección equiparable». Esto último es **ilegal tal como está escrito**.
  - La sección «MENORES DE EDAD» dice que los menores pueden usar los servicios con autorización paterna. **Es incoherente con un catálogo de stripers.**
  - Política de cancelación ambigua: «hasta 15 días antes, 50 %» y «de 5 a 15 días, sin devolución». *Hay que confirmar los tramos con el cliente.*
  - **No hay política de privacidad separada** ni condiciones de contratación, pese a vender online (sellos de «compra segura», registro, recuperación de contraseña y formulario con reCAPTCHA en `/es/web/contactar`).
- **Edad +18:** ningún aviso ni verificación (capturas `01`, `04`). La ficha de una artista muestra fotos sugerentes (semidesnudo cubierto) en la primera pantalla.

### 6.2 Requisitos para la web nueva

| # | Requisito | Cómo | Impacto |
|---|---|---|---|
| 1 | **Aviso legal LSSI** completo: titular, NIF, domicilio completo, email y teléfono | `AvisoLegal` de core con `negocio` y `contacto.direccion` (pide calle y CP) | Alto |
| 2 | **Privacidad RGPD (art. 13)**: responsable, finalidades (consultas por WhatsApp o teléfono, gestión de reservas, envío de datos al artista o proveedor), bases jurídicas, plazos, destinatarios (artistas y proveedores como encargados o cesionarios, según el contrato), transferencias (Meta/WhatsApp, Google: Data Privacy Framework), derechos actuales y reclamación ante la AEPD | `PoliticaPrivacidad` de core más un apartado propio de «proveedores y artistas». **Borrar el texto antiguo** | Alto |
| 3 | **Condiciones de contratación** (aunque se reserve por WhatsApp): precio final con IVA, suplementos por desplazamiento (hoy se calculan con Google Maps), señal, cancelación, cambios de artista, menores y alcohol | Página `/condiciones`, enlazada en el mensaje de confirmación. Recordar la excepción al desistimiento de los servicios de ocio con fecha concreta (art. 103.l TRLGDCU) | Alto |
| 4 | **+18** | Aviso **no bloqueante** en cabecera o pie y en la ficha («Servicios para mayores de 18 años»), y confirmación de edad en el asistente de WhatsApp antes de reservar. **Recomiendo no poner una pantalla intersticial que bloquee**: tapa el contenido a Google y sube la tasa de rebote. Tampoco `meta rating=adult` en toda la web: filtraría «despedida de soltera Sevilla» con SafeSearch. Fotos siempre no explícitas, para que SafeSearch no filtre las páginas | Alto |
| 5 | **Consentimiento y derechos de imagen de las artistas** (LO 1/1982 y RGPD: la foto, la edad, la nacionalidad y la altura son datos personales). Hace falta un documento por artista con cesión de imagen (web, redes, duración y revocación), comprobación documental de que es **mayor de 18**, uso del nombre artístico (nunca el real) y consentimiento expreso para publicar nacionalidad y edad. Procedimiento de **retirada en 48–72 h** cuando una artista deje de colaborar (hoy hay 313 URL de fichas muertas, de artistas que ya no están). El requisito de Ysst («conservar exactamente los datos») depende de que esos consentimientos existan | Pregunta al cliente; campo `consentimiento: {fecha, alcance}` en el dato de cada ficha (no se publica) | Alto |
| 6 | **Imágenes de IA:** las tarjetas de categoría de la home (`…stripper-female-femenina.jpeg`, `…stripper-boys-hombre-masculino-male.jpeg`) parecen generadas. Si lo son, que **nunca** se confundan con las artistas reales (Ley de Competencia Desleal, arts. 5 y 7) y se valore el aviso del AI Act, art. 50 | Solo como ilustración de categoría; **en las fichas, solo fotos reales** | Medio |
| 7 | Cookies y mapa | `AvisoCookies` y `MapaGoogle` de core; con Ads, ver §5 | Medio |
| 8 | Sin formularios ni cuentas | Desaparecen el registro, la contraseña y reCAPTCHA (menos datos que custodiar) | Medio |
| 9 | Hojas de reclamaciones de Andalucía (Decreto 472/2019) | *A verificar con su asesor*: si hay que informar de ellas en la web | Bajo |

## 7. Búsquedas del nicho (para priorizar plantillas)

- **No encontré volúmenes públicos fiables** de Keyword Planner, Semrush o Ahrefs para «despedida de soltera Sevilla», «stripper despedida», «discobus Sevilla» o «limusina despedida» (búsqueda del 16/12). No doy cifras inventadas. Prensa como Xataka confirma que Sevilla es uno de los destinos de despedidas más fuertes de España ([Xataka](https://www.xataka.com/magnet/sevilla-el-ejemplo-perfecto-de-como-las-despedidas-de-soltero-son-una-bendicion-y-un-infierno)). Los agregadores ([Yumping](https://www.yumping.com/ofertas/despedidas-de-soltero/malaga/despedida-de-soltero-a-en-discobus-malaga--o82943), [Cronoshare](https://www.cronoshare.com/croner-5623250-despedidas-de-soltera-sevilla-eventos-deluxe)) posicionan sobre todo páginas de «despedida + ciudad» y «discobús + ciudad».
- **La fuente buena es el Search Console del cliente** (consultas y clics reales por URL de los últimos 16 meses), y después Keyword Planner con ubicación España. Es la primera petición al cliente.
- Hipótesis de prioridad, a validar con esos datos:
  1. «despedida de soltera/soltero + ciudad»: la intención más amplia; plantilla de **guía de ciudad**, ya probada en `/es/despedidas-de-soltera/sevilla`.
  2. «<servicio> + ciudad» (stripper, boys, discobús, limusina, boat party): plantilla de **categoría × ciudad**.
  3. «<servicio> + precio»: bloque de precio «desde» y tabla por ciudad.
  4. La ficha individual (nombre de artista), con poca búsqueda: es plantilla de conversión, no de captación.
- **Ortografía:** la web escribe «striper» (`/stripers/`). La RAE da «estríper» y el uso común es «stripper». Recomiendo **mantener el slug** (no romper URL) y usar «stripper» en títulos y textos, salvo que Search Console diga otra cosa.

## 8. Propuestas

### 8.1 Estructura de URL y adaptación de kit

- Kit da `/servicios/[slug]` para una pyme. Aquí hacen falta **4 niveles**:
  - `/es/servicios/[categoria]`
  - `/es/servicios/[categoria]/[ciudad]`
  - `/es/servicios/[categoria]/[ciudad]/[ficha]`
  - las guías `/es/despedidas-de-soltera[/ciudad]`, `/es/despedidas-de-soltero[/ciudad]`, `/es/fiestas/[tipo]` y `/es/packs/packs-despedidas/[ciudad]/[pack]`.
- **Recomendación: conservar estas rutas tal cual** (con `/es/`), porque son las que Google ya conoce y una migración sin cambios de URL es la más segura.
- Datos: un archivo tipado (Zod) por ficha, con la lista de ciudades y el precio por ciudad, y un JSON por categoría × ciudad con su texto propio.
- `generateStaticParams` genera ~1.200 páginas estáticas (viable con SSG).
- Sitemap propio por tipo, no `crearSitemap` de core: `sitemap-servicios.xml`, `sitemap-fichas.xml`, `sitemap-guias.xml`, con `lastmod` real.
- Las legales con las rutas de kit (`/aviso-legal`, `/privacidad`, `/cookies`) y 301 desde `/es/web/*`.

### 8.2 Una ficha = una URL canónica (impacto alto)

- Cada artista o servicio tiene **una sola URL**, la de su «ciudad base» (la de más clics en Search Console o la de residencia; *pregunta al cliente*).
- La ficha muestra **la tabla completa de ciudades y precios**, así que no se pierde ningún dato.
- Las páginas de ciudad la enlazan con ancla al precio de esa ciudad (`#precio-avila`).
- Las demás URL de la misma ficha → **301** a la base. Son ~536 redirecciones (652 − 116).

### 8.3 Plan de redirecciones 301 (por patrón, en `next.config.ts` → `redirects`, o en `vercel.json` si son muchas)

| Patrón de origen | Destino | Nº aprox. |
|---|---|---|
| `http://`, sin www, mayúsculas, barra final | `https://www.…/<ruta-en-minúsculas-sin-barra>` (un solo salto) | todas |
| `/es/servicios/<cat>/<ciudad>/<ficha>` duplicada | `/es/servicios/<cat>/<ciudad-base>/<ficha>` | ~536 |
| `/es/servicios/alquiler-limusinas[/<ciudad>[/<ficha>]]` (quitando el sufijo `ww`) | `/es/servicios/alquiler-de-limusinas[/<ciudad>[/<ficha>]]` si existe; si no, la ciudad o el índice | 128 |
| `/es/servicios/alojamientos/*` | `/es/servicios/alojamientos-para-despedidas/*` | ~2 |
| `/es/packs/packs-para-despedidas`, `/es/packs/bromas-actores`, `/es/packs/discotecas` | `/es/packs/packs-despedidas`, `/es/servicios/bromas-actores`, `/es/servicios/discotecas` | 3+ |
| `/es/asistente/despedidas-de-soltera-en-<c>` | `/es/despedidas-de-soltera/<c>` si existe la guía; si no, `/es/despedidas-de-soltera` | 65 |
| `/es/asistente/despedidas-de-soltero-en-<c>` | `/es/despedidas-de-soltero/<c>` o el hub | 65 |
| `/es/asistente/despedida-mixta-en-<c>`, `fiestas-de-cumpleanos-en-<c>`, `comidas-cenas-…-en-<c>` | `/es/fiestas/despedida-mixta`, `/es/fiestas/cumpleanos`, `/es/fiestas/comidas-cenas-de-empresa-o-de-grupo` | 195 |
| `/es/asistente/fiestas-en-<c>`, `/es/asistente` | `/es/packs/packs-despedidas/<c>` si existe; si no, `/` | 66 |
| Ciudades sin fichas (73 «No se encontraron resultados») | Índice de la categoría si tienen impresiones; si no, **410** | 73 |
| Fichas muertas del sitemap (313, artistas que ya no están) | Página de la categoría en esa ciudad (si tienen enlaces o clics); si no, 410 | 313 |
| `/es/mifiesta`, `/es/web/registro`, `/es/web/olvido` | 410 (o `/` si Search Console muestra tráfico) | 3 |
| `/es/web/aviso-legal`, `/Aviso-Legal`, `/es/web/politica-de-cookies`, `/es/web/contactar` | `/aviso-legal`, `/cookies`, `/contacto` | 4 |
| `/listado.htm`, `/es/index` | `/` | 2 |

**Antes de publicar:**

1. Exportar de Search Console las páginas con clics o impresiones y las URL con enlaces externos, y cruzarlas con esta tabla.
2. Probar las 2.073 URL de `urls-estado.json` contra la web nueva (script: cada una 200, 301 → 200 o 410; ningún 404 ni cadena de redirecciones).
3. Mandar el sitemap nuevo y vigilar la «Cobertura» durante 4 semanas.

### 8.4 Qué indexar y qué no

| Indexar (`index,follow`) | `noindex,follow` | No existe (410/301) |
|---|---|---|
| Home; índices de categoría; categoría × ciudad con ≥ 1 ficha; fichas canónicas; guías de despedida por ciudad; packs; `/contacto` | Legales; 404; páginas de ciudad con 1 ficha y sin texto propio hasta tenerlo (*opcional, según Search Console*) | Asistente, Mi Fiesta, registro, ciudades vacías, duplicados |

Regla: una página de categoría × ciudad se indexa si tiene fichas **y** una introducción propia (zona, nº de artistas, precio «desde» real, preguntas). Un texto de plantilla con el nombre de la ciudad cambiado vuelve a ser duplicado.

### 8.5 Plantillas de title y description

Límites: title ≤ 60, description ≤ 155. Sin datos, no se inventa: el bloque se omite.

| Tipo | Title | Description |
|---|---|---|
| Home | `Despedidas y fiestas en toda España · Martín Espectáculos` | `+25 años organizando despedidas y fiestas: stripers, boys, discobús, limusinas y packs en {N} ciudades. 4,7/5 en Google. Pide precio por WhatsApp.` (cifras validadas) |
| Índice de categoría | `{Categoría} para despedidas en España · Martín Espectáculos` | `{N} {categoría} en {M} ciudades, con fotos, duración y precio. Elige tu ciudad y reserva por WhatsApp.` |
| Categoría × ciudad | `{Servicio} en {Ciudad} para despedidas · Martín Espectáculos` (si pasa de 60, sin marca) | `{N} {servicio} en {Ciudad} desde {precio mínimo} €. Fotos, duración y vestuario. Disponibilidad y reserva por WhatsApp.` |
| Ficha | `{Nombre}, {servicio} en {Ciudad base} · Martín Espectáculos` | `{Nombre}: {resumen de atributos: duración, vestuario}. Disponible en {ciudades}. Desde {precio} €.` (solo datos de la ficha) |
| Guía de ciudad | `Despedida de soltera en {Ciudad}: planes y packs` | El extracto del primer párrafo de la guía |
| Pack | `{Pack} en {Ciudad} · Packs de despedida` | `{Incluye: cena + espectáculo + …}. {Precio por persona} €.` |
| Legales | `Aviso legal`, etc. (con el `%s · Martín Espectáculos` del layout) | `noindex` |

Un solo `<h1>` por página (hoy, 777 fichas tienen dos). Los `<h2>` del pie pasan a ser texto o `<p>`.

### 8.6 Schema por tipo (JSON-LD; nada de `aggregateRating` ni `Review`)

- **Layout (todas):** `Organization` + `EntertainmentBusiness` (`@id` `/#organization`): `name`, `url`, `logo`, `telephone`, `email`, `address` (Sevilla; *domicilio a confirmar*), `areaServed: España`, `sameAs` (redes y ficha de Google) y `foundingDate` (*año a confirmar*). Más `WebSite`.
- **Índice de categoría y categoría × ciudad:** `CollectionPage` + `ItemList` de las fichas (`url`, `name`, `position`) + `BreadcrumbList`.
- **Ficha:** `Service` (`serviceType` = categoría, `provider` = `/#organization`, `areaServed` = ciudades) con `offers` = un `Offer` por ciudad (`price`, `priceCurrency: EUR`, `areaServed`; solo precios reales del catálogo) + `BreadcrumbList` + `ImageObject` de la portada. **No usar `Person`** con datos de la artista (edad, nacionalidad): exponerlos de forma estructurada no aporta nada y aumenta el riesgo de privacidad.
- **Guía de ciudad:** lo que ya tiene `/es/despedidas-de-soltera/sevilla` (`WebPage`, `Service`+`Offer`, `BreadcrumbList`). `FAQPage` es opcional y no da resultado enriquecido.
- **Pack:** `Service` + `Offer` (precio por persona) + `BreadcrumbList`.
- `crearDatosEstructurados` de core da el `LocalBusiness` base; el resto lo genera el proyecto.

---

## Qué debe pedir el prompt de Claude Design

1. **Rutas fijas de 4 niveles** que conserven las URL actuales: `/es/servicios/[categoria]/[ciudad]/[ficha]`, guías `/es/despedidas-de-soltera/[ciudad]`, `/es/despedidas-de-soltero/[ciudad]`, `/es/fiestas/[tipo]` y `/es/packs/packs-despedidas/[ciudad]/[pack]`. Legales y contacto con las rutas de kit.
2. **Ficha única por artista o servicio** con una **tabla de precios por ciudad** visible (y ancla por ciudad), galería con todas las fotos, atributos (altura, nacionalidad, edad, vestuario, duración) y un solo `<h1>`.
3. Página **categoría × ciudad** con un hueco para la **introducción propia de la ciudad** (no plantilla), rejilla de fichas, precio «desde» real y migas.
4. **Plantilla de guía de ciudad** que respete el contenido largo actual (H2, tablas de precios por persona, FAQ en `<details>`).
5. **Paleta dorado/negro accesible:** dorado solo como texto sobre negro o como fondo con texto negro, **nunca texto blanco sobre `#d7a547`** (2,24:1). Foco visible y objetivos táctiles ≥ 44 px (también los puntos del carrusel).
6. **Fotos con proporción fija** (tarjeta 4:5 o 1:1, galería con `aspect-ratio`) para tener CLS 0. `next/image` con AVIF/WebP. Una **portada no explícita** por ficha para Open Graph 1200×630.
7. **Aviso +18 no bloqueante** (cabecera o pie y ficha) y la confirmación de edad como primera pregunta del asistente de WhatsApp. **Nada de intersticial que tape el contenido.**
8. **Valoración de Google** como texto con enlace a la ficha («4,7 de 5 · N reseñas en Google»), sin estrellas falsas por artista ni marcado de reseñas.
9. Pie con `enlacesLegales` de core más un enlace a `/condiciones` y «Configurar cookies». Sin `<h2>` decorativos en el pie.
10. **Sin formularios, carrito, registro ni buscador con `<input>` sin etiqueta.** El selector «Dónde / Qué» es navegación (enlaces o un `select` con `label`), no un formulario.
11. Las imágenes de IA solo como ilustración de categoría, **nunca en fichas**.
12. Presupuesto: LCP ≤ 2,0 s en móvil, ≤ 2 familias tipográficas con `next/font` y carruseles sin librería pesada.

## Preguntas para el cliente

1. **Acceso a Google Search Console** (y Analytics/Ads), para priorizar ciudades y plantillas, elegir la «ciudad base» de cada ficha y decidir 301 o 410 en las URL muertas.
2. ¿Siguen invirtiendo en **Google Ads**? Si es así, hace falta un consentimiento de publicidad (Consent Mode v2) en la web nueva.
3. **Domicilio completo** del titular para el aviso legal. ¿Sigue siendo persona física (autónomo) o hay sociedad? ¿Cuántos empleados y qué facturación? (Para la Ley 11/2023 de accesibilidad.)
4. ¿Tienen **por escrito el consentimiento de imagen** de cada artista (web y redes, duración), la **comprobación de mayoría de edad** y el permiso para publicar edad, nacionalidad y altura? ¿Qué artistas ya no colaboran?
5. ¿Tienen los **originales de las fotos** en alta resolución? (Hoy la web sirve miniaturas de 400×400.)
6. ¿Las fotos de las tarjetas de categoría de la home están generadas con IA?
7. **Política de cancelación y señal** exacta (los tramos actuales de 15 y 5 días se contradicen), cómo se paga ahora la reserva y cómo se calculan los suplementos por desplazamiento.
8. **URL de la ficha de Google**, cifra exacta de reseñas y valoración, y año de fundación («+25 años»).
9. ¿Funciona `https://martinespectaculos.com` (sin www)? Desde nuestro entorno la conexión se cortó.
10. ¿Quieren bloquear los rastreadores de IA en `robots.txt` o dejarlos (visibilidad en asistentes de búsqueda)?
