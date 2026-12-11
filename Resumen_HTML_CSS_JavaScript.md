# Resumen de repaso: HTML, CSS y JavaScript

Chuleta de examen de Lenguajes de Marcas (hasta objetos literales). Prioridad: **JavaScript > CSS > HTML**. Cada bloque va de lo esencial a los fallos típicos.

## 0. Antes de empezar: cómo funciona la web

Todo lo que viene después se apoya en esto, así que merece un repaso.

- **Cliente y servidor.** El **cliente** es tu navegador: pide páginas. El **servidor** es otro ordenador que las guarda y las envía. Es como pedir en un restaurante: tú (cliente) haces el pedido y la cocina (servidor) lo prepara.
- **Front y back.** El **front** es lo que corre en tu navegador (HTML, CSS, JavaScript). El **back** es el programa del servidor que guarda datos y decide qué responder.
- **URL:** la dirección de un recurso. Tiene protocolo (`https://`), dominio (`ejemplo.com`), ruta (`/cursos/lm`), a veces `?consulta` y `#ancla`.
- **HTTP** es el idioma de la petición y la respuesta. Los verbos de una API **REST** son `GET` (leer), `POST` (crear), `PUT`/`PATCH` (modificar) y `DELETE` (borrar). La respuesta lleva un **código de estado**: `200` bien, `404` no existe, `500` fallo del servidor.
- **JSON** es el formato de texto con el que se intercambian datos: `{ "nombre": "Lucía", "nota": 8.5 }`. Se parece mucho a un objeto de JavaScript, y por eso es tan cómodo.
- **Rutas de archivo:** relativa (`img/foto.png`, se cuenta desde el archivo que la escribe), `../` sube una carpeta, y `/` al principio solo funciona con servidor. Un enlace roto se ve como un `404` en la pestaña **Red** de las herramientas del navegador (F12).
- **`file://` frente a `http://`:** abrir el archivo con doble clic usa `file://`, que **bloquea los módulos y `fetch`** (el origen es `null`, por seguridad). Por eso en clase se usa un servidor local (**Live Server** en VS Code).

## 1. HTML: la estructura

HTML dice **qué es** cada cosa en la página: esto es un título, esto un párrafo, esto un enlace, esto un formulario. No dice cómo se ve (eso es CSS).

### 1.1 Sintaxis y documento mínimo

Una **etiqueta** tiene apertura, contenido y cierre: `<p>Hola</p>`. Los **atributos** (`nombre="valor"`) van siempre en la apertura. Las etiquetas se **anidan bien**: lo que abres último se cierra primero (`<p><strong>hola</strong></p>`, nunca cruzadas). Algunas no llevan cierre (`<img>`, `<br>`, `<input>`).

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Mi página</title>
</head>
<body>...</body>
</html>
```

- `<!DOCTYPE html>` avisa de que es HTML moderno.
- **`lang="es"`** en `<html>`: lo usan la síntesis de voz (para pronunciar bien) y los buscadores.
- **`charset="UTF-8"`** evita que las tildes y eñes salgan como símbolos raros.
- **`viewport`**: sin ella, el móvil finge ser una pantalla de escritorio y encoge la página.
- **`<title>`** es obligatorio: sale en la pestaña y en los resultados de búsqueda.
- `<head>` es lo que no se ve (configuración); `<body>` es lo que se ve.

**Atributos globales** (valen en cualquier etiqueta): `id` (nombre **único** en la página), `class` (se puede repetir y combinar), `title` (texto flotante), `hidden` (oculto) y `lang`.

### 1.2 Contenido de texto, enlaces e imágenes

| Elemento | Qué es | Claves |
| --- | --- | --- |
| `h1`–`h6` | Encabezados | **Un solo `h1`** por página y **sin saltar niveles** (de `h2` a `h4` no). Forman el índice del documento, y los lectores de pantalla navegan por él |
| `p`, `strong`, `em` | Párrafo, énfasis fuerte y énfasis | `strong` y `em` **significan** importancia; no los uses solo para poner negrita o cursiva (eso es CSS) |
| `<a href="...">` | Enlace | El texto debe tener **sentido por sí solo** ("Descargar el temario", nunca "pincha aquí"). Si abre otra pestaña: `target="_blank" rel="noopener"` |
| `<img src="..." alt="...">` | Imagen | **`alt` siempre**: es el texto que lee el lector de pantalla y el que se ve si la imagen falla. Si es solo decorativa, `alt=""` (vacío, pero presente). `width` y `height` evitan que la página "salte" al cargar |

### 1.3 Listas y tablas

- **`ul`** lista sin orden (viñetas), **`ol`** lista con orden (números), cada elemento en un **`li`**. **`dl`** con `dt` (término) y `dd` (definición) para glosarios. Un `li` solo puede vivir dentro de una lista.
- **Tablas:** `table` contiene filas `tr`, y cada fila celdas `td` (datos) o `th` (cabeceras). Se usan para **datos tabulares**, nunca para maquetar. `<th scope="col">` indica si la cabecera lo es de columna o de fila, y así el lector de pantalla relaciona cada dato con su cabecera. `colspan` y `rowspan` unen celdas, y **cada fila debe sumar el mismo total de columnas** (si no, la tabla se descuadra). Una tabla sin `th` es inaccesible.

### 1.4 Formularios

Un formulario recoge datos del usuario y los envía a algún sitio.

```html
<form action="/registro" method="post">
  <label for="nombre">Nombre</label>
  <input type="text" id="nombre" name="nombre" required>

  <label for="correo">Correo electrónico</label>
  <input type="email" id="correo" name="correo" required>

  <button type="submit">Enviar solicitud</button>
