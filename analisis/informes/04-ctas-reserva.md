# 04 · CTAs y embudo de reserva

Análisis del embudo actual de martinespectaculos.com y propuesta del embudo nuevo. Fuentes: inventario (`otras-paginas.md`, `servicios__stripers.md`), `datos/pages.json.gz` (1.714 páginas), capturas 01, 03, 04, 10, 11, 14 y 15, y comprobaciones en vivo con Playwright el 16/12/2026 (sin enviar formularios, sin registrarse y sin añadir nada al carrito).

---

## 1. Resumen

1. **La web tiene aspecto de tienda, pero no cobra.** El paso final de «Mi Fiesta» no lleva a una pasarela de pago. Pide nombre, email y móvil y muestra «Nos pondremos en contacto en unos minutos» y «Te hemos enviado un correo electrónico con los detalles de tu fiesta» (`/es/mifiesta`). Quien confirma la disponibilidad y cierra la venta es una persona, el «PPA (Personal Party Assistant)». Los logos de Redsys, Bizum y tarjetas («compra segura», en el pie de todas las páginas) no corresponden a ningún paso del flujo que se ve. El carrito, el registro y el «Nº de fiesta» son, en la práctica, **un formulario de contacto de 8 a 12 pasos**.
2. **El canal con menos pasos está roto.** Con las cookies opcionales rechazadas, el botón flotante «WhatsApp» (`#me-widget-request`, «Abrir asistente de WhatsApp») **abre el panel «Configurar cookies»** en lugar de WhatsApp (comprobado en vivo en `/es/servicios/stripers/valencia/luna`). El único enlace `wa.me` de la ficha es el de «Comparte», que no lleva número (`https://wa.me/?text=Luna…`). Un visitante que rechaza las cookies no tiene ningún enlace directo a un chat con el negocio.
3. **El precio no se ve donde se decide.** Los listados por ciudad (`/es/servicios/stripers/valencia`, captura 03) muestran foto, nombre y «+ info», sin precio. En el HTML servido, **112 de 130 fichas de stripers y 131 de 151 de boys** dicen «Pendiente de calcular» (además de 53 de actividades, 23 de gogós y 15 de alojamientos); el precio lo pinta JavaScript después. Para Google y para cualquier visitante sin JS, el precio no existe.
4. **Recomendación (impacto alto):** quitar el carrito con registro y poner un embudo de WhatsApp. Precio «desde X € en <ciudad>» visible en tarjetas y fichas, botón «Reservar por WhatsApp» con un mensaje que ya lleva artista o pack, ciudad, fecha y nº de personas, y «Mi Fiesta» como lista guardada en el navegador que se envía por WhatsApp de una vez. **El cobro de la señal se queda donde ya está hoy: en manos del PPA**, con un enlace de pago (Bizum o Redsys) cuando confirma la disponibilidad. Pros, contras y alternativas en §5, para que decida Ysst.

---

## 2. Cómo se convierte hoy (inventario de CTAs)

