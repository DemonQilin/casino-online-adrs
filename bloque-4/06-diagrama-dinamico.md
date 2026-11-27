# Fase 6 — Diagrama dinámico de la operación crítica

**Proyecto:** Casino Andino, casino online regulado en Colombia
**Sección de la plantilla:** 9 (Diagrama dinámico de la operación crítica)
**Criterio de la rúbrica:** Diagrama dinámico. Nivel "Logrado": "Recorre la operación crítica, distingue lo que espera de lo que no y muestra dónde se cumple o se arriesga la medida." El error más común según la revisión del C4 del material: "Recorrer el camino feliz de una operación que no es la crítica".

**Insumos:**
- `bloque-2/06-escenarios.md`: ESC-02, con su medida de la respuesta.
- `bloque-3/02-linea-base.md` §3.1: los pasos de la operación de saldo en la línea base.
- `bloque-3/07-interaccion-y-limites.md` §3.1: el tiempo de la operación con las tácticas (~43 ms de 250 ms) e I1.
- `bloque-3/correcciones-feedback/03-supuestos-sin-fuente.md` y `04-inconsistencias.md` §1: 4 envíos por operación y el drenaje a 6.900/s.
- `bloque-4/05-modelo-c4.md` §1.2, §1.4, §4 y §5: tecnologías, tiempo de elección de Patroni (S52), contenedores y componentes.
- `bloque-4/02-arqueologia.md` §2 y §10: `RES-01` a `RES-19`.
- Material de clase: plantilla §9; ejemplo ReservaLab (`entrega/c4-ejemplo-reservalab.html`, "Reservar un equipo en el pico"); revisión del C4 (`entrega/widget_entrega.html`).

**Qué fija esta fase:**
1. El escenario que se recorre y su medida (tarea 6.1).
2. La secuencia en Mermaid, en dos partes: la operación en el pico y la misma operación con el estímulo del escenario (tarea 6.2).
3. Dónde se cumple y dónde se arriesga la medida, paso por paso (tarea 6.3).
4. Dos hallazgos sobre la confirmación en 2 de 3 que la fase 5 no había visto (§5).

**Notación.** `->>` es un mensaje que **espera** la respuesta para continuar; `-->>` es esa respuesta; `-)` es un mensaje que **no espera**; `-x` es un mensaje que no llega a su destino. Los participantes llevan los nombres de las cajas del nivel 2 (fase 5, §4). La base del saldo se abre en dos participantes, el servidor que atiende y las dos réplicas, porque la espera de la confirmación en 2 de 3 ocurre entre ellos y es lo que esta secuencia tiene que mostrar.

---

## 1. Escenario (tarea 6.1)

**Escenario que se propone: ESC-02, "Caída del servidor de saldo en pleno pico"** (E2 en la plantilla). Es una **decisión del equipo** (§9, decisión 1).

**Medida de la respuesta, copiada de `bloque-2/06-escenarios.md`:**

> **0 operaciones confirmadas perdidas**, verificado por la conciliación operador–proveedores posterior al evento. **0 saldos negativos.** Juego y saldo restablecidos en **≤ 15 min**. **100 %** de las jugadas incompletas con su resultado visible al reconectarse. Aviso a Coljuegos en **≤ 30 min**. A los **5 min** del restablecimiento, las operaciones de saldo vuelven a **p99 ≤ 250 ms**

**Entorno:** sábado de quincena a las 21:30, en el pico de diseño. 12.000 jugadores simultáneos, ~3.000 operaciones de saldo por segundo [S6], confirmadas a los proveedores con p99 ≤ 250 ms [S14]. Una ronda de *crash* en curso con 2.400 apuestas registradas.

**Por qué ESC-02:**

| Razón | Evidencia |
|-------|-----------|
| Es el escenario de la tensión dominante | T2, Fiabilidad × Eficiencia de desempeño (fase 1, §1): "garantizar que ninguna operación de saldo confirmada se pierda choca con responder cada operación en p99 ≤ 250 ms". El material pide "la operación crítica del escenario principal" |
| Su operación es la operación crítica | La operación de saldo es la operación crítica de la línea base (`bloque-3/02-linea-base.md` §3.1) y la flecha que más pesa del nivel 1 (fase 5, §3.3) |
| Su medida tiene las dos caras de la tensión | "0 operaciones confirmadas perdidas" obliga a esperar la grabación en 2 de 3 (RES-01); "p99 ≤ 250 ms" mide cuánto cuesta esa espera. La secuencia muestra las dos en el mismo paso |
| Recorre los cinco ADR del saldo | La operación pasa por la firma (ADR-04), la admisión (ADR-05), la transacción con el identificador (ADR-03) y la libreta en 2 de 3 (ADR-02). En la caída, los reenvíos del proveedor los vuelve inofensivos ADR-03 (interacción I1 del Bloque 3) |

**Cómo se recorre.** En dos partes, como el ejemplo de ReservaLab, que recorre la reserva y después el reintento con la misma clave:

