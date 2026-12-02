# Amigo secreto: diseño

Un organizador arma la sala con el sorteo ya hecho y le manda a cada persona su link por
WhatsApp. Cada persona abre su link, ve a quién le regala, lee la lista de deseos de esa persona y
escribe la suya.

No hay backend. El sitio es estático (GitHub Pages) y el estado compartido vive en un relay de
Nostr, cifrado.

## Principios

**El relay es el servidor.** Cada cambio es una petición: se manda el evento y se espera el `OK`
del relay. Lo que no recibió `OK` no está guardado, y la pantalla lo dice. No hay colas locales ni
reintentos en segundo plano.

**El navegador no guarda nada.** Ni sesión, ni datos, ni caché. Toda la sesión viene en el
fragmento del link, que se queda en la barra de direcciones para que recargar funcione. Sin el link
no se entra.

**Un escritor por evento.** Cada evento del relay lo firma una sola clave y solo esa clave puede
reemplazarlo. Las listas de personas distintas viven en direcciones distintas y no pueden pisarse.

**El sorteo va en el link.** A quién le regala cada persona viaja dentro de su link, no en el
relay. Si el relay pierde datos o no responde, cada persona sigue sabiendo a quién le regala.

**El organizador puede ver el sorteo.** Él genera todas las claves. La app no se lo muestra, pero
técnicamente puede descifrarlo. Es una decisión, no un descuido: a cambio, el sorteo se hace de
inmediato sin esperar a nadie y los links no dependen de que cada persona genere nada.

**La sala y el sorteo nacen juntos.** Crear una sala es sortear: en ese momento se generan las
claves, la asignación y los links, y todo se sube al relay de una vez. Después, lo único que
cambia en el estado del organizador son las marcas de «Enviado». Nunca existe una sala sin
sorteo.

**Sortear de nuevo es crear una sala nueva.** La sala anterior se cierra y queda apuntando a la
nueva. Se copian los nombres, las exclusiones y el modo del sorteo; todo lo demás (código, claves,
links, listas de deseos y marcas de «abierto») empieza de cero.

## Stack

- React, Vite, Tailwind y TypeScript, como Topónimo.
- `nostr-tools` para firmar eventos (Schnorr sobre secp256k1) y hablar con el relay.
- WebCrypto para AES-GCM y HKDF.
- Un solo relay, fijo en tiempo de build: `wss://relay.damus.io`.

## Claves

Todas las genera el organizador al crear la sala, que es el mismo momento en que se sortea.

| Clave | Cómo se obtiene | Quién la tiene | Para qué |
|---|---|---|---|
| `A` | 32 bytes aleatorios al crear la sala | organizador | todo lo del organizador sale de acá |
| `org_sk` | `HKDF(A, "amigo-secreto/firma")` | organizador | firma `sala` y `admin` |
| `org_enc` | `HKDF(A, "amigo-secreto/admin")` | organizador | cifra `admin` |
| `R` | 32 bytes aleatorios al crear la sala | todos los participantes | cifra `sala` |
| `seed_i` | 32 bytes aleatorios al crear la sala, uno por persona | persona `i` y organizador | de acá salen las tres siguientes |
| `sk_i` | `HKDF(seed_i, "amigo-secreto/firma")` | persona `i` y organizador | firma `deseos` y `abierto` de `i` |
| `K_i` | `HKDF(seed_i, "amigo-secreto/abierto")` | persona `i` y organizador | cifra `abierto` de `i` |
| `W_i` | `HKDF(seed_i, "amigo-secreto/deseos")` | persona `i`, quien le regala y organizador | cifra `deseos` de `i` |

Quien le regala a `i` recibe `W_i` en su link, y con eso puede leer la lista de `i`. No recibe
`seed_i` ni `K_i`, así que no puede leer a quién le regala `i` ni escribir su lista.

Una clave secreta de secp256k1 tiene que ser menor que el orden de la curva. Si el HKDF da un
valor fuera de rango (probabilidad del orden de 2⁻¹²⁸), se deriva de nuevo con un contador en la
etiqueta.

Todo lo cifrado usa AES-GCM-256 con un IV aleatorio de 12 bytes. El `content` del evento es
`base64(iv ‖ texto cifrado)`. AES-GCM además autentica: un contenido alterado no se descifra.

## Los links

El código de sala son 10 caracteres aleatorios en base32. No se dicta, así que no hace falta que
sea corto; sirve para nombrar los eventos en el relay.