| Dónde | CTA / elemento | Qué hace | Evidencia |
|---|---|---|---|
| Home, hero | Buscador «Dónde» + «Qué buscas» + «Buscar» | «Dónde» autocompleta municipios de toda España («Valencia — Valencia», «Valencia de don juan — León»…); «Qué buscas» abre un desplegable de categorías que en móvil tapa el botón «Buscar» (Playwright no pudo pulsarlo: el desplegable se interponía). Envía un GET a `/es/buscar` | captura 01-home-movil-pantalla; formulario `action=/es/buscar` |
| Home | 15 tarjetas de servicio con «+ info» **y** «Ver más» | Dos CTA por tarjeta con significado casi idéntico; ninguno dice qué pasa | `otras-paginas.md` `/` |
| Home | «Packs destacados · Sevilla · Cambiar ciudad» | Packs de Sevilla por defecto, sin precio en la tarjeta | `otras-paginas.md` `/` |
| Índice de categoría | «Elige ciudad» (buscador de 33 ciudades + «Ver más») y luego tarjetas con «+ info» | Dos niveles antes de ver un precio | `servicios__stripers.md`, índice |
| Listado por ciudad | Tarjeta foto + nombre + «+ info» | Sin precio, duración ni atributos | captura 03 |
| Ficha | Caja dorada «180,00 € · Precio del servicio (IVA incluido)» + Fecha (calendario) + Hora (48 opciones, 00:00–23:30) + Localidad (**271 opciones** en Valencia, «consultaremos la distancia con Google Maps para calcular el suplemento») + «Calcular desplazamiento» + «AÑADIR A MI FIESTA» | En escritorio es lo más visible; **en móvil queda debajo de la galería y del texto**, fuera del primer pantallazo | capturas 04 escritorio y móvil |
| Ficha de pack | «1050,00 € · Por persona: 105,00 €» + Fecha + Participantes + «AÑADIR A MI FIESTA» | El total en grande y el precio por persona en pequeño | captura 10 (`Dia y noche total`, Sevilla) |
| Ficha de limusina | Fecha, Hora, Tiempo, «EXTRAS: Carta bebidas», «Combinación no disponible» | Configurador con estados de error visibles en el HTML | `/es/servicios/alquiler-de-limusinas/barcelona/hummer-rosa-12-pax` |
| Fichas de restaurante y barco | «Por persona» + Participantes + Menús/Opciones + «Recalculando precio…» | | `/…/restaurantes-para-despedidas/alicante/pilsen` (33 €/pers.), `/…/boat-party/alicante/fiesta-en-barco` (79 €/pers.) |
| Ficha | «VER MÁS STRIPERS DE VALENCIA» | Vuelta al listado | captura 04 |
| Cabecera | «MI FIESTA» (carrito) y «ACCEDER» (login) | Login con «ID o correo» y contraseña | formulario `acc=2000` |
| `/es/asistente` | Ciudad (92), Fecha, Tipo (6), Participantes (4 tramos), «Presupuesto Pna.» con **teclado numérico propio en pantalla** (C, 0, «,», 7 8 9…) → lista de packs y servicios con precio | 397 páginas `/es/asistente/<tipo>-en-<ciudad>` con la misma plantilla | captura 11; `otras-paginas.md` |
| `/es/mifiesta` | «Nº de fiesta: 2017-35266546», total, «Cada participante», acceso o registro (Nombre, Primer apellido, Segundo apellido, Teléfono, Correo, Contraseña), Comentarios, «ERROR. Ponle nombre a tu fiesta.», Nombre + Correo* + Móvil*, «CONTRATAR» y «VER DISPONIBILIDAD» | Termina en «Nos pondremos en contacto en unos minutos» | captura 14; `otras-paginas.md` |
| `/es/web/contactar` | Nombre, Correo, Teléfono, Comentario + reCAPTCHA («No soy un robot») + Enviar | reCAPTCHA de Google; carga cookie `_GRECAPTCHA` | captura 15 |
| Pie (todas las páginas) | 699 51 30 32, 615 82 78 61 (`tel:`), email, «¿No encuentras lo que buscas? Te llamamos. Déjanos tu número de teléfono» + ENVIAR | Tercer formulario | captura 04 escritorio |
| Flotante | «WhatsApp» | Pide consentimiento de «Contenido externo opcional» antes de abrir el widget de terceros *WidgetWhats* | Playwright; `/es/web/politica-de-cookies` |
| Pie | «compra segura» + Redsys, ServiRed, Mastercard, Maestro, Visa, Bizum | Sin pago visible en el flujo | capturas 04 y 14 |

**Formularios propios:** 5 (buscador, login/registro, «Te llamamos», contacto con reCAPTCHA y el formulario final de Mi Fiesta), además del configurador de cada ficha y del asistente.

---

## 3. Fricción medida

### 3.1 Recorrido «quiero una striper en Valencia», en móvil, con el flujo actual

