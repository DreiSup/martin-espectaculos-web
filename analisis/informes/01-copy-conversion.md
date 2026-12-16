# 01 · Copy para convertir — martinespectaculos.com

Informe de la especialidad «copy para convertir». Fuentes: `analisis/inventario/*.md` (rastreo del 16/12/2026), `analisis/datos/catalog.json` y capturas de `analisis/capturas/`. Cada propuesta lleva su impacto (alto, medio o bajo). Las cifras del negocio que no constan en la web aparecen como pregunta para el cliente.

**Regla de oro para este rediseño:** el copy nuevo **envuelve** los datos de cada ficha y nunca los sustituye. Nombre, textos propios del artista, atributos (altura, nacionalidad, edad, vestuario), duración, ciudades, precios por ciudad y fotos pasan tal cual al archivo de datos. Lo que cambia es el orden, los titulares, los bloques comunes, los CTA y la ortografía de los **textos de la agencia**. En los textos de los artistas, cualquier corrección se propone aparte para que el cliente la apruebe (ver §5).

---

## 1. Diagnóstico

### 1.1 Propuesta de valor: existe, pero está repartida

La web tiene una buena propuesta de valor, pero nunca la dice entera en un solo sitio:

| Pieza | Dónde aparece hoy | Problema |
|---|---|---|
| Lo organizamos todo (show, cena, transporte, noche, alojamiento) | Texto largo de `/es/despedidas-de-soltera` y `/es/despedidas-de-soltero`, al final | Va al final de un muro de texto. La home solo dice «+25 años organizando tus fiestas en toda España» |
| Precio al momento para tu localidad, con desplazamiento calculado | Índice de stripers («una web única que calcula la distancia hasta tu localidad») y la caja de precio de la ficha (captura `04-striper-ficha-movil.jpg`: «180,00 € · IVA incluido · Desplazamiento calculado») | Es el gran diferencial y se cuenta en una frase enterrada |
| El artista va a donde estéis (restaurante, casa, limusina, discobús) | Índice de stripers y página de Sevilla | Solo en dos páginas |
| Presupuesto en minutos, sin PDF eternos | `/es/despedidas-de-soltero`: «nada de largas esperas… ni largos pdf» | Muy buen argumento, invisible |
| Prueba social | Home: «★★★★★ 4,7/5,0 y +500 reseñas en Google» | Solo en la home. Ninguna ficha ni página de ciudad lo repite |
| Trato personal frente a precio | «no somos los más baratos… la calidad del trato personalizado» | Honesto y diferencial, pero escondido |

**Impacto alto.** La home (captura `01-home-movil-pantalla.jpg`) solo ofrece un H1 de antigüedad y un buscador «Dónde / Qué buscas». No dice qué gana el visitante.

### 1.2 Incoherencias que restan confianza (impacto alto)

- **Antigüedad contradictoria.** Según la página, la web dice «18 años» (índice de stripers, `/es/fiestas/despedida-mixta`, fichas de boys como Crysthian: «18 nos avalan»), «20 años» (despedidas), «22 años» (meta de Tenerife), «+25 años» (home), «25 nos avalan» (Badajoz), «26 años de experiencia» y «desde el año 2000» (meta de Cáceres; pie «2000 - 2026»). Propuesta: una sola cifra calculada a partir del año de fundación, que el cliente debe confirmar.
- **Meta descriptions con datos que no cuadran:**
  - Ficha de Dante: «**Rubén** boys en Barcelona… | **150€**». El artista se llama Dante y su precio en Barcelona es 180,00 €.
  - Ciudad de Girona: «llamanos **|150€**». Las stripers de Girona cuestan 220,00 € (Anabel).
  - Pack Discobus Party Alicante: «desde **25 euros** por persona». El precio publicado es 23,50 €.
  - Ciudad de Burgos: «270€ Precio para Burgos». Habría que comprobarlo contra la ficha de Miriam.

  Propuesta: generar title y description **desde los datos** (nombre, ciudad, precio desde), nunca escritos a mano.
- **Ciudades sin oferta y páginas vacías.** Hay 13 páginas de ciudad de stripers que dicen «No se encontraron resultados» (Cáceres, Ciudad Real, Soria…), 7 de boys, 22 de `alquiler-limusinas` y 7 de `alquiler-de-limusinas`. Además, 6 páginas de ciudad de stripers (Albacete, Ávila, Barcelona, Granada…) no tienen title ni H1. Una página que promete «Stripers en Soria» y no enseña a nadie es la peor experiencia posible.
- **Política de privacidad con el nombre de otra empresa:** «…noticias de **Pentacion**» (`/es/web/aviso-legal`). Es un problema legal y de confianza, no solo de copy.
- **Valoración por ficha.** Hay fichas con 3,47 (Susi), 3,73 (Adara) o 3,75 (Anabel), y 256 fichas del catálogo con valoración 0. Si se muestran, contradicen el 4,7 de Google. No sabemos de dónde salen (pregunta al cliente).

### 1.3 Tono