```
Participante:  …/amigo-secreto/#p.{código}.{org_pk}.{R}.{seed_i}.{asignación}
Organizador:   …/amigo-secreto/#a.{código}.{A}
```

- `org_pk` es la clave pública del organizador. El participante solo acepta `sala` firmada por
  ella: en el relay cualquiera puede publicar un evento con la misma etiqueta `d`.
- `asignación` es `base64url` de `{ nombre, pk, W }` de la persona a la que le regala: su nombre,
  su clave pública (para buscar su lista) y su `W`. No va cifrada: estaría cifrada con una clave
  que viaja en el mismo link, y eso no protege nada. El link entero es el secreto.

Todos los valores binarios van en `base64url` sin relleno. Un link de participante queda en unos
300 caracteres.

El fragmento no llega al servidor de GitHub Pages ni a la vista previa de WhatsApp, que descarga
la página pero no recibe lo que va después del `#`.

## Eventos en el relay

Todos son de kind 30078 (datos de aplicación, *addressable*). El relay guarda uno solo por
`(pubkey, kind, d)`: el de `created_at` mayor, y ante empate el de `id` menor. Todos llevan además
la etiqueta `["h", código]`.

| `d` | Firma | Cifrado con | Contenido |
|---|---|---|---|
| `as/{código}/sala` | `org_sk` | `R` | `Sala` |
| `as/{código}/admin` | `org_sk` | `org_enc` | `Admin` |
| `as/{código}/deseos` | `sk_i` | `W_i` | `Deseo[]` |
| `as/{código}/abierto` | `sk_i` | `K_i` | `{ primeraVez: number }` |

```ts
/** Lo que ven todos los participantes. */
interface Sala {
  nombre: string;          // «Navidad familia»
  presupuesto?: string;    // texto libre: «$20.000»
  fecha?: string;          // ISO 8601, solo fecha
  participantes: string[]; // nombres, en orden
  /** true cuando la sala se reemplazó por un sorteo nuevo. */
  cerrada?: boolean;
}

/** El estado completo. Solo lo lee el organizador. */
interface Admin {
  nombre: string;
  presupuesto?: string;
  fecha?: string;
  personas: Persona[];
  /** Pares de índices de `personas` que no pueden tocarse entre sí, en ninguna dirección. */
  exclusiones: [number, number][];
  /** true: el sorteo es un solo ciclo que pasa por todos. false: puede haber ciclos aparte. */
  cicloUnico: boolean;
  R: string;
  /** Una por persona, en el orden de `personas`. */
  seeds: string[];
  /** `regalaA[i]` es el índice de la persona a la que le regala `i`. */
  regalaA: number[];
  /** Índices a los que el organizador ya les tocó «Enviar». Lo único que cambia después de crear. */
  enviados: number[];
  /** Fragmento del link de administración de la sala que reemplazó a esta, si la hay. */
  reemplazadaPor?: string;
}

interface Persona {
  nombre: string;
}

interface Deseo {
  id: string;     // uuid
  texto: string;
  link?: string;
  creado: number; // epoch ms
}
```

`Admin` guarda todo lo necesario para armar los links: `R`, las semillas y la asignación. Cada
vez que el organizador abre la app, descarga `admin` y vuelve a armar los links de todos. `pk` y
`W` de cada persona se derivan de su semilla y no se guardan.

`admin` se escribe completo al crear la sala. Después solo se reescribe para agregar a alguien a
`enviados` o para cerrar la sala, y siempre leyendo antes la versión actual, igual que la lista de
deseos. Si dos dispositivos del organizador se pisan, lo peor que puede pasar es perder una marca
de «Enviado»: las semillas y la asignación son las mismas en todas las versiones.

## Escribir un evento

Toda escritura sigue el mismo camino:

1. Se arma el evento, con `created_at = max(ahora, created_at del último visto + 1)`. Lo segundo
   protege de un teléfono con la hora atrasada, cuyo evento el relay descartaría por viejo.
2. Se firma y se manda `["EVENT", evento]`.
3. La pantalla muestra «Guardando…» y espera `["OK", id, …]` hasta 10 segundos.
4. Con `OK` en `true`, está guardado. Con `false` o sin respuesta, se muestra el error y un botón
   **Reintentar**.

Reenviar el mismo evento es inofensivo: tiene el mismo `id` y el relay lo ignora si ya lo tiene.

