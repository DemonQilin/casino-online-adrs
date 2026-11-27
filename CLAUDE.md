# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es este repositorio

Proyecto de aula de **Arquitectura de Software (ITM, Equipo 8)**. Desarrolla de forma **teórica** la arquitectura de *Casino Andino*, un casino online regulado en Colombia. Avanza bloque a bloque, según el material que publica el profesor.

No hay código de producto, ni build, ni lint, ni pruebas. Los entregables son documentos markdown y una presentación HTML por bloque.

## Mapa del curso

| Bloque | Tema | Estado | Efecto sobre los ADR |
|--------|------|--------|----------------------|
| 2 | Atributos de calidad, escenarios y ADR | Entregado (`bloque-2/`) | Context y opciones consideradas. Estado: Propuesto |
| 3 | Tácticas y sizing | Entregado (`bloque-3/`) | Se completan Decision y Consequences. Estado: Aceptado |
| 4 | Estilos arquitectónicos y modelado C4 | Entregado (`bloque-4/`) | El estilo se deduce de las decisiones (RES-01 a RES-21) y queda en ADR-06; los ADR del Bloque 3 reciben notas fechadas que lo enlazan |

## Fuente de autoridad

El material del profesor en `docs/class-material/` define qué se entrega, con qué formato y con qué rúbrica. Léelo antes de empezar un bloque. Si contradice algo ya escrito en el proyecto, prevalece el material.

Esos archivos son widgets HTML interactivos: casi todo el contenido está en constantes JavaScript dentro de `<script>`, no en el texto visible. Lee los datos del script, no solo el HTML renderizado.

## Estructura

| Ruta | Contenido |
|------|-----------|
| `README.md` | Índice del proyecto |
| `docs/class-material/` | Material del profesor, con el bloque en el nombre del archivo |
| `bloque-N/` | Entregables de un bloque: `NN-nombre.md` por fase y la presentación HTML |

Cada bloque nuevo empieza con `bloque-N/00-plan-de-trabajo.md`, derivado del material de clase: qué se entrega, fases, criterio de terminado por fase y puntos de control. `bloque-2/00-plan-de-trabajo.md` es el modelo.

## Flujo de trabajo

1. **Markdown primero.** El contenido se redacta y se valida en los markdown por fase. La presentación HTML se integra al final a partir de ellos y nunca es la fuente.
2. **Una fase por archivo.** Cada fase declara al inicio sus insumos (las fases anteriores) y cierra con una sección de verificación y un punto de control.
3. **Punto de control.** Al cerrar una fase, detente y espera la validación del equipo. No empieces una fase sobre otra sin validar.
4. **La rúbrica es el criterio de terminado.** Cada fase indica qué criterio alimenta y debe alcanzar el nivel "Logrado".

## Rol de Claude

Propone, justifica y redacta el entregable completo de cada fase.

- Deja el razonamiento escrito: el equipo sustenta el trabajo ante el profesor y debe poder defender cada decisión.
- Marca como **decisión del equipo** lo que sea discutible (puntajes, selección de escenarios, elección entre opciones) y preséntalo con variantes en el punto de control.
- No elijas por el equipo en silencio ni cambies texto ya aprobado sin señalarlo.

## Reglas del contenido

Estas reglas cruzan varios archivos. Romper una rompe la cadena completa.

| Regla | Detalle |
|-------|---------|
| Toda cifra tiene origen | Cada número se marca **[Fuente]** (`F#`, definidas en `01`) o **[Supuesto]** (`S#`, definidos en `02` con su razón). Una cifra nueva de requisito en un escenario o ADR exige agregar su supuesto a la ficha. Las cifras sobre la solución (límites de la línea base, efecto y costo de las tácticas) continúan la numeración `S#` y `F#` y se registran en la fase del Bloque 3 donde nacen |
| Mecanismos, no marcas | Fichas, escenarios y opciones de ADR describen lo que el sistema hace, sin nombres de tecnologías ni productos. Los nombres de tácticas entran solo cuando el Bloque 3 las introduce. Desde el Bloque 4, el campo tecnología del C4, la estructura de carpetas y la herramienta que verifica las dependencias sí nombran tecnologías, siempre con el mecanismo que garantizan y, cuando exista, con la fuente que las midió. Restricciones, retrato, matriz y ADR siguen sin marcas |
| El escenario es el Context | El Context de cada ADR es su escenario copiado tal cual. Si cambia el escenario, cambia el Context y la presentación |
| Los ADR no se reescriben | Un ADR cambia de estado (Propuesto, Aceptado, reemplazado por otro) y se enlaza; no se borra ni se edita para cambiar la historia |
| Un ADR por escenario crítico | Es crítico si su atributo dominante es alto y cumplirlo le cuesta a otro atributo alto. Un escenario por tensión, no por atributo |
| Presupuesto de 18 puntos | Ocho atributos ISO 25010, de 1 a 5, suma exacta 18, máximo tres atributos en 4 o más. Reparto adoptado: Seguridad 4, Fiabilidad 3, Compatibilidad 3, Desempeño 3, Adecuación funcional 2 y el resto en 1. Es alto un atributo con 3 o más |
| Identificadores estables | `ESC-NN`, `ADR-NN`, `T#` (tensiones fuertes), `L#` (leves), `S#`, `F#`, `H#` (hallazgos), `TAC-NN` (tácticas del Bloque 3). No se renumeran: un elemento que cambia de categoría recibe un identificador nuevo y los demás conservan el suyo |
| Vocabulario ISO 25010 | Se usan las ocho características del widget del curso. La tabla de equivalencias con los términos del taller GPSMetro está en `bloque-2/00-plan-de-trabajo.md` §5 |
| Alcance | Solo juegos de casino de proveedores externos. Fuera: apuestas deportivas, juegos propios, póker entre jugadores y bingo |