Hoy mezcla tres registros: el comercial gritado («¿Te las vas a perder...?», «Entra YA», «¡¡La diversión está asegurada!!»), el de SEO de relleno («Stripers Sevilla a domicilio | Striper en Sevilla al mejor precio») y el de agencia cercana, que es el mejor («te atenderemos gustosamente», «no somos los más baratos»). También alterna el **tú** y el **vosotros** dentro del mismo párrafo («Te lo ponemos fácil… ¿A que esperáis?»).

**Propuesta (impacto medio):** tono de agencia cercana, segura y con humor medido. Pícaro, nunca vulgar. **Tú** para quien organiza, porque es una persona la que escribe por WhatsApp y paga. **Vosotros** solo para describir lo que vivirá el grupo («se queda a hacerse fotos con vosotros»). Fuera las mayúsculas gritadas, los «!!» dobles y los «…» de suspense.

### 1.4 Ortografía y estilo (impacto medio; alto en titles, H1 y nombres de categoría)

| Hoy | Propuesta | Evidencia |
|---|---|---|
| «striper/stripers» (≈480 apariciones) frente a «stripper/strippers» (≈66), mezclados incluso en la misma ficha | En el texto visible, **stripper / strippers** (grafía correcta del anglicismo). La URL `/stripers/` se decide con SEO (ver pregunta 3); si se mantiene, no pasa nada | Índice de stripers: «Stripers para eventos…» y, dos párrafos después, «para contratar un stripper» |
| «Gogos», «gogó» | **gogós** (plural con tilde) | Índice `/es/servicios/gogos`, H1 «Gogos» |
| «Discobus», «Discobús» | **discobús** en el texto; «Discobus Party» como nombre propio de pack | Packs y categoría |
| «15m a 20m», «30m aproximadamente» | «15–20 min», «unos 30 min en total» | 36 fichas de stripers y 40 de boys |
| «1,75cm», «1'72cm», «1'80» | Mostrar como «1,75 m», «1,72 m», «1,80 m» (formato de presentación; el dato original se guarda tal cual) | Adara, Anabel, Dante |
| «whastapp» (12), «tán» (28: «tán sólo», «tán aseguradas»), «podeis», «dudeis», «abalan», «acitivades», «bollybood», «pool dance», «simpátia», «despeues», «Boat Part», «depedidas», «kilometros», «telefono», «Cordoba» sin tilde en titles | WhatsApp, tan, podéis, dudéis, avalan, actividades, bollywood, pole dance, simpatía, después, Boat Party, despedidas, kilómetros, teléfono, Córdoba | Recuento con `grep` sobre el inventario |
| «¿ A que esperáis» (espacio y sin tilde) | «¿A qué esperáis?» | Índice de stripers, ciudad de Sevilla |
| «SI estás buscando packs…» (title) | Ver §3 | Title de `/es/packs/packs-despedidas` |
| «Dia y noche total» y «Día y Noche Total» (el mismo pack con dos grafías), «premium \| Cena…» en minúscula, «espectaculo» sin tilde en los nombres de pack | Formato único: **Nombre · qué incluye** («Premium · cena + discobús o limusina + espectáculo + reservado VIP») | Lista de packs (inventario, líneas 351–1734) |
| «Publicado: 01/05/2024 00:00:00» visible en cada ficha | Quitarlo de la vista. Una fecha de 2017 sugiere que la ficha está abandonada | Todas las fichas |
| La meta description pegada como primer párrafo de la ficha («Contratar una stripper en Murcia y cualquier localidad Martin Espectaculos te lo pone fácil») | Sacarla del cuerpo. Se queda solo como meta (generada) | Adara, Anabel, Bea, Susi… |
| «Contenido externo pendiente de permiso. Configurar cookies» en mitad de la ficha | Miniatura con el texto «Ver su show en YouTube» o «Ver su Instagram» y un enlace externo (regla de kit: sin iframes sin consentimiento) | Anastasia, Anais |

### 1.5 Textos duplicados

- **Bloque de duración** («El espectáculo tiene una duración aproximada de entre 15m a 20m…»): repetido en 36 fichas de stripers y 40 de boys, con variantes («30m proximadamente» en Bea). No es un problema si deja de ser texto suelto y pasa a ser un **bloque estructurado común** («Cómo es el show»), alimentado por un dato `duracion` por categoría.
- **Páginas de ciudad.** La mayoría solo tienen H1 y rejilla, sin texto propio. Sevilla repite casi palabra por palabra el texto del índice. Los textos largos de `/es/despedidas-de-soltera` y `/es/despedidas-de-soltero` son el mismo con «novia/novio» cambiado. Para la ciudad se propone una plantilla con **datos reales de esa ciudad** (artistas, precio desde, packs, servicios disponibles) en lugar de párrafos clonados (§4.3).
- **Muletillas:** «en tan sólo 2 minutos» aparece en 22 meta descriptions de fichas de stripers y boys. Se puede usar una vez, como microcopy del CTA, no como relleno.

### 1.6 Objeciones sin resolver

