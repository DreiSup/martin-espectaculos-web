# 03 · Estructura de páginas y arquitectura de información

> Fuentes: `datos/urls-estado.json` (2.073 URL), `datos/catalog.json`, `datos/precios_por_ciudad.json`, `datos/pages.json.gz`, `inventario/*.md`, capturas `01`, `03`, `04`. Además, comprobaciones en vivo con `curl` (16/12/2026): canonical, `robots`, sitemap y las 31 páginas de ciudad que el rastreo dejó en blanco.

## 0. Resumen en 6 líneas

1. Hoy hay **1.714 URL con 200 y 359 con 404**. El 67 % de las URL son fichas (`/es/servicios/<cat>/<ciudad>/<ficha>`: 1.153, de las que 346 dan 404). Detrás solo hay **337 fichas únicas** (336 `artist_id`), con **2.117 fotos únicas**.
2. La misma ficha se publica en varias ciudades con **el mismo texto** (`text_variants_by_city` está vacío en todas). La web ya lo «resuelve» con un `canonical` a una sola ciudad: Google ya trata cada artista como **una** página.
3. Hay basura estructural: categorías duplicadas (`alquiler-limusinas`, `alojamientos`, `packs-para-despedidas`, `packs/discotecas`, `packs/bromas-actores`), **86 páginas ciudad × categoría sin fichas**, **390 páginas `/asistente/<tipo>-en-<ciudad>` huérfanas** (sin enlaces internos) y un sitemap con **309 URL que dan 404**.
4. Propuesta: **rutas fijas cortas**: `/<categoria>`, `/<categoria>/<ciudad>` solo donde hay catálogo propio, `/<categoria>/<ficha>` (una página por ficha) y el precio por ciudad *dentro* de la ficha.
5. **301 desde todas las URL antiguas** con un mapa generado desde los datos (no basta con reglas por patrón: hay 31 slugs repetidos que son fichas distintas).
6. Los datos de cada ficha se migran **al 100 %** a un `catalogo` tipado (Zod). Cambian las URL, la navegación, la presentación y el embudo (carrito y registro → WhatsApp).

---

## 1. Mapa actual

### 1.1 Tipos de página y cantidades (rastreo del 16/12/2026)

| Patrón | URL | 200 | 404 | Qué es |
|---|---|---|---|---|
| `/es/servicios/<cat>/<ciudad>/<ficha>` | 1.153 | 807 | 346 | Ficha (artista, vehículo, local, actividad) repetida por ciudad |
| `/es/servicios/<cat>/<ciudad>` | 411 | 411* | 0* | Listado de la categoría en una ciudad |
| `/es/asistente/<tipo>-en-<ciudad>` | 396 | 390 | 6 | Configurador precargado: 6 tipos × 65 ciudades (+6 rotas `…-en-`) |
| `/es/packs/<cat>/<ciudad>/<pack>` | 44 | 38 | 6 | Ficha de pack |
| `/es/packs/<cat>/<ciudad>` | 20 | 20 | 0 | Packs de una ciudad |
| `/es/servicios/<cat>` | 16 | 15 | 1 | Índice de categoría con «Elige ciudad» (`alquiler-limusinas` da 404) |
| `/es/packs/<cat>` | 3 | 3 | 0 | `packs-despedidas`, `discotecas`, `bromas-actores` (las dos últimas, vacías) |
| `/es/despedidas-de-soltera[/<ciudad>]` | 8 | 8 | 0 | Índice + 7 guías por ciudad (Alicante, Barcelona, Cádiz, Córdoba, El Puerto, Málaga, Sevilla) |
| `/es/despedidas-de-soltero[/<ciudad>]` | 5 | 5 | 0 | Índice + 4 ciudades (Córdoba casi vacía: solo el h1 y «Ver en otras ciudades») |
| `/es/fiestas/*` | 3 | 3 | 0 | Cumpleaños, despedida mixta, comidas/cenas de empresa |
| `/es/web/*` | 7 | 7 | 0 | Contactar, aviso legal (dos veces: `Aviso-Legal` y `aviso-legal`), cookies, registro, olvido, `404` (devuelve **200**: falso 404) |
| Otras | 6 | — | — | `/`, `/es/index` (duplicado de la home), `/es/mifiesta` (carrito), `/es/asistente`, `/%url%` (plantilla rota con 200), `/listado.htm` (error de IIS) |

\* El rastreo dio 200 en las 23 páginas de `alquiler-limusinas/<ciudad>`, pero en vivo `/es/servicios/alquiler-limusinas/madrid` responde **404** con la plantilla pintada (`<title> - Madrid`). Además, 105 fichas de esa categoría fantasma están en el sitemap y 100 dan 404.

**404 de fichas (346):** 259 son slugs que ya no existen (artistas o vehículos dados de baja), 49 son erratas con `ww` al final (`hummer-8-paxww`) y 44 son slugs que existen en otra ciudad. Por categoría: stripers 70, actividades 58, boys 54, `alquiler-limusinas` 100, limusinas 21, discobus 16, restaurantes 13.

**Sitemap** (`/sitemap.xml` → `sitemap1.xml` con 1.445 URL + `sitemap2.xml` con 83): **309 de las 1.522 URL dan 404**. Incluye las 23 páginas de ciudad y las 58 fichas de `alquiler-limusinas`.

**Mayúsculas:** 13 URL con `/Sevilla/` (8 packs y 5 boys), duplicadas de `/sevilla/`. La home enlaza los packs con `/Sevilla/`.

### 1.2 Categorías duplicadas o vacías