| # | Acción | Riesgo de abandono |
|---|---|---|
| 1 | Home → «Dónde» (escribir y elegir municipio) | Medio: autocompletado de más de 1.000 municipios |
| 2 | «Qué buscas» → Stripers | Medio: el desplegable tapa «Buscar» |
| 3 | Buscar → listado (o bien menú → Servicios → Stripers → Elige ciudad: 3 toques) | |
| 4 | Recorrer tarjetas **sin precio** y tocar «+ info» | **Alto**: hay que abrir cada ficha para comparar precios |
| 5 | Ficha: bajar más allá de la galería y del texto hasta la caja de precio | **Alto** en móvil (captura 04-movil-pantalla: la caja no sale en el primer pantallazo) |
| 6 | Fecha (calendario) | |
| 7 | Hora (desplegable de 48 valores) | |
| 8 | Localidad (desplegable de 271 valores) + «Calcular desplazamiento» (consulta a Google Maps) | **Alto**: hay que buscar el pueblo en una lista enorme |
| 9 | «AÑADIR A MI FIESTA» → aviso → «ir a Mi Fiesta» | |
| 10 | Mi Fiesta: poner nombre a la fiesta (si no, «ERROR. Ponle nombre a tu fiesta.») | Medio: pide algo que no aporta |
| 11 | Acceder o registrarse: 6 campos, con contraseña | **Muy alto**: registro obligatorio para un servicio de una noche; hay dos caminos (registro, o nombre + email + móvil) y no se sabe cuál toca |
| 12 | «CONTRATAR» o «VER DISPONIBILIDAD» | Medio: dos botones finales que hacen lo mismo |
| 13 | Esperar la llamada o el correo («revisar la carpeta SPAM») | Alto: después de 12 pasos, el cliente todavía no sabe si hay disponibilidad |

**Resultado: unos 14–18 toques, 9–12 campos (contraseña incluida) y unos 4 minutos, para acabar en «te llamamos».** La web promete «reserva ONLINE en tan sólo 2 minutos» (`servicios__stripers.md`, índice) y «Contrata en tán sólo 2 minutos» (metas de Madrid y Valencia); en la práctica no se cumple.

### 3.2 Otros puntos de fricción

- **Asistente `/es/asistente`** (captura 11): el teclado numérico propio para «Presupuesto Pna.» duplica el teclado del móvil. Además, el título de la captura pone «2026» y los tramos de participantes llegan solo hasta «31-40». Termina en la misma lista de productos y en el mismo carrito.
- **Tres formularios de contacto distintos** (pie, `/contactar` y Mi Fiesta) y dos teléfonos sin decir para qué es cada uno.
- **El WhatsApp depende de las cookies:** rechazar las opcionales, que es lo que pide el RGPD, desactiva el canal que más convierte en este público (despedidas organizadas por grupos de amigos desde el móvil).
- **El precio llega tarde:** se ve solo en la ficha, y solo con JS. Cambia según la ciudad (Bea: Sevilla 180 €, Huelva 200 €, Cádiz 210 €, Córdoba 220 €, Badajoz 300 €; `precios_por_ciudad.json` / inventario), pero el listado no lo muestra.
- **Señales técnicas de abandono:** «Combinación no disponible», «Recalculando precio…» y «Procesando….» aparecen como texto en el HTML de limusinas, barcos y restaurantes. «Nº de fiesta 2017-…» y «Publicado: 03/04/2017 00:00:00» en la ficha de Bea dan sensación de web antigua.
- **Contradicciones que restan confianza:** «+25 años» (home), «Nos avalan 18 años de experiencia» (índice de stripers) y «agencia desde el año 2000» (metas).

---

## 4. Embudo propuesto (compatible con kit)

Principio: **el cliente ve el precio en cuanto elige ciudad, y en dos toques tiene en WhatsApp un mensaje que el PPA puede contestar sin preguntar nada más.** Sin backend, sin registro y sin formularios: solo `BotonWhatsApp` y `BotonLlamada`.

### 4.1 Recorrido nuevo (striper en Valencia)

1. Home: «¿Dónde es la fiesta?» (selector de las ~60 ciudades con catálogo, no de 1.000 municipios) → `/stripers/valencia`. **2 toques.**
2. Listado con tarjetas que ya muestran **«180 € en Valencia · show 15–20 min»** y un botón de WhatsApp en cada tarjeta.
3. Ficha: en móvil, barra fija abajo con «Reservar por WhatsApp» y el precio; mini-asistente opcional de **3 preguntas con botones** (fecha: «Este finde», «Elegir día»; hora: «Cena», «Noche», «Madrugada», o una hora; lugar: «Valencia capital», «Otro pueblo», que pide escribir el nombre) que solo **compone el mensaje**.
4. WhatsApp se abre con el mensaje hecho. **De 4 a 6 toques, 0 campos obligatorios.**