| Objeción del organizador | Qué dice hoy la web | Hueco |
|---|---|---|
| ¿Cuánto dura y qué incluye? | 15–20 min de show y unos 30 min en total con fotos | Resuelto, pero enterrado. Debe ir arriba, junto al precio |
| ¿A dónde va? | Restaurante, domicilio, limusina o discobús; «a la localidad más remota» | Resuelto en el índice. Falta en la ficha |
| ¿Cuánto cuesta el desplazamiento? | «dependerán de los kilómetros siempre desde la capital» y la caja «Desplazamiento calculado: 0 km» | Falta la regla clara (¿cuánto por km?, ¿desde dónde?) → **pregunta** |
| ¿Cómo se paga? ¿Hay señal? | Logos de Redsys, Visa, Mastercard y Bizum en el pie (captura de ficha) | No se explica el proceso (¿señal?, ¿resto al artista?) → **pregunta** |
| ¿Y si cancelo? | Solo en el aviso legal: 50 % hasta 15 días antes; sin devolución de la reserva entre 15 y 5 días (se puede aplazar); 100 % a menos de 5 días; cada proveedor tiene su propia política | El texto general se contradice («hasta 15 días: 50 %» frente a «de 5 a 15 días: sin devolución»). Hay que aclararlo con el cliente y resumirlo en las FAQ |
| ¿Es seguro, discreto y puntual? | Solo «educado, divertido, puntual» en Dante y «garantía 100 %» en Dante | Ningún mensaje de agencia sobre profesionalidad, discreción o puntualidad → **pregunta** qué pueden garantizar |
| ¿Las fotos son reales? | Meta de Cáceres: «Fotos reales y actualizadas» | Si es cierto, es un gran argumento: va al lado de la galería. Hay fotos de 2017 (Ari) → **pregunta** |
| ¿Qué pasa si la artista elegida no está disponible? | Nada | **Pregunta** (¿sustitución equivalente?) |
| ¿Hasta dónde llega el show? | En despedidas de soltero: «striptease clásico integral o un espectáculo fuerte… show doble» | Hace falta una explicación sobria de los niveles de show que existen, sin explicitar, y si cambian el precio → **pregunta** |
| ¿Hay edad mínima? | Nada visible | Aviso +18 en las categorías de adultos (impacto alto, también legal) |

### 1.7 Prueba social y urgencia

- **Prueba social real disponible:** 4,7/5 y +500 reseñas en Google (home), +25 años (por unificar), clientes que repiten («clientes que repiten de un año para otro»), el testimonio de una boda en Jaén en el índice de limusinas y los méritos de cada artista (Anais: «chica Playboy 2019»; Anabel: «modelo de fotografía, publicidad y pasarela»; Dante: «7 temporadas en Miami»; Bea: gogó en discotecas de Ibiza). Hoy los méritos se pierden en el párrafo. Propuesta: sacarlos como **«Lo que la distingue»**, una línea destacada con el texto original.
- **Urgencia y escasez que la propia web ya afirma** (no hay que inventar nada): boat party con «plazas limitadas, recomendamos reservar con bastante tiempo»; Cádiz: «reservar con al menos un mes de antelación, especialmente en primavera y verano»; alojamiento para grupos «cada vez más difícil»; localidades lejanas: «llamar con antelación». No se proponen contadores falsos ni «solo quedan 2».

---

## 2. Mensaje principal y home

**Mensaje principal (impacto alto):**

> **Tu despedida, resuelta en un WhatsApp.**
> Stripper o boy, cena, discobús, limusina, barco y noche: lo organizamos en tu ciudad, con el precio para tu localidad al momento. Más de [X] años y 4,7/5 en Google (+500 reseñas).

Alternativas de H1 para probar:
1. «Despedidas y fiestas en toda España, con el precio al momento»
2. «Show, cena y fiesta: tu despedida organizada de principio a fin»

**Estructura de texto de la home:**
1. Hero: H1 + subtítulo + selector «¿En qué ciudad?» + «¿Qué celebráis?» (despedida de soltera, de soltero, mixta, cumpleaños, empresa) + CTA «Ver qué hay en mi ciudad». Debajo, la prueba social: «★ 4,7/5 · +500 reseñas en Google».
2. «Elige por dónde empezar»: las 15 categorías con una línea cada una (ver §3).
3. «Cómo funciona», en 3 pasos: *Elige ciudad y fecha → Mira precio con desplazamiento incluido → Confírmalo por WhatsApp o teléfono*.
4. Packs destacados de la ciudad elegida, con el precio por persona («desde X €/persona»; confirmar que es por persona).
5. «Por qué con nosotros»: 4 puntos tomados de la web actual: *Lo organizamos todo · Presupuesto en minutos, sin PDF · El artista va a donde estéis · Trato personal, no el precio más bajo*.
6. Reseñas de Google (texto real; pedir permiso y las reseñas al cliente).
7. FAQ generales (§6.1).
8. CTA final: «Cuéntanos qué celebráis y te lo montamos» + WhatsApp + teléfono.

**Title:** «Despedidas de soltero y soltera en toda España | Martín Espectáculos». **Description:** «Strippers, boys, discobús, limusinas, cenas y barcos en tu ciudad. Precio al momento para tu localidad y reserva por WhatsApp. 4,7/5 en Google.»