### La lista de deseos

Es un evento con la lista entera. Cada cambio —agregar, editar o borrar un deseo— es:

1. **Leer** la versión actual: `REQ` con `{ kinds: [30078], authors: [pk_i], "#d": ["as/{código}/deseos"] }`
   y esperar `EOSE`.
2. **Modificar** la lista descifrada.
3. **Publicar** con el procedimiento de arriba. **Reintentar** vuelve al paso 1.

Leer justo antes de escribir hace que una edición parta de la última versión guardada. El único
caso que pierde datos es que la misma persona edite desde dos dispositivos con segundos de
diferencia: los dos leen lo mismo y el segundo pisa al primero. Se acepta: es improbable y lo
perdido se ve en pantalla.

Mientras la pantalla está abierta, la suscripción sigue viva después del `EOSE`, así que una
edición desde otro dispositivo aparece sola.

Listas de personas distintas no pueden chocar nunca: cada una la firma una clave distinta.

### La marca de «abierto»

Al abrir su link, el participante consulta su evento `abierto`. Si no existe, lo publica con la
hora actual. Si existe, no lo toca. Si la publicación falla no se reintenta: la próxima vez que
abra el link se vuelve a revisar.

El organizador lee el `abierto` de cada persona (conoce `pk_i` y `K_i`) y lo muestra junto a su
nombre.

## El sorteo

Es una permutación de las personas donde nadie se regala a sí mismo y ningún par excluido se toca.
Se busca probando permutaciones al azar hasta encontrar una válida. Si no aparece después de
10.000 intentos, la app dice que las exclusiones no tienen solución.

### Ciclo único o ciclos aparte

Al crear la sala el organizador elige entre dos modos:

- **Un solo ciclo** (A→B→C→…→A). Todos quedan en una misma cadena y no se forman subgrupos que
  se regalan entre ellos. Con tres personas o más, nadie le regala a quien le regala a él.
- **Da lo mismo.** Se aceptan ciclos aparte: por ejemplo A→B→A y C→D→E→C.

El modo se guarda en `Admin.cicloUnico` y se copia a la sala nueva al sortear de nuevo, igual
que las exclusiones. Por defecto es **Da lo mismo**.

Cómo se busca en cada modo:

- **Da lo mismo:** permutación al azar; se descarta si alguien se regala a sí mismo o toca a un
  par excluido.
- **Un solo ciclo:** se baraja el orden de las personas y cada una le regala a la siguiente (la
  última a la primera). Así toda permutación probada ya es un ciclo único y nadie se regala a sí
  mismo; solo se descarta si toca a un par excluido. No sirve generar permutaciones al azar y
  filtrar las de un ciclo: solo 1 de cada `n` lo es.

Con exclusiones, un solo ciclo puede no tener solución aunque con ciclos aparte sí la haya. En
ese caso el mensaje lo dice y sugiere cambiar a **Da lo mismo** o quitar exclusiones.

### Crear la sala

Todo pasa al tocar **Crear y sortear**:

1. Elige la permutación. Si no hay solución, se muestra el error y no se publica nada.
2. Genera el código, `A`, `R` y una semilla por persona.
3. Publica `admin` y espera `OK`.
4. Publica `sala` y espera `OK`.

`admin` va primero: si se publica `sala` y falla `admin`, la sala existiría sin semillas guardadas
y nadie podría armar los links. Si falla `sala`, la pantalla ofrece **Reintentar** y los botones
para enviar links quedan bloqueados hasta que `sala` reciba su `OK`. Un participante que abre su
link y no encuentra `sala` ve «La sala todavía no está lista. Intenta de nuevo en un rato».

### Sortear de nuevo

Hace falta, por ejemplo, si se suma alguien o cambia una exclusión: después de crear la sala no se
pueden editar las personas. Antes de hacerlo la app advierte: «Se creará una sala nueva. Se
borrarán las listas de deseos y tendrás que enviar links nuevos a todos».

1. Abre el formulario de crear con los datos de la sala actual: nombre, presupuesto, fecha,
   personas, exclusiones y modo. El organizador hace los cambios.
2. **Crear y sortear** crea la sala nueva como arriba.
3. Cierra la sala anterior: publica su `sala` con `cerrada: true` (cifrada con la `R` anterior,
   para que los links viejos puedan leerla) y su `admin` con `reemplazadaPor`.