### 4.2 «Mi Fiesta» sin backend

- Lista en `localStorage` (clave tipo `mi-fiesta`): artista o pack, ciudad y precio mostrado. Es almacenamiento necesario para una función que pide el usuario: no necesita banner, pero hay que explicarlo en la política de cookies (hoy ya existe `CARTFIESTA` con el mismo fin).
- Botón «+ Añadir a Mi Fiesta» en cada tarjeta y ficha, y un contador en la cabecera.
- Página `/mi-fiesta`: lista editable, total orientativo («desde»), nº de personas y fecha, y un único CTA, **«Enviar mi fiesta por WhatsApp»**. Sin nº de fiesta, sin nombre de fiesta y sin cuenta.
- **Adaptación de kit:** core limita `mensajeWhatsapp` a 200 caracteres en `site.config`. El mensaje de Mi Fiesta se compone en el cliente y puede ser más largo (wa.me admite textos de unos 2.000 caracteres sin problema). Ese límite es para el texto fijo del config, no para lo que compone el asistente. Hay que comprobar que `BotonWhatsApp` no recorta.
- **Regla de kit (§11):** el componente cliente de Mi Fiesta recibe los datos como props o solo importa tipos, para no meter zod en el navegador.

### 4.3 Asistente de la home (sustituye a `/es/asistente`)

4 preguntas con botones: **ciudad** → **qué celebráis** (soltera, soltero, mixta, cumpleaños, empresa o grupo, otra fiesta: los 6 tipos actuales) → **cuántos sois** (2–10, 11–20, 21–30, más de 30) → **qué os apetece** (multiselección: stripers, boys, discobus, limusina, cena, barco, actividad, alojamiento, «Sorpréndenos»). Termina en (a) la página de packs de esa ciudad filtrada y (b) el botón «Pedir propuesta por WhatsApp». Se quita el presupuesto por persona con teclado propio. Si el cliente quiere conservarlo, que sean 4 botones de tramo.

**SEO:** las 397 URL `/es/asistente/<tipo>-en-<ciudad>` tienen tráfico de búsqueda potencial («despedidas de soltera en Sevilla»). Que pasen a páginas estáticas de «tipo de fiesta + ciudad» con su listado y el CTA, y no a un configurador. Esto se coordina con el informe de SEO y arquitectura.

### 4.4 «Te llamamos» y contacto

- Se quitan el formulario del pie y el de `/contactar` con reCAPTCHA (sin backend, y reCAPTCHA pone cookies de Google).
- En su lugar: **«¿Prefieres que te llamemos?»** como `BotonWhatsApp` con el mensaje «Hola, ¿me podéis llamar? Es para una [despedida] en [ciudad] el [fecha]». El número del cliente ya lo trae WhatsApp.
- Para cenas de empresa (clientes que a veces no usan WhatsApp), `BotonLlamada` y el email se ven también en la cabecera de escritorio.

### 4.5 WhatsApp flotante

Se cambia el widget de terceros (*WidgetWhats*, bloqueado tras el consentimiento) por un enlace directo `wa.me/34XXXXXXXXX?text=…`, que no carga nada de terceros ni pide consentimiento (es lo que hace `BotonWhatsApp` de core). En móvil, **barra inferior combinada [WhatsApp | Llamar]** en lugar del botón flotante que hoy tapa texto (capturas 03 y 04 móvil).

---

## 5. ¿Mantener carrito y pago online? Recomendación para Ysst

**Datos:** hoy no se cobra dentro del flujo (§1). La disponibilidad la confirma una persona porque depende de cada artista y proveedor, y cada proveedor tiene su política de cancelación (Aviso legal: «cada proveedor de servicio tiene su propia política de cancelación»). El suplemento por desplazamiento se calcula por km.

