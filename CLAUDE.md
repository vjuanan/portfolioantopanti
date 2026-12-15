# CLAUDE.md — Portfolio de Antonella Barone

Guía para cualquier agente que trabaje en este repo. Leerla completa antes de tocar código.

## Qué es

Portfolio personal de **Antonella Barone** (investigación social, UX research y gestión de
proyectos). Sitio de una sola página, en español (`lang="es"`), público y en producción.

- **En vivo:** https://www.antonellabarone.com.ar (dominio propio; `portfolioantopanti.vercel.app` sigue vivo)
- **Repo:** https://github.com/vjuanan/portfolioantopanti (público, rama por defecto `main`)
- **Deploy:** Vercel, proyecto `juanans-projects-d939887f/portfolioantopanti`, conectado por
  integración de GitHub. **Todo push a `main` publica automáticamente en producción.**
  No hay comando de build ni variables de entorno: es un sitio estático puro.

### DNS — el dominio vive en Cloudflare, no en Vercel

`antonellabarone.com.ar` usa los nameservers de **Cloudflare** (cuenta `Admin@epnstore.com.ar`,
plan free). Vercel sólo recibe el tráfico; el DNS se edita en Cloudflare. Son dos registros,
los dos apuntando al mismo destino que da Vercel:

| Tipo | Nombre | Contenido | Proxy |
|---|---|---|---|
| CNAME | `@` | `9d249a0a6bf5e0f4.vercel-dns-017.com` | **Solo DNS** |
| CNAME | `www` | `9d249a0a6bf5e0f4.vercel-dns-017.com` | **Solo DNS** |

Tres cosas que no hay que romper:

- **El proxy va apagado (nube gris).** Vercel lo pide explícito. Con la nube naranja el
  certificado de Vercel no se emite y se arma un bucle de redirección. Cloudflare muestra un
  aviso amarillo recomendando prenderlo: ignoralo.
- **El CNAME en la raíz es legal acá** porque Cloudflare lo aplana solo (CNAME flattening) y
  devuelve las IPs de Vercel. En un DNS común un CNAME en el apex no se puede.
- **No pasar los nameservers a `ns1.vercel-dns.com`.** Esa es la ruta alternativa (mover el DNS
  entero a Vercel) y es excluyente con la que está puesta.

En Vercel, `www` es el dominio de producción y el apex hace un **308 hacia www**.

## El PDF fuente — leer esto antes de cambiar el diseño

Todo el lenguaje visual del sitio (paleta, tipografía, formas, fotos) está **calcado de
`Antonella Barone portfolio.pdf`**, la presentación que armó ella en Canva. El PDF no está en
el repo; lo tiene Antonella. Si hay que rehacer o extender una lámina y no lo tenés, pedíselo.

De ahí salieron, medidos del propio archivo:

| Cosa | Valor exacto del PDF |
|---|---|
| Fondo de las láminas / color de marca | `#b99175` (camel) |
| Crema | `#f2f1eb` |
| Tinta (todo el texto) | `#312727` |
| Tipografía | **Glacial Indifference** Regular + Bold |
| Manuscrita (firma y anotaciones) | **Brittany Signature** |

**Ninguna de las dos fuentes está en Google Fonts.** Se sustituyeron por las más parecidas
que sí están, y quedaron declaradas *después* de la original en el stack, así que si algún día
se auto-hospedan las reales entran solas sin tocar CSS:

- `Glacial Indifference` → **Jost** (revival de Futura, mismas proporciones geométricas).
- `Brittany Signature` → **Sacramento** (script monolineal).

La firma "Anto Barone" **no** usa fuente: es `assets/firma-anto.png`, la firma real recortada
del PDF con transparencia. Es más fiel que cualquier sustituto.

## Stack y estructura

HTML, CSS y JavaScript vanilla. **Sin build step, sin dependencias, sin `package.json`.**

```
.
├── index.html      # Página completa: markup + <style> del portfolio + <script> de interacciones
├── styles.css      # Sistema de diseño base "Organic": tokens, fuentes y componentes
├── assets/
│   ├── anto-avatar-2026.jpg # Foto circular del hero
│   ├── anto-pdf-retrato.jpg # Retrato del PDF; va en el polaroid de "Sobre mí" y en la portada social
│   ├── og-anto-2026.jpg     # Portada de compartir, 1200×630: ese mismo retrato sobre crema + la firma
│   ├── firma-anto.png       # Firma "Anto Barone" recortada del PDF, con transparencia
│   ├── logo-emprendeya.png  # Logo del cliente del Proyecto 1 (círculo, fondo transparente)
│   ├── logo-hsbrands.png    # Logo de HS Brands Global (transparente)
│   ├── p1-reunion.jpg       # Proyecto 1 · paso 1 — captura de la reunión virtual
│   ├── p1-carnet.jpg        # Proyecto 1 · paso 3 — carnet de investigadora sobre una encuesta
│   ├── p1-fundadora.jpg     # Proyecto 1 · paso 3 — foto con la fundadora en el lanzamiento
│   ├── p1-portada-2026.png  # Proyecto 1 · paso 5 — portada de la presentación de resultados
│   └── p1-productos-2026.png # Proyecto 1 · paso 5 — lámina de insights "Productos de la tienda"
├── .claude/launch.json  # Config del preview del navegador (python -m http.server 8123)
├── vercel.json     # cleanUrls + cache inmutable de un año para /assets/*
├── CLAUDE.md       # Este archivo
└── README.md
```

