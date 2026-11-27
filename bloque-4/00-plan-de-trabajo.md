# Plan de trabajo — Bloque 4: estilos arquitectónicos y modelado C4

**Materia:** Arquitectura de Software · Bloque 4 (estilos y modelado)
**Sistema:** Casino Andino, casino online regulado en Colombia
**Nivel:** pregrado · **Caso:** proyecto final (pregrado)
**Material de autoridad:** `docs/class-material/estilos/entrega/` (enunciado, ejemplo ReservaLab, revisión del C4, sustentación, rúbrica y plantilla) y `docs/class-material/estilos/desarrollo/` (sesiones 1 a 7, con sus fichas de estilo, diagramas de FleetCore y, en la sesión 7, la matriz y el mapa de estilos del bloque)
**Insumos del Bloque 3:** `bloque-3/06-adrs.md`, `bloque-3/07-interaccion-y-limites.md`, `bloque-3/08-extension.md`, `bloque-3/plantilla-entrega.md` y `bloque-3/correcciones-feedback/`, que prevalece sobre las fases donde difieran
**Estado del plan:** validado por el equipo el 26 de noviembre de 2026.

---

## 1. Qué hay que entregar (según el material del profesor)

La idea central del enunciado: **deducir el estilo, no escogerlo**. Cada táctica del Bloque 3 ya es una restricción, y un conjunto de restricciones coordinadas es un estilo. El orden es el del razonamiento: primero las decisiones, después el estilo, después el modelo.

| # | Pieza | Regla clave |
|---|-------|-------------|
| 1 | Punto de partida | Tensión dominante, ADR del Bloque 3 en una línea, cifras del sizing (pico, límite, margen, siguiente cuello, pista para el Bloque 4) y quiénes construyen y operan el sistema |
| 2 | Arqueología | Cada táctica o decisión convertida en una restricción: "Como decidimos X, nuestro sistema ya no puede / siempre debe Y", con el eje que afecta |
| 3 | Matriz táctica → restricción → estilo | Una fila por restricción: atributo, táctica, estilo que empuja y eje. El estilo es el que la restricción empuja, no el que el equipo prefiere |
| 4 | Retrato por ejes | Tres frases (código, despliegue, comunicación), cada una con su presión. Si una no la tiene, se dice |
| 5 | Estilo deducido y alternativa descartada | Estilo por eje y su combinación. El estilo tentador, descartado con una cifra o restricción, y el umbral medible para elegirlo |
| 6 | C4 nivel 1 | Personas, sistemas externos y relaciones |
| 7 | C4 nivel 2 | Lo que se despliega por separado y los almacenes, con tipo, tecnología y el ADR o restricción de cada uno. Si se despliega junto, es un solo contenedor |
| 8 | C4 nivel 3 | El interior del contenedor con más reglas: organización del código visible y regla de dependencias |
| 9 | Diagrama dinámico | La operación crítica paso a paso: qué espera y qué no, y dónde se cumple o se arriesga la medida |
| 10 | Código y datos | Estructura de carpetas que coincide con el nivel 3, regla de dependencias y cómo se verifica, dueño de cada dato, una base o varias |
| 11 | Mapa de comunicación | Qué interacciones preguntan y cuáles avisan. Si hay asincronía: modelo, cómo no perder, cómo tolerar duplicados y qué hacer con lo que falla siempre |
| 12 | ADR de estilo | Contexto con cifras, Decision en voz activa, alternativas, consecuencias y umbrales en las dos direcciones |
| 13 | Extensión y décima parte | Con X1: ¿cambia el estilo y qué se separa primero? Con la décima parte: qué se quita y qué se conserva |
| 15 | El punto débil | La pregunta que más teme el equipo, su respuesta y la evidencia |
| 16 | Lo que el equipo reconoce | La decisión de estilo menos segura y el autochequeo |
| 17 | Inconsistencias | Solo la IA la diligencia al transcribir la plantilla |

**Regla de trazabilidad del material:** cada contenedor, cada flecha importante y cada frase del retrato debe poder rastrearse hasta un ADR, una táctica o una cifra del Bloque 3. En la sustentación se señala una caja y se pregunta "¿de qué decisión sale esto?".