| Categoría | Estado | Qué hacer |
|---|---|---|
| `servicios/alquiler-de-limusinas` (44 ciudades, 46 fichas) vs `servicios/alquiler-limusinas` (23 ciudades, 0 fichas, índice 404) | La segunda es un resto | Una sola categoría; 301 de la vieja |
| `servicios/alojamientos-para-despedidas` (15 ciudades, **1 ficha**: «Alojamientos», `artist_id` 540, la misma en las 15) vs `servicios/alojamientos` (2 ciudades, «No se encontraron resultados») | Es un servicio nacional, no un catálogo | Página única de servicio, sin páginas por ciudad |
| `packs/packs-despedidas` (19 ciudades, 30 packs) vs `packs/packs-para-despedidas` (1 ciudad, 404 en vivo) | Resto | 301 a packs |
| `packs/discotecas`, `packs/bromas-actores` | Índices sin contenido | 301 a la categoría de servicio |
| `servicios/gogos` | 2 fichas llamadas igual («Gogos», ids 495 y 210) en 14 + 9 ciudades | Una página de servicio con precio por ciudad; preguntar al cliente si son dos productos (¿chicas y chicos?) |
| `servicios/bromas-actores` | 1 ficha (id 211) en 5 ciudades, 1 foto | Página de servicio única |
| Tuppersex | El mismo id en `actividades` (53 ciudades) y `beauty-party` (3) | Una ficha con dos categorías |

### 1.3 Páginas vacías

- **86 parejas categoría × ciudad sin ninguna ficha** («No se encontraron resultados» o vacías): por ejemplo, `stripers/caceres`, `palencia`, `salamanca`, `valladolid`, `zamora`, `pamplona`, `san-sebastian`, `vitoria` y `las-palmas`; `boys/zaragoza`, `huesca`, `teruel` y `lugo`; `disco-bus/valencia`, `malaga` y `marbella`; y las 23 de `alquiler-limusinas`. El selector «Elige ciudad» de cada índice **enlaza esas páginas vacías**: en `/es/servicios/stripers/madrid/ari` salen `stripers/caceres`, `palencia`, `salamanca`, `valladolid` y `zamora`.
- **Ojo con el inventario:** 31 páginas de ciudad salieron en blanco en el rastreo, pero en vivo sí tienen fichas. Por ejemplo, `stripers/barcelona` tiene 9 (Virginia, Anabel, Nora, Tammy, Eliana, Susi, Marta Sánchez, Kristin y Sara XXL), `stripers/albacete` 5, `stripers/avila` 4, `boys/toledo` 4, `actividades/cordoba` 8 y `alquiler-de-limusinas/sotogrande` 3. Las fichas sí están en `catalog.json`, salvo las 3 limusinas de Sotogrande (en `unique`, sin URL rastreada) y `boys/toledo/ruben-el-nino`. **La relación ciudad → fichas hay que regenerarla desde las fichas, no desde los listados.** Siguen sin contenido en vivo: `packs-despedidas/cadiz`, `restaurantes-para-despedidas/mojacar` y `albacete`, y `packs-para-despedidas/cordoba` (404).

### 1.4 La misma ficha en varias ciudades (contenido duplicado)

| Categoría | Fichas únicas | Fichas por ciudad | En > 1 ciudad | Máximo |
|---|---|---|---|---|
| Stripers | 40 | 114 | 27 | Sara, 7 ciudades |
| Boys | 44 | 133 | 28 | Migue J, Fran y Joni, 7 |
| Actividades | 53 | 186 | 7 | Tuppersex, 53; Gymkana de la risa, 50 |
| Limusinas | 46 | 115 | 13 | Lincoln Karaoke Rosa, 11 |
| Discobus | 9 | 27 | 4 | Discobus Negro 21 pax, 8 |
| Restaurantes, discotecas, beach y temáticos | 74 | 74 | 0 | Son locales: 1 ciudad cada uno |

- **El texto es idéntico en todas las ciudades**, y a veces habla de otra: `stripers/avila/anastasia` dice «Las mejores stripers en Madrid…»; `stripers/avila/sara`, «…striper en Salamanca, Zamora, Valladolid y Avila».
- **Lo único que cambia por ciudad es el precio.** De 242 nombres en `precios_por_ciudad.json` (60 ciudades), 79 tienen precios distintos: Ari cuesta 180 € en Madrid, 220 € en Guadalajara, 230 € en Toledo, 250 € en Segovia y 270 € en Ávila; Fran, 9 precios en 11 ciudades. La ficha muestra «Pendiente de calcular» hasta elegir fecha, hora y localidad, y suma un desplazamiento calculado con Google Maps (captura `04`).
- **El canonical ya apunta a una sola ciudad** (en vivo): `stripers/albacete/vanesa` y `murcia/vanesa` → `alicante/vanesa`; `stripers/avila/ari` → `madrid/ari`; `actividades/soria/tuppersex` → `sevilla/tuppersex`; `alquiler-de-limusinas/cadiz/chrysler-blanca-8-pax` → `chiclana-de-la-frontera/…`. Todas llevan `robots index,follow`. **Conclusión: hoy Google indexa ~1 URL por ficha; las demás son duplicados declarados.**
- **Slugs repetidos que son fichas distintas: 31.** `boys/fran` es dos artistas: id 133 (Madrid, Ávila, Guadalajara, Segovia y Toledo; canonical `madrid/fran`) e id 873 (Sevilla, Badajoz, Cáceres, Cádiz, Córdoba y Huelva; canonical `sevilla/fran`). Lo mismo con `ismael`, `guillermo` y `leo` (boys), `paintball`, `kayak`, `escape-room` y `karting-indoor` (actividades de proveedores distintos), `chrysler-blanca-8-pax`, `basic` y `dia-y-noche-total` (packs)… **La clave de una ficha es `artist_id`, no el slug.**

### 1.5 Ciudades

- **96 identificadores de ciudad** mezclan ciudades, provincias o comunidades e islas: `asturias`, `oviedo` y `gijon`; `cantabria` y `santander`; `guipuzcoa` y `san-sebastian`; `tenerife` y `santa-cruz-de-tenerife`; `las-palmas` y `gran-canaria`. Hay incluso `andorra` y `lisboa`. El asistente usa otra lista: 65 ciudades.
- Solo **54 ciudades** tienen al menos una categoría con 2 o más fichas propias. Las que concentran catálogo: Sevilla (16 categorías, 70 fichas), Córdoba, Málaga, Barcelona, Madrid, Alicante, Valencia, Cádiz, Chiclana, Murcia, Palma y Badajoz.

### 1.6 Navegación y enlazado interno