</form>
```

**`action` y `method`.** `action` es la URL a la que se envían los datos; `method` es **cómo**:

| Método | Qué hace | Cuándo |
| --- | --- | --- |
| `get` | Los datos van **en la URL**, tras un `?`. Se ven y quedan en el historial | Búsquedas y filtros |
| `post` | Los datos van **en el cuerpo** de la petición. No se ven en la barra | Todo lo que crea o modifica algo, y cualquier dato personal |

Una contraseña enviada con `get` acaba escrita en el historial del navegador y en los registros del servidor. Nunca lo hagas.

**`name` es lo que viaja (el punto que más se confunde).** Al pulsar "Enviar", el navegador junta todos los campos que tienen `name` en un paquete (por ejemplo `nombre=Ana&turno=tarde`).

- **`id`** sirve para enlazar la etiqueta `<label>` y para el CSS y el JavaScript. **No se envía.**
- **`name`** es la clave con la que llega el dato al servidor.
- **Un campo sin `name` no se envía**: existe en la página, se rellena, y al enviar se pierde sin ningún aviso.

**`label`.** Cada campo necesita su `<label>`, y el `for` del label debe coincidir con el `id` del campo. Al pulsar en el texto se activa el campo (más fácil en móvil) y el lector de pantalla anuncia qué se pide. Un formulario sin `label` es inutilizable a ciegas.

| Control | Código | Para qué |
| --- | --- | --- |
| Texto | `<input type="text">` | Texto libre y corto |
| Contraseña | `<input type="password">` | Oculta lo que se teclea |
| Correo | `<input type="email">` | Teclado con `@` y comprueba el formato |
| Número | `<input type="number">` | Cantidades; añade flechas |
| Fecha | `<input type="date">` | Abre el calendario |
| Casilla | `<input type="checkbox">` | Sí o no; se pueden marcar varias |
| Opción única | `<input type="radio">` | Una sola entre varias; se agrupan con el **mismo `name`** |
| Desplegable | `<select>` + `<option>` | Elegir entre muchas |
| Texto largo | `<textarea>` | Varias líneas |
| Botón | `<button type="submit">` | Envía el formulario |

**`fieldset` + `legend`** agrupan campos relacionados (imprescindibles en un grupo de `radio`: sin ellos, un lector de pantalla lee "Mañana, Tarde" sin decir de qué se trata). Dos detalles que se olvidan: (1) dos `radio` con `name` distinto **no forman grupo**; (2) un DNI, un código postal o un teléfono **no son `number`** (no son cantidades): usa `type="text"` con `pattern`.

### 1.5 Los dos mundos de la web

El formulario es el mismo; cambia **quién envía los datos y qué vuelve**.

- **Mundo clásico:** el navegador envía el formulario solo; un programa del servidor (por ejemplo PHP: `$_POST['nombre']` lee el dato enviado con `name="nombre"`) guarda los datos y **fabrica una página HTML entera nueva**. Ves un **parpadeo en blanco** y cambia la dirección. Ejemplos: periódicos, blogs, tiendas sencillas.
- **Mundo moderno:** **JavaScript** envía los datos, el servidor responde **solo con datos**, y JavaScript **cambia un trozo** de la página (sin parpadeo ni cambio de dirección). Es **asíncrono**: la página no se congela mientras llega la respuesta. Ejemplos: Gmail, Instagram, Google Maps. Ventaja extra: el mismo backend sirve a la web y a la app del móvil.

Para reconocerlos: pulsa un enlace; si la página se queda un instante en blanco y cambia entera, es clásico; si solo cambia un trozo, es moderno.

### 1.6 Validación en tres sitios

**Validar** es comprobar que los datos son correctos antes de usarlos. Piensa en un portero de discoteca: puedes tener uno en la calle, otro dentro y otro en la barra, pero el de la barra es el que de verdad no deja pasar a quien no debe.

| Dónde | Quién | Para qué sirve | ¿Se puede saltar? |
| --- | --- | --- | --- |
| 1. Sin JavaScript | El navegador, con atributos HTML | Avisar al momento de errores típicos, gratis | Sí, en diez segundos |
| 2. Con JavaScript | Tu código en el navegador | Comprobaciones a medida y mensajes propios | Sí |
| 3. En el backend | El programa del servidor | **Proteger los datos de verdad** | **No** |

**1. Atributos HTML** (el navegador no deja enviar si algo falla): `required` (no vacío), `type="email"`/`url` (formato), `minlength`/`maxlength` (longitud), `min`/`max`/`step` (valores en números y fechas), `pattern` (expresión regular, por ejemplo `[0-9]{5}` para un código postal; añade `title` para que el mensaje de error tenga sentido). `autocomplete="email"` deja que el navegador rellene solo.

**2. Con JavaScript**, para lo que los atributos no saben hacer (por ejemplo comprobar que dos contraseñas coinciden):

```js
formulario.addEventListener('submit', evento => {
  if (clave.value !== repite.value) {
    evento.preventDefault();   // no se envía
    aviso.textContent = 'Las contraseñas no coinciden';
  }
});
```

**3. En el backend:** las dos anteriores ocurren en el ordenador del usuario, y el usuario manda ahí: con F12 puede borrar un `required` en diez segundos o enviar datos sin pasar por tu formulario. Por eso el servidor **vuelve a comprobarlo todo** antes de guardar.

**Regla del curso: validar en el navegador es comodidad; validar en el servidor es seguridad.**

**Otra "validación":** el **validador del W3C** (validator.w3.org) revisa que tu **código HTML** esté bien escrito. Resultados: *error* (arréglalo), *warning* (sospechoso) e *info*. Mensajes típicos: *End tag X seen, but there were open elements* (cerraste dejando cosas abiertas), *Unclosed element*, *Element X not allowed as child of Y* (anidamiento inválido), *Duplicate ID*, *An img element must have an alt attribute*, *Element head is missing a required instance of child element title*. **Cero errores antes de entregar**, empezando por el **primero** de la lista (un error suele provocar una cascada de errores falsos).

### 1.7 Semántica y accesibilidad

Antes se hacía todo con `<div>`, que no dice nada. Los elementos semánticos son **`<div>` con significado**, y dos páginas pueden verse idénticas y ser muy distintas para un lector de pantalla o un buscador.

| Elemento | Qué contiene |
| --- | --- |
| `header` | Cabecera de la página o de una sección |
| `nav` | Bloque de navegación principal |
| `main` | Contenido principal. **Uno solo por página** |
| `article` | Algo con sentido completo por sí solo (noticia, receta, comentario) |
| `section` | Parte temática, normalmente con su encabezado |
| `aside` | Contenido secundario: si lo quitas, lo principal se entiende igual |
| `footer` | Pie de la página o de una sección |
| `figure` / `figcaption` | Ilustración con su pie |
| `button` | Algo que se pulsa para hacer una acción |

Cuándo elegir cuál: ¿tiene sentido sacado de la página? → `article`. ¿Es un trozo temático con título? → `section`. ¿Solo agrupo para dar estilo? → `div`. Un `div` con clic **no es un botón** (no se alcanza con el tabulador, no responde al teclado, no se anuncia como pulsable); un `<button>` te da todo eso gratis.

**Accesibilidad** es que la página la pueda usar cualquiera (quien no ve, quien no puede usar el ratón...). En HTML es sobre todo **usar bien el HTML**: (1) jerarquía de encabezados correcta, (2) `alt` en las imágenes, (3) `<label>` en cada campo, (4) texto de enlace con sentido propio, (5) `lang` en `<html>`, (6) elementos semánticos, (7) tablas con `<th>` y `scope`. **La prueba del teclado:** recorre la página solo con `Tab`; debes llegar a todo, **ver** dónde estás (cuidado con `outline: none`) y que el orden tenga sentido. No des información **solo por color**.

## 2. CSS: la presentación

Si HTML dice **qué hay**, CSS decide **cómo se ve** (colores, tamaños, posición). Es la ropa y la decoración de una casa ya construida. Una característica que despista: **CSS no da errores**. Si escribes algo mal, el navegador lo ignora en silencio, así que hay que aprender a diagnosticar con el panel de **Estilos** (F12).

### 2.1 Enganchar el CSS y escribir reglas

| Forma | Cómo es | ¿Se usa? |
| --- | --- | --- |
| **Hoja externa** | Archivo `.css` enlazado con `<link rel="stylesheet" href="css/estilos.css">` en el `<head>` | **Sí, siempre** |
| Etiqueta `<style>` | CSS dentro del HTML | No |
| Atributo `style="..."` | CSS dentro de una etiqueta | No |

¿Por qué la externa? Un único archivo sirve a todo el sitio (cambias un color y cambia en 20 páginas), el navegador lo guarda en **caché**, y **separa estructura y presentación**. Con varias hojas **gana la última**. `@import` añade una petición que **bloquea** la carga: mejor varios `<link>`.

Una **regla** es un **selector** (a quién) más un bloque de **declaraciones** (qué se le hace), cada una `propiedad: valor;`:

```css
p {
  color: #333;
  font-size: 1.125rem;
}
```

**Fallos silenciosos típicos:** falta el `;` (se rompe esa y la siguiente), falta la **unidad** (`width: 300` no vale; solo `line-height`, `z-index`, `opacity` y `flex-grow` van sin unidad), falta el `:`, o una propiedad mal escrita (`colour`). Las **abreviaturas** (`font`, `background`, `border`) **resetean** lo que no mencionas (`background: red` borra un `background-image` anterior).

### 2.2 Selectores

Usa el **selector más corto que funcione**, y nombres de clase que digan **qué es** (`.aviso`), no **cómo se ve** (`.rojo`).

| Selector | Elige | Ejemplo |
| --- | --- | --- |
| Tipo | Todas las etiquetas de ese tipo | `p { }` |
| `.clase` | Lo que tenga esa clase (repetible) | `.aviso { }` |
| `#id` | El único con ese id | `#cabecera { }` |
| `*` | Todo | `* { margin: 0 }` |
| `[attr]` | Lo que tenga ese atributo | `[required] { }` |
| `a, b` | Agrupa | `h1, h2 { }` |