1. **La operación en el pico** (§2.1): un abono de la ronda de *crash* que se confirma. Es la operación que ESC-02 protege: lo que se confirma aquí es lo que no puede perderse después.
2. **La misma operación con el estímulo de ESC-02** (§2.2): el servidor que atiende deja de responder con la operación en curso.

---

## 2. La secuencia (tarea 6.2)

### 2.1 Parte 1: el abono en el pico

```mermaid
---
title: Dinámico · Abono de una ronda de crash en el pico · Casino Andino
---
sequenceDiagram
  autonumber
  participant P as Proveedor de juego<br/>(crash)
  participant A as Proceso de peticiones
  participant R as Registro de rechazos
  participant B as Base del saldo<br/>servidor que atiende
  participant Q as Base del saldo<br/>réplicas (2)
  participant C as Proceso de copia<br/>y reporte
  participant S as Sistema alterno
  participant I as Sistema de inspección

  rect rgb(230, 240, 252)
    Note over P,Q: Camino de la respuesta. p99 ≤ 250 ms medido en el operador [S14]
    P->>A: Abono firmado, con su identificador [HTTPS, protocolo del proveedor]
    Note over A: Pieza del proveedor: traduce y verifica la firma, 0,045 ms [F36]
    opt Firma inválida (ADR-04)
      A-)R: Evento de rechazo [archivo de solo agregar]
      A-->>P: Rechazo, sin tocar el saldo
    end
    Note over A: Admisión: 3.000/s de un tope de 6.500/s [S48]. Un abono pasa aun en el tope
    A->>B: Paso indivisible: busca el identificador, aplica la regla, anota operación e identificador [JDBC]
    B->>Q: Registro de la libreta [replicación síncrona, quórum ANY 1]
    Q-->>B: En disco en la más rápida de las dos
    B-->>A: Confirmado, 2 de 3 en disco
    A-->>P: Resultado y saldo nuevo. ~43 ms de 250 ms
  end

  rect rgb(240, 240, 240)
    Note over C,I: Después de responder. Nadie en el camino de la respuesta espera esto (RES-04, RES-17)
    C->>B: Libreta desde la última posición copiada y reportada [JDBC]
    B-->>C: Operaciones confirmadas, en orden
    C->>S: Operaciones confirmadas [HTTPS con autenticación mutua]
    S-->>C: Acuse de recibo
    C-)I: Transacciones confirmadas [XML de Coljuegos]
  end
```

### 2.2 Parte 2: cae el servidor que atiende con la operación en curso

```mermaid
---
title: Dinámico · Caída del servidor que atiende en el pico (ESC-02) · Casino Andino
---
sequenceDiagram
  autonumber
  participant P as Proveedor de juego<br/>(crash)
  participant A as Proceso de peticiones
  participant B as Base del saldo<br/>servidor que atiende
  participant Q as Base del saldo<br/>réplicas (2)

  P->>A: Abono firmado, con su identificador [HTTPS]
  A-xB: Paso indivisible, sin confirmar: el servidor deja de responder
  rect rgb(253, 236, 230)
    Note over B,Q: Elección: vence el candado (20 s), las réplicas lo notan (≤ 5 s)<br/>y Patroni promueve a la que tiene la libreta completa (~3 s)<br/>≈ 28 s ≤ 30 s [S52][S40]
    Note over P,A: Sin respuesta en ~3 s [S14]: el proveedor reenvía<br/>con el mismo identificador, hasta 4 envíos [F24][S46]
    P->>A: Reenvío
    A-->>P: Error: no hay servidor que atienda
  end
  Note over A,Q: El controlador prueba los 3 servidores y se queda con el que acepta escrituras [F49]
  P->>A: Reenvío, mismo identificador
  A->>Q: Paso indivisible en la réplica promovida [JDBC]
  alt La operación original no se había confirmado
    Note over B,Q: No está en la libreta: se aplica una vez (RES-03)
  else Se había confirmado y se perdió la respuesta
    Note over B,Q: Está en la libreta: devuelve la respuesta guardada,<br/>sin aplicarla otra vez (ADR-03)
  end
  Q-->>A: Confirmado, 2 de 3 en disco: la promovida y la otra réplica
  A-->>P: Resultado y saldo
  Note over P,Q: Drenaje de ~90.000 operaciones [F24] a 6.900/s: 13,0 s, ~52 s con 4 envíos<br/>p99 ≤ 250 ms antes de 5 min [S24]
```

### 2.3 Pasos, parte 1

Los números son los de `autonumber` en el diagrama. Las notas (verificación de la firma, admisión) no son mensajes entre participantes: son trabajo dentro del proceso de peticiones y van en la tabla con su paso.