Si el paso 3 falla, la pantalla ofrece **Reintentar**. Hasta que funcione, los links viejos siguen
mostrando la asignación anterior sin aviso.

Si alguien abre un link de una sala cerrada, la app muestra «Este amigo secreto se volvió a
sortear. Pídele tu link nuevo al organizador». Si el organizador abre el link de administración de
una sala cerrada, la app lo lleva a la sala nueva.

Los eventos `deseos` y `abierto` de la sala anterior siguen en el relay, pero firmados por claves
que nadie vuelve a consultar.

## Pantallas

### Sin link

«Crear un amigo secreto» y un texto: «Para entrar a una sala, abre el link que te mandaron».

### Organizador

1. **Crear:** un solo formulario con nombre, presupuesto y fecha opcionales; las personas; las
   exclusiones; y el modo del sorteo: **Un solo ciclo** o **Da lo mismo** (ver «Ciclo único o
   ciclos aparte»). Nada de esto se guarda hasta tocar **Crear y sortear**: si se recarga la página
   antes, se pierde.
2. **Crear y sortear:** crea la sala (ver «Crear la sala») y muestra el link de administración con
   una advertencia: **es la única forma de volver a esta sala**. Botones para mandárselo a uno
   mismo por WhatsApp y para copiarlo.
3. **Invitar:** una fila por persona con su estado y tres acciones. Abajo, **Sortear de nuevo**.

| Estado | Condición |
|---|---|
| Sin enviar | no está en `enviados` |
| Enviado | está en `enviados` y no tiene `abierto` |
| Abrió el link · 2 dic | tiene `abierto` |

- **Enviar por WhatsApp** abre `https://wa.me/?text=` con el mensaje codificado con
  `encodeURIComponent`. WhatsApp muestra el selector de chats y el organizador elige a la persona.
  El `#` del link tiene que ir codificado, o corta el parámetro.
- **Compartir…** abre el menú del sistema con `navigator.share`.
- **Copiar link.**

Cualquiera de las tres agrega a la persona a `enviados` y publica `admin` (leyendo antes la
versión actual). «Enviado» significa que se tocó el botón: WhatsApp no confirma el envío.

El mensaje:

```
¡Hola Ana! Estás en el amigo secreto «Navidad familia».
Abre este link para ver a quién le regalas. Es solo para ti, no lo reenvíes:
https://…/amigo-secreto/#p.…
```

El nombre en el saludo ayuda a notar que se eligió el chat equivocado antes de mandarlo.

Si el organizador también participa, entra con su propio link de participante. La pantalla de
organizador nunca muestra quién le regala a quién.

### Participante

- Nombre de la sala, presupuesto y fecha (de `sala`).
- **Le regalas a Ana** (del link: se ve aunque el relay no responda).
- **La lista de Ana**, con la fecha en que se agregó cada deseo.
- **Mi lista**: agregar, editar y borrar.

## Riesgos asumidos

- **El organizador puede ver el sorteo.**
- **Quien reenvía su link entrega su asignación y su lista.** El link es la identidad.
- **El relay no promete guardar los datos.** El sorteo no depende de él. Si se pierden las listas
  de deseos, se vuelven a escribir. Si se pierde `admin`, el organizador ya no puede regenerar
  links ni ver estados; los participantes siguen viendo su asignación.
- **Si se pierde el link de administración, se pierde la sala** para el organizador. Al sortear de
  nuevo hay un link de administración nuevo; el viejo sigue sirviendo mientras su `admin` tenga
  `reemplazadaPor`.
- **Lo que se escribe antes de crear la sala no se guarda.** Si se recarga la página en el
  formulario, hay que escribir los nombres de nuevo.
- **Dos dispositivos del organizador** pueden pisarse y perder una marca de «Enviado».
- **Un solo relay es un solo punto de falla.** Si Damus no responde, se ve la asignación pero no
  las listas.
- **Quien le regala a `i` tiene `W_i`** y podría leer la lista de `i`, que es la idea, pero no
  escribirla: para eso hace falta `sk_i`.
- **Dos ediciones simultáneas de la misma lista desde dos dispositivos** pueden perder una.
- **Lo que se ve en el relay sin claves:** qué claves públicas publicaron en qué sala (por la
  etiqueta `h` y la `d`) y cuándo. No se ven nombres, deseos ni el sorteo.

## Pendiente

- Qué se muestra si la persona a la que le regalas todavía no escribe su lista.