**Lo que el material dice que no se pide:** escoger un estilo de catálogo y justificarlo después; microservicios o eventos "porque escalan" (sin una cifra que lo pida, la respuesta correcta suele ser un monolito modular, y vale lo mismo); diagramas sin trazabilidad; código nuevo.

**Formato:** la entrega en presentación HTML, como en los bloques 2 y 3, más la plantilla en un archivo `.md`.

**Fuera del alcance por ser de posgrado:** la sección 14 de la plantilla (alternativa completa modelada, extensión X2, sensibilidad y Conway) y el criterio "Profundización" de la rúbrica.

---

## 2. Principios de trabajo

1. **Un archivo markdown por fase**, con insumos al inicio y verificación y punto de control al cierre. La presentación y la plantilla se integran al final y nunca son la fuente.
2. **Punto de control al cierre de cada fase.** Ninguna fase arranca sobre una anterior sin validar.
3. **Primero las restricciones, después el estilo.** Ningún nombre de estilo aparece antes de la fase 3. Si una fase posterior necesita un estilo que la matriz no produce, se vuelve a la matriz; no se ajusta la matriz al estilo.
4. **Una caja sin decisión es una caja de más.** Todo contenedor, componente y flecha importante cita su `ADR-NN`, `TAC-NN` o `RES-NN`. Lo que no tenga origen se quita o se declara sin presión.
5. **El estilo es la regla, no la herramienta.** Una restricción dice qué prohíbe u obliga ("solo la pieza de cada proveedor conoce su protocolo"), no qué producto se usa.
6. **Las cifras se copian, no se rehacen.** Las del sizing vienen del Bloque 3 con las correcciones aplicadas (`bloque-3/correcciones-feedback/`). Una cifra nueva continúa la numeración (`S51`, `F46`…) y se registra en la fase donde nace.
7. **Separar exige una cifra.** Cada pieza que se despliegue aparte responde los filtros de clase: ritmo de despliegue distinto (sesión 4), carga distinta con cifra, fallo que debe aislarse, transacciones con otras partes y equipo dueño (sesión 5).
8. **Preguntar o avisar con la regla de la sesión 6.** Se pregunta cuando se necesita la respuesta para continuar; se avisa cuando algo ya pasó y a quien publica no le importa qué hacen los demás. Toda asincronía dice cómo no pierde, cómo tolera duplicados y qué hace con lo que falla siempre.
9. **Los ADR no se reescriben.** ADR-01 a ADR-04 conservan su texto. Si el estilo condiciona alguno, se agrega una nota fechada con el enlace al Bloque 4.
10. **La rúbrica es el criterio de terminado.** Cada fase indica qué criterio alimenta y debe alcanzar el nivel "Logrado".

---

## 3. Mapa de fases

| Fase | Entregable | Sección de la plantilla | Criterio de la rúbrica | Punto de control |
|------|-----------|-------------------------|------------------------|------------------|
| 1. Punto de partida | `01-punto-de-partida.md` | 1 | Base de todos | **Decisión del equipo:** equipos que construyen y operan |
| 2. Arqueología | `02-arqueologia.md` | 2 | Arqueología | **Decisión del equipo:** qué decisiones entran como restricción |
| 3. Matriz y retrato | `03-matriz-y-retrato.md` | 3 y 4 | Matriz y deducción · Retrato con presiones | Validar |
| 4. Estilo deducido | `04-estilo-deducido.md` | 5 | Matriz y deducción · Alternativa descartada | **Decisión del equipo:** el estilo de cada eje |
| 5. Modelo C4 | `05-modelo-c4.md` | 6, 7 y 8 | C4 niveles 1 y 2 · C4 nivel 3 y código | **Decisión del equipo:** tecnología de cada contenedor |
| 6. Diagrama dinámico | `06-diagrama-dinamico.md` | 9 | Diagrama dinámico | **Decisión del equipo:** escenario que recorre |
| 7. Código, datos y comunicación | `07-codigo-datos-comunicacion.md` | 10 y 11 | C4 nivel 3 y código · Datos y comunicación | Validar |
| 8. ADR de estilo | `08-adr-estilo.md` | 12 | ADR de estilo | Validar Decision y umbrales |
| 9. Extensión y décima parte | `09-extension-y-decima-parte.md` | 13 | Extensión y décima parte | Validar |
| 10. Revisión integral | `10-revision.md` | 15 y 16 | Los 10 criterios de pregrado | Aprobación final |
| 11. Integración | Presentación HTML y `plantilla-entrega.md` | Todas | — | Entrega |