| # | Origen → destino | Mensaje | ¿Espera? | Cómo | ADR o restricción |
|---|------------------|---------|----------|------|-------------------|
| 1 | Proveedor → Proceso de peticiones | Abono firmado, con su identificador | **Sí**: el proveedor espera hasta ~3 s [S14] | HTTPS, protocolo del proveedor | ADR-04; RES-07, RES-08, RES-09 |
| — | Dentro del proceso de peticiones | La pieza del proveedor traduce a la petición común y verifica la firma | — | En el mismo proceso, sin salto de red | ADR-03, ADR-04 (TAC-06, TAC-07); RES-07, RES-08 |
| 2 | Proceso de peticiones → Registro de rechazos | Evento de rechazo (solo si la firma no es válida) | **No**: la respuesta no espera a la alerta | Línea en el archivo local | ADR-04 (TAC-08); RES-10 |
| 3 | Proceso de peticiones → Proveedor | Rechazo, sin tocar el saldo | Es la respuesta de 1 | HTTPS | ADR-04; RES-08 |
| — | Dentro del proceso de peticiones | La admisión cuenta la tasa hacia la base; el abono pasa aun en el tope | — | Conteo en memoria | ADR-05; RES-13, RES-14 |
| 4 | Proceso de peticiones → Base, servidor que atiende | Paso indivisible: buscar el identificador, aplicar la regla del dominio, anotar la operación y el identificador | **Sí** | JDBC, transacción explícita en el adaptador | ADR-02, ADR-03; RES-02, RES-05, RES-06, RES-19 |
| 5 | Servidor que atiende → Réplicas | Registro de la libreta | **Sí**: la confirmación no sale hasta que una réplica lo tiene en disco | Replicación síncrona, quórum `ANY 1` [F46] | ADR-02 (TAC-01); RES-01 |
| 6 | Réplicas → Servidor que atiende | En disco en la más rápida de las dos | Es la respuesta de 5 | — | RES-01 |
| 7 | Servidor que atiende → Proceso de peticiones | Confirmado, 2 de 3 en disco | Es la respuesta de 4 | JDBC | RES-01 |
| 8 | Proceso de peticiones → Proveedor | Resultado y saldo nuevo | Es la respuesta de 1 | HTTPS | ADR-02, ADR-03 |
| 9 | Proceso de copia y reporte → Base | Libreta desde la última posición copiada y reportada | Espera el proceso de copia; **no espera nadie del camino de la respuesta** | JDBC | ADR-02; RES-04, RES-17 |
| 10 | Base → Proceso de copia y reporte | Operaciones confirmadas, en orden | Es la respuesta de 9 | JDBC | RES-04, RES-17 |
| 11 | Proceso de copia y reporte → Sistema alterno | Operaciones confirmadas | Espera el proceso de copia, para avanzar su posición; **no la jugada** | HTTPS con autenticación mutua (E7 [F1]) | ADR-02; RES-04 |
| 12 | Sistema alterno → Proceso de copia y reporte | Acuse de recibo | Es la respuesta de 11 | HTTPS | RES-04 |
| 13 | Proceso de copia y reporte → Sistema de inspección | Transacciones confirmadas | **No** | XML con el esquema de Coljuegos [F1] | RES-17 |

**Lo que no hay en la secuencia, a propósito.** Ningún mensaje va del proceso de peticiones al proceso de copia: la copia lee la libreta por su cuenta. Por eso RES-04 se cumple por construcción: no hay flecha con la que la jugada pueda quedarse esperando al alterno. El acuse de 12 es lo que le permite al proceso de copia avanzar su posición sin perder nada; sus garantías (cómo no pierde, duplicados, lo que falla siempre) las fija la fase 7 (tarea 7.6), y si la inspección pregunta o avisa (paso 13), la tarea 7.5.

### 2.4 Pasos, parte 2

| # | Origen → destino | Mensaje | ¿Espera? | Cómo | ADR o restricción |
|---|------------------|---------|----------|------|-------------------|
| 1 | Proveedor → Proceso de peticiones | Abono firmado, en curso | **Sí**, hasta ~3 s [S14] | HTTPS | ADR-04 |
| 2 | Proceso de peticiones → Base, servidor que atiende | Paso indivisible: no llega a confirmarse | **Sí**, pero el servidor deja de responder | JDBC | ESC-02 (estímulo) |
| — | Entre los tres servidores | Elección del servidor que atiende: ≈ 28 s | — | Patroni sobre etcd [F47][F48] | ADR-02 (TAC-02, TAC-03); RES-03 |
| 3 | Proveedor → Proceso de peticiones | Reenvío con el mismo identificador, durante la elección | **Sí** | HTTPS | ADR-03 |
| 4 | Proceso de peticiones → Proveedor | Error: no hay servidor que atienda | Es la respuesta de 3 | HTTPS | RES-03 |
| — | Dentro del proceso de peticiones | El controlador prueba los 3 servidores y se queda con el que acepta escrituras | — | Controlador JDBC, `targetServerType=primary` [F49] | RES-03 |
| 5 | Proveedor → Proceso de peticiones | Reenvío con el mismo identificador, después de la elección | **Sí** | HTTPS | ADR-03 |
| 6 | Proceso de peticiones → Réplica promovida | Paso indivisible con el reenvío | **Sí** | JDBC | ADR-03; RES-03, RES-05, RES-06 |
| — | Dentro de la réplica promovida | Si la operación no estaba confirmada, se aplica una vez; si estaba, se devuelve la respuesta guardada | — | Registro de identificadores en la misma transacción | ADR-03 (TAC-04); RES-05, RES-06 |
| 7 | Réplica promovida → Proceso de peticiones | Confirmado, 2 de 3 en disco | Es la respuesta de 6 | JDBC | RES-01 |
| 8 | Proceso de peticiones → Proveedor | Resultado y saldo | Es la respuesta de 5 | HTTPS | ADR-02, ADR-03 |