**Ojo con el cache inmutable de `/assets/*`:** si cambiás el CONTENIDO de una imagen sin
cambiarle el nombre, quien ya la tenga cacheada sigue viendo la vieja durante un año. Para
reemplazar una foto, usá un nombre nuevo — por eso las láminas del paso 5 llevan el sufijo
`-2026`: reemplazaron a `p1-resultados.png` y `p1-insights.png`, que están en el historial.

**Orden de cascada (importante):** `styles.css` se enlaza *primero* y define los tokens del
sistema base. El `<style>` embebido en `index.html` se carga *después* y **sobrescribe**
`:root` con la paleta del portfolio (camel + crema + tinta). Si un color no cambia cuando lo
tocás, revisá cuál de los dos manda.

### Desarrollo local

```bash
python -m http.server 8000
```

Y abrir http://localhost:8000. Cualquier servidor estático sirve (`npx serve .` también).
Abrir `index.html` con `file://` funciona a medias — las fuentes de Google y algunos
comportamientos se ven raros. Usá el servidor.

## Sistema de diseño

- **Paleta:** crema `#f2f1eb`, tinta `#312727`, camel `#b99175` como acento principal y
  magenta `#e6197f` (el de Emprende Ya) reservado **sólo** para ese proyecto. Las rampas
  (`--color-accent-100` … `-900` y las de magenta y neutros) están generadas en OKLCH sobre
  una misma escala de luminosidad: el paso `-400` de camel pesa visualmente igual que el `-400`
  de magenta. **Si agregás un color, agregalo como rampa completa respetando esa escala**, no
  como hex suelto.
- **Tipografía:** ver la tabla de arriba. Se importan desde Google Fonts en la primera línea
  de `styles.css`. `--font-script` es la manuscrita.
- **Curvas de animación:** `--spring` (rebote corto), `--soft` (salida suave),
  `--drop` (la caída con rebote al acomodarse — es la firma del sitio).
- **`--edge`:** margen lateral fluido, `clamp(20px, 5vw, 80px)`. Usalo en vez de paddings fijos.

## Lenguaje gráfico del PDF (las cuatro piezas que se repiten)

Las láminas se apoyan siempre en los mismos cuatro recursos. Están implementados como
utilidades y conviene reusarlos antes que inventar otros:

1. **`.wavy`** — panel de borde ondulado (el "bloque de texto" de casi todas las láminas).
   Variantes de relleno: `.tan`, `.paper`, `.cream`. Markup:
   ```html
   <div class="wavy tan">
     <svg class="wavy-bg" data-blob="wave" aria-hidden="true"></svg>
     <div class="wavy-in"> …contenido… </div>
   </div>
   ```
2. **`.foto`** — la foto del caso: esquinas redondeadas y una sombra que la despega del fondo
   crema. **El marco festoneado del PDF (el borde de bollitos redondos) se eliminó a pedido**;
   está en el historial junto con el modo `scallop` del generador. La inclinación de collage va
   en la `<figure>` ENTERA (`.tilt-l` / `.tilt-r`, que definen `--tilt`), no en la foto: así el
   epígrafe manuscrito acompaña la dirección de la imagen en vez de estar torcido por su cuenta.
   Al pasar el mouse la figura se endereza y la foto crece un poco.
3. **`.spark`** — estrellita de cuatro puntas: `<svg class="spark" style="…"><use href="#spark4"/></svg>`.
   El símbolo está definido una sola vez en un `<svg>` de `defs` al principio del `<body>`.
4. **`.doodle`** — garabato de línea fina. Se **dibuja solo** al entrar en viewport: el JS mide
   `getTotalLength()` de cada `path` y lo pone en `--len` para animar el `stroke-dashoffset`.

Además: `.polaroid` (marco crema + filete camel + la firma abajo) y `.hand` (texto manuscrito).

### Cómo se generan las formas orgánicas — `blobPath()`

Tanto la onda como el festoneado salen de **una sola función** en el `<script>`. Recorre el
perímetro de un rectángulo redondeado, desplaza cada punto sobre su normal siguiendo una onda,
y suaviza con Catmull-Rom convertido a cúbicas de Bézier:

- El número de ondas es **entero**, así la curva cierra sin costura.
- **Se dibuja a la medida real del elemento**, no se estira un SVG fijo. Eso es deliberado: con
  `preserveAspectRatio` la onda quedaría chata y larga en desktop y apretada en mobile, y
  perdería el aire de "hecho a mano". Por eso hay que redibujar cuando cambia el tamaño —
  `drawShapes()` se llama en `load`, en `resize` (con debounce), cuando resuelve
  `document.fonts.ready`, al cambiar de filtro y al elegir una sección.

Si agregás un panel ondulado nuevo, alcanza con poner el markup de arriba: `drawShapes()` lo
toma por `[data-blob="wave"]`.

## Sistema de animación de "caída"

Es la identidad de movimiento del sitio: **todo entra desde arriba, apenas rotado, y se
acomoda con un rebote.** No lo reemplaces por fades genéricos.

- `[data-reveal]` — un elemento que cae. Se configura con variables inline:
  `--fall` (distancia), `--tilt` (rotación de entrada), `--rest` (rotación final), `--d` (delay).
- `[data-cascade]` — un contenedor cuyos hijos caen escalonados; el JS le asigna a cada hijo
  un `--d` incremental de 0.09 s y alterna el `--tilt` en los pares.
- `[data-watch]` — solo marca una sección para que el observer le ponga la clase `.in`.
- Un único `IntersectionObserver` (threshold 0.12) agrega `.in` y **deja de observar**
  (`unobserve`): las animaciones ocurren una sola vez, no se repiten al volver a scrollear.