- **Cabecera** (captura `01`): `HOME · SERVICIOS ▾ · FIESTAS ▾ · CONTACTAR`, y a la derecha `MI FIESTA` (carrito) y `ACCEDER`. En móvil: logo, carrito, usuario y hamburguesa (captura `03`). Hay un botón flotante «WhatsApp».
- **Home:** buscador «Dónde / Qué buscas» y 16 tarjetas de servicio con «+ info». Enlaza 37 URL: las 16 categorías y 7 packs, todos de `/Sevilla/`.
- **Pie** (en las 1.608 páginas): 16 servicios + «Asistente de fiestas», 5 tipos de fiesta (solo las guías de Sevilla y Córdoba), teléfonos 699 51 30 32 / 615 82 78 61, email y un formulario «Te llamamos».
- **Ficha** (captura `04`): sin migas, sin otras artistas relacionadas, con un solo enlace «VER MÁS STRIPERS DE VALENCIA» y el selector «Elige ciudad» con todas las ciudades de la categoría (vacías incluidas).
- **Huérfanas:** las 390 `/es/asistente/<tipo>-en-<ciudad>` no reciben ningún enlace interno (solo las encuentra el sitemap). Son la misma plantilla de configurador («A continuación te mostramos los packs y servicios que tienes disponibles…») con 18 títulos propios. Son **doorway** de manual. Las guías `/es/despedidas-de-soltera/malaga`, `alicante`, `barcelona`… solo se enlazan desde su índice: el pie solo enlaza Sevilla y Córdoba. Son el **único contenido editorial por ciudad que vale la pena** (Málaga: unas 800 palabras).

---

## 2. Tabla ciudad × categoría (fichas únicas por ciudad)

Leyenda: número = fichas; `0*` = la página de ciudad existe, pero sin fichas; `·` = no hay página. Columnas: Pack = packs de despedidas, Act = actividades, Aloj = alojamientos, Lim = limusinas, Anim = animadores, Beach = beach club y pool, Beau = beauty party, Boat = boat party, Brom = bromas y actores, Bus = discobus, Disc = discotecas, Gogo = gogós, Rest = restaurantes para despedidas, RTem = restaurantes temáticos, Strip = stripers. Calculada con `unique[].cities` de `catalog.json` (`Sevilla` y `sevilla` juntas). `alquiler-limusinas` y `alojamientos` no salen como columna porque no tienen fichas. Los `0*` de Sotogrande, Torrevieja, Elche, Lloret, Cartagena y Gijón tienen fichas en vivo (ver 1.3).