**Qué cubre cada caso de la respuesta de ESC-02.** "Operación ya confirmada → se conserva": Patroni no promueve a una réplica que no tenga todas las transacciones confirmadas [F47], y el reenvío encuentra el identificador (rama `else`). "Operación en curso sin confirmar → sin efecto, con ambos saldos coincidiendo": la operación del paso 2 no está en la libreta de la réplica promovida y el reenvío la aplica una sola vez (rama `alt`); si el proveedor revierte en lugar de reenviar, la reversión tampoco encuentra nada que deshacer. "Jugada incompleta → resultado visible al volver": es el resultado que el proveedor obtiene en el paso 8 y muestra al jugador.

**Lo que ESC-02 mide y esta secuencia no recorre.** El aviso a los jugadores, el registro del incidente y el aviso a Coljuegos en ≤ 30 min [S22] no son mensajes de la operación de saldo; los hace el personal de operación sobre el incidente. Se dicen aquí para que no parezca que se olvidaron.

---

## 3. Dónde se cumple la medida (tarea 6.3)

### 3.1 El tiempo de la respuesta, paso por paso

Las cifras son las de `bloque-3/07-interaccion-y-limites.md` §3.1, puestas en el paso donde ocurren. La medida se toma en el operador [S14]: la red entre el proveedor y el operador no cuenta.

| Paso (parte 1) | Qué consume | Tiempo | Origen |
|----------------|-------------|--------|--------|
| Pieza del proveedor | Verificar la firma | 0,045 ms | [F36] |
| Pieza del proveedor | Llamada dentro del proceso | < 0,1 ms | TAC-06 (`bloque-3/05-tacticas-y-efecto.md`) |
| Proceso de peticiones | Interpretar, admitir y armar la respuesta | ~1 ms | [S33] |
| 4 a 7 · Base | El paso indivisible en la base, saturada (cota) | < 40 ms | [F34] |
| 4 a 7 · Base | La inserción del identificador | ≤ 1 ms | [S41] |
| 5 y 6 · Réplicas | La espera de la grabación en la segunda copia | ~1 ms | [S40] |
| **Total** | | **43,1 ms de 250 ms** | 40 + 1 + 1 + 1 + 0,045 + 0,1 = 43,1 |

```
margen sobre la medida   250 ÷ 43,1 = 5,8
peso de los pasos 4 a 7  (40 + 1 + 1) ÷ 43,1 = 0,97   → la base es el 97 % del tiempo
lo que suman las tácticas 1 + 1 + 0,045 + 0,1 = 2,15 ms   (0,9 % de 250 ms)
uso del tope de admisión 3.000 ÷ 6.500 = 0,46
```

**Lectura.** La medida se cumple en los pasos 4 a 7, y ahí mismo se juega: la base pone el 97 % del tiempo. La espera que exige la tensión dominante (pasos 5 y 6) cuesta ~1 ms, el 2 % de la respuesta. La admisión no cambia el tiempo: en el pico usa el 46 % de su tope, y al rechazar costaría ~0,5 ms [S45], no la base. Dos precisiones que vienen del Bloque 3: sumar los p99 de cada paso es una cota prudente, y F34 ya mide con la espera de una réplica, así que el ~1 ms de los pasos 5 y 6 puede estar contado dos veces.

**Por qué el quórum ayuda al p99.** Con `ANY 1` entre dos réplicas, la confirmación espera a la más rápida de las dos [F46]. Una réplica lenta o caída no alarga el paso 6 mientras la otra responda.

### 3.2 Dónde se arriesga

