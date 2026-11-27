# 13 — Visor C4 a pantalla completa

**Proyecto:** Casino Andino, casino online regulado en Colombia
**Fecha:** 27 de noviembre de 2026
**Archivos tocados:** `bloque-4/Casino-Andino-C4.html` (nuevo), `bloque-4/Casino-Andino-Bloque-4.html` (antes `Casino Andino.html`), `bloque-4/plantilla-entrega.md`, `README.md`, `CLAUDE.md` y este archivo

**Insumos:**
- Fuentes Mermaid de los diagramas: nivel 1, `05-modelo-c4.md` §3; nivel 2, `10-revision.md` §10.3; nivel 3, `10-revision.md` §10.1; dinámico parte 1, `10-revision.md` §10.2; parte 2, `06-diagrama-dinamico.md` §2.2.
- Tablas de la presentación: personas, sistemas y relaciones del nivel 1; contenedores, almacenes y relaciones del nivel 2; componentes y relaciones del nivel 3; pasos de las dos partes del dinámico.
- `docs/class-material/estilos/entrega/c4-ejemplo-reservalab.html`: el visor que usó el profesor para su C4 dinámico, como referencia de formato.

Esta fase no cambia ninguna caja, flecha, texto, cifra ni decisión. Cambia dónde y cómo se dibujan los cinco diagramas.

---

## 1. Por qué

El equipo pidió sacar el C4 de la presentación y mejorarlo visualmente. Hay dos problemas:

1. **Legibilidad.** Los cinco diagramas son SVG de mermaid-cli dentro de láminas de ~1.000 px. El nivel 2 mide 1.877 × 1.622 px; el dinámico parte 1, 3.000 px de ancho. Al encogerlos, el texto queda ilegible. A tamaño real, hay que desplazarse dentro de la lámina.
2. **Estética y lectura.** En el nivel 2, Mermaid ubica las 17 flechas como líneas ortogonales que se cruzan, y las etiquetas con fondo gris tapan las líneas. Cada caja centra en un solo bloque el nombre, la tecnología, la descripción y las referencias, sin jerarquía. Nada es interactivo: para saber qué cruza una flecha hay que buscar la tabla.

La sintaxis C4 de Mermaid ya se descartó por la misma razón: no deja ubicar las cajas (`05-modelo-c4.md` §6).

## 2. Decisión del equipo

| Punto | Decisión | Alternativa descartada |
|-------|----------|------------------------|
| Cómo se dibuja | SVG propio, con cada caja y cada flecha ubicada a mano para cortar los cruces | Mermaid con otro estilo: queda más bonito, pero el layout, que es lo que enreda el nivel 2, sigue siendo el de Mermaid |
| Dónde | Un visor aparte, `Casino-Andino-C4.html`, a pantalla completa, con las cinco vistas | Dejarlos en la presentación con un botón de ampliar |
| Identidad | Paleta C4 clásica (persona `#08427B`, sistema `#1168BD`, contenedor y almacén `#438DD5`, componente `#85BBF0`, externo `#8A8A8A`), con la tipografía y el papel de la presentación | La identidad de plano de obra (grafito, terracota, oliva): más coherente con la presentación, pero se lee menos como C4 |
| Pantalla objetivo | 23,8" a 1920 × 1080; se verifica también a 2560 × 1440 y 1280 × 720 | — |

Los Mermaid de las fases siguen siendo la fuente del **contenido**: el visor copia literalmente el nombre, el tipo, la tecnología, la descripción y las referencias de cada caja, y la etiqueta de cada flecha. Lo que deja de venir de Mermaid es la **posición**.

## 3. El visor

**Un solo archivo autocontenido.** Igual que la presentación, la única dependencia externa son las fuentes de Google (Barlow Condensed, IBM Plex Sans, IBM Plex Mono). El contenido vive en constantes JavaScript y el código solo lo pinta:

| Constante | Contenido |
|-----------|-----------|
| `VIEWS` | Las cinco vistas: título, leyenda, posición de ambos dentro del lienzo y tamaño del lienzo |
| `NODES` | Por vista: cada caja con su clase C4, su posición y sus textos tal cual |
| `BOUNDS` | Límite del sistema o del módulo y, en el nivel 3, los anillos y el núcleo |
| `EDGES` | Por vista: cada flecha con origen, destino, si espera o no, su etiqueta tal cual, su recorrido y la posición de la etiqueta |
| `SEQ` | Las dos partes del dinámico: participantes, pasos, zonas, notas y bloques condicionales |
| `TABLES` | Las tablas de la presentación (`L1P`, `L1S`, `L1R`, `L2C`, `L2A`, `L2R`, `L3C`, `L3R`, `DYN1`, `DYN2`), copiadas por un script desde sus constantes, para el panel de detalle |