| Opción | Pros | Contras |
|---|---|---|
| **A. WhatsApp + enlace de pago del PPA (recomendada)** | Cabe en kit (sin backend); de 14–18 pasos a 4–6; el PPA ya hace hoy ese trabajo; sin datos personales que custodiar ni registro; Bizum y Redsys siguen siendo los métodos de pago (enlace de pago o Bizum al confirmar) | Depende de que el PPA conteste rápido, también de noche y en fin de semana (hay que medirlo); el cliente no paga «solo»; los presupuestos se pierden si no se lleva un registro en WhatsApp Business (etiquetas) |
| **B. Mantener carrito con pago Redsys en la web** | Reserva sin hablar con nadie, a cualquier hora; la señal queda cobrada | Backend, base de datos, cuentas y PCI/Redsys: **fuera de kit** y fuera del «menos de una tarde»; obliga a llevar disponibilidad en tiempo real de decenas de artistas (hoy no existe); pagos de servicios sin confirmar, con devoluciones y disputas; con la política de cancelación actual (50–100 %), cobrar antes de confirmar genera conflictos |
| **C. Híbrido por fases** | Empieza con A; si los datos lo piden, se añade luego un «Pagar señal» con un enlace de pago fijo por servicio (Stripe Payment Links, Redsys «pago por enlace» o Bizum), sin carrito | Hay que mantener enlaces por servicio y ciudad (el precio varía por ciudad: 280+ combinaciones solo en stripers y boys) |

**Recomendación: A ahora y C como opción a medio plazo si el cliente lo pide.** Lo que pesa más: el negocio ya trabaja así (CONTRATAR → llamada en minutos) y la caja de la ficha ya no puede dar un precio final cerrado (suplemento por km, «Combinación no disponible»). El carrito añade pasos sin dar seguridad. **Antes de decidir, preguntar al cliente** qué parte de sus reservas entra hoy por el carrito, cuál por teléfono y cuál por WhatsApp (§9). Si el carrito trae una parte importante de las ventas y el pago se hace realmente online, la opción B o C gana peso.

---

## 6. CTAs por tipo de página

Número de WhatsApp: **pendiente** (no se sabe cuál de los dos móviles tiene WhatsApp; ver §9). En los ejemplos, `[fecha]` y `[nº]` los rellena el asistente; si el usuario no responde, se quita la línea.