---

## 4. Fases en detalle

### Fase 1 — Punto de partida

**Objetivo:** fijar qué llega del Bloque 3, ya corregido, y quiénes construyen el sistema.

| Tarea | Qué se hace |
|-------|------------|
| 1.1 Tensión dominante | Copiarla del Bloque 3 (T2, Fiabilidad × Eficiencia de desempeño), con sus cifras y marcas. |
| 1.2 ADR en una línea | ADR-01 a ADR-04, Decision en voz activa, cada uno con sus `TAC-NN`. Declarar el estado de ADR-05: Aceptado según la corrección 2 (`bloque-3/correcciones-feedback/02-limite-de-la-base.md` §5), con Decision y condición de revisión, pero sin escenario propio (ESC-06) ni sección en `bloque-3/06-adrs.md`, como decidió el punto de control de `bloque-3/08-extension.md` §11 (decisión 4). La plantilla entregada lo describe "sin formalizarlo"; la diferencia se resuelve aquí. |
| 1.3 Cifras del sizing | Pico 3.000 operaciones de saldo/s (4.000 en la ráfaga); límite ~10.000/s (7.000 a 14.000); margen 3,3 (2,3 a 4,7); siguiente cuello: la base única; pista para el Bloque 4 copiada de la sección 7. Valores después de las correcciones del 26 de noviembre de 2026. |
| 1.4 Quiénes construyen y operan | La ficha dice 14 personas de ingeniería [S9], sin repartirlas en equipos. El reparto en equipos es una cifra nueva (`S51`), con su razón. |
| 1.5 Qué cambió desde el Bloque 3 | Las cinco correcciones por la retroalimentación del profesor, con las cifras que cambian (índice de `bloque-3/correcciones-feedback/`). |
| 1.6 Ejercicios de clase | El equipo no llenó las hojas de las sesiones 1 a 7. Sus preguntas se responden en las fases que las cubren: el retrato (sesiones 1 y 7) en la fase 3, los módulos y el filtro de separación (sesiones 4 y 5) en la tarea 3.2, el C4 (sesión 4) en la fase 5 y la décima parte (sesión 7) en la fase 9. |

**Entregable:** `01-punto-de-partida.md`

**Terminado cuando:** cada cifra coincide con el Bloque 3 corregido y lo que cambió está declarado.

**Punto de control:** **decisión del equipo** sobre el reparto de las 14 personas en equipos. Afecta el filtro de la sesión 4 (equipos con ritmos de despliegue distintos).

---

### Fase 2 — Arqueología: de las decisiones a las restricciones

**Objetivo:** convertir cada táctica y decisión en una regla que prohíbe u obliga.

| Tarea | Qué se hace |
|-------|------------|
| 2.1 Inventario | Recorrer TAC-01 a TAC-10, las Decision de ADR-01 a ADR-04 y la Decision corregida de ADR-05. |
| 2.2 Restricción por decisión | Una `RES-NN` por cada decisión que produzca una regla, en la forma "Como decidimos ___, nuestro sistema ya no puede / siempre debe ___". |
| 2.3 Eje | Ubicar cada restricción en código, despliegue, comunicación o datos. |
| 2.4 Origen regulatorio | Decidir si entran las reglas que trae la línea base por exigencia del reglamento (sistema alterno, fallo cerrado de los retiros). No vienen de una táctica; si entran, se marcan con su origen. |
| 2.5 Chequeo | Ninguna restricción nombra una tecnología (el error más común de la sesión 1: "usamos Redis" no es una regla). |

**Entregable:** `02-arqueologia.md`

**Terminado cuando:** cada restricción tiene origen concreto, la forma "ya no puede / siempre debe" y un eje.

**Punto de control:** **decisión del equipo** sobre la tarea 2.4 y sobre las restricciones que se consideran duplicadas.

---

### Fase 3 — Matriz y retrato

**Objetivo:** ver qué estilo empuja cada restricción y escribir el retrato del sistema.