De atributo con valor: `[href^="https"]` (**empieza** por), `[href$=".pdf"]` (**termina** en), `[href*="ejemplo"]` (**contiene**).

| Combinador | Elige | Ejemplo |
| --- | --- | --- |
| Espacio | Descendiente (cualquier profundidad) | `nav a` |
| `>` | **Hijo directo** | `ul > li` |
| `+` | **Hermano inmediato** | `h2 + p` |
| `~` | Todos los hermanos posteriores | `h2 ~ p` |

**`a.externo` no es `a .externo`:** pegado es "un `a` con la clase `externo`"; con espacio es "algo con esa clase **dentro** de un `a`".

**Pseudoclases** (estado o posición, empiezan por `:`): de interacción `:hover`, `:focus`, `:focus-visible`, `:active`; de formulario `:required`, `:invalid` (marca error antes de que el usuario escriba), **`:user-invalid`** (espera a que interactúe), `:checked`, `:disabled`; de posición `:first-child`, `:nth-child(2n)`; modernas `:not()`, `:is()`, `:where()` (como `:is()` pero con **especificidad cero**) y **`:has()`** (el padre que contiene algo: `.tarjeta:has(img)`).

**Nunca `:hover` sin `:focus`:** quien navega con teclado también debe ver el resaltado. **Pseudoelementos** `::before` / `::after` con `content`: son **solo decoración**, no pongas información importante ahí.