|Ciudad|Pack|Act|Aloj|Lim|Anim|Beach|Beau|Boat|Boys|Brom|Bus|Disc|Gogo|Rest|RTem|Strip|Total|Cats|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|sevilla|13|12|1|2|2|1|4|7|7|1|2|7|1|5|1|4|70|16|
|barcelona|1|3|1|7|·|·|·|·|9|1|1|·|1|2|·|9|35|10|
|cordoba|4|8|1|2|2|·|2|·|2|0*|1|3|0*|4|0*|3|32|11|
|malaga|1|11|1|5|·|1|1|1|3|·|0*|1|1|1|1|3|31|13|
|madrid|1|3|1|5|·|·|·|·|5|1|2|·|1|3|·|6|28|10|
|alicante|3|2|1|5|·|·|·|1|4|·|2|2|1|2|·|5|28|11|
|valencia|1|3|1|3|·|·|·|2|3|·|0*|1|1|4|1|4|24|11|
|cadiz|1|3|1|3|2|·|·|1|3|1|2|·|1|2|·|3|23|12|
|chiclana-de-la-frontera|1|13|·|3|·|·|·|2|·|·|·|·|·|1|1|·|21|6|
|murcia|·|2|·|6|·|·|·|·|4|·|2|·|1|1|·|4|20|7|
|palma-de-mallorca|1|3|1|4|·|0*|·|2|1|·|2|0*|1|3|0*|2|20|10|
|badajoz|2|6|1|0*|2|·|·|·|3|·|0*|·|1|1|·|4|20|8|
|huelva|·|3|1|0*|2|·|·|0*|3|1|2|·|1|·|·|4|17|8|
|ibiza|0*|4|1|0*|·|·|·|1|2|·|·|2|1|2|·|2|15|8|
|girona|·|2|·|·|·|·|·|·|6|·|·|·|1|·|·|6|15|4|
|tarragona|·|2|·|·|·|·|·|·|7|·|·|·|0*|·|·|5|14|3|
|albacete|·|2|·|·|·|·|·|·|3|·|2|1|1|0*|·|5|14|6|
|punta-umbria|0*|6|·|·|·|1|·|3|0*|·|·|2|·|2|·|·|14|5|
|lleida|·|2|·|·|·|·|·|·|6|·|·|·|1|·|·|3|12|4|
|avila|·|2|·|·|·|·|·|·|3|·|·|·|·|·|·|7|12|3|
|bilbao|1|3|1|2|·|·|·|1|1|·|·|·|·|·|1|1|11|8|
|el-puerto-de-santa-maria|2|2|·|3|·|·|·|1|·|·|·|1|·|1|1|·|11|7|
|benalmadena|·|3|·|5|·|·|·|1|1|·|0*|·|·|·|1|·|11|5|
|granada|·|3|1|0*|·|·|1|·|3|·|·|·|1|·|1|1|11|7|
|mojacar|1|4|·|·|·|2|·|2|·|·|·|0*|·|0*|0*|1|10|5|
|guadalajara|·|2|·|·|·|·|·|·|3|·|·|·|·|·|·|5|10|3|
|segovia|·|0*|·|·|·|·|·|·|3|·|·|·|·|·|·|7|10|2|
|toledo|·|2|·|·|·|·|·|·|3|·|·|·|·|·|·|5|10|3|
|almeria|·|2|1|0*|·|·|·|·|3|·|·|·|1|1|·|2|10|6|
|conil-de-la-frontera|1|4|·|3|·|·|·|·|·|·|·|·|·|·|1|·|9|4|
|caceres|·|2|·|·|2|·|·|·|3|·|·|·|1|·|·|1|9|5|
|torremolinos|·|2|·|5|·|1|·|·|1|·|0*|0*|·|·|0*|·|9|4|
|fuengirola|·|2|·|5|·|·|·|1|1|·|0*|·|·|·|·|·|9|4|
|jerez-de-la-frontera|·|4|·|3|·|·|1|·|·|·|·|·|·|·|·|·|8|3|
|castellon-de-la-plana|·|2|·|·|·|·|·|·|2|·|·|·|1|·|·|3|8|4|
|marbella|·|·|·|5|·|·|·|·|1|·|0*|·|1|·|·|1|8|4|
|soria|·|6|·|1|·|·|·|·|0*|·|·|·|·|·|·|0*|7|2|
|santander|·|1|·|3|·|·|·|·|2|·|·|·|·|·|·|1|7|4|
|cuenca|·|2|·|·|·|·|·|·|3|·|·|·|·|·|·|1|6|3|
|burgos|·|2|·|2|·|·|·|·|1|·|·|·|·|·|·|1|6|4|
|vitoria|·|1|·|4|·|·|·|·|1|·|·|·|·|·|·|0*|6|3|
|jaen|·|2|·|0*|·|·|·|·|1|·|·|·|1|·|·|1|5|4|
|san-sebastian|·|2|·|2|·|·|·|·|1|·|·|·|·|·|·|0*|5|3|
|logrono|·|2|·|2|·|·|·|·|1|·|·|·|·|·|·|0*|5|3|
|tenerife|·|3|·|·|·|·|·|·|1|·|·|·|·|·|·|1|5|3|
|pamplona|·|2|·|2|·|·|·|·|1|·|·|·|·|·|·|0*|5|3|
|rota|·|1|·|3|·|·|·|1|·|·|·|·|·|·|·|·|5|3|
|estepona|·|·|·|4|·|·|·|·|1|·|·|·|·|·|·|·|5|2|
|algeciras|·|1|·|3|·|·|·|·|·|·|·|·|·|·|·|·|4|2|
|tarifa|1|·|·|3|·|·|·|·|·|·|·|·|·|·|·|·|4|2|
|denia|·|1|·|1|·|·|·|·|·|·|1|·|1|·|·|·|4|4|
|zaragoza|·|2|·|0*|·|·|·|·|0*|·|·|·|·|1|·|·|3|2|
|gandia|·|1|·|·|·|·|·|1|·|·|·|·|1|·|·|·|3|3|
|leon|·|2|·|·|·|·|·|·|1|·|·|·|·|·|·|0*|3|2|
|chipiona|·|·|·|3|·|·|·|·|·|·|·|·|·|·|·|·|3|1|
|la-linea-de-la-concepcion|·|·|·|3|·|·|·|·|·|·|·|·|·|·|·|·|3|1|
|el-hierro|·|1|·|·|·|·|·|·|2|·|·|·|·|·|·|·|3|2|
|lanzarote|·|1|·|·|·|·|·|·|2|·|·|·|·|·|·|·|3|2|
|valladolid|·|1|·|·|·|·|·|·|1|·|·|·|·|·|·|1|3|3|
|fuerteventura|·|1|·|·|·|·|·|·|2|·|·|·|·|·|·|·|3|2|
|benidorm|·|·|·|·|·|·|·|·|1|·|2|·|·|·|·|·|3|2|
|la-gomera|·|1|·|·|·|·|·|·|2|·|·|·|·|·|·|·|3|2|
|a-coruna|·|2|·|·|·|·|·|·|1|·|·|·|·|·|·|·|3|2|
|calpe|·|·|·|·|·|·|·|·|·|·|2|·|·|·|·|·|2|1|
|salamanca|·|2|·|·|·|·|·|·|0*|·|·|·|·|·|·|0*|2|1|
|el-palmar|·|1|·|·|·|1|·|·|·|·|·|·|·|·|·|·|2|2|
|oviedo|·|1|·|·|·|·|·|·|1|·|·|·|·|·|·|·|2|2|
|orense|·|1|·|·|·|·|·|·|1|·|·|·|·|·|·|·|2|2|
|zamora|·|1|·|·|·|·|·|·|·|·|·|·|·|·|·|1|2|2|
|palencia|·|1|·|·|·|·|·|·|·|·|·|·|·|·|·|1|2|2|
|javea|·|·|·|·|·|·|·|·|·|·|2|·|·|·|·|·|2|1|
|andorra|·|1|·|·|·|·|·|·|1|·|·|·|·|·|·|·|2|2|
|san-fernando|·|·|·|2|·|·|·|·|·|·|·|·|·|·|·|·|2|1|
|sanlucar-de-barrameda|·|1|·|1|·|·|·|0*|·|·|·|·|·|·|·|·|2|2|
|magaluf|·|·|·|·|·|1|·|·|·|·|·|·|·|1|·|·|2|2|
|guipuzcoa|·|2|·|·|·|·|·|·|·|·|·|·|·|·|·|·|2|1|
|gran-canaria|·|·|·|·|·|·|·|·|2|·|·|·|·|·|·|·|2|1|
|pontevedra|·|1|·|·|·|·|·|·|1|·|·|·|·|·|·|·|2|2|
|huesca|·|2|·|·|·|·|·|·|0*|·|·|·|·|·|·|·|2|1|
|la-palma|·|1|·|·|·|·|·|·|1|·|·|·|·|·|·|·|2|2|
|lugo|·|2|·|·|·|·|·|·|0*|·|·|·|·|·|·|·|2|1|
|cartagena|·|·|·|·|·|·|·|·|0*|·|2|·|·|·|·|·|2|1|
|ayamonte|·|·|·|·|·|·|·|1|·|·|·|·|·|·|·|·|1|1|
|lisboa|·|·|·|·|·|·|·|·|1|·|·|·|·|·|·|·|1|1|
|teruel|·|1|·|·|·|·|·|·|0*|·|·|·|·|·|·|·|1|1|
|ciudad-real|·|1|·|·|·|·|·|·|0*|·|·|·|·|·|·|0*|1|1|
|las-palmas|·|·|·|·|·|·|·|·|1|·|·|·|·|·|·|0*|1|1|
|sotogrande|·|·|·|0*|·|·|·|·|·|·|·|·|·|·|·|·|0|0|
|gijon|·|0*|·|·|·|·|·|·|0*|·|·|·|·|·|·|·|0|0|
|asturias|·|0*|·|·|·|·|·|·|·|·|·|·|·|·|·|·|0|0|
|torrevieja|·|·|·|·|·|·|·|·|·|·|0*|·|·|·|·|·|0|0|
|santa-cruz-de-tenerife|·|0*|·|·|·|·|·|·|·|·|·|·|·|·|·|·|0|0|
|lloret-de-mar|·|·|·|·|·|·|·|·|·|·|·|·|·|·|·|0*|0|0|
|elche|·|·|·|·|·|·|·|·|·|·|0*|·|·|·|·|·|0|0|
|cantabria|·|0*|·|0*|·|·|·|·|·|·|·|·|·|·|·|·|0|0|