**Interacción.**
- Cinco vistas (Nivel 1, Nivel 2, Nivel 3, Dinámico 1, Dinámico 2), con enlace directo (`#n1`, `#n2`, `#n3`, `#d1`, `#d2`) y atajos `1` a `5`.
- Al abrir, los niveles 1 a 3 se ajustan a la pantalla. Zoom con la rueda o con `+` y `-`, `0` para volver a ajustar, y arrastre para desplazarse. El título y la leyenda van dentro del lienzo, en esquinas vacías de cada vista, para que el ajuste use toda la pantalla.
- **Lente.** Al pasar el mouse por una caja, se apaga todo lo que no está conectado con ella.
- **Detalle.** Al hacer clic en una caja o flecha, un panel lateral muestra su fila de la tabla y sus relaciones. `Esc` lo cierra.
- **Dinámico.** Una secuencia de 14 pasos es alta: ajustada a la altura quedaba al 46 % a 1920 y no se leía. Se ajusta al ancho, la rueda desplaza (Ctrl + rueda, zoom) y una cabecera fija muestra los participantes al bajar. `←` y `→`, o la barra de pasos, recorren las filas de la tabla de pasos, incluidas las notas que tienen fila, y centran cada una con su ficha en el panel.
- Tema claro y oscuro (`T`), modo presentación (`F`) y enlace de vuelta a la pestaña de la presentación que corresponde (5 · C4 o 6 · Dinámico). Por debajo de 1600 px de ancho la barra superior se compacta.

## 4. Layout por vista

**Convención de flechas**, la misma de las fases: línea continua, interacción que espera la respuesta; punteada, una que no espera. En el nivel 3, continua es una llamada y punteada "implementa", del adaptador al puerto. La etiqueta va sobre la línea, con la tecnología entre corchetes en letra monoespaciada.

### 4.1 Nivel 2 (lienzo 1960 × 960)

```text
 Personal del operador      Jugador                      Proveedores de juego (5)
        │  └──────────────────┐ │ ┌────────────────────────────┘   ▲
┌ Casino Andino ──────────────┼─┼─┼──────────────────────────────┐ │
│ Proceso de alertas        Proceso de peticiones ───────────────┼─┘ ── Pasarela de pagos
│      │                     │    │   │                          │  ◄─
│ Registro de rechazos ◄─────┘    │   └──────► Lista vigente     │ ───► Proveedor de listas
│                                  ▼                ▲             │
Sistema alterno ◄─ Proceso de copia ─► Base del saldo ◄─ Proceso de reconsulta │
Sistema de inspección ◄───┘                                       │
└─────────────────────────────────────────────────────────────────┘
```

- El proceso de peticiones queda al centro y arriba: toca 10 de las 17 flechas.
- Los procesos de fondo se ubican junto a lo que tocan. Alertas va arriba a la izquierda, entre el registro de rechazos y el personal al que avisa. Copia y reporte va abajo a la izquierda, junto al alterno y la inspección, que quedan fuera del límite. Reconsulta va abajo a la derecha, entre la lista y la base.
- Los almacenes van abajo, con la base al centro, debajo del proceso de peticiones.
- Las personas van arriba; el personal, a la izquierda, sobre alertas, para que la flecha del correo suba recta.
- Proveedores, pasarela y proveedor de listas van a la derecha.
- **Cruces: 0.**

### 4.2 Nivel 1 (lienzo 1960 × 960)

- Casino Andino al centro. El oficial, operación y el jugador van arriba, cada uno con su flecha bajando recta o con un solo quiebre.
- La UIAF va arriba a la izquierda, junto al oficial: su flecha va del oficial a la UIAF sin pasar por el sistema. El equipo de seguridad va a la izquierda, a la altura del sistema, para que la alerta salga horizontal.
- Los proveedores de juego van a la derecha, debajo del jugador: reciben la flecha del jugador y cruzan dos flechas paralelas con el sistema.
- Inspección, alterno, proveedor de listas y pasarela van abajo, en ese orden, para que sus flechas bajen sin cruzarse.
- **Cruces: 0.**

### 4.3 Nivel 3 (lienzo 1960 × 1040)

- Los anillos se dibujan como columnas de izquierda a derecha y no como bandas apiladas, que sumaban 2.448 px de alto. El orden es: externos al módulo → adaptadores de entrada y API de saldo → núcleo (aplicación, con el dominio debajo) → adaptadores de salida → almacenes.
- En la aplicación, la cadena fija de RES-14 baja en una columna (AplicarOperacion → Admisión → caso de uso) y los tres puertos de salida van en otra a su derecha.
- La flecha de la API de saldo a `LecturaDeLibreta` pasa por debajo del núcleo. Por dentro cruzaba la flecha del caso de uso al dominio.
- Las flechas "implementa" van punteadas de los adaptadores de salida hacia los puertos, en el sentido de la dependencia del código. El recuadro del núcleo va sombreado.
- **Cruces: 0.**

### 4.4 Dinámico (2000 y 1820 de ancho; el alto lo calcula el visor)