| # | Dónde | Qué se arriesga | Cifra | Qué lo contiene |
|---|-------|-----------------|-------|-----------------|
| A1 | Parte 1, pasos 4 a 7 | El p99 de 250 ms, si la base sale de su rango | < 40 ms es la cota medida con la base saturada [F34]; el límite real está entre 7.000 y 14.000/s [S47] | ADR-05: el tope de 6.500/s [S48] evita que la base llegue a saturarse |
| A2 | Parte 1, pasos 5 y 6 | Que no haya réplica que confirme | Las dos réplicas caídas a la vez | Hallazgo H1 (§5.1): con el modo estricto, la base deja de confirmar en lugar de confirmar con una sola copia. Se pierde el tiempo, no la operación |
| A3 | Parte 1, entre 4 y 7 | Que la espera de la réplica se cancele y la operación se vea como confirmada sin estarlo | Una cancelación por vencimiento del cliente | Hallazgo H2 (§5.2): la aplicación no cancela esa espera |
| A4 | Parte 2, la elección | Juego y saldo restablecidos en ≤ 15 min | ≈ 28 s [S52] | Se cumple con holgura frente a 15 min; frente a los 30 s de S40 quedan ~2 s (fase 5, §1.4) |
| A5 | Parte 2, el drenaje | p99 ≤ 250 ms a los 5 min del restablecimiento [S24] | ~90.000 operaciones sin respuesta [F24]; 13,0 s con 1 envío, ~52 s con 4 [S46] | 52 s < 300 s. Durante la elección y el drenaje las repetidas superan 250 ms; es la interacción I1, aceptada en el Bloque 3 porque la medida vigente en ese momento es la de ESC-02 |
| A6 | Parte 1, paso 11 | La copia en el alterno, si cae el sitio completo | 3.000 a 15.000 operaciones [F43][S37] | Fuera de la medida de ESC-02, que es la caída de un servidor. Es el "No resuelve" de ADR-02 |

```
drenaje con 1 envío    90.000 ÷ 6.900 = 13,0 s        (6.900 = 10.000 − 3.000 − 100)
drenaje con 4 envíos   360.000 ÷ 6.900 = 52 s
holgura a los 5 min    300 ÷ 52 = 5,8
elección frente a S40  30 − 28 = 2 s
```

**Las ~90.000 son una cota.** Salen de 3.000/s × 30 s. Con la elección de ≈ 28 s serían ~84.000; se conserva la cifra de 30 s, que es la del Bloque 3 y la más segura (fase 5, §1.4).

---

## 4. Lo que la secuencia confirma del modelo

| Señal | Resultado |
|-------|-----------|
| Los participantes son cajas del nivel 2 | ✔ Proveedor, proceso de peticiones, registro de rechazos, base del saldo, proceso de copia y reporte, sistema alterno y sistema de inspección. La base se abre en servidor que atiende y réplicas para mostrar el 2 de 3 |
| Ninguna espera donde una restricción dice que nadie espera | ✔ El rechazo (RES-10) y la inspección (RES-17) van con `-)`. La copia al alterno (RES-04) espera su acuse dentro de su propio proceso, que nadie del camino de la respuesta espera |
| Las esperas que exigen las restricciones están | ✔ La respuesta al proveedor sale después de la grabación en 2 de 3 (RES-01, pasos 5 a 8). La admisión va antes de la base (RES-14) |
| El orden fijo del nivel 3 | ✔ Pieza del proveedor, admisión, paso indivisible (fase 5, §5.3, regla 3) |

---

## 5. Hallazgos

Al revisar qué pasa en los pasos 5 y 6 cuando algo falla, se leyó otra vez la página de modos de replicación de Patroni [F47]. Salen dos reglas que la fase 5 no había escrito. Ninguna cambia el estilo; las dos son configuración o regla del adaptador de salida "Libreta en PostgreSQL".

### 5.1 H1 · Sin réplica disponible, la base confirma con una sola copia

**Qué dice la fuente.** Con el modo síncrono activado y sin el modo estricto, "When no suitable standby is available, primary server will still accept writes, but does not guarantee their replication." El modo estricto "prevents Patroni from switching off the synchronous replication on the primary when no synchronous standby candidates are available", bloqueando las escrituras "until at least one synchronous replica comes up". La página dice que el modo estricto también funciona igual en el modo de quórum [F47]. No dice cuál es su valor por omisión, pero lo presenta como algo que se activa además del modo síncrono.

**Por qué importa.** Sin el modo estricto, con las dos réplicas caídas, el paso 5 dejaría de esperar y el paso 7 confirmaría con 1 de 3 en disco. Es lo que RES-01 prohíbe: "ya no puede responder al proveedor antes de esa grabación".

**Qué se propone.** `synchronous_mode_strict` activado. Con dos de tres servidores caídos, la base deja de confirmar y el proveedor no recibe respuesta: se pierde el tiempo (la medida de 250 ms y la de 15 min, si dura), no una operación confirmada. Es el mismo fallo cerrado que el reglamento pide para los retiros (RES-15), aplicado al saldo. ESC-02 solo tumba un servidor; este caso queda fuera de su medida, pero la secuencia lo muestra porque es donde la tensión dominante se resuelve a favor de la fiabilidad. **Decisión del equipo** (§9, decisión 2).

### 5.2 H2 · Una espera cancelada hace visible lo que no se copió