| Página | CTA primario | CTA secundario | Mensaje precargado (ejemplo real) | Confianza junto al CTA |
|---|---|---|---|---|
| **Home** | «Organiza tu fiesta» → asistente (§4.3) | «Llamar» (`BotonLlamada`) | «Hola, estoy organizando una despedida de soltera en Sevilla para 12 personas el [fecha]. ¿Qué me proponéis?» | «4,7/5 · +500 reseñas en Google» (pendiente de verificar), años en el sector (cifra a unificar), «Confirmamos disponibilidad en minutos» |
| **Índice de categoría** (`/stripers`) | Selector «¿En qué ciudad?» | «Pregúntanos por WhatsApp» | «Hola, busco una striper para una despedida de soltero. ¿En qué ciudades tenéis disponibilidad el [fecha]?» | «Artistas en +40 ciudades» (contar de datos: 46 ciudades con página de stripers), fotos reales (pendiente de confirmar) |
| **Listado por ciudad** (`/stripers/valencia`) | En cada tarjeta: «Reservar» (WhatsApp) | «+ Mi Fiesta» | «Hola, me interesa Luna (striper) en Valencia, 180 €. ¿Está disponible el [fecha] a las [hora]?» | Precio «180 € en Valencia», duración «show 15–20 min · unos 30 min en total» |
| **Ficha de artista** | «Reservar a Luna por WhatsApp» (barra fija en móvil) | «Llamar» · «+ Añadir a Mi Fiesta» | «Hola, quiero reservar a Luna (striper) en Valencia. Precio en web: 180 €. Fecha: [fecha] · Hora: [hora] · Lugar: [Valencia capital / pueblo] · Somos [nº]. ¿Está disponible?» | IVA incluido, duración, «Se desplaza a domicilio, restaurante, limusina o discobus» (texto actual), política de cancelación en un desplegable, «+18» |
| Ficha de artista (otra ciudad) | Igual | | «Hola, quiero reservar a Bea (striper) en Huelva. Precio en web: 200 €…» | |
| **Ficha de boy** | «Reservar a Ronnie por WhatsApp» | | «Hola, quiero reservar a Ronnie (boy) en Albacete. Precio en web: 230 €. Fecha: …» | |
| **Ficha de pack** | «Pedir este pack por WhatsApp» | «+ Mi Fiesta» | «Hola, nos interesa el pack Día y noche total en Sevilla (105 €/persona). Somos [10] → 1.050 €. Fecha: [fecha]. ¿Hay plazas?» | Lista «Incluye», horarios del barco, «IVA incluido» |
| Ficha de pack (Alicante) | Igual | | «Hola, nos interesa el pack Basic: cena + espectáculo en Alicante (45 €/persona). Somos [nº]. Fecha: [fecha].» | Mensaje de promoción del propio pack si el cliente lo confirma (en el HTML: «Si sois más de 15 participantes, 1 es gratis») |
| **Restaurante / barco** | «Reservar mesa / plazas por WhatsApp» | «Ver menú» | «Hola, queremos reservar en Pilsen (Alicante), 33 €/persona, para [nº] personas el [fecha]. ¿Qué menús tenéis?» · «Hola, nos interesa la Fiesta en barco en Alicante (79 €/persona) para [nº] el [fecha].» | Temporada («De mayo a septiembre»), mapa con consentimiento (core) |
| **Limusina / discobus** | «Reservar por WhatsApp» | «+ Mi Fiesta» | «Hola, quiero el Hummer rosa 12 pax en Barcelona (250 €, IVA incluido). Fecha: [fecha] · Hora: [hora] · Duración: [1 h] · ¿Añadís bebida?» · «Hola, quiero el Discobus Rosa 20 pax en Sevilla (250 €)…» | Plazas, duración, extras |
| **Tipo de fiesta** (`/despedidas-de-soltera/sevilla`) | Asistente con ciudad y tipo ya rellenos | Packs destacados | «Hola, organizo una despedida de soltera en Sevilla para [nº]. Nos interesa: [lo marcado]. Fecha: [fecha].» | Reseñas de despedidas (si existen y el cliente las valida) |
| **Mi Fiesta** | «Enviar mi fiesta por WhatsApp» | «Seguir añadiendo» | Ver §6.1 | «Sin compromiso: te confirmamos la disponibilidad y el precio final por WhatsApp» |
| **Contacto** | WhatsApp | Llamar 699 51 30 32 / 615 82 78 61, email | «Hola, os escribo desde vuestra web. Tengo una duda sobre…» | Horario de atención (pendiente), mapa (core) |
| **404** | «Ver servicios en tu ciudad» | WhatsApp | `MENSAJE_NO_ENCONTRADA` de core | |

### 6.1 Mensaje de «Mi Fiesta» (ejemplo)

```
Hola, quiero organizar mi fiesta con Martín Espectáculos:
• Ciudad: Sevilla · Fecha: 14/03/2027 · Somos: 10
• Pack Día y noche total – 105 €/persona (1.050 €)
• Bea (striper) – 180 €
• Discobus Rosa 20 pax – 250 €
Total orientativo: 1.480 € (sin desplazamiento)
¿Me confirmáis disponibilidad?
```
(Los precios son los que publica hoy la web para Sevilla; el total es la suma de lo elegido y la fecha es un ejemplo.)

### 6.2 Textos de los botones

- Primario: **«Reservar por WhatsApp»** (en la ficha, «Reservar a <nombre>»). Evitar «Contratar»: promete una compra que no ocurre.
- Secundario: «Llamar», «+ Mi Fiesta», «Ver precio en mi ciudad».
- Fuera: «+ info» y «Ver más» duplicados. La tarjeta entera enlaza a la ficha.
- Todos los botones de WhatsApp llevan `LogoWhatsApp` de core.

---

## 7. Cómo mostrar el precio