### 2.3 Cascada, especificidad y herencia

Si dos reglas dicen cosas distintas del mismo elemento, ¿cuál gana? Tres criterios **por orden**: (1) **origen e importancia** (`!important` es una trampa que obliga a usar más `!important`, y cuenta como error; existe `@layer` para ordenar bloques), (2) **especificidad**, (3) **orden de aparición** (gana la última).

**Especificidad** = tres números `(id, clases, elementos)`:

| Selector | Especificidad |
| --- | --- |
| `p` | (0, 0, 1) |
| `.aviso` | (0, 1, 0) |
| `p.aviso` | (0, 1, 1) |
| `nav .menu a:hover` | (0, 2, 2) |
| `#cabecera` | (1, 0, 0) |

Se comparan **de izquierda a derecha**: solo si empatan el primer número se mira el siguiente. Por eso **no es una suma**: un `#id` (1,0,0) **vence a cualquier número de clases**. Por encima de todo quedan el atributo `style` y `!important`.

**Resolver un conflicto:** mira cuál gana en el panel Estilos; **acorta o borra** antes de añadir; si hay que subir fuerza, sube la perdedora **una clase**, no un `id`.

**Herencia:** algunas propiedades pasan solas de padres a hijos. Se heredan las del **texto** (`color`, `font-*`, `line-height`, `text-align`); **no** las de la **caja** (`margin`, `padding`, `border`, `background`, `width`, `display`). Los controles de formulario (`input`, `button`) no heredan la tipografía: `font: inherit`. Valores globales: `inherit`, `initial`, `unset`, `revert`.

### 2.4 El modelo de caja

Todo elemento es una caja de cuatro capas, de dentro a fuera: **contenido**, **`padding`** (relleno, **se pinta con el fondo**), **`border`** y **`margin`** (espacio exterior, **transparente**). Es como un cuadro: pintura, paspartú, marco y la pared libre entre cuadros.

- **Fusión de márgenes:** dos márgenes verticales que se tocan **no se suman: gana el mayor** (30 y 20 dan 30). Solo pasa en **vertical**, con `margin` y en **flujo normal**; en flex y grid no, por eso se prefiere **`gap`**.
- **`box-sizing`:** por defecto `width` mide solo el contenido (300 + relleno + borde = **344**). La solución, primera línea de casi cualquier CSS: `*, *::before, *::after { box-sizing: border-box; }`.
- **Reinicio mínimo:** `box-sizing: border-box`, `body { margin: 0 }`, `img { max-width: 100%; height: auto }`, `font: inherit` en controles.

### 2.5 Color, unidades, variables y tipografía

**Color:** nombre, hex, `rgb()` y **`hsl()`** (la mejor para trabajar: tono, saturación, luminosidad). **Contraste mínimo 4,5:1** en texto normal y 3:1 en texto grande y bordes de controles. **El color nunca es la única señal.**

| Unidad | Depende de | Cuándo |
| --- | --- | --- |
| `px` | Nada | Bordes y detalles |
| `em` | Tamaño de letra **del propio elemento** | Se **acumula** (un `em` dentro de otro se multiplica) |
| `rem` | Tamaño de letra de la **raíz** | **Para letra**: respeta la preferencia del usuario |
| `%` | El padre | Anchos relativos |
| `ch` | Ancho del carácter "0" | Medida de línea |
| `vh` / `dvh` | Altura de la ventana | `dvh` mejor en móvil |
| `fr` | Espacio sobrante | **Solo en grid** |