- Cada participante es una tarjeta del color de su caja en el nivel 2, con su línea de vida. Los almacenes van como cilindros.
- Los pasos llevan su número en un círculo, como `autonumber`.
- Las zonas `rect` van teñidas: azul para el camino de la respuesta, gris para lo que pasa después de responder y coral para la elección.
- Las notas son tarjetas sobre las líneas de vida, y `opt` y `alt` son marcos con su rótulo y su `else`.
- El visor mide cada etiqueta y apila los elementos en el orden del Mermaid, así que no hay posiciones a mano. Las flechas: continua con punta llena, espera la respuesta; punteada, la respuesta; punta abierta, no espera; X, no llega.

## 5. Cambios en la presentación y la plantilla

| Archivo | Cambio |
|---------|--------|
| `Casino-Andino-Bloque-4.html` | Cambia de nombre: antes era `Casino Andino.html`. En las pestañas 5 y 6, los cinco SVG de Mermaid se reemplazan por una tarjeta por diagrama con "Abrir a pantalla completa", que enlaza a su vista (`#n1` a `#d2`). Tablas, notas, cálculos y leyendas quedan igual. Se quita el código de "Ver al 100 %". La notación del dinámico pasa de `->>`, `-)` y `-x` a la forma de la flecha. El archivo baja de 493 KB a 209 KB |
| `plantilla-entrega.md` | `herramienta_de_diagramas` y `enlace_o_archivo_de_la_entrega` nombran el visor. "Dónde está en la entrega" de §6 a §9 apunta a la vista del visor y a la pestaña que la abre. La notación del dinámico se describe por la forma de la flecha |
| `README.md`, `CLAUDE.md` | El visor entra al índice y a la tabla de presentaciones, y los dos archivos aparecen con su nombre nuevo |

**Nombres de los archivos.** A pedido del equipo, la presentación pasa a `Casino-Andino-Bloque-4.html` y el visor a `Casino-Andino-C4.html`: sin espacios, el nombre sirve tal cual como enlace y deja claro de qué bloque es la entrega. Se actualizaron los enlaces entre los dos archivos, la plantilla, `README.md` y `CLAUDE.md`. Las fases cerradas (`00`, `11` y `12`) siguen nombrando `Casino Andino.html`: registran cómo se llamaba el archivo cuando se escribieron, y desde hoy ese nombre corresponde a `Casino-Andino-Bloque-4.html`.

## 6. Verificación

27 de noviembre de 2026, con Chrome.

- [x] **Cotejo literal contra los Mermaid.** Un script de Node lee las constantes del visor y los bloques Mermaid de las fuentes, y compara cada caja (texto y clase), cada flecha (origen, destino, continua o punteada, etiqueta), cada participante y cada elemento de la secuencia en orden. Resultado: 0 diferencias. Nivel 1, 11 cajas y 13 flechas; nivel 2, 14 y 17; nivel 3, 16 y 17; dinámico 1, 8 participantes y 14 pasos; dinámico 2, 4 y 8. Cada paso apunta a su fila de la tabla. Se probó en negativo: con una etiqueta y un tipo de flecha alterados en una copia, reporta las dos diferencias.
- [x] **Legibilidad.** Las cinco vistas se revisaron a 1920 × 960, 2560 × 1340 y 1280 × 720. Un script en la página confirma que ninguna caja desborda su texto, que ninguna etiqueta se monta sobre otra, sobre una caja o sobre un rótulo, y que no hay cajas encimadas. Tamaño efectivo al ajustar a 1920:

  | Vista | Ajuste | Nombres | Descripciones y etiquetas | Tecnología y referencias |
  |-------|-------:|--------:|--------------------------:|-------------------------:|
  | Nivel 1 y 2 | 91 % | 16 px | 13 px | 11 px |
  | Nivel 3 | 84 % | 15 px | 12 px | 10,5 px |
  | Dinámico 1 | 94 % | 17 px | 14 px | 12 px |
  | Dinámico 2 | 104 % | 19 px | 15 px | 13 px |

  La letra monoespaciada de tecnología y referencias queda por debajo de 13 px al ajustar en los niveles. Con `F` (pantalla completa) o un toque de `+` sube. A 1280 × 720 todo cabe, pero la letra baja a 8 a 11 px: en un proyector de esa resolución hay que acercar con `+`.
- [x] **Interacción.** Funcionan el enlace directo, la lente, el panel con sus enlaces cruzados, `Esc`, `+`, `0`, `T`, `←` y `→`, y el enlace de vuelta a la pestaña correcta. `F` usa la pantalla completa del navegador; no se puede disparar desde una prueba automatizada.
- [x] **Presentación.** Las pestañas 5 y 6 enlazan las cinco vistas. Las trece secciones pintan todas sus tablas y no hay errores de consola en ninguno de los dos archivos.
- [x] **Sin andamiaje interno.** Ni el visor ni la presentación nombran markdowns, fases, puntos de control, borradores, hallazgos ni Mermaid.

## 7. Punto de control

1. **Estética del nivel 2**, con capturas en claro y oscuro. Validada por el equipo el 27 de noviembre de 2026 ("Me gusta, continua").
2. **Revisión final** con las cinco vistas integradas a la presentación y la plantilla.
