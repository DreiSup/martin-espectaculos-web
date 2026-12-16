# Análisis de martinespectaculos.com (16/12/2026)

Punto de partida del rediseño. Todo sale de un rastreo completo de la web actual y de seis análisis especializados.

## Qué hay aquí

| Ruta | Qué es |
|---|---|
| `prompt-claude-design.md` | **El encargo para Claude Design** (se pega junto al brief v2 de kit y `datos/muestra-claude-design.json`) |
| `inventario/` | Un `.md` por categoría: página índice, páginas por ciudad y **cada ficha única con su texto completo, atributos, precios por ciudad y todas sus fotos**. `otras-paginas.md`: home, fiestas, despedidas, asistente, Mi Fiesta, contacto y legales |
| `informes/01-copy-conversion.md` | Copy: propuesta de valor, incoherencias, ortografía, titulares, fichas reescritas (antes/después), FAQ, microcopy |
| `informes/02-diseno-visual.md` | Diseño: auditoría por captura, paleta y tipografía reales, piezas. **Su paleta «Gala» queda sustituida**: Ysst decidió (16/12) mantener los colores actuales (ver §4 del encargo) |
| `informes/03-estructura-paginas.md` | Arquitectura: mapa actual, tabla ciudad × categoría, rutas, 301, navegación, modelo de datos |
| `informes/04-ctas-reserva.md` | Embudo: cómo convierte hoy, fricción medida, CTAs por página, carrito sí o no |
| `informes/05-movil-whatsapp.md` | Móvil y WhatsApp: primer pantallazo, barra, selector de ciudad, compartir, mensajes precargados |
| `informes/06-seo-tecnico-legal.md` | SEO, rendimiento (PageSpeed), accesibilidad, cookies, legal, plan de 301 |
| `capturas/` | 18 páginas clave en escritorio (1440) y móvil (390). `-pantalla` = primer pantallazo |
| `datos/catalog.json` | Catálogo estructurado (categoría → ciudades → fichas → fichas únicas) |
| `datos/precios_por_ciudad.json` | Precio de cada ficha y pack por ciudad (sacado de las páginas del asistente) |
| `datos/muestra-claude-design.json` | Muestra real para Claude Design (Luna, Anabel, Bea, Dante, discobús, limusinas, packs…) |
| `datos/urls-estado.json` | Las 2.073 URL rastreadas y su código (1.714 vivas, 359 dan 404) |
| `datos/pages.json.gz`, `datos/other_pages.json` | Texto, títulos, H1/H2, imágenes y enlaces de todas las páginas |

## Cifras

- 1.714 páginas vivas, pero solo **337 fichas únicas**: la misma artista se repite en varias ciudades con el mismo texto y otro precio.
- 40 stripers, 44 boys, 46 limusinas, 9 discobuses, 37 restaurantes, 27 barcos, 53 actividades, 20 discotecas, 30 packs y el resto; unas 60 ciudades con precio.
- **2.115 fotos originales** (más sus miniaturas). Las URL están en el inventario y en `catalog.json`. **No se han descargado** (≈ 1 GB): se bajan y se pasan a WebP/AVIF al implementar.

## Lo más importante que encontramos

1. **El WhatsApp no funciona si se rechazan las cookies**: es un widget de terceros. No hay ningún enlace `wa.me` directo en toda la web.
2. **El carrito no cobra**: «Mi Fiesta» acaba en «te llamamos en unos minutos», tras 14–18 toques y un registro con contraseña.
3. **El precio no se ve donde se decide**: en móvil, la ficha de una striper lo enseña a ~1.900 px, tras un desplegable de 271 localidades.
4. **Contenido duplicado y páginas vacías**: 390 páginas de asistente finas, 86 combinaciones categoría × ciudad sin fichas, 73 «No se encontraron resultados» con código 200 y un sitemap con un 20 % de 404.
5. **Datos que se contradicen**: 18, 20, 22, 25 y 26 años según la página; precios de packs distintos en la foto y en el asistente; el aviso legal cita a otra empresa («Pentacion») y su política de cancelación se contradice.
6. **Fotos en miniatura**: la web enseña versiones de 400×400 cuando existen originales de hasta 1230×1496.
7. **El oro es un parche** sobre una web que fue magenta; quedan restos magenta y el pie pone texto blanco sobre oro (2,2:1).

## Decisiones pendientes de Ysst

Cuatro del §12 del encargo: URL, reserva y pago, barra móvil y analítica. El encargo va con la opción recomendada de cada una. Colores: decididos por Ysst el 16/12/2026, los del sistema actual (negro + oro del logo), con una ejecución más especial y renovada.

## Preguntas para el cliente (las imprescindibles)

1. ¿Qué número tiene WhatsApp y cuál es para llamar? ¿Horario y tiempo de respuesta?
2. ¿Cuántos años lleváis? ¿Siguen siendo 4,7/5 y +500 reseñas? Enlace a la ficha de Google.
3. ¿Los precios por ciudad están al día? ¿Cómo se calcula el desplazamiento? Precios de los packs: ¿por persona y con mínimo?
4. ¿Cómo se cobra (señal, Bizum, Redsys)? ¿Qué parte de las reservas entra por el carrito?
5. Política de cancelación real y condiciones de contratación.
6. ¿Qué artistas siguen activos y en qué ciudades? ¿Hay consentimiento de imagen y comprobación de mayoría de edad de cada uno?
7. Logo oficial (¿oro o magenta?) en vectorial, y originales de las fotos.
8. Acceso a Google Search Console y si siguen con Google Ads.
9. Domicilio completo y titular para el aviso legal.

El resto de preguntas, por tema, está al final de cada informe.