**`clamp(mín, ideal, máx)`** sustituye a varias media queries (`font-size: clamp(1rem, 2.5vw, 1.5rem)`); en **`calc()`** los signos necesitan espacios (`calc(100% - 2rem)`).

**Variables:**

```css
:root { --color-principal: #0a7; --espacio: 1rem; }
.boton { background: var(--color-principal, blue); padding: var(--espacio); }
```

`var(--x, reserva)` usa la reserva si no existe. **Distinguen mayúsculas, se heredan, no valen** en nombres de propiedad, selectores ni media queries. Ventaja: cambias un valor en un sitio; el **modo oscuro** se hace redefiniendo valores.

**Tipografía:** medida de línea de 45–75 caracteres (`max-width: 68ch`); `line-height` de 1,5–1,6 **sin unidad**; escala con una razón constante (1,25); `font-family` **termina en una genérica** (`sans-serif`); `text-wrap: balance` en títulos; evita `justify` en web.

### 2.6 Flujo, `display` y `position`

El **flujo normal**: los elementos de bloque (`div`, `p`, `h1`) se apilan ocupando todo el ancho; los de línea (`span`, `a`) fluyen como palabras.

| `display` | Comportamiento |
| --- | --- |
| `block` | Todo el ancho, línea nueva; admite ancho, alto y márgenes |
| `inline` | Fluye con el texto; **no admite ancho, alto ni márgenes verticales** |
| `inline-block` | Fluye como línea pero **sí** admite ancho y alto |
| `flex` / `grid` | Contenedor de maquetación |
| `none` | Desaparece, **también para lectores de pantalla** |

- **`position`:** `static` (por defecto); `relative` (**conserva su hueco**, y es la referencia de los absolutos); `absolute` (**sale del flujo**, no es para maquetar); `fixed` (fijo respecto a la ventana); `sticky` (conserva el hueco, se pega al hacer scroll: lo habitual en cabeceras).
- **`z-index` solo funciona en elementos posicionados.**

### 2.7 Flexbox y Grid

**Flexbox** reparte en **una dimensión** (fila o columna); **Grid** en **dos** (filas y columnas).

```css
.barra {
  display: flex;
  justify-content: space-between; /* eje PRINCIPAL */
  align-items: center;            /* eje TRANSVERSAL */
  gap: 1rem;
}
```

- `justify-content` reparte en el eje **principal**, `align-items` en el **transversal**; **`flex-direction: column` los intercambia** (la mayor fuente de confusión).
- `align-items: stretch` es el valor por defecto; `flex-wrap` deja pasar a la línea siguiente; `gap` separa; `flex: crece encoge base` (`flex: 1` ocupa el espacio libre); `margin-top: auto` empuja al final. **Pie abajo:** `min-height: 100vh` en body + `flex: 1` en `main`.

```css
.galeria {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}
```

- **`fr` = fracción del espacio sobrante** (`1fr 2fr`: la segunda, el doble). No desborda; los `%` sí.
- `repeat(auto-fit, minmax(240px, 1fr))`: galería adaptable **sin media queries**. `grid-template-areas`, `span 2`, `1 / -1`. Si desborda: `minmax(0, 1fr)`.
- **Se combinan:** la página con grid y el interior de cada pieza con flex. El HTML debe tener sentido **en su propio orden** (Tab y lectores siguen el marcado).

### 2.8 Responsive y depuración

**Tres ingredientes:** etiqueta **viewport**, contenido flexible (`rem`, `%`, `fr`, imágenes con `max-width: 100%`) y **media queries**:

```css
.contenido { display: block; }          /* base: móvil */
@media (min-width: 48rem) {
  .contenido { display: grid; grid-template-columns: 1fr 2fr; }
}
```

**Primero el móvil** con `min-width` (no mezcles con `max-width`); los cortes **donde se rompe el diseño**, no en tamaños de móviles; las media queries van **después** de la regla que modifican; objetivos táctiles de **44×44 px** mínimo; existen las consultas de contenedor (`@container`).

| En Estilos ves... | Significa |
| --- | --- |
| La regla **no aparece** | El **selector no encaja** |
| **Tachada con aviso** | Declaración **mal escrita** |
| **Tachada sin aviso** | Válida pero **perdió la cascada** |
| Gana pero no se ve | Mira `display` y la caja |

**Orden de revisión:** 1) ¿cargó el CSS? (pestaña **Red**: un 404 no avisa), 2) ¿aparece en Estilos?, 3) ¿tachada?, 4) caja y `display`. Otros paneles: **Calculado** y **`:hov`** (fuerza `:hover`/`:focus`).

## 3. JavaScript: lo más importante

JavaScript es la **tercera capa**: HTML dice **qué hay**, CSS **cómo se ve** y JS **qué pasa**. Las instrucciones se ejecutan **de arriba abajo** y **un error detiene el script en ese punto**: lo que estaba escrito después no llega a ejecutarse. Por eso, ante un fallo, arregla **el primer error** de la consola.