**Qué dice la fuente.** "Because of the way synchronous replication is implemented in PostgreSQL it is still possible to lose transactions even when using `synchronous_mode_strict`." La condición: "If the PostgreSQL backend is cancelled while waiting to acknowledge replication (as a result of packet cancellation due to client timeout or backend failure) transaction changes become visible for other backends." Y: "Such changes are not yet replicated and may be lost in case of standby promotion." [F47]

**Por qué importa aquí, y no en abstracto.** Es exactamente la combinación de la parte 2. Si el adaptador cancela la espera del paso 5 por un vencimiento propio, el abono queda visible en el servidor que atiende sin estar en ninguna réplica. El reenvío del proveedor llega, encuentra el identificador y recibe la respuesta guardada (ADR-03): el proveedor da el abono por confirmado. Si después cae ese servidor, Patroni promueve una réplica que no lo tiene. Resultado: una operación confirmada perdida, que es la medida principal de ESC-02.

**Qué se propone.** Una restricción nueva, con origen "tecnología", en la forma de la fase 2 y sin nombrar el producto:

**RES-20**
- Viene de: tecnología (fase 5, §1.2, base del saldo). La base hace visible una transacción cuya espera de la réplica se cancela [F47].
- Restricción: Como construimos sobre una base que hace visible una confirmación cuya espera de la réplica se cancela, nuestro sistema **ya no puede** cancelar desde la aplicación la espera de la confirmación, ni por un vencimiento propio ni porque el proveedor dejó de esperar: **siempre debe** dejar que la confirmación termine o que el servidor caiga.
- Eje que afecta: código (el adaptador de salida "Libreta en PostgreSQL", fase 5, §5.1).

**Qué cuesta.** Un hilo del proceso de peticiones puede quedar esperando una confirmación que tarda más que los ~3 s del proveedor; el proveedor reenvía y el reenvío espera detrás, porque la transacción original todavía no es visible para nadie. El peor caso es la elección completa, ≈ 28 s [S52], con los hilos de las operaciones en curso esperando. La condición "backend failure" de la cita no la controla la aplicación: si el proceso de la base que atiende la transacción falla pero el servidor sigue vivo, el riesgo existe. Queda como riesgo para la sustentación (fase 10).

**¿Cambia la matriz?** No:

| RES | Atributo | Táctica u origen | Restricción que impone | Estilo que empuja | Eje |
|-----|----------|------------------|------------------------|-------------------|-----|
| RES-20 | Fiabilidad | Tecnología: confirmación visible tras cancelar la espera | La aplicación no cancela la espera de la confirmación en 2 de 3 | **Hexagonal**: la regla vive en el adaptador de salida, y el núcleo no sabe que existe | Código |

**Decisión del equipo** (§9, decisión 3).

### 5.3 Cifras y fuentes

No hay cifras nuevas. H1 y H2 citan F47, ya registrada en la fase 5, §1.5; esta fase leyó su sección "Synchronous mode", que la fase 5 no había usado. Las cuentas de §3 son derivadas de cifras existentes.

---

## 6. Correspondencia con la plantilla

Borrador de la sección 9, para transcribir en la fase 11.

**Escenario que recorre (E… y su medida de la respuesta):** E2, caída del servidor de saldo en pleno pico. 0 operaciones confirmadas perdidas; 0 saldos negativos; juego y saldo restablecidos en ≤ 15 min; 100 % de las jugadas incompletas con su resultado visible al reconectarse; aviso a Coljuegos en ≤ 30 min; a los 5 min del restablecimiento, p99 ≤ 250 ms.

**Dónde está en la entrega:** presentación HTML, diagrama dinámico (dos partes); fuente en `bloque-4/06-diagrama-dinamico.md` §2.

**Pasos, en orden (origen → destino: mensaje | síncrono o asíncrono):**
1. Proveedor de juego → proceso de peticiones: abono firmado | síncrono (espera hasta ~3 s).
2. Proceso de peticiones (pieza del proveedor): traduce y verifica la firma | dentro del proceso.
3. Proceso de peticiones → registro de rechazos: evento de rechazo, solo si la firma no es válida | asíncrono.
4. Proceso de peticiones (admisión): cuenta la tasa; el abono pasa | dentro del proceso.
5. Proceso de peticiones → base del saldo: paso indivisible con el identificador | síncrono.
6. Base, servidor que atiende → réplicas: registro de la libreta | síncrono (quórum ANY 1).
7. Base → proceso de peticiones: confirmado, 2 de 3 en disco | respuesta.
8. Proceso de peticiones → proveedor: resultado y saldo nuevo | respuesta, ~43 ms.
9. Proceso de copia y reporte → base, y después → sistema alterno e inspección: operaciones confirmadas | asíncrono respecto a la jugada.
10. Con el estímulo: el servidor que atiende deja de responder; elección en ≈ 28 s; el proveedor reenvía con el mismo identificador; la réplica promovida lo aplica una vez o devuelve la respuesta guardada | síncrono.