- `.mask > span` — títulos que suben desde detrás de una máscara al entrar en viewport.
- **`.teclea` — texto que se escribe solo.** Es una utilidad general, no algo de una sección:
  el JS parte el contenido letra por letra (`.ch`) y cada una aparece de golpe —
  `transition-duration: 0.01s`, no un desvanecido — con `--i * 0.026s` de retardo. El cursor es
  el `::after` del propio `.teclea`; espera su turno (`--cursor-desde`), titila mientras dura el
  tecleo (`--cursor-veces`) y se apaga. Los dos valores los calcula el JS según cuántas letras
  haya. El color sale de `--cursor-color`, que por defecto es `currentColor`.

  **Encadenar dos bloques:** varios `.teclea` dentro de un mismo `[data-teclea-seq]` comparten el
  contador, así se escriben uno **después** del otro en vez de arrancar juntos. Es lo que usa la
  cabecera de "Mi experiencia": primero el cargo, después la fecha.

  Está puesto en los títulos de paso del Proyecto 1 (`.step-t .hl`, con cursor camel) y en
  `.exp-role` + `.exp-fecha`.

- Los títulos de los pasos del Proyecto 1 (`.step-t`) van **grandes y sin regla debajo** (se
  probó y quedó pobre) y se tipean con `.teclea`. Cuando cae la última letra, un marcador camel
  (`.hl`, un `background-size` de `0%` a `100%`) barre el título entero; su retardo (`--hld`)
  también sale del largo del texto.

  Dos detalles del corte en letras: se recorren sólo los **nodos de texto**, para no romper el
  `<i>` de adentro; y **los espacios no se envuelven** — envolverlos rompe el corte de línea —
  aunque sí suman al contador, para que el ritmo del tecleo sea parejo. Las letras van
  `display: inline` por lo mismo: con `inline-block` el título cortaría por letra.

  **Todos van alineados a la izquierda:** hubo una versión donde los pasos pares iban a la
  derecha y se veía desprolijo apenas el título envolvía, con la segunda línea colgando. La
  alternancia izquierda/derecha sigue viva pero sólo en el `.step-grid` (panel y foto).
- `.name .ch` — el nombre del hero se parte letra por letra desde JS (`.split-letters`) y cada
  letra cae con `--i * 0.05s` de retraso. "Barone" va en `outline` (contorno) y se rellena de
  camel al hover en desktop o al entrar en viewport en touch (`.name.lit`).

**Al probar:** si saltás con `scrollTo` de golpe, los elementos que te salteás nunca
intersectan y quedan en `opacity: 0`. No es un bug — scrolleá de a poco, o forzá `.in` a mano
mientras revisás maquetación.

### Decisión deliberada: `prefers-reduced-motion` se ignora

En el `<script>` hay `const reduce = false;` con todas las ramas de reducción cableadas pero
inactivas. **Es intencional y fue pedido explícitamente** (commit `f463de1`): el portfolio
tiene que lucir todos los efectos aunque la máquina de quien lo mira tenga activado "reducir
movimiento", porque es una pieza de presentación. **No lo "arregles" por accesibilidad sin
preguntar.** Si algún día se revierte, alcanza con volver a
`const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;` — el resto del código
ya respeta esa bandera.

## Secciones

En orden: **hero** (la tapa del PDF: "Research & Insights" + el nombre) → marquee →
**01 Sobre mí** (con el índice al final) → **02 Formación & Habilidades** →
**03 Mi experiencia** → **04 Mis proyectos** → **05 Contacto**.

El orden lo pidió Antonella: primero quién es, después qué sabe, dónde lo aprendió y qué hizo.
**Si agregás una sección, actualizá tres lugares:** el `<nav>`, el numerito del `.kicker` y el
índice.

### El sello circular del hero (`.badge`)

El anillo de texto que gira alrededor de la flecha de bajada dice **"UX RESEARCH · DESIGN ·"**
(antes "UX RESEARCH · INSIGHTS ·", y antes sumaba "cuali + cuanti"; se cambió a pedido). El texto va sobre un `<textPath>` y **tiene
que medir exactamente lo mismo que el círculo**, 239 unidades: si mide menos queda un hueco a la
vista, si mide más se pisa en la costura. Con el cuerpo fijo en 11.2 px, lo que ajusta es el
`letter-spacing` — hoy 4.66 px para 23 caracteres.

**Si cambiás el texto del sello, recalibrálo:**
`document.querySelector('.badge svg text').getComputedTextLength()` tiene que dar ≈ 239.

### El índice en tarjetas (`.indice` / `.ix` / `.sec-uno`)

**"Sobre mí" es la única sección que se lee scrolleando.** Las otras cuatro viven detrás de un
índice: cuatro tarjetas grandes en grilla 2×2 (una columna en mobile) y, debajo, **sólo la
sección elegida**. Las demás no están ocultas con opacidad: no se muestran (`display`), así la
página queda corta y no hay nada que se superponga.

Dos reglas que no hay que romper:

1. **Nada se pega arriba.** El índice scrollea con la página como cualquier otro bloque.
2. **Una sección por vez.**

**Esto reemplazó a un acordeón de encabezados pegajosos que se apilaban** (`.acc` / `.acc-head`,
en el historial). La idea era poder saltar de sección sin volver arriba, y funcionaba, pero con
cuatro secciones la pila comía 300 px de pantalla, el contenido se veía pasar por las costuras
entre píldoras y por los costados, y se leía como ruido. Se intentó arreglar sellando la pila
con bandas opacas a sangre completa y **aun así amontonaba**: Antonella lo rechazó dos veces.
No lo reintentes; si hace falta acceso permanente al índice, el `<nav>` ya lo tiene.