**Lectura:** de las 429 parejas categoría × ciudad con página o fichas, **132 tienen 2 o más fichas propias**, 114 tienen 1, **97 solo tienen fichas «nacionales»** (Tuppersex, Gymkana, Alojamientos, Gogós: las mismas en 10 o más ciudades) y **86 no tienen nada**. Por categoría, con 2 o más fichas propias: boys 31 ciudades, stripers 23, limusinas 21, discobus 12, actividades 10, restaurantes 10, boat party 6, animadores 6, packs 5 y discotecas 5.

---

## 3. Arquitectura nueva (propuesta; la decide Ysst)

### 3.1 Principios

1. **Una página por cosa real.** Una ficha es una página, aunque se contrate en 7 ciudades. La ciudad es un **dato** de la ficha (dónde está y cuánto cuesta allí), no una copia. Es lo que el canonical actual ya le dice a Google. **Impacto alto:** pasamos de 807 fichas indexables a 337, sin duplicados ni textos que citan otra ciudad.
2. **La página de ciudad solo existe si tiene catálogo propio.** Kit prohíbe las páginas por municipio vacías (doorway); aquí hay catálogo local real, así que la regla es por datos, no por lista de ciudades:
   - `/<categoria>/<ciudad>` **indexable** con 2 o más fichas propias de esa ciudad (no nacionales) **y** un párrafo de introducción propio (`ciudades[].intro` o `categoria.introPorCiudad`). Hoy: **132 páginas**.
   - **1 ficha propia:** la página existe para el usuario (llega desde «Elige ciudad»), pero con `noindex, follow`. Hoy: 114.
   - **0 fichas propias, o solo nacionales:** **no hay página**. 301 a `/<categoria>`, que muestra «Disponible en toda España» y el precio por ciudad. Hoy: 183 (97 + 86).
   - Servicios nacionales (alojamientos, gogós, bromas y actores, animadores, tuppersex, gymkanas): **una sola página** con una tabla de precios por ciudad. Nunca 15 o 53 copias.
   - El umbral se calcula en el build desde los datos, igual que kit oculta una sección sin datos. Si se da de baja la última artista de una ciudad, su página desaparece sola (y entra su 301).
3. **Las guías editoriales por ciudad se conservan y se amplían**: `/despedidas-de-soltera/<ciudad>` y `/despedidas-de-soltero/<ciudad>`, solo con texto real (hoy: 7 + 3; Córdoba soltero está vacía). Hacen de **hub de ciudad**: enlazan las categorías de esa ciudad que pasan el umbral. No hace falta otro hub `/ciudades/<ciudad>`. **Impacto alto** (son las páginas con más intención de búsqueda local).
4. **Rutas fijas, como en kit**: las mismas para siempre; la etiqueta del menú es libre y la ruta no.

### 3.2 Rutas

Recomendación: **quitar `/es/` y el nivel `servicios/` o `packs/`** (no hay otros idiomas; URL más cortas). Como hay que hacer 301 de todas formas (las fichas pierden la ciudad), cuesta lo mismo. Alternativa conservadora: mantener `/es/servicios/<cat>` y solo cambiar las fichas. Mi recomendación es la corta.

| Ruta | Plantilla | Cantidad hoy | Notas |
|---|---|---|---|
| `/` | Home | 1 | Buscador ciudad + qué → enlaza a `/<cat>/<ciudad>` o `/<cat>` |
| `/<categoria>` | Índice de categoría | 15 | Rejilla de fichas, filtro por ciudad (cliente, sin cambiar de URL), «Elige ciudad» **solo con ciudades que tienen página** |
| `/<categoria>/<ciudad>` | Categoría en ciudad | ~132 indexables + ~114 `noindex` | Intro de la ciudad, fichas, precios de esa ciudad, enlace a la guía de despedidas de la ciudad |
| `/<categoria>/<ficha>` | Ficha | 337 (stripers 40, boys 44…) | Galería completa, textos, atributos, duración, **tabla «Dónde y cuánto»** (ciudad → precio) y botones de WhatsApp con la ciudad elegida |
| `/packs` | Índice de packs | 1 | Por ciudad |
| `/packs/<ciudad>` | Packs de una ciudad | 19 (las que tienen packs) | Mismo umbral |
| `/packs/<pack>` | Ficha de pack | 30 | Lista lo que incluye, con enlaces a las fichas (restaurante, discobus…) |
| `/despedidas-de-soltera`, `/despedidas-de-soltero`, `/despedida-mixta`, `/cumpleanos`, `/cenas-de-empresa` | Tipo de fiesta | 5 | Contenido de `/es/fiestas/*` y de los índices actuales |
| `/despedidas-de-soltera/<ciudad>`, `/despedidas-de-soltero/<ciudad>` | Guía de ciudad | 7 + 3 | Solo si hay `guia.contenido` |
| `/ciudades` | Directorio | 1 | Todas las ciudades y qué hay en cada una (la tabla de §2 hecha página). Una sola página: no es doorway |
| `/organiza` | Asistente de WhatsApp | 1 | Sustituye a `/es/asistente` y a `/es/mifiesta`: tipo de fiesta, ciudad, personas, fecha → mensaje |
| `/contacto`, `/aviso-legal`, `/privacidad`, `/cookies` | Kit | 4 | Mapa y aviso de cookies de core |