| Tarea | Qué se hace |
|-------|------------|
| 3.1 Matriz | Una fila por `RES-NN`: atributo ISO 25010, táctica, estilo que empuja y eje, con la forma de la matriz de la sesión 7 (atributo → táctica → restricción → estilo → eje). El estilo se nombra con el mapa de estilos de la sesión 7: capas, hexagonal, limpia, monolito modular, basada en servicios, microservicios, orientada a eventos; y los patrones que acompañan: capa anticorrupción, saga, outbox, estrangulamiento. |
| 3.1b La restricción decide, no el nombre | La matriz de clase tiene sobre todo tácticas de modificabilidad; las del Bloque 3 son casi todas de fiabilidad y seguridad. Una táctica con el mismo nombre puede imponer otra restricción: el "intermediario" de la sesión 7 desacopla productor y consumidores (eventos), mientras que TAC-06 traduce el protocolo de cada proveedor (más cerca de la capa anticorrupción). El estilo sale de la restricción. Una restricción que no empuje ningún estilo se dice así, no se fuerza. |
| 3.2 Filtros por pieza | Para cada parte que alguien quiera separar: ritmo de despliegue distinto, carga distinta con cifra, fallo que debe aislarse, transacciones con otras partes y equipo dueño (hojas de las sesiones 4 y 5). |
| 3.3 Retrato | Una frase por eje ("Nuestro sistema organiza el código…", "se despliega como…", "se comunica…"), cada una con la presión que la justifica. |
| 3.4 Frases sin presión | Señalar las frases que no tienen presión detrás y por qué se conservan. |

**Entregable:** `03-matriz-y-retrato.md`

**Terminado cuando:** cada fila de la matriz sale de una `RES-NN` y cada frase del retrato cita una restricción, un ADR o una cifra.

---

### Fase 4 — Estilo deducido y alternativa descartada

**Objetivo:** nombrar el estilo que resulta y descartar con cifras el que tienta.

| Tarea | Qué se hace |
|-------|------------|
| 4.1 Estilo por eje | Código, despliegue y comunicación, leídos de la matriz. |
| 4.2 La combinación | Una frase que una los tres ejes. |
| 4.3 Estilo tentador | El que se descarta (el material anticipa microservicios o eventos con broker), por qué tienta en este sistema y la cifra o restricción que lo descarta. |
| 4.4 Umbral para elegirlo | La condición medible que lo haría correcto, atada a una cifra del Bloque 3. |

**Entregable:** `04-estilo-deducido.md`

**Terminado cuando:** cada eje se sigue de la matriz y el descarte cita una cifra propia y un umbral.

**Punto de control:** **decisión del equipo.** Es la decisión central del bloque. Se presentan las variantes que la matriz permita en cada eje, con lo que cuesta cada una.

---

### Fase 5 — Modelo C4

**Objetivo:** modelar el estilo deducido en los niveles 1, 2 y 3.

| Tarea | Qué se hace |
|-------|------------|
| 5.0 Tecnologías | Elegir la tecnología de cada contenedor y almacén, cada una con el mecanismo que garantiza y su fuente cuando exista (§8, decisión 2). Elegir también el lenguaje y el framework del contenedor principal, que no tienen fuente en el Bloque 3 y se justifican con criterio propio. Las restricciones que imponga el framework se agregan a la fase 2 como `RES-NN` nuevas, con origen "framework", y se revisa si cambian la matriz. |
| 5.1 Nivel 1 | Jugadores, operador, regulador, proveedores de juego, pasarela de pagos, proveedor de listas y sistema alterno, con lo que hace cada uno y lo que cruza cada relación. Sin tecnologías ni componentes internos. |
| 5.2 Nivel 2 | Cada contenedor con nombre, tipo, tecnología, qué hace y su `ADR-NN` o `RES-NN`; los almacenes con qué guardan y quién escribe; cada flecha con qué cruza, cómo y si es síncrona. Si se despliega junto, es un solo contenedor. |
| 5.3 Nivel 3 | El contenedor con más reglas, con su organización interna visible (capa, anillo o módulo de cada componente) y su regla de dependencias. |
| 5.4 Límite y leyenda | Límite del sistema en los niveles 1 y 2, título con nivel y sistema, y leyenda si hay colores o formas con significado. |
| 5.5 Chequeo contra las señales del material | Ningún contenedor que ningún ADR mencione; ninguna flecha síncrona donde una restricción dice que nadie espera; el nivel 2 cuenta la misma historia que el retrato; el nivel 3 usa la organización que dice la matriz. |