Las tarjetas son grandes a propósito — son el menú principal del sitio y tienen que competir
con el contenido, no susurrar. Cada una toma un tono distinto de la rampa camel; **la elegida se
llena de camel** con el texto en crema y la flecha girada, así se ve de una dónde estás parado.
Entran cayendo escalonadas, con el mismo gesto que el resto del sitio.

Al elegir una sección, el JS (`elegir()`):

- llama a `drawShapes()` **de forma síncrona** (no dentro de un `requestAnimationFrame`): leer
  `offsetWidth` fuerza el recálculo de estilos, así la sección ya mide y las ondas se dibujan
  con su ancho real. Dentro de un rAF queda a merced de que el navegador decida pintar;
- revela lo que ya está en pantalla **o por encima**, y le devuelve el resto al
  `IntersectionObserver`. Si se les pone `.in` a todos de golpe, los cinco pasos del caso animan
  juntos y para cuando llegás scrolleando ya pasó todo: se ve estático, que es justo lo
  contrario de lo que se busca. Lo de "por encima" no es un detalle: el observador sólo avisa
  cuando algo **entra**, así que un bloque que ya quedó pasado no se revelaría nunca. Al
  ocultar la sección les saca `.in`, así la próxima vez vuelven a emerger.

### Dos trampas del revelado que ya costaron caro

Las dos salen del mismo malentendido: creer que `.in` es una propiedad del elemento
cuando en realidad la mayoría de los selectores la buscan en **cualquier ancestro**.

**1 · Un contenedor revelable revela todo lo que tiene adentro.** Los selectores del
sistema son descendentes (`.in .mask > span`, `.in .emerge > *`, `.in .step-t .ch`): les
alcanza con que *algún* ancestro tenga `.in`. En bloques chicos eso es lo que se busca —
`#sobre-mi` se marca y su título y su bajada emergen juntos. Pero `#p1case` envuelve los
**cinco pasos**, cada uno de una pantalla: con `.in` en el contenedor, los cinco títulos se
tipeaban de una apenas se abría la sección, y para cuando llegabas scrolleando ya estaba
todo escrito. Se veía como si el efecto no existiera. Por eso **`#p1case` no lleva
`data-watch`** y el garabato que vive adentro se revela solo. Regla: si un bloque es más
alto que la ventana, que no se marque a sí mismo — que se marquen sus hijos.

**2 · Un elemento sin caja no se revela.** Lo que está dentro de algo en `display: none`
mide 0, y un rect en cero tiene `top === 0`, que pasa como "está arriba de la ventana" y se
daba por visible. Pasaba con el caso del Proyecto 1 mientras el filtro estaba en "Todos": se
revelaba oculto. Por eso `revelar()` arranca con `if (!el.offsetWidth && !el.offsetHeight)
{ io.observe(el); return; }` — sin caja, va al observador y espera.

`revelar(root)` y `soltar(root)` están definidas al lado del observador y son el **único**
camino para mostrar un bloque que aparece (el filtro y `elegir()` las usan). No agregues
`.in` a mano: te comés las dos trampas.

**Ojo con lo que se oculta esperando ser revelado.** Un elemento sin `.in` sigue ocupando su
alto: si nadie se lo da, queda un hueco enorme y en blanco. Ya pasó con los `.h-sect`, que no
tenían ningún ancestro revelable — por eso **todos los `<h2 class="h-sect">` llevan
`data-watch`**. Si agregás contenido con máscara o `[data-reveal]`, asegurate de que algo se lo
revele.

Los enlaces del `<nav>` que apuntan a una de las cuatro secciones **la eligen** en vez de saltar
a un ancla; lo mismo con el `#hash` al cargar. El de "Sobre mí" salta normal.

### Mis proyectos y el filtro

Dos chips (`.chip[data-filter]`): **`Todos`** y **`Proyecto 1`**. Cada bloque filtrable lleva
`data-cat`; el que no matchea recibe `.is-hidden`.

La regla de visibilidad tiene una vuelta de tuerca — **`[data-only]`**:

```js
const show = el.dataset.cat === want || (want === 'all' && !el.hasAttribute('data-only'));
```

`#p1case` lleva `data-only`, así que **queda fuera de "Todos"**. En "Todos" se ve sólo una
tarjeta resumen (`data-cat="teaser"`) y el caso entero aparece recién al elegir el filtro
"Proyecto 1" — o al tocar "Ver el caso completo", un `<button data-goto="p1">` que elige el
filtro y baja a la sección. Fue un pedido explícito: no volcar todo el caso de entrada.

Tres detalles que ya costaron una vuelta:

- **El zigzag de las tarjetas lo asigna el JS (`restripe()`), no `:nth-child`.** Con
  `:nth-child(even)` las tarjetas ocultas seguían contando y al filtrar el zigzag se rompía.
- Lo que aparece al filtrar recibe `.in` a mano: si no, un bloque que nunca intersectó
  quedaría invisible al mostrarlo.
- **La tarjeta resumen es un enlace entera** (`.pcard.is-link`): no se expande ni se cierra, su
  contenido está siempre a la vista y tocar cualquier parte lleva al caso completo. El "Ver el
  caso completo" sigue ahí como señal de a dónde va, pero no hay que apuntarle. El handler
  ignora `a, button` para que el botón de adentro no dispare dos veces. El toggle de expandir
  sigue vivo para las `.pcard` que no sean `.is-link`, si algún día vuelven las otras tarjetas.