**Slugs de categoría** (propuesta; mantener las palabras clave actuales): `stripers`, `boys`, `gogos`, `animadores`, `bromas-y-actores`, `discobus`, `limusinas` (o `alquiler-de-limusinas` si Ysst prefiere no perder la palabra «alquiler»), `restaurantes`, `restaurantes-tematicos`, `discotecas`, `beach-club` (hoy `beach-y-pool`), `boat-party`, `actividades`, `beauty-party`, `alojamientos`.

**Slug de ficha:** el actual. Si choca (31 casos), `<slug>-<ciudad canonical actual>`: `fran-madrid` (id 133), `fran-sevilla` (id 873), `paintball-cordoba`… La ciudad canonical hay que **leerla en vivo** (`<link rel="canonical">` de cada una de las 807 fichas que dan 200), porque `catalog.json` no la guarda.

**Choque de rutas:** `/<cat>/<ciudad>` y `/<cat>/<ficha>` comparten profundidad. El build tiene que fallar si un slug de ficha coincide con un slug de ciudad. Alternativa sin ese riesgo: `/<cat>/en/<ciudad>`. Recomiendo validar en el esquema (como kit con los slugs repetidos), porque es más legible.

### 3.3 Redirecciones 301 (imprescindibles)

Se generan **desde los datos** (`catalogo.fichas[].urlsAntiguas`), no a mano. Orden de reglas:

| Antiguo | Nuevo | Cuántas |
|---|---|---|
| `/es/servicios/<cat>/<ciudad>/<ficha>` (200) | `/<catNueva>/<slugFicha>` por **mapa exacto** (`artist_id`) | 807 |
| Ídem, 404 con slug existente (44) | La ficha | 44 |
| Ídem, errata `…ww` (49) | La ficha sin `ww` (si existe) | 49 |
| Ídem, 404 de fichas dadas de baja (259) | `/<catNueva>/<ciudad>` si existe, si no `/<catNueva>` | 259 |
| `/es/servicios/<cat>/<ciudad>` | `/<catNueva>/<ciudad>` si existe, si no `/<catNueva>` | 411 |
| `/es/servicios/<cat>` | `/<catNueva>` | 16 |
| `/es/servicios/alquiler-limusinas/**` | Equivalente de `limusinas` | 129 |
| `/es/servicios/alojamientos/**` | `/alojamientos` | 3 |
| `/es/packs/packs-despedidas/<ciudad>/<pack>` | `/packs/<pack>` (mapa por id) | 44 |
| `/es/packs/packs-despedidas/<ciudad>` | `/packs/<ciudad>` o `/packs` | 20 |
| `/es/packs/packs-para-despedidas/**`, `/es/packs/discotecas`, `/es/packs/bromas-actores` | `/packs`, `/discotecas`, `/bromas-y-actores` | 4 |
| `/es/asistente/despedidas-de-soltera-en-<ciudad>` (y soltero) | `/despedidas-de-soltera/<ciudad>` si existe, si no `/despedidas-de-soltera` | 130 |
| `/es/asistente/despedida-mixta-en-*`, `fiestas-de-cumpleanos-en-*`, `comidas-cenas-…-en-*`, `fiestas-en-*` | `/despedida-mixta`, `/cumpleanos`, `/cenas-de-empresa`, `/organiza` | 260 |
| `/es/asistente`, `/es/mifiesta` | `/organiza` | 2 |
| `/es/fiestas/cumpleanos`, `despedida-mixta`, `comidas-cenas-de-empresa-o-de-grupo` | `/cumpleanos`, `/despedida-mixta`, `/cenas-de-empresa` | 3 |
| `/es/despedidas-de-soltera[/<c>]`, `/es/despedidas-de-soltero[/<c>]` | Misma ruta sin `/es` | 13 |
| `/es/web/contactar`, `aviso-legal`, `Aviso-Legal`, `politica-de-cookies` | `/contacto`, `/aviso-legal`, `/cookies` | 4 |
| `/es/web/registro`, `olvido`, `404`; `/es/index`, `/%url%`, `/listado.htm` | `/` (o 410 para `registro` y `olvido`) | 6 |
| Cualquier ruta con `/Sevilla/` | En minúsculas antes de buscar en el mapa | 13 |

Total: unas 2.070 entradas. **Cómo:** el mapa exacto en un `redirects.json` generado, servido por las *Bulk Redirects* de Vercel o por un `proxy.ts` que solo actúe en `/es/:path*`. Las reglas por patrón (`/es/fiestas/:x`, legales) van en `next.config.ts`. **Hay que comprobar el límite de redirecciones de `next.config` y de Vercel antes de elegir**: no lo doy por sabido. El proxy solo corre en URL antiguas, así que no toca las páginas nuevas (a diferencia del `proxy.ts` que Ysst descartó en kit, §12). Comprobación después del lanzamiento: un script con `curl` que recorra `urls-estado.json` y espere `301` + destino `200`. **Impacto alto:** sin esto se pierde todo el posicionamiento de 25 años.

**Sitemap nuevo:** solo las páginas indexables (~5 + 15 + 132 + 337 + 19 + 30 + 10 ≈ 550), generado como `crearSitemap` de core. Cuando esté publicado, se reenvía en Search Console y se quitan `sitemap1.xml` y `sitemap2.xml`.

### 3.4 Navegación