**Entregable:** `05-modelo-c4.md`, con cada nivel en Mermaid (`C4Context`, `C4Container`, `C4Component`) y, al lado, una tabla con el `ADR-NN` o `RES-NN` de cada caja y flecha. El código Mermaid y su tabla son la fuente de los diagramas de la presentación y de las secciones 6 a 8 de la plantilla.

**Terminado cuando:** cada caja tiene nombre, tipo y tecnología, y cada flecha dice qué cruza, cómo y de qué decisión sale.

**Punto de control:** **decisión del equipo** sobre la tecnología de cada contenedor (ver §8).

---

### Fase 6 — Diagrama dinámico de la operación crítica

**Objetivo:** recorrer la operación de saldo en el pico, paso a paso.

| Tarea | Qué se hace |
|-------|------------|
| 6.1 Escenario | Elegir el escenario y copiar su medida de la respuesta. Propuesta: la operación de saldo de un proveedor en el pico, donde se cruzan ADR-02, ADR-03 y ADR-04 con p99 ≤ 250 ms [S14]. |
| 6.2 Pasos | Cada mensaje en orden, con origen, destino y si espera o no. Los nombres coinciden con las cajas del nivel 2. |
| 6.3 Dónde se cumple o se arriesga | Marcar en la secuencia el paso que consume el presupuesto de tiempo y el que lo arriesga, con las cifras del Bloque 3 (~43 ms de 250 ms; la escritura en dos de tres servidores). |

**Entregable:** `06-diagrama-dinamico.md`, con la secuencia en Mermaid (`sequenceDiagram`, que distingue la flecha que espera, `->>`, de la que no, `-)`) y una tabla con el origen de cada paso.

**Terminado cuando:** recorre la operación crítica, distingue lo que espera de lo que no y muestra dónde se cumple la medida.

**Punto de control:** **decisión del equipo** sobre el escenario que se recorre.

---

### Fase 7 — Código, datos y comunicación

**Objetivo:** mostrar que el código y los datos cuentan la misma historia que el modelo.

| Tarea | Qué se hace |
|-------|------------|
| 7.1 Estructura de carpetas | La del contenedor principal, que coincide componente por componente con el nivel 3. |
| 7.2 Regla de dependencias | Qué no puede importar qué y cómo se verifica: herramienta, prueba o revisión. |
| 7.3 Dueño de cada dato | Dato, quién escribe, quién lee y cómo. |
| 7.4 Una base o varias | Con la presión que lo decide (la transacción común de ADR-03 y la libreta de ADR-02 son candidatas). |
| 7.5 Mapa de comunicación | Cada interacción importante: pregunta o avisa, y por qué, con la regla de la sesión 6. |
| 7.6 Garantías de la asincronía | Si la hay: modelo (cola, publicar y suscribir, log, bus en proceso), cómo no pierde (outbox, ack), cómo tolera duplicados (idempotencia) y qué hace con los mensajes que fallan siempre. La sesión 7 contrasta el gestor de mensajes con el outbox y una cola en la misma base (volumen, orden, relectura, operación); ese contraste sirve para elegir el modelo con cifras. |

**Entregable:** `07-codigo-datos-comunicacion.md`

**Terminado cuando:** las carpetas coinciden con el nivel 3, cada dato tiene un dueño y cada asincronía tiene sus tres garantías.

---

### Fase 8 — ADR de estilo

**Objetivo:** dejar la decisión de estilo como un ADR con umbrales de revisión.

| Tarea | Qué se hace |
|-------|------------|
| 8.1 ADR-06 | Título, estado Aceptado y Context con cifras del Bloque 3 y del equipo. |
| 8.2 Decision | En voz activa ("Usaremos…"), con el estilo de cada eje. |
| 8.3 Alternativas | Una línea cada una, entre ellas el estilo tentador de la fase 4. |
| 8.4 Consequences | Qué se gana, qué se paga y qué no se resuelve. |
| 8.5 Umbrales | Uno para separar más y uno para volver a juntar, cada uno con una cifra medible, como el "umbral de vuelta" del ADR 014 de FleetCore (sesión 7). Lo que se cede a conciencia se escribe en las Consequences. |
| 8.6 Enlaces | Nota fechada en `bloque-3/06-adrs.md` en los ADR que el estilo condicione, con el enlace a este archivo. |

