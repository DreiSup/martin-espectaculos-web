# Brief · Martín Espectáculos (Sevilla, toda España)

**Web:** https://www.martinespectaculos.com/ · **Analizada:** 16/12/2026 · **Por:** skill analizar-web v3.2 (6 subagentes), fuera del CRM (no es lead en la base)

## Mejoras (de más a menos importante)

1. **En el móvil no hay forma rápida de escribir ni de llamar.** Evidencia: no hay ningún `wa.me` con su número; el botón «WhatsApp» es un widget de terceros que, si se rechazan las cookies, abre la configuración de cookies en vez del chat (y con cookies aceptadas son 3+ toques). Los teléfonos solo están en el pie (portada móvil de 11.277 px). En la landing de Sevilla: 0 enlaces de WhatsApp. Competencia: Despedidas Big y Tu Despedida tienen WhatsApp directo a un toque a 344 y 412 px. Por qué le cuesta clientes: el grupo de amigas que organiza la despedida desde el móvil escribe a quien le deja escribir en un toque.
2. **El precio y la reserva quedan enterrados.** Evidencia: en /es/despedidas-de-soltera/sevilla el primer precio aparece a 20.800 px (página de 35.508 px); despedidadesolterasevilla.es pone «Desde 59 €» en su título de Google y el precio a 385 px. En cada ficha, la acción principal es «AÑADIR A MI FIESTA» (carrito con registro) y la ficha salta sola a 1.591 px al abrirse. Por qué le cuesta clientes: quien compara precios se va a la web que se los enseña primero.
3. **600 reseñas con 4,7 que la web no enseña.** Evidencia: ficha de Google 4,7 con 600 reseñas (551 de 5★) y 273 fotos reales; la web dice «+500», solo como texto en la portada, sin ninguna reseña ni enlace a Google; la landing de Sevilla no muestra nota. El competidor más visible enseña «4.6/5 (177 votos)» con enlace. Por qué le cuesta clientes: tiene más prueba social que nadie en Sevilla y no la usa donde se decide.
4. **Fotos de artistas pequeñas y borrosas, y portada lenta en el móvil.** Evidencia: las galerías son recortes cuadrados de 400×400 ampliados en el móvil (los originales de ~1.000×1.500 existen); al tocar una foto se descarga el JPG entero. Portada: 2,5 MB de fotos, sin WebP; la imagen principal tarda unos 4 s en verse (PageSpeed móvil). Por qué le cuesta clientes: en este negocio la foto del artista es el producto.
5. **Detalles que restan confianza.** Evidencia: el icono de Twitter del pie lleva a la cuenta de otra persona («Martin Willis Live Shows», @MartinShows, 7 seguidores); el favicon es el logo rosa antiguo y la web va en dorado; la página de privacidad muestra «404»; el aviso legal es anterior al RGPD y nombra a otra empresa («Pentacion»). Por qué le cuesta clientes: quien duda antes de pagar una señal mira estos detalles.

## Frase para el email

En el móvil no hay ningún botón para escribiros por WhatsApp a un toque (si alguien rechaza las cookies, el botón abre la configuración de cookies) y el teléfono solo aparece al final de la página, mientras vuestros competidores en Sevilla lo ponen nada más abrir.

## Notas para Ysst

- **No está en el CRM.** No se guardó nada en la base ni hay ticket. Si quieres, lo doy de alta como lead para seguirlo en el kanban.
- **Para el email:** info@martinespectaculos.com recibe correo (MX `mail.martinespectaculos.com`). Robinson: no figura (consulta 16/12/2026, vale hasta el 15/01/2027).
- **Dominio:** caduca el 1/4/2027 (Dinahosting, desde 2005). Buen motivo para una llamada: «¿lo tenéis en renovación automática?».
- **Ficha de Google:** el nombre lleva palabras clave («Martin Espectaculos / despedidas soltera sevilla»), lo que va contra las normas de Google y puede acabar en suspensión. Además enlaza a la web en `http`. Reseñas recientes sin responder (2 de 6 vistas tenían respuesta) y 39 de 1★.
- **Datos que no cuadran entre sitios:** la web tiene dos teléfonos (699 51 30 32 y 615 82 78 61) y Google solo el 699. Hay tres direcciones según la fuente (Páginas Amarillas: Espartinas 41807; blog de 2012: Rico Cejudo, Sevilla; Infobel: Juan Rabadán 35, sin verificar). La web no publica horario (Google: abre hasta las 0:00).
- **Técnico (para el informe completo, no para el pitch):** IIS + ASP clásico con jQuery/Bootstrap de 2016; `cache-control: no-store` en todo; servidor lento (TTFB real 1,07 s); http→https con 302; el dominio sin www corta la conexión (sin confirmar desde fuera); reCAPTCHA pone su cookie antes del consentimiento en /contactar; una URL rota muestra la ruta interna del servidor (`C:\ASGARD\…`); formularios sin casilla de privacidad; 11/11 fotos de la galería sin `alt`; sin canonical ni JSON-LD en la portada; sitemap de 2022 con 313 URL rotas. Invierte en Google Ads (AW-17901334703) y GA4, ambos solo con consentimiento.
- **Fotos de la portada:** las portadas nuevas (oct. 2026) parecen hechas con IA (a ojo, sin confirmar). Las 273 fotos reales de su ficha de Google (limusinas, discobús, barcos) son mejor material.
- **Lo que no se pudo comprobar:** el horario semanal de Google, las 10 últimas reseñas y sus respuestas, los posts de la ficha, Instagram y Facebook (piden iniciar sesión; puede haber dos páginas de Facebook), Wayback (bloqueado) y el certificado real.
- **Ojo con el tono:** es un negocio grande, con 25 años y Google Ads. El ángulo no es «tu web está mal», sino «estás perdiendo reservas en el móvil frente a webs más pequeñas que la tuya».