### 3.1 Enganchar el script y depurar

```html
<script src="js/app.js" defer></script>
```

**`defer` es clave:** el navegador construye la página de arriba abajo. Un script normal en el `<head>` se ejecuta **antes de que exista el `<body>`**: `document.querySelector('#boton')` devuelve `null` y todo revienta (**el error número uno**). Con `defer` se descarga a la vez y se ejecuta cuando el HTML ya está construido.

| Forma | Qué pasa |
| --- | --- |
| `defer` | Se ejecuta con el HTML ya construido y **respeta el orden**. Casi siempre |
| Sin `defer` en el `head` | Corre antes del `body`: **error** |
| `async` | Se ejecuta al terminar de descargarse, **sin respetar el orden** |
| `type="module"` | Implica `defer`, permite `import`/`export` y **exige servidor** (no vale con `file://`) |

Los `onclick="..."` escritos en el HTML son un error: los eventos se enganchan desde el JS.

**Consola:** `console.log` (imprime un valor), `console.table` (array de objetos como tabla), `console.error`, `console.time`, `console.assert`; puntos de interrupción y la palabra `debugger;`. Un **`catch` vacío esconde errores**: la aplicación falla en silencio.

| Mensaje | Qué significa |
| --- | --- |
| `Cannot read properties of null` | Usas un **elemento que no existe** (id mal escrito, o script sin `defer`) |
| `Cannot read properties of undefined` | Usas un **campo de algo que no está** |
| `x is not defined` | Nombre mal escrito, o **fuera de su bloque** |
| `x is not a function` | Existe, pero **no es una función** |
| `Cannot access 'x' before initialization` | Usas una `const`/`let` **antes de declararla** |
| `Assignment to constant variable` | Intentas **cambiar una `const`** |

### 3.2 Variables y tipos

Una **variable** es una caja con nombre donde guardas un dato:

```js
const nombre = 'Lucía';   // no va a cambiar
let intentos = 0;          // va a cambiar
intentos = intentos + 1;
```

**`const` por defecto**, `let` si el valor va a cambiar, `var` no se usa. **`=` guarda** y **`===` compara** (`nota = 5` guarda; `nota === 5` pregunta). Nombres en **camelCase** que digan qué guardan; **distinguen mayúsculas**.

| Tipo | Qué es | Ejemplo |
| --- | --- | --- |
| `string` | Texto | `'hola'` |
| `number` | Número (decimales con **punto**) | `3.5` |
| `boolean` | Verdadero o falso | `true` |
| `undefined` | **Sin valor**: existe pero nadie le dio nada | `let x;` |
| `null` | **Vacío a propósito** | `let x = null;` |

`typeof '42'` es `'string'`. `Number()` y `String()` convierten; `Number('hola')` da **`NaN`**. La regla que explica muchos fallos: **todo lo que llega de un formulario es texto**, aunque el campo sea `type="number"`. **Plantillas** con comillas invertidas: `` `${nombre} ha sacado ${nota}` ``.

### 3.3 Operadores

- **Aritméticos** `+ - * / % **`: `%` da el **resto** (`n % 2 === 0` es par). Atajos: `+=`, `-=`, `++`, `--`.
- **El `+` con texto concatena:** `'5' + 3` da `'53'`. En cambio `-`, `*`, `/` sí convierten (`'5' - 3` da 2). Convierte con `Number()` **al entrar** el dato.
- **Comparación:** `===`, `!==`, `>`, `<`, `>=`, `<=`. **Siempre `===`, nunca `==`**: `'5' == 5` es `true`, `'5' === 5` es `false`.
- **Lógicos:** `&&` (y), `||` (o), `!` (no). Orden: paréntesis, aritméticos, comparaciones, `&&`, `||`.

### 3.4 Condicionales

```js
if (nota >= 9) {
  console.log('Sobresaliente');
} else if (nota >= 5) {
  console.log('Aprobado');
} else {
  console.log('Suspenso');
}
```

- **`if / else if / else`:** se comprueban **en orden** y se ejecuta **solo el primero que cumple**. Ordena de la condición **más estricta a la más amplia** (si pones `nota >= 5` primero, un 9 nunca llegaría a "Sobresaliente").
- **`switch`:** un `case` por valor; **sin `break` cae al siguiente caso**; `default` es el `else`; compara con `===`.
- **Ternario:** `cond ? valorSi : valorNo`.
- **Solo seis valores son falsos:** `false`, `0`, `''`, `null`, `undefined`, `NaN`. Todo lo demás es verdadero, **incluidos `[]` y `{}` vacíos** (para un array: `lista.length > 0`).

### 3.5 Bucles

| Situación | Bucle |
| --- | --- |
| Sé cuántas vueltas, o **necesito la posición** | `for` |
| **Cada elemento** de un array | `for...of` |
| Repetir **hasta que pase algo** | `while` |
| Igual, pero **al menos una vez** | `do...while` |
| **Claves de un objeto** | `for...in` |

```js
const notas = [7, 4, 9];
for (let i = 0; i < notas.length; i++) { console.log(notas[i]); }
for (const nota of notas) { console.log(nota); }
```