1. **En el HTML, no solo con JS** (impacto alto): el precio sale de los datos (`precios_por_ciudad.json` + catálogo) en el build. Termina con los «Pendiente de calcular» del HTML servido.
2. **Formato en la ficha:** «**180 €** en Valencia capital · IVA incluido». Si la ficha existe en varias ciudades, una tabla «Precio por ciudad» con enlace a cada versión (Bea: Sevilla 180 € · Huelva 200 € · Cádiz 210 € · Córdoba 220 € · Badajoz 300 €).
3. **En tarjetas e índices:** «desde 180 €» (el mínimo entre ciudades) en el índice nacional y el precio exacto en el listado de una ciudad.
4. **Packs y servicios por persona:** «**105 €/persona** · 1.050 € para 10». El precio por persona va grande, porque es lo que compara el grupo (hoy está al revés, captura 10).
5. **Suplemento por desplazamiento:** hoy se calcula con Google Maps sobre 271 localidades. Sin backend hay dos opciones:
   - (a) **Recomendada si el cliente da la regla:** texto fijo «Precio en <ciudad> capital. Fuera de la capital hay un suplemento por km desde la capital» más una tabla por zonas o radios (por ejemplo «hasta 20 km: +X €»), que solo se rellena con cifras del cliente.
   - (b) Si no hay regla fija: «Fuera de <ciudad> capital te confirmamos el suplemento por WhatsApp», y el asistente pregunta el pueblo para que vaya en el mensaje.

   Quitar el cálculo con Google Maps también elimina una llamada a terceros.
6. **Extras** (bebidas en limusina, menús de restaurante): «desde» y la lista de opciones como texto; el precio final se confirma por WhatsApp.
7. Sin datos de precio en una ciudad: «Consultar precio» y el botón de WhatsApp. Nunca inventar ni copiar el de otra ciudad.

---

## 8. Elementos de confianza (dónde y cuáles)

| Elemento | Dónde | Estado |
|---|---|---|
| «4,7/5 · +500 reseñas en Google» con enlace a la ficha | Hero, junto al CTA de la ficha y en Mi Fiesta | Lo dice la home; **verificar** la cifra actual |
| Años en el sector | Hero y pie | **Unificar**: +25, 18 o «desde 2000» |
| «IVA incluido» | Junto a cada precio | Ya existe |
| «Te confirmamos disponibilidad en minutos» | Bajo cada botón de reserva | Lo dice hoy Mi Fiesta; confirmar el horario real de respuesta |
| Política de cancelación resumida (50 % hasta 15 días…) | Desplegable en la ficha y en Mi Fiesta | Está en el Aviso legal; **revisar** con el cliente porque la redacción es confusa |
| Formas de pago (Bizum, tarjeta) | Bajo el CTA de Mi Fiesta, con «se paga al confirmar» | Solo si se confirma el método real |
| «Fotos reales» | Galería de cada artista | Aparece en algunas metas; **confirmar** que se puede afirmar |
| Discreción y +18 | Pie y fichas de espectáculos | Pendiente de redactar con el cliente |

---

## 9. Prioridades

| # | Propuesta | Impacto | Por qué |
|---|---|---|---|
| 1 | WhatsApp directo (`wa.me` con número) en todas las páginas, sin depender de cookies; barra móvil [WhatsApp \| Llamar] | **Alto** | Hoy el canal principal queda bloqueado al rechazar las cookies |
| 2 | Precio por ciudad en el HTML, en tarjetas y fichas | **Alto** | Es lo primero que compara el grupo; hoy sale «Pendiente de calcular» o no sale |
| 3 | Botón de reserva con mensaje compuesto (artista o pack + ciudad + fecha + personas) | **Alto** | Ahorra la primera ronda de preguntas del PPA |
| 4 | Quitar registro, login, nº de fiesta y CONTRATAR/VER DISPONIBILIDAD | **Alto** | 6 campos con contraseña para acabar en «te llamamos» |
| 5 | Mi Fiesta en el navegador → WhatsApp | Medio | Conserva el valor de «organizar varias cosas» sin backend |
| 6 | Asistente de 4 preguntas en la home | Medio | Sustituye al buscador y al configurador con teclado propio |
| 7 | Suplemento por desplazamiento como regla fija o por WhatsApp | Medio | Quita Google Maps y el desplegable de 271 pueblos |
| 8 | Quitar los formularios «Te llamamos» y de contacto con reCAPTCHA | Medio | Sin backend y sin cookies de Google |
| 9 | Unificar cifras de confianza y quitar fechas de 2017 | Bajo | Coherencia |

---

## Qué debe pedir el prompt de Claude Design