- **Escritorio:** `Servicios ▾` (megamenú en 4 grupos: *Espectáculos*: stripers, boys, gogós, animadores, bromas y actores; *Transporte*: discobus, limusinas; *Comer y salir*: restaurantes, restaurantes temáticos, discotecas, beach club; *Experiencias*: boat party, actividades, beauty party, alojamientos) · `Packs` · `Tipos de fiesta ▾` · `Ciudades` · `Contacto` + botones de llamada y WhatsApp. Fuera `Mi fiesta` y `Acceder` (ver 3.6). **Impacto medio.**
- **Selector de ciudad global** («¿Dónde lo celebras?»): se guarda en `localStorage`, filtra los listados y muestra el precio de esa ciudad en la ficha, sin cambiar la URL. Solo ofrece ciudades con datos. Sustituye al «Elige ciudad» que hoy lleva a páginas vacías. **Impacto alto.**
- **Móvil:** barra fija `[Menú] [WhatsApp] [Llamar]`: la combinada de kit, con WhatsApp en el centro porque es el canal que ya usan (botón flotante actual). El menú, a pantalla completa con los 4 grupos y el selector de ciudad arriba.
- **Migas** (hoy no hay): `Inicio › Stripers › Valencia › Luna` cuando se llega desde una ciudad (la ciudad sale del selector); en una visita directa a la ficha, `Inicio › Stripers › Luna`. Con `BreadcrumbList` en JSON-LD (la miga canónica sin ciudad).
- **Enlazado interno:** la ficha enlaza «Más stripers en <ciudad>» (3 a 6 fichas), los packs que la incluyen y la guía de despedidas de la ciudad. La página de categoría en ciudad enlaza las otras categorías de esa ciudad que pasan el umbral. El pie enlaza las 7 guías (hoy solo 2) y `/ciudades`. **Impacto alto** en el rastreo: hoy 390 páginas no reciben ningún enlace.

### 3.5 Modelo de datos tipado (amplía el `site.config` de kit)

El `site.config.ts` de kit (negocio, contacto, legales, SEO, analítica, mapa) **se mantiene**. El catálogo va aparte, en `catalogo/` (un JSON o TS por categoría, generado desde `catalog.json` + `precios_por_ciudad.json` + canonical en vivo), validado con Zod en el build. Si el generador se hace en Python, recordar **Marshmallow** (regla de kit).

```ts
// Imagen y Video: los de core ({ src, alt, origen? }); se añade:
type ImagenFicha = Imagen & { srcMiniatura?: string; srcOriginal: string /* URL antigua /files/servicios/... */ };

ciudades: Array<{
  slug: string;                 // "castellon-de-la-plana"
  nombre: string;               // "Castellón de la Plana"
  provincia: string; comunidad: string;
  tipo: "ciudad" | "provincia" | "isla" | "zona";   // asturias, cantabria, guipuzcoa…
  alias: string[];              // ["Sevilla"] → normaliza la URL antigua
  coordenadas?: { lat: number; lng: number };
  intro?: string[];             // necesario para indexar /<cat>/<ciudad>
  guiaDespedidaSoltera?: { titulo: string; contenido: string[]; imagenes: Imagen[] };
  guiaDespedidaSoltero?: { … };
}>

categorias: Array<{
  slug: string; slugsAntiguos: string[];   // ["alquiler-de-limusinas","alquiler-limusinas"]
  nombre: string; nombreSingular: string;
  grupo: "espectaculos" | "transporte" | "comer-y-salir" | "experiencias";
  tipoFicha: "artista" | "vehiculo" | "local" | "actividad" | "servicio";
  alcance: "por-ciudad" | "nacional";      // nacional = sin páginas por ciudad
  titulo: string; intro: string[]; banner: Imagen;   // hoy: category_banner
  introPorCiudad?: Record<string /*ciudad*/, string[]>;
  preguntas: Pregunta[]; seo: { titulo: string; descripcion: string };
}>

fichas: Array<{
  id: string;                    // artist_id (clave única: "873")
  categorias: string[];          // ["actividades","beauty-party"] (Tuppersex)
  slug: string; ciudadCanonica: string;
  urlsAntiguas: string[];        // todas, también las de 404 → generan los 301
  nombre: string;                // "Luna" (literal)
  resumen: string;               // hoy: description (literal)
  contenido: string[];           // hoy: text, en párrafos (literal, sin reescribir)
  publicado: string;             // "2017-04-27"
  valoracionInterna?: number;    // hoy: rating "4,68" → 4.68 (¿se muestra? pregunta)
  duracion?: { minMin: number; maxMin: number; totalMin?: number };  // "15m a 20m", "30m"
  atributos: {
    altura?: string;             // literal: "1'74 cm"
    nacionalidad?: string; edad?: number; vestuario?: string[];
    capacidad?: number;          // limusinas, discobus, barcos: "8 pax"
    color?: string; modelo?: string;          // vehículos
    tipoLocal?: string; direccion?: Direccion; // restaurantes, discotecas, beach
  };
  atributosOriginales: Array<{ etiqueta: string; valor: string }>; // copia literal de lo que hay hoy
  imagenes: ImagenFicha[];       // TODAS, en el orden actual
  videos: Video[];
  disponibilidad: Array<{
    ciudad: string;
    precio?: { importe: number; modo: "total" | "por-persona"; ivaIncluido: true };
    precioTexto?: string;        // "Pendiente de calcular" (literal, si no hay cifra)
  }>;
  notaDesplazamiento?: string;   // suplemento por localidad (pregunta)
  mensajeWhatsapp?: string;
}>

packs: Array<Omit<Ficha, "atributos"> & {
  incluye: Array<{ texto: string; fichaId?: string }>;  // "cena en Pilsen" → restaurante
  precioPorPersona: Record<string /*ciudad*/, number>;  // Basic Alicante: 45 €/pers.
  precioTotal?: Record<string, number>;                  // 225 €
  minimoPersonas?: number;
}>

tiposFiesta: Array<{ slug: "despedidas-de-soltera" | …; titulo: string; contenido: string[];
  categoriasDestacadas: string[]; packsDestacados: string[]; preguntas: Pregunta[] }>
```

Validaciones que hacen fallar el build: `id` único; `slug` único por categoría y sin coincidir con ningún slug de ciudad; cada `disponibilidad.ciudad` existe en `ciudades`; cada ficha tiene al menos 1 imagen con `alt`; `urlsAntiguas` sin repetir entre fichas; sin precio inventado (`importe` solo si viene de los datos).

### 3.6 Qué se mantiene al 100 % y qué cambia