- En `for (inicio; condición; paso)` con arrays se escribe **`i < length`** (no `<=`: te pasas uno y lees `undefined`).
- **`break`** sale del bucle; **`continue`** salta la vuelta. Cuidado con el **bucle infinito** en `while`.
- **Patrón acumular:** una variable antes del bucle que se actualiza en cada vuelta (suma, contador, máximo). El **máximo se inicia con `notas[0]`**, no con 0. Los bucles se pueden **anidar**.

### 3.6 Funciones

Una función es un **bloque de código con nombre** que ejecutas cuando quieras, como una receta.

```js
function saluda(nombre = 'invitado') {   // parámetro con valor por defecto
  return `Hola, ${nombre}`;
}
console.log(saluda('Ana'));   // 'Ana' es el argumento
```

- **Declarar no ejecuta:** hay que **llamar** con `()`. **Parámetro** (en la declaración) y **argumento** (en la llamada); el orden importa.
- **`return`** devuelve el resultado **y termina la función**; sin él devuelve `undefined`. **`console.log` no es `return`.**
- **Ámbito:** lo declarado dentro (de una función o de unas llaves con `let`/`const`) **no existe fuera**.
- **Flechas:** `n => n * 2`. Con una sola expresión se devuelve sola; con llaves hay que escribir `return`; con un solo parámetro los paréntesis son opcionales.
- **Son valores:** se guardan en variables y se pasan como argumento (**callback**). `addEventListener('click', saluda)` **pasa** la función; `saluda()` la **ejecuta ya**.
- **IIFE:** `(() => { ... })()`, se crea y ejecuta a la vez, con ámbito privado. **Función pura:** no toca nada de fuera y con los mismos datos devuelve lo mismo.
- Buenas costumbres: nombre con **verbo** (`calculaTotal`, `esPar`), una función una tarea, cortas.

### 3.7 Arrays

Un array es una **lista ordenada de valores** en una sola variable.

```js
const notas = [7, 4, 9];
notas[0];                    // 7
notas.length;                // 3
notas[notas.length - 1];     // 9 (el último)
```

- Se crean entre corchetes; `new Array(3)` crea **3 huecos**, no un array con un 3. Son dinámicos.
- **El índice empieza en 0** y el último es `length - 1`. Una posición inexistente da `undefined`.
- **`const`** impide cambiar la variable por otra lista, **no cambiar lo que hay dentro**.

| Método | Qué hace |
| --- | --- |
| `push(x)` / `pop()` | Añade / quita al **final** |
| `unshift(x)` / `shift()` | Añade / quita al **principio** |
| `splice(i, n)` | Quita `n` elementos desde la posición `i` |
| `includes(x)` / `indexOf(x)` | ¿Está? / posición (**`-1` si no está**) |
| `concat`, `[...a, ...b]`, `slice(0, 2)` | Unir / copiar un trozo (el segundo número no entra) |
| `join(' - ')` / `'a,b'.split(',')` | Array a texto / texto a array |

**Recorrer:** `for` si necesitas la posición, `for...of` si solo el valor. **Con arrays no uses `for...in`** (da las posiciones como texto). Array de arrays: `tablero[0][2]` = fila 0, columna 2. **Fallos típicos:** contar desde 1; `<=` en el bucle; `if (lista)` para ver si hay elementos (usa `lista.length === 0`); **borrar mientras recorres** (el bucle se salta uno).

**Métodos que reciben una función** (los que más caen): elige según lo que quieres obtener.

| Quiero... | Método | Devuelve |
| --- | --- | --- |
| Hacer algo con cada uno | `forEach` | nada |
| **Transformar** cada uno | `map` | array del **mismo tamaño** |
| **Quedarme con algunos** | `filter` | array igual o **más corto** |
| Un **solo valor** (suma, total) | `reduce((acc, x) => ..., inicial)` | un valor |
| **Encontrar** uno | `find` / `findIndex` | elemento o `undefined` / índice o `-1` |
| **Comprobar** | `some` / `every` / `includes` | `true` o `false` |

```js
const notas = [7, 4, 9, 3];
notas.map(n => n * 10);                // [70, 40, 90, 30]
notas.filter(n => n >= 5);             // [7, 9]
notas.reduce((acc, n) => acc + n, 0);  // 23
notas.find(n => n < 5);                // 4
```

- **`reduce`:** la función recibe lo **acumulado** y el elemento **actual**; el segundo argumento es el **valor inicial** (`0` para sumar).
- **Se encadenan:** `.filter(n => n >= 5).map(n => n * 10).reduce((a, n) => a + n, 0)`.
- **`sort` sin función ordena como texto** (`[10, 100, 9]`): para números `(a, b) => a - b` (menor a mayor) o `(a, b) => b - a`. Para textos con tildes, `localeCompare`.
- `querySelectorAll` **no devuelve un array de verdad**: conviértelo con `[...x]` o `Array.from(x)`.

**Inmutabilidad.** Una variable guarda una **referencia**, no el array: `const otra = original` **no copia**, y modificar desde un nombre se ve desde todos (dos personas con llaves del mismo piso). Inmutabilidad = no modificar lo que existe, crear uno nuevo con el cambio.