## Cuando algo cambia

Un cambio se propaga en el orden de la cadena: investigación → ficha → tensiones → priorización → selección → escenarios → ADR → presentación HTML.

1. Actualiza cada archivo afectado, no solo el que originó el cambio.
2. Si la fase ya tenía el punto de control cerrado, registra el cambio con fecha y la lista de archivos tocados, como en `bloque-2/08-revision.md` §7.
3. Repite las verificaciones de la sección siguiente.

## Verificación

No hay herramientas automáticas en el repositorio. Antes de dar una fase por terminada, comprueba y reporta:

- [ ] Las cifras derivadas se recalcularon y cuadran con la ficha.
- [ ] Cada cifra de un escenario o ADR se rastrea hasta una `F#` o un `S#`.
- [ ] El Context de cada ADR coincide con su escenario.
- [ ] La priorización suma 18 y respeta los límites.
- [ ] Ningún escenario nombra tácticas, tecnologías o marcas.
- [ ] La presentación HTML dice lo mismo que los markdown.

## La presentación HTML

Cada bloque tiene su presentación en `bloque-N/Casino Andino.html` (en el Bloque 4, `Casino-Andino-Bloque-4.html`, con el visor `Casino-Andino-C4.html`): un único archivo autocontenido cuya única dependencia externa son las fuentes de Google. El contenido vive en constantes JavaScript y el marcado solo lo pinta. Para cambiar contenido, edita esas constantes.

| Presentación | Constantes principales | Notas |
|--------------|------------------------|-------|
| `bloque-2/Casino Andino.html` | `ATTRS`, `TENS`, `SC`, `ADR`, `SUPS`, `SRCS` | Identidad de mesa de paño: verde y latón |
| `bloque-3/Casino Andino.html` | `CHAIN`, `CAND`, `TACS`, `ADR`, `INTER`, `MX`, `LIM`, `X1USE`, `X1STEP`, `X1TAC`, `RUB`, `SUPS`, `SRCS` | Identidad de plano de capacidad: azul noche, ámbar, cian y coral, en claro y oscuro. `renderRuler()` pinta la regla de operaciones de saldo por segundo (0 a 20.000) con las marcas de `RULER_MAIN`, `RULER_BASE` y `RULER_X1`. El Context de cada `ADR` se copia tal cual de su escenario |
| `bloque-4/Casino-Andino-Bloque-4.html` | `CHAIN`, `ADRS`, `RES`, `MX`, `PORTRAIT`, `TEMPT`, `TECH`, `L1R`, `L2C`, `L2R`, `L3C`, `DYN1`, `DYN2`, `TREE`, `OWN`, `MAP`, `ASYNC`, `ADR6`, `THR`, `X1`, `TENTH`, `AUTO`, `S15`, `S16`, `SUPS`, `SRCS` | Identidad de plano de obra: papel cuadriculado, grafito, terracota para lo que separa y oliva para lo que se conserva, en claro y oscuro. Los cinco diagramas viven en el visor C4: las pestañas 5 y 6 traen una tarjeta por diagrama que lo abre a pantalla completa. No nombra markdowns, fases, puntos de control, hallazgos ni riesgos de la revisión: cita pestañas o secciones de la plantilla del profesor (`12-limpieza-de-la-entrega.md`) |
| `bloque-4/Casino-Andino-C4.html` | `TABLES`, `VIEWS`, `NODES`, `BOUNDS`, `EDGES`, `SEQ` | Visor C4 a pantalla completa (`13-visor-c4.md`): niveles 1 a 3 y las dos partes del dinámico, en SVG con coordenadas a mano y paleta C4 clásica, con la tipografía de la presentación, en claro y oscuro. Los textos de cajas, flechas, mensajes y notas son literales de los Mermaid (nivel 1 de `05`, niveles 2 y 3 y dinámico parte 1 de `10-revision.md` §10, parte 2 de `06` §2.2); `TABLES` copia las constantes de la presentación. Si cambia un Mermaid, cambia el visor. Mismas reglas de limpieza que la presentación |

## Correcciones por retroalimentación del profesor

Cuando el profesor devuelve retroalimentación sobre un bloque entregado, **no se editan los markdown de las fases**: quedan como registro de lo entregado.

- Las correcciones van en `bloque-N/correcciones-feedback/`: un `00-indice.md` y un archivo por punto del profesor.
- Cada archivo cita el punto tal cual, dice qué sección de fase supera, trae el contenido corregido con sus cuentas y dice dónde se propagó.
- Donde una fase y una corrección difieran, prevalece la corrección.
- La plantilla de entrega y la presentación HTML sí se actualizan; su fuente para esos cambios es la carpeta de correcciones.

## Git

No se trabaja con ramas: todo va directo a `main`, en commits organizados.

- Un commit por unidad de trabajo: una fase, una corrección o un cambio de estructura. No se mezclan en el mismo commit.
- Un cambio que se propaga por la cadena va completo en un solo commit, con todos los archivos que toca.
- Mensajes en formato Conventional Commits, en inglés, que digan el resultado y no la lista de archivos.

## Idioma

Los entregables se escriben en español neutro y profesional. Los nombres de las secciones del ADR quedan en inglés, como en el material del curso: Context, Decision, Consequences.