**Entregable:** `08-adr-estilo.md`

**Terminado cuando:** el Context tiene cifras, la Decision está en voz activa y hay umbrales en las dos direcciones.

---

### Fase 9 — Con la extensión y con la décima parte

**Objetivo:** probar el estilo con más y con menos carga.

| Tarea | Qué se hace |
|-------|------------|
| 9.1 X1 | Copiar la nueva carga del Bloque 3 (15.000 operaciones de saldo/s durante 2 h; admisión de ADR-05 al 65 % del límite medido, 6.500/s). Decir si cambia el estilo en algún eje y qué se separaría o agregaría primero, y por qué esa parte. |
| 9.2 Décima parte | Con ~300 operaciones de saldo/s, con la tabla de revisión de la sesión 7: por cada decisión, la presión que la justificó, si sigue y su veredicto (conservar, simplificar o devolver). La sesión 7 da las señales: se mantiene lo que no depende del tamaño (regulación, auditoría, contrato); se devuelve lo que la cifra ya no paga. |

**Entregable:** `09-extension-y-decima-parte.md`

**Terminado cuando:** con X1 se dice qué parte cambia primero; con la décima parte, qué se quita y qué se conserva, y por qué. Ninguna respuesta se reduce a "más servidores".

---

### Fase 10 — Revisión integral

| Tarea | Qué se hace |
|-------|------------|
| 10.1 Autoevaluación | Recorrer los 10 criterios de pregrado de la rúbrica con la evidencia de cada uno. |
| 10.2 Trazabilidad | Señalar cada caja, flecha y frase del retrato y comprobar que tiene su ADR, táctica, restricción o cifra. |
| 10.3 Coherencia | Retrato, matriz, nivel 2, nivel 3 y carpetas cuentan la misma historia; las cifras coinciden con el Bloque 3 corregido. |
| 10.4 Autochequeo | Los 10 puntos de la sección 16 de la plantilla. |
| 10.5 Punto débil y lo que el equipo reconoce | Secciones 15 y 16. **Las aporta el equipo**; se proponen solo si el equipo lo pide. |

**Entregable:** `10-revision.md`, con hallazgos (`H#`) y correcciones aplicadas.

---

### Fase 11 — Integración

| Tarea | Qué se hace |
|-------|------------|
| 11.1 Presentación HTML | `bloque-4/Casino Andino.html`, autocontenida, con el contenido en constantes. Los diagramas entran como SVG ya dibujado desde el Mermaid de los markdown: Mermaid se usa solo al construir y la presentación no depende de él. Se integra desde los markdown. |
| 11.2 Plantilla | `plantilla-entrega.md`: la plantilla del material diligenciada por transcripción literal; se borran la sección 0, la 14 y los comentarios; la sección 17 registra las inconsistencias sin corregirlas. |
| 11.3 Índices | `README.md` y el mapa del curso de `CLAUDE.md`, incluida la fila del Bloque 4 en la tabla de presentaciones. |

---

## 5. Convenciones

- **Nombres de archivo:** `NN-nombre.md`, numerados por fase.
- **Identificador de restricción: `RES-NN`.** La plantilla las numera R1, R2…, pero en el proyecto `R#` ya nombra los riesgos de `bloque-3/09-revision.md` (R1 a R13). La correspondencia se anota una vez, como con `TAC-NN`.
- **ADR de estilo: `ADR-06`.** `ADR-05` ya es la admisión bajo sobrecarga, nacida en la extensión X1 del Bloque 3 y nombrada así por el profesor en su retroalimentación.
- **Cifras nuevas:** continúan desde `S51` y `F46`, y se registran en la fase donde nacen.
- **Nombres de estilo:** los de las fichas de clase. En la matriz se nombra el estilo que empuja cada restricción; en el retrato, la frase describe el sistema y no repite el nombre.
- **Diagramas:** cada diagrama vive en el markdown como código Mermaid, con una tabla de trazabilidad al lado (`ADR-NN` o `RES-NN` de cada caja y flecha). Los niveles 1 a 3 usan la sintaxis C4 de Mermaid y el dinámico usa `sequenceDiagram`. Si un diagrama C4 queda enredado (Mermaid ubica las cajas según el orden en que se escriben y no permite moverlas), ese diagrama pasa a `flowchart` con estilo C4. La presentación recibe el SVG ya dibujado.