1. **Barra inferior fija en móvil** en todas las páginas: [WhatsApp (con `LogoWhatsApp`) | Llamar]; en la ficha, la barra muestra también el precio («180 € · Valencia») y el botón «Reservar a <nombre>».
2. **Tarjeta de artista o servicio** con foto, nombre, ciudad, **precio de esa ciudad**, duración o plazas, botón de reserva por WhatsApp y «+ Mi Fiesta». Toda la tarjeta enlaza a la ficha. Sin «+ info» ni «Ver más».
3. **Bloque de reserva de la ficha** (columna lateral fija en escritorio; en móvil, justo después de la primera foto): precio grande + «IVA incluido» + mini-asistente de 3 preguntas con botones (fecha, franja horaria, capital u otro pueblo) que muestra **la vista previa del mensaje** de WhatsApp antes de abrirlo + «Añadir a Mi Fiesta» + política de cancelación en un `<details>`.
4. **Tabla «Precio por ciudad»** en las fichas que existen en varias ciudades, con enlace a cada versión.
5. **Precio por persona como cifra principal** en packs, restaurantes y barcos, con el total para N personas al lado y un selector de nº de personas que solo recalcula en pantalla.
6. **Aviso de suplemento por desplazamiento** como texto o tabla junto al precio (sin mapa ni cálculo con Google).
7. **Página Mi Fiesta**: lista editable, fecha, nº de personas, total orientativo y un solo botón «Enviar mi fiesta por WhatsApp», con la vista previa del mensaje; estado vacío con accesos a packs de la ciudad; contador en la cabecera.
8. **Asistente de la home** (ciudad → tipo de fiesta → nº de personas → qué os apetece, multiselección) con progreso, que termina en packs filtrados y en «Pedir propuesta por WhatsApp». Sin teclado numérico propio ni campos de texto, salvo el pueblo.
9. **Selector de ciudad** persistente (las ~60 ciudades con catálogo), que cambia los precios mostrados en toda la web.
10. **Franja de confianza** junto a cada CTA principal: reseñas de Google, años, «IVA incluido», «confirmamos en minutos», formas de pago; todo con datos del `config`, ocultos si faltan.
11. Ningún formulario, login ni reCAPTCHA; ningún widget de WhatsApp de terceros; mapa y cookies con los componentes de core.
12. Mensajes de WhatsApp compuestos en el cliente (pueden pasar de 200 caracteres); componentes cliente sin importar valores de `site.config`, solo tipos.

## Preguntas para el cliente

1. ¿Qué número tiene WhatsApp (699 51 30 32, 615 82 78 61 o los dos)? ¿Es WhatsApp Business? ¿Quién contesta, en qué horario y en cuánto tiempo, también de noche y en fin de semana?
2. ¿Qué parte de las reservas entra hoy por el carrito o Mi Fiesta, cuál por teléfono y cuál por WhatsApp? ¿Algún cliente paga online desde la web sin hablar antes con vosotros?
3. ¿Cómo se cobra hoy? ¿Hay señal o pago completo, con Redsys, Bizum o transferencia, y cuándo (al confirmar, antes del evento, el mismo día)?
4. ¿Cómo se calcula el suplemento por desplazamiento (€/km desde la capital, tramos, mínimo)? ¿Podemos publicarlo como tabla?
5. ¿Los precios de `precios_por_ciudad` están al día? ¿Cuál es el «precio en capital» de cada artista en cada ciudad? ¿Cambian en fin de semana o temporada?
6. ¿Qué cifra de experiencia usamos (+25 años, 18 años, desde 2000)? ¿Siguen siendo 4,7/5 con +500 reseñas en Google? ¿Cuál es el enlace a la ficha?
7. ¿La política de cancelación del aviso legal sigue vigente? ¿Se puede resumir en la ficha?
8. ¿Se puede decir «fotos reales» de todas las artistas?
9. ¿Necesitáis el login y el historial de fiestas para algo interno (clientes que repiten, empresas)?
10. ¿Las promociones que aparecen en los packs («Si sois más de 15 participantes, 1 es gratis») siguen vigentes?
11. Para cenas de empresa: ¿necesitáis factura o presupuesto formal por email? Si es así, el email se queda como CTA secundario en esas páginas.