---

## 3. Titulares por tipo de página y categoría

Patrón de **título SEO de índice:** «[Categoría] para despedidas y fiestas | Martín Espectáculos». **Ciudad:** «[Categoría] en [Ciudad] · precio al momento | Martín Espectáculos». **Ficha:** «[Nombre], [tipo] en [Ciudad] · desde [precio] € | Martín Espectáculos». **Description generada:** «[Nombre]: show de 15–20 min en [Ciudad] y alrededores, desde [precio] € con IVA. Mira el precio para tu localidad y resérvala por WhatsApp.»

| Categoría | H1 | Subtítulo (con datos que ya da la web) |
|---|---|---|
| Strippers | Strippers para despedidas y fiestas | Show de 15–20 min donde estéis: restaurante, casa, limusina o discobús. Precio con desplazamiento al momento |
| Boys | Boys para despedidas de soltera | Bailarines profesionales con vestuario a elegir. Se desplazan a vuestro restaurante o casa |
| Gogós | Gogós para animar tu fiesta | (Pedir al cliente duración y formato; hoy solo hay 2 fichas) |
| Discobús | Discobús: la discoteca que os lleva de fiesta | «Watios de sonido, luces discoteca, cañón de humo, barra» (texto actual, corregido: vatios) |
| Limusinas | Alquiler de limusinas para despedidas y eventos | Un paseo con cava antes o después de la cena |
| Restaurantes | Restaurantes para despedidas con reservado | Salones privados o restaurantes con animación y espectáculo |
| Restaurantes temáticos | Restaurantes temáticos con show | Cena con espectáculo y ambiente de despedida |
| Boat party | Boat party: vuestra fiesta en el mar | Plazas limitadas: reserva con tiempo (texto actual) |
| Actividades | Actividades para despedidas | Paintball, karting, humor amarillo, escape room y talleres (lista actual) |
| Beauty party y spa | Beauty party y spa para despedidas de soltera | Talleres y tratamientos con música y cava |
| Animadores | Animadores y DJ para fiestas privadas | — |
| Bromas y actores | Bromas y actores para sorprender al novio o la novia | Camareros infiltrados y bromas personalizadas |
| Beach club y pool party | Beach club y pool party | Día de sol y música para el grupo |
| Discotecas | Reservados y entradas en discotecas | Descuentos en locales colaboradores (texto actual) |
| Alojamientos | Alojamiento para grupos y despedidas | Pisos, villas, hoteles o casas rurales: dinos fecha y grupo y lo buscamos |
| Packs | Packs para despedidas: todo incluido, desde [X] €/persona | Cena + espectáculo, discobús, barco o limusina en un solo precio |
| Tipos de fiesta | Despedida de soltera · Despedida de soltero · Despedida mixta: una fiesta, doble diversión (H1 actual, bueno) · Cumpleaños para recordar · Cenas de empresa que no aburren | — |
| Contacto | Cuéntanos tu fiesta | WhatsApp, teléfono y email; respuesta en «unos minutos» (lo promete `/es/mifiesta`; confirmar horario) |

---

## 4. Estructuras modelo

### 4.1 Ficha de artista (stripper, boy, gogó)

Orden pensado para el móvil. **[D]** = dato de la ficha, intacto. **[C]** = copy común de la categoría.

1. Galería con **todas** las fotos [D] (las 18 de Anabel, no una selección) y el vídeo como miniatura con enlace [D].
2. **H1:** nombre [D] + línea «Stripper en [ciudades]» [D].
3. **Caja de precio** fija: «Desde [precio de la ciudad actual] € · IVA incluido» [D] + «En otras ciudades: [lista de precios por ciudad]» [D] + «Fuera de la capital se suma el desplazamiento» [C] + CTA.
4. **Ficha rápida** en chips: altura, nacionalidad, edad [D] · duración 15–20 min / unos 30 min en total [C] · «Va a restaurante, casa, limusina o discobús» [C].
5. **«Sobre [nombre]»:** sus textos propios [D], sin la meta pegada y sin la fecha.
6. **«Lo que la distingue»:** la frase más fuerte de su texto destacada (cita del dato, no invento).
7. **Vestuario a elegir:** chips [D] + «Dinos cuál prefieres al reservar» [C].
8. **«Cómo es el show»** [C]: llega, 15–20 min de show con su coreografía, fotos con el grupo, unos 30 min en total.
9. **«Cómo reservar»** en 3 pasos [C] + FAQ de la categoría (§6.2).
10. «Otras strippers en [ciudad]» [D].

### 4.2 Pack

1. H1 = nombre del pack. Subtítulo = «qué incluye» con iconos (cena · espectáculo · discobús).
2. Precio: «[X] € por persona» [D] (confirmar si es por persona) + ciudad.
3. «Incluye»: lista literal del texto del pack [D].
4. «Elige tu espectáculo»: erótico o humorístico, con enlaces a los boys y strippers de esa ciudad [D].
5. Restaurantes a elegir con su nombre [D] y mapa con consentimiento.
6. «Cómo es la noche»: horario aproximado [C, solo si el cliente lo da].
7. FAQ de packs + CTA de WhatsApp con el pack y la fecha.