**Igual al 100 % (migración literal, comprobada con un script que compare campo a campo con `catalog.json`):**
- Cada una de las 337 fichas y 30 packs: nombre, descripción, texto completo, atributos (altura, nacionalidad, edad, vestuario, capacidad, duración), fecha de publicación, todas las fotos (2.117 únicas, en su orden y con miniatura) y vídeos.
- Ciudades de cada ficha (regeneradas desde las fichas, más las 31 páginas que comprobé en vivo) y **precio por ciudad** (`precios_por_ciudad.json`: 60 ciudades, 242 nombres).
- Los textos de las guías por ciudad y de los tipos de fiesta.

**Cambia:**
- URL (con 301), una página por ficha, desaparecen las 86 páginas vacías, las 390 del asistente y las categorías duplicadas.
- Presentación y copy *alrededor* de los datos: intros, títulos SEO y descripciones. Los textos de las fichas se pueden **mejorar en una capa aparte** (`contenidoMejorado?`) sin borrar el original, para que Ysst o el cliente lo apruebe.
- El embudo: carrito «Mi Fiesta», registro, «olvido» y el formulario «Te llamamos» → asistente de WhatsApp (regla de kit: sin formularios). El precio con fecha, hora y desplazamiento de Google Maps no se puede replicar sin backend: la ficha muestra el **precio base por ciudad** + «el desplazamiento se confirma por WhatsApp» (pregunta).
- La valoración: kit no pone `aggregateRating` en el JSON-LD; el «4,7/5,0 y +500 reseñas en Google» de la home va en `valoracion` (sin schema).

---

## 4. Prioridades

| # | Propuesta | Impacto | Por qué |
|---|---|---|---|
| 1 | Mapa completo de 301 generado desde los datos + comprobación con `curl` | Alto | Sin él se pierde el SEO; los 31 slugs repetidos impiden usar solo patrones |
| 2 | Una página por ficha + precios por ciudad dentro | Alto | Quita 470 duplicados y cumple el requisito de no perder datos |
| 3 | Umbral de páginas por ciudad calculado desde los datos | Alto | Fuera doorways (86 vacías + 97 solo con fichas nacionales) |
| 4 | Guías de ciudad como hub + enlazado interno | Alto | Es el contenido local que convierte; hoy está escondido |
| 5 | Selector de ciudad global | Alto | El «Elige ciudad» actual lleva a páginas vacías |
| 6 | Normalizar ciudades (provincia, isla, alias) | Medio | 96 identificadores incoherentes |
| 7 | Rutas cortas sin `/es/` | Medio | Más legibles; el coste en 301 es el mismo |
| 8 | Migas + `BreadcrumbList` | Medio | Hoy no hay ninguna |

---

## Qué debe pedir el prompt de Claude Design

1. Diseñar **6 plantillas** con datos reales del inventario: Home, Índice de categoría, Categoría en ciudad, **Ficha** (artista, vehículo y local: tres variantes de la misma), Ficha de pack y Guía de ciudad / tipo de fiesta. Más Directorio de ciudades, `/organiza` y 404.
2. En la ficha: **galería que admita de 1 a ~25 imágenes** (la ficha de Bea lista 25 entre fotos y miniaturas; Bromas y actores, 1) y vídeo opcional; bloque de atributos que se oculta campo a campo; duración; tabla **«Dónde y cuánto»** (ciudad → precio, con la ciudad elegida destacada); botones de WhatsApp y llamada con el mensaje precargado `«Hola, quiero a <nombre> en <ciudad> el <fecha>»`; «Más <categoría> en <ciudad>».
3. Diseñar el **selector de ciudad global** (cabecera y menú móvil) y cómo se ve una ficha sin ciudad elegida («Desde X €» = el mínimo de sus ciudades).
4. Megamenú de 4 grupos en escritorio, menú a pantalla completa en móvil y barra fija `[Menú] [WhatsApp] [Llamar]`.
5. Migas visibles en categoría en ciudad, ficha y pack.
6. Página de categoría con filtro por ciudad sin recargar, y el estado «Este servicio está disponible en toda España» para las categorías nacionales.
7. Un precio que no existe («Pendiente de calcular») se muestra como «Consultar precio» con un botón de WhatsApp, nunca con una cifra inventada.
8. Las mismas rutas y tokens comunes que kit (16 tokens, `BotonLlamada`, `BotonWhatsApp`, `LogoWhatsApp`, `MapaGoogle` y `AvisoCookies` de core). Nada de carrito ni de registro.
9. Aviso o confirmación de mayoría de edad (+18) para las categorías de espectáculos adultos: proponer dónde va sin bloquear el SEO.

## Preguntas para el cliente

1. **Dos «Fran», dos «Ismael», «Leo», «Guillermo»…**: ¿son personas distintas? ¿Cómo quiere que se llamen en la web (`Fran (Madrid)` / `Fran (Sevilla)`)?
2. ¿Las dos fichas «Gogos» (ids 495 y 210) son dos servicios distintos (¿chicas y chicos?) o se pueden unir?
3. ¿Los precios de `precios_por_ciudad.json` siguen vigentes? ¿Incluyen IVA? ¿Cómo se calcula el **suplemento de desplazamiento** a otra localidad y el recargo por fecha u hora, si lo hay?
4. ¿Qué artistas, vehículos y locales siguen activos? (259 fichas antiguas dan 404 y hay páginas que listan fichas que ya no están.)
5. ¿En qué ciudades trabaja de verdad cada artista? Hoy el texto de Ávila habla de Madrid. ¿Y qué significa `andorra` o `lisboa`?
6. Lista oficial de ciudades: ¿Asturias, Oviedo o Gijón? ¿Tenerife o Santa Cruz? ¿Gran Canaria o Las Palmas?
7. ¿La valoración interna de cada ficha (`rating`: 4,68, 3,31…) se enseña? ¿De dónde sale?
8. ¿Hay textos de guía para más ciudades además de las 7 actuales? ¿Quién los escribe?
9. ¿Mantener «alquiler-de-limusinas» en la URL o basta «limusinas»?
10. ¿Tienen acceso a Google Search Console para ver qué URL antiguas traen tráfico y priorizar los 301?
11. ¿El carrito «Mi Fiesta» y el pago con tarjeta o Bizum (pie: Redsys, Bizum) se pueden sustituir del todo por la reserva por WhatsApp, o necesitan cobrar una señal online?