Los cinco pasos usan tres layouts, según cuántas fotos tengan:

- **una foto** → dos columnas, panel y foto lado a lado, alternando el orden en los pares.
- **sin foto** (`.step-solo`) → el panel ocupa todo el ancho.
- **dos fotos** (`.step-duo`) → el panel ocupa todo el ancho y las fotos van **una al lado de la
  otra debajo**. Iban apiladas en la columna angosta, y eso la hacía altísima: con
  `align-items: center` el panel quedaba centrado contra esa altura y se abría un hueco enorme
  entre el título del paso y el primer párrafo. Si agregás una segunda foto a un paso, ponele
  `step-duo`.

**Proyecto 1 (`#p1case`)** no es una tarjeta compacta sino el caso completo, lámina por lámina:
cabecera con el logo de Emprende Ya, panel "Contexto & Objetivo general" y los cinco pasos con
sus fotos. Va **fuera** de `#plist` a propósito: `#plist` recibe un `skewY` continuo por inercia
de scroll, y sobre un bloque tan alto ese cizallamiento se ve mal.

## Capa táctil (mobile) — lección aprendida

En desktop las tarjetas de proyecto se expanden con `:hover`. En touch no hay hover, así que:

- `document.documentElement` lleva la clase `is-touch` cuando `(hover: none)` o `(pointer: coarse)`.
- La tarjeta más centrada en pantalla se auto-realza con la clase `.focus` mientras se scrollea.
- **El bug que ya se corrigió (commit `1281ad8`): parpadeo/bucle abrir-cerrar.** Al expandirse,
  una tarjeta cambia de alto y mueve la geometría, lo que hacía que el cálculo de "cuál está
  más centrada" saltara entre dos tarjetas en loop. La solución vigente en `focusNearest()`:
  1. se mide la distancia al **header** de la tarjeta (`.pc-top`), que no se mueve al expandirse,
     no al elemento completo;
  2. hay **histéresis** — una tarjeta ya enfocada se mantiene hasta que otra esté claramente más
     centrada (`bd < cd - innerHeight * 0.14`), y solo se adquiere el foco si está bien centrada; y
  3. se descartan las tarjetas ocultas por el filtro (`.is-hidden` / sin `offsetParent`), si no
     el foco podía quedarse pegado a una tarjeta que ya no se ve.
  Si tocás esa función, **probá en mobile real o en el emulador con scroll lento**, es donde
  reaparece el problema.
- Además del foco por scroll, tap o Enter fijan la tarjeta abierta con la clase `.open`
  (las tarjetas tienen `tabindex="0"`, así que el teclado también funciona).

## Bucle de scroll (`requestAnimationFrame`)

Un solo `loop()` continuo maneja cuatro cosas — si agregás efectos de scroll, sumalos ahí en
vez de crear otro listener:

1. **Marquee** (`.marq-track`): se mueve solo a velocidad base y el scroll lo empuja más rápido.
2. **Parallax**: cualquier elemento con `data-par="0.05"` se desplaza según su posición. Usa la
   propiedad CSS `translate` (no `transform`) **a propósito**, para no pisar los `transform` de
   los estados hover.
3. **Círculos del bloque de contacto**: derivan vía la variable `--pc`.
4. **Inercia**: la pila de proyectos (`#plist`) se ladea con `skewY` según la velocidad del
   scroll, con amortiguación y tope de ±2.2°.

El handler de `scroll` está separado, con `passive: true` y throttle por `rAF`; maneja la barra
de progreso, la clase `.scrolled` del nav y el foco táctil.

## Bullets: el punto va en un `::before` absoluto, nunca como ítem flex

Los `<li>` de `.exp-list` **no** son contenedores flex, aunque para poner el puntito redondo sea
lo primero que uno hace. Con `display: flex` en el `<li>`, cualquier elemento inline de adentro
— un `<a>`, un `<b>` — se convierte en **otro ítem flex** y el texto se parte en columnas:
literalmente se ve el párrafo cortado en dos bloques con el enlace al medio. Pasó con el enlace
a oportunidadeshsbrands.com.

La forma correcta, que es la que está puesta:

```css
.exp-list li { position: relative; padding-left: 23px; }
.exp-list li::before { content: ""; position: absolute; left: 0; top: 0.6em; … }
```

Así el texto fluye normal y admite cualquier inline adentro. Si agregás otra lista con viñetas,
copiá este patrón.

## Texto en contorno: siempre con `paint-order`

Los glifos de **Jost están construidos con contornos superpuestos**. Rellenos no se nota, pero
al trazarlos (`-webkit-text-stroke` con `color: transparent`) se dibuja cada costura interna y
aparecen líneas cruzando cada letra. No es culpa del tracking ni de la versión variable: la
instancia estática tiene exactamente el mismo problema.

La única solución es **pintar el trazo primero y el relleno encima**:

```css
color: var(--color-bg);            /* el color del fondo que hay DETRÁS del texto */
-webkit-text-stroke: 0.03em var(--color-text);
paint-order: stroke fill;          /* el relleno tapa la mitad interna del trazo */
```

Cuatro consecuencias a tener en cuenta:

1. **El trazo va al doble de grosor**, porque la mitad de adentro queda cubierta.
2. **El grosor se escribe en `em`, nunca en px.** Los tres textos en contorno tienen el cuerpo
   fluido (`clamp`), así que un valor fijo cambia de peso con la pantalla: el trazo se mantiene
   mientras la letra se achica. "Barone" llegó a producción con `5px` sobre un cuerpo que va de
   46px a 164px, y en el celular eso era `0.109em` — tres veces y media el peso que tenía en
   desktop. El trazo se comía el 53 % del hueco de la `o` y el apellido se leía como una mancha.
   En `em` el trazo acompaña al cuerpo y el dibujo es el mismo en los dos extremos.