### 4.3 Página de ciudad (por categoría)

1. H1 «[Categoría] en [Ciudad]» + subtítulo con **números reales**: «[N] strippers disponibles · desde [precio mínimo] €» (calculado).
2. Rejilla de fichas con nombre, foto, precio en la ciudad y CTA.
3. «También en [Ciudad]»: packs y otros servicios con oferta en esa ciudad (venta cruzada real).
4. Localidades cercanas a las que se desplazan (hoy existe «Ver otras ciudades: Benidorm, Denia, Calpe…» en Alicante).
5. Un párrafo **propio** de la ciudad solo si el cliente lo aporta (como el de Cádiz, que es bueno). Si no, ninguno: mejor corto que clonado.
6. FAQ de la categoría.
7. **Sin oferta** (Soria, Cáceres…): no se publica la página o se convierte en «Aún no tenemos strippers publicadas en Soria. Escríbenos y buscamos para tu fecha» con un CTA de WhatsApp y `noindex`. Esto se decide con SEO.

---

## 5. Ejemplos antes/después (sin cambiar datos)

> En el «después», todo lo que es dato aparece igual que en el inventario. Las correcciones ortográficas dentro del texto propio del artista van marcadas con † para que el cliente las apruebe.

### 5.1 Stripper: Anabel (`/es/servicios/stripers/barcelona/anabel`)

**Antes (resumen literal):** «Anabel / Anabel / Publicado: 28/10/2021 00:00:00 / Si estais pensando en hacer una despedida de soltero en Barcelona con stripper, no dudeis en hacer vuestro pedido de fiesta en tan solo 2 minutos / Anabel, modelo nacional indiscutible con su 1'72cm os dejara sin habla con su espectáculo fino y elegante, para los amantes del buen gusto. Destacar que es modelo de fotografía, publicidad y pasarela / El espectáculo tiene una duración aproximada de entre 15m a 20m… / Vestuario Catwoman… / Altura 1'72cm / Nacionalidad Española»

**Después:**

> **Anabel**
> Stripper en Barcelona, Girona y Tarragona
>
> **Desde 180,00 € en Barcelona** · IVA incluido
> Girona 220,00 € · Tarragona 210,00 € · Fuera de la capital se suma el desplazamiento.
> [Pedir a Anabel por WhatsApp] [Llamar]
>
> `1,72 m` `Española` `Show de 15–20 min` `Unos 30 min en total`
>
> **Lo que la distingue:** modelo de fotografía, publicidad y pasarela.
>
> **Sobre Anabel**
> Anabel, modelo nacional indiscutible con su 1,72 m†, os dejará† sin habla con su espectáculo fino y elegante, para los amantes del buen gusto.
>
> **Vestuario a elegir:** Catwoman · Colegiala · Ejecutiva · Enfermera · Marinera · Policía† · Vaquera · Jugadora de béisbol†
> Dinos cuál prefieres al reservar.
>
> **Cómo es el show:** llega a vuestro restaurante, casa, limusina o discobús; hace su show de 15–20 minutos y después se queda un rato para fotos con vosotros. Unos 30 minutos en total.
>
> [18 fotos en galería]

Meta generada: «Anabel, stripper en Barcelona: show de 15–20 min desde 180 € con IVA. También en Girona y Tarragona. Precio para tu localidad y reserva por WhatsApp.»

### 5.2 Stripper: Bea (`/es/servicios/stripers/sevilla/bea`)

**Antes:** «Bea stripper más demandada en Sevilla para cualquier fiesta o evento por su belleza y simpatía, andaluza " por los cuatro costaos..." Precio al instante / Bea, una espectacular Gogo en las mejores discotecas de Ibiza y striper en Sevilla más demandada para despedidas de soltero y cumpleaños o cualquier fiesta o evento por su simpátia y belleza, andaluza " por los cuatro costaos..." / …30m proximadamente.»

**Después:**

> **Bea**
> Stripper en Sevilla, Huelva, Cádiz, Córdoba y Badajoz *(ver nota)*
>
> **Desde 180,00 € en Sevilla** · IVA incluido
> Huelva 200,00 € · Cádiz 210,00 € · Córdoba 220,00 € · Badajoz 300,00 €
> [Pedir a Bea por WhatsApp] [Llamar]
>
> `Show de 15–20 min` `Unos 30 min en total`
>
> **Lo que la distingue:** gogó en las mejores discotecas de Ibiza y andaluza «por los cuatro costaos».
>
> **Sobre Bea**
> Bea, una espectacular gogó† en las mejores discotecas de Ibiza y la stripper† más demandada en Sevilla para despedidas de soltero, cumpleaños o cualquier fiesta o evento por su simpatía† y belleza, andaluza «por los cuatro costaos».
>
> **Cómo es el show:** (bloque común).
> [12 fotos]