---

## 6. Riesgos a vigilar

| Riesgo | Cómo lo evitamos |
|--------|------------------|
| Escoger el estilo antes y armar la matriz para justificarlo | Principio 3: ningún estilo aparece antes de la fase 3 |
| Restricciones que nombran tecnologías | Chequeo 2.5 |
| Separar piezas sin una cifra que lo pida | Filtros de la tarea 3.2; el material dice que sin cifra la respuesta suele ser un monolito modular |
| Dibujar módulos como contenedores | Tarea 5.2: si se despliega junto, es un solo contenedor |
| Un nivel 3 que no coincide con la matriz o con las carpetas | Chequeo 5.5 y tarea 7.1 |
| Contenedores sin decisión (una caché, un intermediario, un gestor de mensajes) | Principio 4 y chequeo 5.5 |
| Asincronía sin garantías | Tarea 7.6 |
| Tecnologías sin mecanismo | Cada tecnología del nivel 2 dice qué garantiza (§8, decisión 2) |
| Cifras distintas de las del Bloque 3 corregido | Principio 6 y tarea 10.3 |
| Forzar un estilo en tácticas que no empujan ninguno | Tarea 3.1b: la restricción decide; si no empuja estilo, se dice |
| Sin hojas de clase, el retrato no tiene un primer borrador con el que contrastarse | El retrato se escribe solo desde la matriz (fase 3) y cada frase cita su presión |

---

## 7. Preguntas de la sustentación

El material anuncia estas preguntas; cada fase debe dejar su respuesta a la vista.

| Pregunta | Fase que la responde |
|----------|----------------------|
| Este contenedor, ¿de qué ADR sale? Si lo quitamos, ¿qué medida deja de cumplirse? | 5 |
| Su retrato dice "monolito modular". ¿Qué verifica que los módulos no se crucen? | 7 |
| Esta flecha es asíncrona. ¿Qué pasa si el mensaje llega dos veces? | 7 |
| ¿Por qué no microservicios? ¿Qué cifra de su sizing lo descarta? | 4 y 8 |
| Con la mitad del equipo, ¿qué simplificarían primero? | 1 y 9 |
| ¿Qué cifra cambiaría el estilo, en las dos direcciones? | 8 |

---

## 8. Punto de control del plan (cerrado el 26 de noviembre de 2026)

1. **Mapa de fases aprobado** (§3), con sus puntos de control.
2. **Tecnologías en el C4: tecnologías reales, cada una con su mecanismo** (opción A, decidida por el equipo el 26 de noviembre de 2026). El material pide tecnología en cada caja del nivel 2, una estructura de carpetas y una herramienta o prueba que verifique la regla de dependencias. Se nombran productos solo en esos tres lugares, siempre con el mecanismo que garantizan y, cuando exista, con la fuente que los midió; se prefieren los que el Bloque 3 ya midió: la base de la prueba de referencia [F34][F35] y el consenso por mayoría [F40]. Restricciones, retrato, matriz y ADR siguen sin marcas. La regla de `CLAUDE.md` se ajustó en el mismo cambio. Variante descartada: categorías genéricas ("base de datos relacional"), por el riesgo de quedar en "En desarrollo" en el criterio C4 niveles 1 y 2 y porque deja implícita la cadena con F34.
3. **Herramienta de diagramas: Mermaid** (decidida por el equipo el 26 de noviembre de 2026). Su sintaxis C4 trae los campos que pide la plantilla (nombre, tecnología, qué hace; qué cruza y cómo), es texto que se versiona y se dibuja en el markdown, y la presentación recibe el SVG ya dibujado, sin dependencias nuevas. Convención en §5. Campo `herramienta_de_diagramas` de la plantilla: Mermaid.
4. **Convenciones `RES-NN` y `ADR-06`** (§5), aprobadas por el equipo el 26 de noviembre de 2026. `RES-NN` porque `R#` es la serie de riesgos para la sustentación (R1 a R13, de los bloques 2 y 3); `ADR-06` porque `ADR-05` ya es la admisión bajo sobrecarga.
5. **Ejercicios de clase:** el equipo no llenó las hojas (26 de noviembre de 2026). Cada pregunta de las hojas se cubre en la fase que le corresponde (tarea 1.6).