3. **El relleno tiene que ser el color del fondo real.** Si movés un texto en contorno a otro
   lado, hay que cambiarle el relleno (por eso "juntos?" del bloque de contacto usa
   `--color-accent-900` y no `--color-bg`).
4. Como el relleno es opaco, dos letras que se solapen se fusionan. Por eso los renglones en
   contorno llevan un tracking apenas positivo (`letter-spacing: 0.008em`) mientras el resto de
   los títulos usa tracking negativo.

Está aplicado en tres lugares. El valor de cada uno es la proporción que ya se veía bien en
desktop, así que el cambio a `em` no movió nada arriba y sólo corrigió el celular:

| Dónde | Cuerpo | Trazo |
| --- | --- | --- |
| `.name .outline` ("Barone") | `clamp(46px, 11.6vw, 164px)` | `0.03em` |
| `.marq-item:nth-child(4n+3)` (marquee) | `clamp(26px, 3.2vw, 44px)` | `0.082em` |
| `.patch .h-sect .thin` ("juntos?") | `clamp(40px, 7vw, 100px)` | `0.04em` |

Ojo con un detalle que confunde al mirarlo en el celular: en touch `.name.lit .outline` pinta el
relleno **y** el trazo de camel, así que ahí el contorno no dibuja ningún borde — lo único que
hace es engordar la letra. Por eso un trazo de más en mobile no se ve como "contorno grueso"
sino como una letra deforme.

## Movimiento: barato o nada

El pedido fue que la información "emerja" en vez de estar quieta. Todo lo que se mueve de forma
continua anima **sólo `opacity` y `transform`**, que van por GPU y no cuestan layout:

- `.emerge > *` — los hijos de un panel entran escalonados (`--i` lo asigna el JS).
- `.spark` — las estrellitas titilan.
- `.wavy-bg` — la onda "respira" con un `scale`/`rotate` mínimo.

**La onda respira con un transform, NO deformando el path.** Se probó morfear la `d` con
`<animate>` de SMIL entre tres fases y hay que descartarlo: con **sólo dos paneles** el atributo
`values` pesaba **63 KB** de datos de path que el navegador interpola en cada frame, y
regenerarlos costaba ~150 ms. En el sitio hay ocho paneles. Se sentía trabado. No lo reintentes.

## Trampa de composición: nada de `backdrop-filter` sobre `.bg-fx`

`.bg-fx` es la capa `position: fixed` con los brillos y el grano. Dos cosas la sostienen y las
dos están comentadas en el CSS:

- Lleva `transform: translateZ(0)` para forzar su propia capa de composición.
- **El nav NO usa `backdrop-filter`.** Con el blur puesto, Chromium tomaba esa capa fija como
  *backdrop root* al hacer scroll y **pintaba media página (o la página entera) de negro**.
  Costó un rato encontrarlo porque el DOM se veía perfecto: el contenido estaba, sólo que no se
  pintaba. Hoy `.nav.scrolled` usa un fondo crema casi opaco, que se ve igual y no tiene ese
  riesgo. **No vuelvas a poner `backdrop-filter` ahí.**

## Contenido

Los datos del sitio son **reales**: salen del PDF y de su CV. No inventes proyectos, cifras ni
credenciales.

- **Proyecto 1 — Emprende Ya** (caso completo, del PDF): app fundada por Nancy Mendoza, mapa
  social de emprendedores de barrio. Investigación exploratoria **mixta** durante el evento de
  lanzamiento: **55 encuestas** en papel y **5 entrevistas** semiestructuradas. Los cinco pasos
  son: reunión con stakeholders → enfoque metodológico e instrumentos → trabajo de campo →
  digitalización y análisis → presentación de resultados. Los porcentajes (91 %, 70,1 %) se ven
  en la lámina de resultados del paso 5; **no** van como cifras sueltas — había una fila de
  contadores animados y Antonella pidió sacarla porque descolgaba del relato. Con eso quedó sin
  uso todo el sistema de contadores (`data-count`) y de `.stat`: se eliminó, está en el historial.
- **Los otros proyectos ya no están en el sitio.** Había cuatro tarjetas más (web internacional
  de HS Brands Latam, cuestionarios en el CRM interno, investigación de usuarios y diseño
  instruccional en Efe Idiomas 2018–2025) y Antonella pidió sacarlas: el portfolio queda
  enfocado en el caso de Emprende Ya, igual que el PDF. Los datos son reales y están en el
  historial de git — si algún día vuelven, el markup de las `.pcard` sirve tal cual y hay que
  devolverles su chip de filtro.
- **Mi experiencia:** Project Assistant en HS Brands Global (agencia global de investigación
  de mercado), **abril 2025 – junio 2026**, con siete ítems que amplían los cuatro de la lámina
  "Experiencia" — los pasó Antonella y salen de su CV. El último enlaza a
  oportunidadeshsbrands.com, la web que hizo.

  **La fecha (`.exp-fecha`)** va **dentro** del panel, en manuscrita, en el mismo renglón que el
  cargo y pegada a la derecha — hubo una versión donde flotaba por fuera y quedó desprolija.
  Cuatro cosas la sostienen, y las cuatro tienen motivo:

  - `white-space: nowrap` — al envolver, "2026" cae solo y se lee mal.
  - `.exp-head` va **`flex-wrap: nowrap`** arriba de 700 px y `min-width: 0` en `.exp-role`: si
    el renglón queda corto, el que envuelve es el CARGO y la fecha se queda en su línea. Con
    `wrap` la fecha se caía entera al renglón de abajo. Debajo de 700 px sí conviene que baje:
    partir "PROJECT ASSISTANT" en dos renglones se ve peor.
  - `margin-left: auto` — la mantiene a la derecha también cuando baja de renglón en mobile.
  - `margin-right: -0.16em` es corrección **óptica**, no un margen negativo por capricho:
    Sacramento deja aire después del último glifo (el trazo de unión de una manuscrita), así que
    la caja termina bastante después de lo que se ve. Sin compensar, la fecha parece descolgada
    del borde contra el que se alinea el texto de abajo.

  Se tipea junto con el cargo: ver `.teclea` y `data-teclea-seq` más arriba.