*Nota de datos:* el campo «Ciudades» del rastreo lista Badajoz, Huelva y Sevilla, pero Bea sale en las páginas de Cádiz y Córdoba y tiene precio en las cinco. Hay que confirmar con el cliente en cuántas ciudades actúa. El mismo desfase se ve en Anastasia (precio en Toledo sin estar en su lista) y Ari (en Cuenca sin precio). Bea no tiene altura, nacionalidad ni edad: los chips solo salen si hay dato. No se inventan.

### 5.3 Boy: Dante (`/es/servicios/boys/barcelona/dante`)

**Antes:** meta y primer párrafo «Rubén boys en Barcelona a domicilio… | 150€ con la garantía de Martín Espectáculos / Dante es un chico educado, divertido, puntual y muy guapo por supuesto, es joven y siempre dispuesto para animar vuestra fiesta. Espectáculo elegante y apto para todos los públicos, garantía 100%. Sus 7 temporadas en Miami han hecho moldear su estilo. / …15m a 20m… / Vestuario… / Altura 1'80»

**Después:**

> **Dante**
> Boy en Barcelona, Girona y Tarragona
>
> **Desde 180,00 € en Barcelona** · IVA incluido
> Girona 220,00 € · Tarragona 200,00 €
> [Pedir a Dante por WhatsApp] [Llamar]
>
> `1,80 m` `Show de 15–20 min` `Unos 30 min en total`
>
> **Lo que le distingue:** 7 temporadas en Miami.
>
> **Sobre Dante**
> Dante es un chico educado, divertido, puntual y muy guapo, por supuesto; es joven y siempre está dispuesto a animar vuestra fiesta. Espectáculo elegante y apto para todos los públicos, garantía 100 %. Sus 7 temporadas en Miami han moldeado† su estilo.
>
> **Vestuario a elegir:** Bombero · Policía† · Chico Martini · Oficial y caballero · Ejecutivo · Militar · Cowboy · Piloto de aviación
>
> **Cómo es el show:** se desplaza a vuestro restaurante o casa, hace su show de 15–20 min y se queda para fotos con vosotras. Unos 30 min en total.

Se elimina la meta con «Rubén» y «150€» (error). **Pregunta:** ¿qué significa «apto para todos los públicos» y «garantía 100 %»? Son promesas que hay que poder cumplir.

### 5.4 Pack: Discobus Party Sevilla (`/es/packs/packs-despedidas/sevilla/discobus-party---discobus---espectaculo`)

**Antes:** «Discobus Party | discobus + espectaculo / Publicado: 16/06/2017 / Este pack para despedidas en Sevilla incluye; -1 hora de servicio en Discobús+ Espectáculo erótico con redada policial muy divertida en el mismo Discobús. Puedes elegir entre los distintos Boys y Stripers en Sevilla / No te lo puedes perder. ¡¡La diversión está asegurada!! / Con capacidad hasta 20 plazas homologadas. / [iframe YouTube]»

**Después:**

> **Discobus Party** · discobús + espectáculo
> Sevilla · **48,50 €** *(¿por persona? confirmar)*
> [Reservar este pack por WhatsApp]
>
> **Incluye**
> - 1 hora de servicio en discobús (hasta 20 plazas homologadas)
> - Espectáculo erótico con redada policial muy divertida en el mismo discobús
>
> **Elige tu espectáculo:** boys o strippers de Sevilla → [Bea] [Patricia] [Laura] [Voga] · [boys de Sevilla]
>
> [Miniatura del vídeo: «Ver el discobús en YouTube»] [4 fotos]
>
> **Bueno saber:** el show dura 15–20 min (bloque común) · Grupos de hasta 20 personas por discobús.

### 5.5 Página de ciudad: Strippers en Sevilla (`/es/servicios/stripers/sevilla`)

**Antes:** title «Stripers Sevilla a domicilio | Striper en Sevilla al mejor precio | Martín Espectáculos»; dos H1 («Stripers en Sevilla» y «¿ A que esperáis para contratar un striper en Sevilla?»); rejilla y, debajo, el texto del índice copiado y cambiado a «Sevilla».

**Después:**

> **H1: Strippers en Sevilla**
> 4 strippers disponibles · desde 180,00 € · Van a toda la provincia
> [Ver precio para mi localidad] [WhatsApp]
>
> [Bea 180 €] [Patricia 180 €] [Laura 180 €] [Voga 180 €] *(precios del asistente de Sevilla)*
>
> **Cómo funciona en Sevilla**
> La artista va a donde estéis, en la capital o en cualquier localidad de Sevilla: el reservado del restaurante, una casa, una limusina o un discobús. Show de 15–20 min y fotos con el grupo; unos 30 min en total. Fuera de la capital se suma el desplazamiento según los kilómetros. Para localidades alejadas, reserva con antelación.
>
> **Completa la noche en Sevilla:** packs Discobus Party · Disco Party Night · Vip Limousine · Boat Dream · discobús rosa o negro (20 plazas) · limusina Lincoln (8 plazas)
>
> FAQ de strippers · CTA final

Title: «Strippers en Sevilla desde 180 € · precio al momento | Martín Espectáculos».

---

## 6. FAQ basadas en lo que la web ya dice