**Dónde se cumple o se arriesga la medida de la respuesta en esta secuencia:** se cumple en los pasos 5 a 7, que ponen el 97 % de los ~43 ms de 250 ms; la espera de la réplica cuesta ~1 ms. Se arriesga en cuatro puntos: (a) sin réplica disponible la base confirmaría con una sola copia, y por eso se activa el modo estricto (H1); (b) si la aplicación cancela la espera de la réplica, el reenvío vería como confirmada una operación no copiada (H2, R20); (c) la elección toma ≈ 28 s, con ~2 s de holgura frente a los 30 s supuestos; (d) el drenaje de los reenvíos toma ~52 s, dentro de los 5 min.

---

## 7. Lo que queda para otras fases

| Qué | Dónde | Por qué allá |
|-----|-------|--------------|
| Las garantías de la copia al alterno (el acuse del paso 11) y si la inspección pregunta o avisa (paso 13) | Fase 7, tareas 7.5 y 7.6 | Regla de la sesión 6 y contraste de la sesión 7 |
| La regla de RES-20 en la estructura de carpetas: vive en el adaptador "Libreta en PostgreSQL" | Fase 7, tarea 7.1 | Las carpetas coinciden con el nivel 3 |
| Nota en ADR-02 sobre H1 y H2, junto con la del tiempo de elección (fase 5, §1.4) | Fase 8, tarea 8.6 | Los ADR no se reescriben; se enlazan |
| H2 con "backend failure" como riesgo que la aplicación no controla | Fase 10 | Riesgos para la sustentación |

---

## 8. Verificación de la fase

| Comprobación | Estado |
|--------------|--------|
| Recorre la operación crítica del escenario principal | ✔ La operación de saldo, con ESC-02, que es el escenario de la tensión dominante T2 (§1) |
| Distingue lo que espera de lo que no | ✔ `->>` y `-)` en el diagrama; columna "¿Espera?" en §2.3 y §2.4 |
| Muestra dónde se cumple y dónde se arriesga la medida | ✔ §3.1 (el tiempo paso por paso) y §3.2 (A1 a A6) |
| Los nombres coinciden con las cajas del nivel 2 | ✔ §4 |
| Cada paso tiene su ADR o restricción | ✔ §2.3 y §2.4 |
| El escenario y su medida se copiaron tal cual | ✔ §1, desde `bloque-2/06-escenarios.md` |
| Cada cifra coincide con los bloques anteriores y lleva marca | ✔ ~3.000/s [S6]; p99 ≤ 250 ms y ~3 s [S14]; 0,045 ms [F36]; ~1 ms [S33]; < 40 ms [F34]; ≤ 1 ms [S41]; ~1 ms y ≤ 30 s [S40]; 6.500/s [S48]; ~0,5 ms [S45]; 7.000 a 14.000/s [S47]; ≈ 28 s, 20 s y ≤ 5 s, ~3 s [S52]; ~90.000 [F24]; 4 envíos [S46]; 6.900/s y 13,0 s (corrección 4); 5 min [S24]; ≤ 30 min [S22]; 3.000 a 15.000 [F43][S37] |
| Las cuentas cuadran | ✔ 40 + 1 + 1 + 1 + 0,045 + 0,1 = 43,145 ≈ 43,1; 250 ÷ 43,1 = 5,8; 42 ÷ 43,1 = 0,97; 3.000 ÷ 6.500 = 0,46; 10.000 − 3.000 − 100 = 6.900; 90.000 ÷ 6.900 = 13,0; 360.000 ÷ 6.900 = 52,2; 300 ÷ 52 = 5,8; 30 − 28 = 2; 3.000 × 28 = 84.000 |
| Las fuentes nuevas se leyeron antes de citarlas | ✔ La sección "Synchronous mode" de F47 se leyó el 27 de noviembre de 2026; las citas de §5 son textuales |
| La restricción nueva no nombra productos | ✔ RES-20 describe el mecanismo; el producto está en la tabla de la fase 5 |
| Los dos diagramas se dibujan sin errores | ✔ §10 |
| Ningún texto aprobado de una fase cerrada se tocó | ✔ RES-20 y la configuración de H1 se registraron en las fases 2, 3 y 5 como notas fechadas al final de cada una (§9) |

---

## 9. Punto de control (cerrado el 27 de noviembre de 2026)

**Decisiones del equipo:** se aprueban las propuestas. Las variantes quedan registradas.