| **Modifican el original** | **Devuelven uno nuevo** |
| --- | --- |
| `push`, `pop`, `shift`, `unshift` | `map`, `filter`, `slice`, `concat` |
| `splice`, `sort`, `reverse`, `fill` | `toSorted`, `toReversed`, `with` |

Copia antes de ordenar: `[...tareas].sort()` (un `sort()` descuidado reordena el original y causa fallos que "parecen aleatorios"). Ventajas: un **único punto de cambio** (`estado = { ...estado, ...cambios }`) y poder **deshacer** guardando referencias anteriores.

### 3.8 Objetos literales

Un **objeto** agrupa varios datos de una misma cosa, **cada uno con su nombre**: un array guarda por **posición**, un objeto por **nombre** (una ficha).

```js
const alumno = {
  nombre: 'Lucía',
  nota: 8.5,
  aprobada: true,
  asignaturas: ['LM', 'Programación']
};
alumno.nota = 9;            // cambiar
alumno.grupo = '1.º DAM';   // añadir: basta con asignar
delete alumno.nota;         // borrar
```

Escrito entre llaves se llama **objeto literal**; cada par `clave: valor` es una **propiedad**, y el valor puede ser de cualquier tipo.

| Leer | Ejemplo | Cuándo |
| --- | --- | --- |
| **Punto** | `alumno.nombre` | Sabes el nombre al escribir el código |
| **Corchetes** | `alumno['nota']`, `alumno[campo]` | La clave está **en una variable** (`alumno.campo` buscaría una propiedad llamada "campo") |

Una propiedad inexistente vale `undefined`; para comprobarla: `alumno.isbn !== undefined` o `'isbn' in alumno`.

- **`const` no impide cambiar propiedades**, solo sustituir el objeto entero.
- **Un nombre mal escrito no da error:** `alumno.notta = 10` **crea una propiedad nueva** y deja `nota` como estaba.
- **Método** = propiedad que es una función (`suma: (a, b) => a + b`); se ejecuta **con paréntesis** (`calculadora.suma(5, 3)`). En un método flecha se usa el nombre del objeto (`cuenta.saldo`), **no `this`** (las flechas no tienen `this` propio). `console.log` es el método `log` del objeto `console`; `notas.push(7)`, el método `push` del array.

**`for...in`:**

```js
for (const clave in alumno) {
  console.log(`${clave}: ${alumno[clave]}`);
}
```

- `clave` vale **el nombre** de la propiedad (como texto), no su valor. El valor se lee con **corchetes**: `alumno[clave]` (`alumno.clave` da `undefined`). **Es el error clásico.**
- `for...in` es para objetos; para arrays, `for` o `for...of`. Un objeto **no tiene `length`**.
- Tratar cada propiedad según su tipo: `typeof alumno[clave] === 'function'` (método) o `=== 'object'` (anidado, que se recorre con otro `for...in` **dentro**).
- Guardar "el mejor": guarda **el nombre** (`let mejor = null`) y compara con `almacen[mejor]`. Construir un objeto nuevo: `const pedido = {}` y `pedido[fruta] = 10`.
- Alternativas: `Object.keys(o)`, `Object.values(o)`, `Object.entries(o)` (lo convierten en array).

**Anidación:** `alumno.direccion.ciudad`. **Array de objetos** (lista de fichas): es la forma de casi todos los datos de una app web y de lo que llega de un servidor; todo lo de arrays sigue valiendo (`alumnos.filter(a => a.nota >= 5)`, `for (const a of alumnos)`).

**Acceso seguro y comparación:**

- **`?.`** lee una propiedad **solo si lo de la izquierda existe**: `alumno.direccion?.ciudad` da `undefined` sin error.
- **`??`** da un valor de reserva **solo con `null` o `undefined`**. **No es `||`:** `||` salta con cualquier valor falso, incluido el `0` (una nota de cero se convertiría en la reserva).
- **`===` con objetos compara referencias:** `{x: 1} === {x: 1}` es `false`; `const c = a` **no copia**, las dos apuntan al mismo objeto.

## 4. Los 12 errores que más se pagan

1. `<img>` sin `alt` o campo sin `<label>`.
2. Campo de formulario sin `name` (no se envía) o `radio` con `name` distinto.
3. Confiar en la validación del navegador y no en la del servidor.
4. Creer que la especificidad se suma.
5. Olvidar `box-sizing: border-box` y `:focus` junto a `:hover`.
6. `z-index` en un elemento sin `position`.
7. Script sin `defer`: `querySelector` devuelve `null`.
8. `=` en vez de `===`, o `==` en vez de `===`.
9. `'5' + 3` da `'53'`: los datos de formulario son texto.
10. `console.log` en vez de `return`, o `saluda()` en vez de `saluda`.
11. `sort()` sin función con números, y `<=` en el bucle de un array.
12. `obj.clave` en vez de `obj[clave]` dentro de `for...in`.

Fuente: [Lenguajes de Marcas · v22](https://phergar23.github.io/Lenguaje-de-Marcas/), sesiones S01–S24.