Las respuestas con **[confirmar]** necesitan validación del cliente antes de publicarse.

### 6.1 Generales (home y contacto)
- **¿Cómo reservo?** Por WhatsApp, teléfono (699 51 30 32) o email; te damos presupuesto en minutos (texto de despedidas).
- **¿Cuánto cuesta?** El precio de cada servicio sale en su ficha con IVA incluido; fuera de la capital se suma el desplazamiento.
- **¿Y si cancelo?** Resumen de la política del aviso legal **[confirmar; hoy se contradice]** + «algunos proveedores tienen su propia política y te la damos siempre».
- **¿Cómo se paga?** Tarjeta, Bizum… **[confirmar proceso, señal y momento del pago]**.
- **¿Con cuánta antelación?** Cuanto antes; en primavera y verano, al menos un mes (FAQ de Cádiz); boat party y alojamiento, con más tiempo.
- **¿Podéis organizarlo todo?** Sí: show, cena, transporte, actividades, discoteca y alojamiento.

### 6.2 Strippers, boys y gogós
- ¿Cuánto dura? 15–20 min de show, unos 30 min en total con las fotos.
- ¿Dónde puede actuar? Restaurante (reservado), domicilio, limusina o discobús.
- ¿Va a mi pueblo? Sí, a cualquier localidad; se suma el desplazamiento por km desde la capital.
- ¿Puedo elegir el vestuario? Sí, el de su lista.
- ¿Qué tipos de show hay? **[confirmar con el cliente: clásico, «fuerte», doble; redactar de forma sobria]**.
- ¿Las fotos son reales? **[confirmar]**.
- ¿Y si no está disponible ese día? **[confirmar]**.
- Edad mínima del público y de quien contrata: +18 **[confirmar]**.

### 6.3 Discobús y limusinas
- ¿Cuántos caben? El dato de cada vehículo (p. ej. «hasta 20 plazas homologadas», «8 plazas»).
- ¿Se puede hacer el show dentro? Sí, «también se puede hacer el espectáculo privado en limusina o discobús» (índice de stripers).
- ¿Se puede beber dentro? **[confirmar]**.

### 6.4 Packs
- ¿El precio es por persona? **[confirmar]**.
- ¿Se pueden personalizar? Sí, «todos nuestros paquetes son totalmente configurables» (FAQ de Cádiz).
- ¿Puedo elegir el espectáculo? Erótico o humorístico, con cualquiera de los boys o strippers de la ciudad.

### 6.5 Boat party, beach club y actividades
- ¿Hay que reservar con tiempo? Sí, plazas limitadas.
- ¿Qué pasa si hace mal tiempo? **[confirmar]**.

---

## 7. Microcopy de CTA (impacto alto)

| Lugar | Texto del botón | Mensaje precargado de WhatsApp |
|---|---|---|
| Ficha de artista | «Pedir a [Nombre] por WhatsApp» | «Hola, quiero a [Nombre] ([categoría]) en [ciudad] para el [fecha] a las [hora] en [localidad]. ¿Está disponible?» |
| Ficha, secundario | «Llamar · 699 51 30 32» | — |
| Pack | «Reservar este pack» | «Hola, me interesa el pack [nombre] en [ciudad] para [nº] personas el [fecha].» |
| Ciudad | «Ver precio para mi localidad» | «Hola, busco [categoría] en [localidad, ciudad] para el [fecha].» |
| Home | «Ver qué hay en mi ciudad» / «Cuéntanos tu fiesta» | «Hola, organizo una [tipo de fiesta] en [ciudad] para [nº] personas el [fecha].» |
| Ciudad sin oferta | «Buscamos para tu fecha» | «Hola, busco [categoría] en [ciudad] el [fecha].» |
| Junto a los CTA | «Respuesta en unos minutos» **[confirmar horario]** · «Sin compromiso» (texto actual: «llamar sin ningún compromiso») | — |

Fuera: «CONTRATAR», «Ver más», «+ info» (hoy en cada tarjeta y sin contexto), «Añadir a mi fiesta» si se elimina el carrito, y «Enviar» en el formulario «Te llamamos». El asistente de WhatsApp de kit sustituye al configurador: 3 preguntas (ciudad, tipo de fiesta y nº de personas, fecha) que componen el mensaje.

---

## 8. Prioridades

| # | Acción | Impacto | Por qué |
|---|---|---|---|
| 1 | Mensaje principal y hero de la home con prueba social y CTA | Alto | Hoy no dice qué gana el visitante |
| 2 | Plantilla de ficha con precio y CTA arriba, chips y bloque común | Alto | Las fichas son las páginas que venden; hoy el precio va tras un muro de texto |
| 3 | Titles y meta generados desde los datos | Alto | Elimina errores como «Rubén… 150 €» |
| 4 | Una sola cifra de antigüedad + quitar «Pentacion» | Alto | Confianza y legal |
| 5 | FAQ de objeciones (pago, cancelación, desplazamiento) | Alto | Es lo que hoy obliga a llamar |
| 6 | Ciudades sin oferta: no publicarlas o convertirlas en «buscamos para tu fecha» | Alto | 13 páginas de strippers vacías |
| 7 | Normalizar ortografía de la agencia y nombres de packs | Medio | Credibilidad |
| 8 | Página de ciudad con números reales y venta cruzada | Medio | Contenido único sin clonar |
| 9 | Correcciones † en los textos de los artistas, con aprobación | Bajo | Requisito de «no tocar datos» |