- **Formación:** Licenciatura en Sociología UBA, marzo 2022 – noviembre 2026, Curso
  Inicial de programación con Python (Agencia de Habilidades para el Futuro, 2024), Inglés B2 (FCE),
  Curso Inicial de Diseño UX/UI (2026), Lovable L1.
- **Enfoque (dic. 2026):** el sitio pasó de "Research & Insights" a **"Research & Design"**. Antonella
  pidió que UX research sea una habilidad más y no la única: también diseño aplicado a la
  resolución de problemas, y análisis. **No arma páginas web en Figma**: no decirlo. Va a sumar proyectos de diseño.
- **Proyecto 2 — AI Coach** (`#p2case`, sep. 2026 – actualidad): app de Juan Vallejos para que
  entrenadores, gimnasios y nutricionistas entreguen programas en el celular. Entrevistas a 6 coaches
  (4 de 6 sin computadora → app nativa), 5 tests de usabilidad presenciales, lanzada en iOS. Los
  pasos 2 a 4 llevan capturas (`p2-*.jpg`; en la web vieja se borraron bio, foto y precio). Cada tarjeta `.pcard.is-link`
  va al caso que indica su botón `[data-goto]`; para un proyecto nuevo, sumar chip, caso y tarjeta.
  Las tarjetas resumen llevan el logo de cada app (`.pc-logo`, sello redondo a la derecha; bajo
  880 px pasa al flujo, chico, arriba del título).
- **Proyecto 3 — HS Brands** (`#p3case`, enero 2026): oportunidadeshsbrands.com, la web de
  proyectos de mystery shopping que Antonella diseñó y desarrolló con Lovable (Gemini y ChatGPT para
  los prompts, base en Excel, redirección a WhatsApp). Volvió como caso completo a pedido suyo
  (dic. 2026); reemplaza el "no sumar HS Brands". Logo: `logo-hsbrands-2026.png`. Las fotos de los
  pasos 3 y 4 tienen tamaños muy dispares, por eso van en `.step-media.libre`: cada `<figure>` pide
  su ancho con `--fw` y envuelven centradas. La captura grande después del contexto va en
  `.step-media.case-wide`.
- **Proyecto 4 — Picadito** (`#p4case`, oct. 2026): proyecto final del curso de Diseño UX/UI
  (Plataforma 5), con Design Thinking en cuatro etapas (empatizar, definir, idear, prototipar). La
  empatía es ficticia y no hubo testeo: el texto lo aclara y hay que mantenerlo. Las imágenes `p4-*`
  son capturas del Figma (archivo `41qt4EtOUaWROERFNfehPd`, frame "Entrega Final"); el botón
  `.case-cta` lleva al prototipo navegable. Reemplaza el "no sumar el curso de diseño".
- **Orden de los proyectos (dic. 2026):** del más reciente al más antiguo (lo pidió así): 1 Picadito
  (oct. 2026), 2 AI Coach (sep.), 3 Emprende Ya (ago.), 4 HS Brands (ene.). Los ids internos
  (`p1case`…`p4case`, `data-filter`, `data-goto`) **no** siguen la numeración visible: p3 es HS
  Brands, p1 Emprende Ya, p2 AI Coach, p4 Picadito. Al sumar uno, reordená chips, tarjetas y casos
  y renumerá sólo los textos `Proyecto N ·`.
- **Contacto:** antonella.m.barone@gmail.com · LinkedIn `antonella-barone2003` · Vicente López, BA.
- **Volver al menú (`.volver`):** botón fijo que sube al índice desde adentro de una sección.
  Va justo encima del WhatsApp (74 px) y es su negativo — crema con borde camel, contra el
  camel relleno del otro — para que se lea quién es la acción principal y quién la navegación.
  **Aparece cuando el índice ya salió por arriba de la pantalla**
  (`indice.getBoundingClientRect().bottom < 60`). Cuidado con esa condición: si se ata a
  "scrolleaste más allá del índice", en páginas cortas el umbral queda fuera de alcance y el
  botón **no aparece nunca** — ya pasó.
- **WhatsApp:** en dos lugares, los dos a `wa.me/5491164613463` — en pantalla se lee
  **+54 11 6461 3463**. El **9** después del 54 no es un error: WhatsApp lo pide para los
  celulares argentinos; sin él el link no abre el chat. Si tocás el número, mantenelo.
  1. Botón fijo abajo a la derecha (`.wa`), en camel para no romper la paleta.
  2. Segundo canal en el bloque de contacto, debajo del mail (`.bigs > .biglink.is-wa`).
     Los dos canales se diferencian por **peso**, no por tono: el diseño original los
     separaba con malva, pero ese malva hoy es el magenta de Emprende Ya y está reservado
     para ese proyecto.

## Meta tags y compartir