| # | Decisión | Aprobado | Variantes | Qué cuesta cada variante |
|---|----------|----------|-----------|--------------------------|
| 1 | Escenario que se recorre | **ESC-02**, en dos partes: el abono en el pico y la misma operación con la caída del servidor que atiende (§1) | B. **ESC-03**, el abono que llega tres veces. C. **La operación de saldo sin escenario**, solo con p99 ≤ 250 ms, como proponía el plan. D. **ESC-05**, la petición falsificada | B: recorre ADR-03 y ADR-04 tan bien como la propuesta, pero no es la tensión dominante y no muestra la espera de la réplica como riesgo. C: la plantilla pide "E… y su medida"; sin escenario, la secuencia no tiene contra qué marcar dónde se cumple. D: es seguridad, no la tensión dominante; la operación se detiene en la pieza del proveedor y casi no toca la base |
| 2 | Qué hace la base sin réplica disponible (H1) | **Deja de confirmar** (modo estricto) | Sigue confirmando con una sola copia (sin modo estricto) | La variante mantiene el tiempo de respuesta cuando caen dos servidores, pero rompe RES-01 y la medida "0 operaciones confirmadas perdidas": si cae el tercero, se pierde lo confirmado |
| 3 | La espera cancelada (H2) | **RES-20**, nueva restricción con origen "tecnología" | Anotarla solo como configuración del adaptador, sin restricción | La variante es más liviana, pero la regla quedaría fuera de la matriz y de la trazabilidad; en la sustentación, "¿qué impide que un reenvío vea como confirmada una operación no copiada?" no tendría una restricción que la responda |
| 4 | Validación | **Validados** los dos diagramas (§2), los pasos (§2.3 y §2.4) y dónde se cumple y se arriesga (§3) | — | — |

**Registro en las fases cerradas.** Al cerrar el punto de control se agregaron, con fecha, sin cambiar el texto aprobado:

| Archivo | Qué se agregó |
|---------|---------------|
| `bloque-4/02-arqueologia.md` §11 | RES-20, con su origen, y el resumen por eje actualizado (20 restricciones) |
| `bloque-4/03-matriz-y-retrato.md` §13 | La fila de RES-20: no cambia el estilo ni el retrato |
| `bloque-4/05-modelo-c4.md` §13 | El modo estricto en la fila "Elección del servidor que atiende" de la tabla de tecnologías y RES-20 en el adaptador "Libreta en PostgreSQL" |

La correspondencia con la plantilla sigue la misma regla: RES-20 → R20.

La fase 7 (código, datos y comunicación) puede arrancar.

---

## 10. Dibujo de los diagramas

Los dos diagramas se dibujaron con mermaid-cli el 27 de noviembre de 2026, sin errores, en `sequenceDiagram` (no hizo falta pasar a `flowchart`, como en la fase 5). En el primer dibujo de la parte 2, las notas de la elección, del reenvío y de las dos ramas quedaban cortadas por los bordes; se partieron en líneas y se extendieron sobre dos participantes. La numeración de `autonumber` es la de las tablas de §2.3 y §2.4.

---

## 11. Cambio posterior al punto de control (27 de noviembre de 2026)

**Qué cambia.** La fase 7 le puso sus garantías a la copia y al reporte (`bloque-4/07-codigo-datos-comunicacion.md` §5.1 y §6), y el equipo aprobó dos cambios sobre los pasos 9 a 13 de la parte 1. El texto aprobado de esta fase no se toca; estas son las adiciones.

| Paso | Antes (§2.3) | Ahora | Por qué |
|------|--------------|-------|---------|
| 9 | Libreta desde la última posición copiada y reportada | Libreta desde la última posición, **solo de transacciones terminadas** y en el orden de la transacción que escribió | Leer por número deja huecos con transacciones concurrentes (hallazgo H3, RES-21) |
| 13 | Proceso de copia y reporte → Sistema de inspección: **No** espera (`-)`) | **Espera el proceso de reporte**, para avanzar su posición; **no la jugada** (`->>`) | Sin acuse, el reporte no sabe si dejó un hueco, y RES-17 no admite huecos (fase 7, decisión 4) |
| 14 (nuevo) | — | Sistema de inspección → Proceso de copia y reporte: acuse de recibo. Es la respuesta de 13 | Igual que el paso 12 del alterno |

**Líneas que cambian en el Mermaid de la parte 1** (§2.1). La presentación dibuja la parte 1 con ellas:

```mermaid
    C->>B: Libreta desde la última posición, solo transacciones terminadas (RES-21) [JDBC]
    %% …pasos 10 a 12 sin cambio…
    C->>I: Transacciones confirmadas [XML de Coljuegos]
    I-->>C: Acuse de recibo
```

**Lectura.** El camino de la respuesta no cambia (pasos 1 a 8, ~43 ms de 250 ms), y la nota del recuadro gris sigue siendo verdad: nadie en el camino de la respuesta espera la copia ni el reporte (RES-04, RES-17). El párrafo "Lo que no hay en la secuencia, a propósito" de §2.3 dejaba las garantías y la inspección para la fase 7; ya están allí (§5.1 y §6.4).

**Archivos tocados:** `bloque-4/06-diagrama-dinamico.md` (esta sección), `bloque-4/02-arqueologia.md` §12, `bloque-4/03-matriz-y-retrato.md` §14, `bloque-4/05-modelo-c4.md` §14 y `bloque-4/07-codigo-datos-comunicacion.md` §5.1 y §11.