---

## Qué debe pedir el prompt de Claude Design

1. **Hero de la home** con el H1 «Tu despedida, resuelta en un WhatsApp» (o la alternativa), un subtítulo con las categorías, el selector Ciudad + Tipo de fiesta, el CTA «Ver qué hay en mi ciudad» y la prueba social «★ 4,7/5 · +500 reseñas en Google» visible sin hacer scroll en el móvil.
2. **Ficha de artista** en el orden de §4.1: galería completa arriba; nombre + ciudades; **caja de precio fija en el móvil** con el precio de la ciudad actual, «IVA incluido», la lista de precios en otras ciudades y la nota de desplazamiento; chips de atributos que **solo aparecen si hay dato**; bloque «Lo que la distingue»; texto propio; chips de vestuario; bloque común «Cómo es el show»; «Cómo reservar» en 3 pasos; FAQ; «Otras en [ciudad]».
3. **Tarjeta de artista** en las rejillas: foto, nombre, ciudad y «desde X €», con el CTA «Ver ficha». Sin «+ info» ni «Ver más».
4. **Página de ciudad** con un subtítulo de cifras calculadas («N disponibles · desde X €»), rejilla, «Completa la noche en [ciudad]» (packs y servicios de esa ciudad), localidades cercanas y un estado vacío diseñado («Buscamos para tu fecha»).
5. **Ficha de pack** con el nombre en el formato «Nombre · qué incluye», precio «por persona» (pendiente de confirmar), lista «Incluye», selector «Elige tu espectáculo» enlazado a las fichas y restaurantes con el mapa de core.
6. **Componente de FAQ** reutilizable (`<details name>` del registro) con las FAQ por categoría de §6.
7. **CTA de WhatsApp con mensaje precargado** por tipo de página (tabla de §7) y el asistente de 3 pasos en lugar del configurador y el carrito.
8. **Vídeos e Instagram como miniatura con enlace**, nunca iframe, con el texto «Ver su show en YouTube».
9. **Aviso +18** discreto en las categorías de adultos y un tono visual elegante, no explícito.
10. Sin fechas de publicación, sin la meta pegada en el cuerpo y un solo H1 por página.
11. Tipografía y espacio pensados para listas largas de precios por ciudad (hasta 6 ciudades por ficha) y de vestuario (hasta 8 elementos).
12. Bloque «Por qué con nosotros» de 4 puntos y bloque de reseñas reales de Google.

## Preguntas para el cliente

1. ¿En qué año empezó la empresa? Usaremos una sola cifra: hoy la web dice 18, 20, 22, 25 y 26 años.
2. ¿Siguen siendo 4,7/5 y más de 500 reseñas en Google? ¿Nos dais permiso para mostrar reseñas concretas y nos pasáis el enlace de la ficha?
3. Grafía: ¿preferís «stripper» (correcta) en los textos? ¿Mantenemos `/stripers/` en las URL? Lo decidimos con los datos de SEO.
4. ¿Cómo se calcula el desplazamiento (€/km, desde qué punto, mínimo)?
5. ¿Cómo se paga? ¿Hay señal? ¿Cuándo se paga el resto y a quién?
6. Política de cancelación: el texto actual se contradice (50 % hasta 15 días frente a «sin devolución» entre 5 y 15 días). ¿Cuál es la regla real?
7. ¿Qué pasa si el artista elegido no puede ese día? ¿Hay sustitución equivalente?
8. ¿Qué tipos de show ofrecéis (clásico, «fuerte», doble…) y cambian el precio? ¿Cómo queréis que se describan?
9. ¿Las fotos de las fichas son reales y actuales? ¿Podemos decir «fotos reales»?
10. ¿Qué podéis garantizar por escrito sobre discreción, puntualidad y profesionalidad?
11. Precios de los packs (p. ej. 48,50 € Discobus Party Sevilla): ¿son por persona? ¿Con un mínimo de personas?
12. ¿En qué ciudades actúa realmente cada artista? Hay desfases entre la lista de ciudades y los precios (Bea, Anastasia, Ari).
13. ¿De dónde salen las valoraciones por ficha (3,47–5,00, muchas en 0)? ¿Las mostramos?
14. Ciudades sin oferta (Soria, Cáceres, Ciudad Real…): ¿las quitamos o atendéis bajo petición?
15. ¿En qué horario contestáis el WhatsApp? ¿Podemos prometer «respuesta en unos minutos»?
16. ¿Aprobáis las correcciones ortográficas (†) dentro de los textos de los artistas?
17. Dante: ¿qué significan «apto para todos los públicos» y «garantía 100 %»?
18. ¿Hay que corregir la mención a «Pentacion» en la política de privacidad? (Parece copiada de otra web.)