Las URLs de `og:image` / `twitter:image` **tienen que ser absolutas**
(`https://www.antonellabarone.com.ar/assets/...`), con `og:image:width` y `og:image:height`
declarados. Con rutas relativas WhatsApp/LinkedIn no levantan la portada — ya pasó y se corrigió
en el commit `4901db0`. Si cambiás la foto de la portada, actualizá también esas dimensiones.

La portada es `assets/og-anto-2026.jpg`, **1200×630** (el 1,91:1 que piden LinkedIn, WhatsApp y
Facebook, así no recortan). Es el retrato del polaroid sobre el crema del sitio, con la firma
abajo a la izquierda y un filete camel arriba. Se generó con Pillow desde `anto-pdf-retrato.jpg`.
Dos cosas que la sostienen: **el retrato va centrado** —donde la vista previa es cuadrada, el
recorte del medio cae sobre la foto y no sobre el fondo vacío— y **no lleva texto tipográfico**,
porque Jost no está instalada localmente y un sustituto se notaría; quien firma la portada es la
firma real. Antes apuntaba a `anto-portrait.jpg`, una foto que ya no está en el sitio: al
compartir el link aparecía una Antonella distinta de la del portfolio.

`anto-portrait.jpg` y `anto-avatar.jpg` quedaron sin uso (están en el historial). No se borraron
por las dudas, pero no las referencia nadie.

El favicon es un SVG embebido como data-URI en el `<link rel="icon">`: **"AB"** en crema sobre
camel, las mismas siglas que la marca del `<nav>`.

## Convenciones de trabajo

- **Idioma:** todo en español — código comentado, commits, README y contenido.
- **Commits:** mensajes en español, en presente, describiendo el efecto visible para quien mira
  el sitio (mirá `git log` para el tono). **Sin tildes ni ñ en el asunto del commit** — la
  consola de Windows los rompe. En los archivos sí van con tildes normales.
- **Estilo de código:** el CSS del portfolio vive embebido en `index.html`, agrupado por
  secciones con comentarios `/* — nombre — */`. Seguí ese orden y ese tono de comentario:
  explican *por qué*, no *qué*.
- **Antes de dar algo por terminado, miralo en el navegador** — desktop y mobile. El sitio es
  puro efecto visual; los cambios no se validan leyendo el diff.

## Archivos locales que no están en el repo

En la carpeta de trabajo original hay material personal que está fuera del control de versiones
(y así debe quedar): `Diploma_TT.pdf`, `StatementOfResult.pdf`, `assets/anto.jpeg` y la carpeta
`capturas-en-vivo/` con capturas de referencia del sitio. Están en `.gitignore`. Si hacen falta
para alguna sección (por ejemplo, publicar el diploma), hay que pedirlos aparte.

## Pendientes e ideas

Ninguna es urgente; el sitio está terminado y en producción. Son las líneas abiertas:

- [ ] Sólo el Proyecto 1 tiene caso completo. Los otros tres siguen siendo tarjetas: si
      aparecen materiales (capturas, documentos), se pueden desarrollar con la misma estructura
      de `#p1case` y sumarles su chip de filtro.
- [ ] Auto-hospedar **Glacial Indifference** y **Brittany Signature** para calcar el PDF al 100 %.
      Ya están declaradas primeras en `--font-heading` / `--font-script`: alcanza con agregar los
      `@font-face`.
- [ ] Las láminas de resultados e insights del paso 5 se leen chicas. Estaría bueno un lightbox
      para verlas en grande.
- [ ] No hay CV descargable en PDF. Sería el complemento natural del bloque de contacto.
- [ ] Sin analítica. Vercel Analytics se activa desde el panel del proyecto, sin tocar código.
- [ ] El sitio ignora `prefers-reduced-motion` a propósito (ver arriba). Si alguna vez se busca
      cumplir accesibilidad estricta, ese es el primer punto a revisar.

## Gasto de IA: modelo, esfuerzo y contexto (REGLA DEL DUEÑO, 2026-12-15 — todo agente, todo repo)

El dueño gastaba tres cuentas de USD 200 por semana; la mayor parte se iba en charlas larguísimas que se releen enteras
en cada paso. Vale para Claude Code, Codex, Antigravity y cualquier otro agente, en este repo y en todos.

- **Modelo y esfuerzo según la tarea, nunca el máximo por costumbre.** Lo difícil (lo que escribe en producción con
  diseño propio, un bug sin causa clara, diseño de producto, textos nuevos para clientes) va con el modelo fuerte en
  esfuerzo alto. Lo mecánico (leer, buscar, scripts, textos con receta, publicar) va con el intermedio. El esfuerzo
  máximo, sólo si el dueño lo pide. Si el agente puede cambiarse solo el modelo (Claude Code: `set_session_model` y
  `set_session_effort` sobre `"self"`), lo hace en el primer paso, sin preguntar, y lo dice en una línea; si algo
  falla dos veces, sube al fuerte antes del tercer intento.
- **Compactar a los 250 mil tokens.** Claude Code: `autoCompactWindow: 250000` en cada modelo de `modelSettings`;
  Codex: `model_auto_compact_token_limit = 250000`.
- **Una tarea por conversación.** Pasados los 200 mil tokens, lo nuevo va a una conversación nueva con un encargo corto.
- **Leer una página es leer texto**, no sacarle captura: cada captura se relee en cada paso. Captura sólo para ver cómo
  se ve algo.
- **Las lecturas grandes van a un ayudante con el modelo intermedio** (de a uno): logs, muchos archivos, páginas
  largas. Vuelve la conclusión y la charla principal no engorda.
