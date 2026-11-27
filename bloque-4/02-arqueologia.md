# Fase 2 — Arqueología: de las decisiones a las restricciones

**Proyecto:** Casino Andino, casino online regulado en Colombia
**Sección de la plantilla:** 2 (Arqueología: de las decisiones a las restricciones)
**Criterio de la rúbrica:** Arqueología. Nivel "Logrado": "Cada restricción viene de un ADR o táctica concreta, está bien formulada y dice qué eje afecta."

**Insumos:**
- `bloque-4/01-punto-de-partida.md` §2: las cinco Decision en una línea y el estado de ADR-05 (Aceptado y vigente).
- `bloque-3/05-tacticas-y-efecto.md` §2 a §4: el mecanismo de TAC-01 a TAC-10.
- `bloque-3/06-adrs.md`: Decision y Consequences de ADR-01 a ADR-04.
- `bloque-3/correcciones-feedback/02-limite-de-la-base.md` §5: la Decision corregida de ADR-05.
- `bloque-3/02-linea-base.md` §4 y `bloque-2/02-ficha-contexto.md` §5: las reglas que trae el reglamento (tarea 2.4).
- Material de clase: plantilla §2, hoja de la sesión 1 (`desarrollo/01-estilos.html`) y ejemplo ReservaLab (`entrega/widget_entrega.html`).

**Qué fija esta fase:**
1. El inventario de decisiones y cuáles producen una regla.
2. Una `RES-NN` por regla, con la forma "ya no puede / siempre debe" y su eje.
3. Lo que no produce regla, dicho con su razón.
4. La propuesta sobre las reglas de origen regulatorio.

Ningún estilo se nombra en esta fase (principio 3 del plan). Una restricción dice qué prohíbe u obliga, no qué producto se usa: el error más común de la sesión 1 es escribir una tecnología en lugar de una regla.

**Forma de cada restricción.** La de la plantilla: "Como decidimos ___, nuestro sistema ya no puede / siempre debe ___". Los ejes son los cuatro de la plantilla: código, despliegue, comunicación y datos. Cuando una regla toca dos, se escribe primero el principal, como el R3 de ReservaLab ("Despliegue y datos").

---

## 1. Inventario (tarea 2.1)

### 1.1 Tácticas y Decision

| Decisión | ADR | Qué decide, en una línea | ¿Produce regla? | Restricción |
|----------|-----|--------------------------|-----------------|-------------|
| TAC-01 Redundancia activa | ADR-02 | Libreta de solo agregar en 3 servidores; se responde cuando 2 de 3 la tienen en disco | Sí, dos | RES-01, RES-02 |
| TAC-02 Latido | ADR-02 | Señal de vida entre los 3 servidores, caída declarada a los 150–300 ms [F40] | Solo junto con TAC-03 (§3) | RES-03 |
| TAC-03 Reconfiguración | ADR-02 | Los dos que quedan eligen al que tiene la libreta completa; se vuelve a atender en ≤ 30 s [S40] | Sí | RES-03 |
| Decision de ADR-02: copia al alterno | ADR-02 | "El sistema alterno seguirá recibiendo la copia leyendo la libreta, fuera del camino de cada jugada" | Sí | RES-04 |
| TAC-04 Transacciones | ADR-03 | Registro de identificadores en la misma transacción que cambia el saldo | Sí | RES-05 |
| TAC-05 Validar entradas | ADR-03 | Misma clave con datos distintos: se rechaza y se alerta | Sí | RES-06 |
| TAC-06 Usar un intermediario | ADR-03 y ADR-04 | Una pieza por proveedor traduce su protocolo a una petición común | Sí | RES-07 |
| TAC-07 Verificar integridad del mensaje | ADR-04 | Firma verificada en la pieza del proveedor, con su esquema y su clave, antes del saldo | Sí | RES-08 |
| Decision de ADR-04: proveedores sin firma | ADR-04 | "No integraremos a un proveedor que no firme el contenido de sus peticiones" | Sí | RES-09 |
| TAC-08 Informar a los actores | ADR-04 y ADR-03 | Cada rechazo deja un evento; un proceso aparte agrupa por origen en ventanas de 1 min [S43] y alerta | Sí | RES-10 |
| TAC-09 Múltiples copias de datos | ADR-01 | Lista vigente propia en memoria; la nueva reemplaza a la anterior solo al terminar de cargar | Sí | RES-11 |
| TAC-10 Limitar la tasa de eventos | ADR-01 | Reconsulta de las 350.000 cuentas a 50 cuentas/s como máximo [S42] | Sí | RES-12 |
| TAC-11 Limitar la tasa de eventos | ADR-05 | Admitir operaciones hacia la base hasta el 65 % del límite medido [S48] | Sí | RES-13 |
| TAC-12 Priorizar eventos | ADR-05 | Al llegar al tope, rechazar descuentos nuevos y aceptar abonos y reversiones | Sí | RES-14 |
| Decision de ADR-05: prueba de capacidad | ADR-05 | Medir el límite antes de operar y después de cada cambio en la base o en el tamaño de los datos | No (§3) | — |

### 1.2 Tácticas nuevas: TAC-11 y TAC-12

La fase 1 (§2.1) dejó dicho que las dos tácticas de ADR-05 reciben `TAC-NN` solo si producen una restricción. Las dos la producen, así que se registran aquí y continúan la serie:

| ID | Táctica (catálogo) | ADR | Mecanismo | Origen |
|----|--------------------|-----|-----------|--------|
| TAC-11 | Limitar la tasa de eventos (Rendimiento → Controlar la demanda) | ADR-05 | Las operaciones de saldo entran a la base solo hasta el 65 % del límite medido (6.500/s con el de diseño de 10.000/s) [S48] | `bloque-3/correcciones-feedback/02-limite-de-la-base.md` §5 |
| TAC-12 | Priorizar eventos (Rendimiento → Controlar la demanda) | ADR-05 | Al llegar al tope, los descuentos nuevos se rechazan y los abonos y reversiones siguen entrando | La misma |

TAC-11 tiene el mismo nombre de catálogo que TAC-10, pero son dos tácticas: TAC-10 frena la reconsulta de ADR-01 y TAC-11 frena las operaciones de saldo. No se renumera nada.

---

## 2. Restricciones (tareas 2.2 y 2.3)

### De ADR-02 · Permanencia de las operaciones confirmadas

**RES-01**
- Viene de: ADR-02, TAC-01.
- Restricción: Como decidimos confirmar cada operación de saldo solo cuando 2 de los 3 servidores de base de datos la tienen grabada en disco, nuestro sistema **ya no puede** responder al proveedor antes de esa grabación: la respuesta **siempre debe** esperarla.
- Eje que afecta: comunicación.
- Cifra que la sostiene: +~1 ms por operación dentro del mismo centro de datos [S40]; pérdida de lo confirmado de ~3.000 a 0 operaciones [S37][S6].

**RES-02**
- Viene de: ADR-02, TAC-01. Origen adicional: el reglamento pide que ningún saldo quede negativo y que cada jugada se pueda reconstruir (C6 y C11 [F1], `bloque-3/02-linea-base.md` §4).
- Restricción: Como decidimos que el saldo de cada jugador se calcula desde una libreta de operaciones de solo agregar, nuestro sistema **ya no puede** cambiar un saldo sin anotar la operación en esa libreta, ni guardar en otra parte un saldo propio que no salga de ella.
- Eje que afecta: datos.

**RES-03**
- Viene de: ADR-02, TAC-02 y TAC-03.
- Restricción: Como decidimos que, cuando cae el servidor que atiende, los dos que quedan eligen al que tiene la libreta completa, nuestro sistema **ya no puede** depender de un servidor de base de datos fijo: el servidor de aplicación **siempre debe** reconectarse al que fue elegido y tratar como sin efecto las operaciones que estaban en curso sin confirmar.
- Eje que afecta: despliegue.
- Cifra que la sostiene: detección en ≤ 0,3 s [F40]; vuelta a atender en ≤ 30 s [S40]; hasta ~90.000 operaciones que los proveedores revierten o reenvían en cada cambio [F24].

**RES-04**
- Viene de: ADR-02, Decision ("el sistema alterno seguirá recibiendo la copia leyendo la libreta, fuera del camino de cada jugada"). El alterno existe por el reglamento (E1 [F1]); la regla sobre **cuándo** se copia es de ADR-02.
- Restricción: Como decidimos que el sistema alterno recibe la copia leyendo la libreta después de confirmar, nuestro sistema **ya no puede** hacer esperar una operación de saldo por el sistema alterno.
- Eje que afecta: comunicación.
- Lo que se cede: con la pérdida del sitio completo quedan de 3.000 a 15.000 operaciones en riesgo [F43][S37] (ADR-02, "No resuelve").

### De ADR-03 · Peticiones repetidas

**RES-05**
- Viene de: ADR-03, TAC-04. Origen adicional: C6 y C11 [F1], igual que RES-02.
- Restricción: Como decidimos registrar cada identificador procesado dentro de la misma transacción que cambia el saldo, nuestro sistema **siempre debe** guardar el registro de identificadores y el saldo en la misma base y cambiarlos en el mismo paso indivisible; **ya no puede** separarlos en almacenes distintos.
- Eje que afecta: datos (y despliegue).
- Cifra que la sostiene: 0 abonos duplicados, incluidos los ~90.000 reenvíos de un cambio de servidor; ~300 GB y +3.000 inserciones/s [S41].

**RES-06**
- Viene de: ADR-03, TAC-05.
- Restricción: Como decidimos comparar cada petición repetida con el resumen guardado de la original, nuestro sistema **siempre debe** decidir si acepta o rechaza una repetición dentro de la transacción del saldo; la pieza del proveedor **ya no puede** tomar esa decisión, porque no guarda memoria de repetidos.
- Eje que afecta: código.

**RES-07**
- Viene de: ADR-03 y ADR-04, TAC-06.
- Restricción: Como decidimos que una pieza por proveedor traduce su protocolo a una petición común, la parte del sistema que cambia el saldo **ya no puede** conocer el protocolo de ningún proveedor: **siempre debe** recibir la petición común (proveedor, jugador, identificador, tipo, monto y resultado de la verificación de origen).
- Eje que afecta: código.
- Cifra que la sostiene: un proveedor nuevo es 1 pieza nueva y 0 cambios en la interfaz de saldo, con 1 o 2 proveedores nuevos al año [S11].

### De ADR-04 · Verificación del origen

**RES-08**
- Viene de: ADR-04, TAC-07.
- Restricción: Como decidimos verificar la firma de cada petición en la pieza de su proveedor, nuestro sistema **ya no puede** dejar que una petición llegue al saldo sin que su firma se haya verificado con el esquema y la clave de ese proveedor.
- Eje que afecta: código.
- Cifra que la sostiene: la batería de falsificación pasa de ~67 % a 100 % con +0,05 ms [F36].

**RES-09**
- Viene de: ADR-04, Decision ("No integraremos a un proveedor que no firme el contenido de sus peticiones").
- Restricción: Como decidimos no integrar proveedores que no firmen el contenido, nuestro sistema **ya no puede** aceptar a un proveedor que se identifique solo con una clave fija: todo proveedor **siempre debe** firmar el contenido de cada petición con su propio esquema [S42].
- Eje que afecta: comunicación (es el contrato con el sistema externo).

**RES-10**
- Viene de: ADR-04 y ADR-03, TAC-08 (los rechazos de TAC-07 y de TAC-05 entran al mismo canal).
- Restricción: Como decidimos que un proceso aparte agrupa los rechazos por origen y alerta al equipo de seguridad, la respuesta a una petición rechazada **ya no puede** esperar a que salga la alerta: el rechazo **siempre debe** dejar un evento y responder; si la agrupación falla, los rechazos y el saldo siguen, sin alerta.
- Eje que afecta: comunicación (y despliegue).
- Cifra que la sostiene: alerta en ≤ 1 min [S43]; hasta 240 alertas falsas al día [S27].

### De ADR-01 · Retiros y listas restrictivas

**RES-11**
- Viene de: ADR-01, TAC-09.
- Restricción: Como decidimos evaluar cada retiro contra una lista vigente propia, cargada en la memoria del servidor de aplicación, nuestro sistema **ya no puede** consultar al proveedor de listas en el camino de un retiro: el retiro **siempre debe** evaluarse contra la copia propia, y una lista nueva solo reemplaza a la anterior cuando termina de cargarse.
- Eje que afecta: comunicación (y datos).
- Cifra que la sostiene: evaluación de hasta ~19,4 h a ≤ 10 ms; carga de 500 MB en ≤ 1 min [S42].

**RES-12**
- Viene de: ADR-01, TAC-10.
- Restricción: Como decidimos limitar la reconsulta a 50 cuentas por segundo [S42], nuestro sistema **ya no puede** dejar que la reconsulta tome la capacidad libre de la base que comparte con el saldo: **siempre debe** recorrer las cuentas con ese ritmo máximo.
- Eje que afecta: datos.
- Cifra que la sostiene: uso de la base de 0,30 a 0,31 con el tope, frente a ~1,0 sin él; reconsulta de ~1,9 h frente a ≤ 6 h [F34][S36].

### De ADR-05 · Admisión bajo sobrecarga

**RES-13**
- Viene de: ADR-05, TAC-11.
- Restricción: Como decidimos admitir operaciones de saldo hacia la base solo hasta el 65 % de su límite medido [S48], nuestro sistema **ya no puede** dejar pasar a la base operaciones por encima de ese tope: la admisión **siempre debe** contar la tasa total que llega a la base, no la de cada servidor de aplicación por separado.
- Eje que afecta: despliegue.
- Cifra que la sostiene: 6.500/s con el límite de diseño de 10.000/s; drenaje de un cambio de servidor en 229 s ≤ 300 s, margen 1,3 [F24][S46].
- Lectura del equipo: "hacia la base" implica un conteo total. Con un solo servidor de aplicación es lo mismo; con varios, el tope de cada uno tiene que salir de un conteo común o de un reparto fijo del total.

**RES-14**
- Viene de: ADR-05, TAC-12.
- Restricción: Como decidimos que, al llegar al tope, se rechazan los descuentos nuevos y siguen entrando los abonos y las reversiones, nuestro sistema **siempre debe** conocer el tipo de cada operación en el punto donde la admite, antes de que llegue a la base.
- Eje que afecta: código.
- Cifra que la sostiene: en X1, 57 % de las jugadas rechazadas, 30,6 M en 2 h [S48].

### De origen regulatorio (tarea 2.4)

Estas tres no vienen de una táctica ni de un ADR, sino de las restricciones fijas de la ficha. Entran marcadas con ese origen, como aprobó el punto de control (§9, decisión 1).

**RES-15**
- Viene de: reglamento, restricción fija 9 de la ficha (fallo cerrado en los retiros, decisión de la fase 3 del Bloque 2). En la línea base: `bloque-3/02-linea-base.md` §4.
- Restricción: Como el reglamento exige fallo cerrado, nuestro sistema **ya no puede** pagar un retiro sin evaluarlo: si la evaluación no está disponible, el retiro **siempre debe** esperar.
- Eje que afecta: comunicación.

**RES-16**
- Viene de: reglamento, restricción fija 4 de la ficha (validación previa por el laboratorio de todo cambio en elementos críticos [F1]).
- Restricción: Como todo cambio en un elemento crítico pasa por el laboratorio antes de producción, lo que se despliega junto con un elemento crítico **siempre debe** validarse con él; un cambio en una parte no crítica **ya no puede** salir sin esa validación si se despliega en la misma pieza que una crítica.
- Eje que afecta: despliegue.
- Cifra que la sostiene: de 2 a 4 semanas por validación [S10], frente a entregas cada 2 semanas que quiere el equipo (ficha, "Cambio").

**RES-17**
- Viene de: reglamento, restricción fija 3 de la ficha (sistema de inspección en Colombia con el formato de Coljuegos [F1]; captura completa de toda transacción, sin huecos [F1][S13]).
- Restricción: Como el reglamento exige que el sistema de inspección capture toda transacción, nuestro sistema **ya no puede** dejar una operación confirmada sin reportar al sistema de inspección.
- Eje que afecta: comunicación.
- Lo que no dice: si el reporte espera o no a la operación. Eso lo decide el mapa de comunicación (fase 7, tarea 7.5), con la regla de la sesión 6.

### 2.1 Resumen por eje

| Eje | Restricciones (principal) | También tocan este eje |
|-----|---------------------------|------------------------|
| Código | RES-06, RES-07, RES-08, RES-14 | — |
| Despliegue | RES-03, RES-13, RES-16 | RES-05, RES-10 |
| Comunicación | RES-01, RES-04, RES-09, RES-10, RES-11, RES-15, RES-17 | — |
| Datos | RES-02, RES-05, RES-12 | RES-11 |

El eje con más reglas es comunicación: casi todas dicen quién espera a quién en el camino del saldo y del retiro. Despliegue tiene tres, y solo RES-16 no nace de la carga. Esta lectura es de conteo; qué estilo empuja cada fila se decide en la fase 3.

---

## 3. Decisiones que no producen restricción

| Decisión | Por qué no produce una regla propia |
|----------|-------------------------------------|
| TAC-02 sola | Vive dentro del grupo de servidores de base: la señal de vida la intercambian ellos, no el software del operador. Lo que sí impone al resto del sistema es la reconexión, y eso queda en RES-03, junto con TAC-03 |
| "Las piezas se ejecutan dentro del mismo proceso, sin salto de red" (mecanismo de TAC-06) | Es un detalle del costeo, no una exigencia: la operación de saldo usa ~43 ms de 250 ms [S14], así que un salto de red cabría. Convertirlo en regla sería fijar el despliegue antes de la fase 3. Se lleva al filtro de la tarea 3.2 como una de las piezas que alguien podría querer separar |
| Prueba de capacidad de ADR-05 | Es una práctica de operación (medir antes de operar y después de cada cambio en la base o en el tamaño de los datos). No prohíbe ni obliga nada en el código, el despliegue, la comunicación o los datos. Se retoma en el ADR de estilo (fase 8) como la fuente de la cifra de sus umbrales |
| Clave fija y lista de direcciones, que ADR-04 conserva como primera barrera | Vienen de la línea base por el reglamento (E11 [F1]), no de ADR-04. Se tratan en la tarea 2.4 (§4) |

---

## 4. Origen regulatorio (tarea 2.4)

> **Decisión del equipo.** Es el primer punto del control de esta fase.

La línea base del Bloque 3 trae piezas que están porque el reglamento las exige (`bloque-3/02-linea-base.md` §4). No vienen de una táctica, y la plantilla pide "Viene de: (ADR-…, táctica T…)". La pregunta es si entran a la arqueología.

### 4.1 Propuesta: entran solo las que tocan un eje

| Regla del reglamento | ¿Toca un eje? | Cómo entra |
|----------------------|---------------|------------|
| Fallo cerrado en los retiros (restricción fija 9) | Sí, comunicación | **RES-15** |
| Validación previa por el laboratorio (restricción fija 4) [F1][S10] | Sí, despliegue | **RES-16** |
| Sistema de inspección con captura completa (restricción fija 3) [F1] | Sí, comunicación | **RES-17** |
| Sistema alterno al día (E1, restricción fija 5) [F1] | Sí, pero ya lo cubre ADR-02 | Origen de RES-04, sin fila nueva |
| Saldo nunca negativo y cada jugada reconstruible (C6 y C11) [F1] | Sí, pero ya lo cubren TAC-01 y TAC-04 | Origen adicional de RES-02 y RES-05, sin fila nueva |
| Canal cifrado y autenticado en ambos sentidos (E7) [F1] | No: se cumple igual con cualquier organización del sistema | Fuera |
| Clave fija y filtro de direcciones (E11) [F1] | No: es la primera barrera de cualquier entrada | Fuera |
| Retorno al jugador ≥ 83 % [F3], dominio ".co", lógica de resultados fuera del dispositivo | No: los cumple el proveedor o el registro del dominio | Fuera |

**Por qué así:**
1. **La sustentación pregunta "¿de qué decisión sale esto?"** y "lo exige el reglamento" es una respuesta válida, siempre que la regla lleve su `F#`.
2. **La fase 9 la necesita.** La sesión 7 dice que con la décima parte "se mantiene lo que no depende del tamaño (regulación, auditoría, contrato)". Si las reglas del reglamento no están en la arqueología, la tabla de revisión no tiene de dónde sacar qué se conserva.
3. **RES-16 es la única presión de despliegue que no viene de la carga.** Sin ella, la fase 3 discute la separación de piezas solo con cifras de tráfico, y el caso tiene una presión de ritmo de entrega ya documentada (fase 1, §4.1).
4. **Las que no tocan un eje se quedan fuera** porque la plantilla pide el eje de cada restricción: una fila sin eje es una restricción genérica, el nivel "En desarrollo" de la rúbrica.

### 4.2 Variantes

| Variante | Qué entra | Qué gana | Qué pierde |
|----------|-----------|----------|------------|
| **B. Solo tácticas y ADR** | RES-01 a RES-14 | Sigue al pie de la letra la plantilla ("Viene de: ADR-…, táctica T…") | Se pierde RES-16, la presión de despliegue del laboratorio; la fase 9 tiene que sacar lo regulatorio de otra parte |
| **C. Toda la frontera regulatoria** | RES-01 a RES-17 más cifrado, filtro de direcciones, retorno y dominio | Nada queda sin listar | Cuatro filas sin eje, que no empujan nada en la matriz |

---

## 5. Posibles duplicados

> **Decisión del equipo.** Es el segundo punto del control de esta fase.

| Par | Por qué se parecen | Por qué la propuesta los separa |
|-----|--------------------|---------------------------------|
| RES-05 y RES-06 | Las dos hablan de la transacción del saldo | RES-05 dice dónde viven los datos (datos); RES-06, qué parte del código decide (código) |
| RES-07 y RES-08 | Las dos ocurren en la pieza del proveedor | RES-07 prohíbe que el saldo conozca protocolos; RES-08 obliga a verificar antes de llegar al saldo. Salen de tácticas distintas (TAC-06 y TAC-07) |
| RES-11 y RES-15 | Las dos dicen que el retiro espera mientras carga la lista | RES-11 sale de una táctica y prohíbe consultar al proveedor; RES-15 sale del reglamento y vale ante cualquier indisponibilidad de los controles, no solo durante la carga |
| RES-13 y RES-14 | Las dos son la admisión de ADR-05 | RES-13 trata del conteo de la tasa total (despliegue); RES-14, del tipo de operación (código) |

**Propuesta:** conservar las 17 por separado. La tarea 3.1b del plan dice que la restricción decide el estilo: dos reglas de ejes distintos pueden empujar cosas distintas en la matriz, y fusionarlas antes de la fase 3 escondería esa diferencia.

**Variante:** fusionar cada par en una restricción con dos orígenes. Quedarían 13. Gana una matriz más corta; pierde la distinción de ejes en tres de los cuatro pares.

---

## 6. Correspondencia con la plantilla

La plantilla numera las restricciones R1, R2… En el proyecto, `R#` ya nombra los riesgos de `bloque-3/09-revision.md` (R1 a R13), así que aquí se usa `RES-NN` (plan, §5). La correspondencia se anota una vez:

| Proyecto | RES-01 | RES-02 | RES-03 | RES-04 | RES-05 | RES-06 | RES-07 | RES-08 | RES-09 |
|----------|--------|--------|--------|--------|--------|--------|--------|--------|--------|
| Plantilla | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 |

| Proyecto | RES-10 | RES-11 | RES-12 | RES-13 | RES-14 | RES-15 | RES-16 | RES-17 |
|----------|--------|--------|--------|--------|--------|--------|--------|--------|
| Plantilla | R10 | R11 | R12 | R13 | R14 | R15 | R16 | R17 |

Si el punto de control saca o fusiona alguna, las demás conservan su número (identificadores estables) y la plantilla se numera en orden al transcribirla en la fase 11.

---

## 7. Lo que queda para otras fases

| Qué | Dónde | Por qué allá |
|-----|-------|--------------|
| Restricciones que imponga el framework | Fase 5, tarea 5.0 | La hoja de la sesión 1 pide al menos una. El plan (§8, decisión 2, y tarea 5.0) elige el framework en la fase 5; sus reglas entran entonces como `RES-NN` nuevas, con origen "framework", y se revisa si cambian la matriz |
| Estilo que empuja cada restricción | Fase 3, tarea 3.1 | Principio 3: ningún estilo antes de la matriz |
| Si las piezas de proveedor, la agrupación de alertas o la reconsulta se separan | Fase 3, tarea 3.2 | Separar exige una cifra (principio 7) |
| Si el reporte al sistema de inspección pregunta o avisa (RES-17) | Fase 7, tarea 7.5 | Regla de la sesión 6 |

---

## 8. Verificación de la fase

| Comprobación | Estado |
|--------------|--------|
| TAC-01 a TAC-10 y las cinco Decision están en el inventario | ✔ §1.1: diez tácticas, ADR-01 a ADR-05, más TAC-11 y TAC-12 de ADR-05 |
| Cada restricción tiene origen concreto | ✔ RES-01 a RES-14 citan ADR y `TAC-NN` o la Decision; RES-15 a RES-17 citan la restricción fija de la ficha y su `F#` |
| Cada restricción tiene la forma "ya no puede / siempre debe" | ✔ Las 17 |
| Cada restricción tiene eje | ✔ Las 17; las de dos ejes indican el principal (§2.1) |
| Ninguna restricción nombra una tecnología (tarea 2.5) | ✔ Se habla de servidores, libreta, base, pieza, proceso y lista, sin productos |
| Ningún estilo se nombra | ✔ No aparece ningún nombre del mapa de estilos de la sesión 7 |
| Cada cifra coincide con el Bloque 3 corregido y lleva marca | ✔ 2 de 3 y +~1 ms [S40]; ≤ 0,3 s [F40]; ≤ 30 s [S40]; ~90.000 [F24]; 3.000 a 15.000 [F43][S37]; ~300 GB [S41]; +0,05 ms [F36]; ≤ 1 min [S43]; 240 al día [S27]; ≤ 10 ms y 500 MB [S42]; 50 cuentas/s [S42]; 0,31 [F34][S36]; 65 % y 6.500/s [S48]; 229 s y 1,3 [F24][S46]; 57 % [S48]; 2 a 4 semanas [S10]; ~43 ms de 250 ms [S14] |
| Las cuentas cuadran | ✔ 0,65 × 10.000 = 6.500; 350.000 ÷ 50 = 7.000 s = 1,94 h; 4 + 3 + 7 + 3 = 17 restricciones por eje principal |
| Sin cifras nuevas | ✔ La última sigue siendo S51. TAC-11 y TAC-12 son identificadores nuevos, no cifras |
| Ningún archivo del Bloque 2 ni del Bloque 3 se tocó | ✔ |

---

## 9. Punto de control (cerrado el 26 de noviembre de 2026)

**Decisiones del equipo:** se aprueban las propuestas. Las variantes quedan registradas.

| # | Decisión | Aprobado | Variantes |
|---|----------|----------|-----------|
| 1 | Origen regulatorio (tarea 2.4) | **Entran RES-15, RES-16 y RES-17**, marcadas "Viene de: reglamento"; el alterno y C6/C11 quedan como origen adicional de RES-02, RES-04 y RES-05 (§4.1) | B, solo tácticas y ADR; C, toda la frontera regulatoria (§4.2) |
| 2 | Duplicados | **Se conservan las 17 por separado** (§5) | Fusionar los cuatro pares: quedarían 13 |
| 3 | Validación | **Validadas** las 14 restricciones de tácticas y ADR (§2), lo que no produce regla (§3) y el registro de TAC-11 y TAC-12 (§1.2) | — |

La fase 3 (matriz y retrato) puede arrancar.

---

## 10. Cambio posterior al punto de control (27 de noviembre de 2026)

**Qué cambia.** Entran dos restricciones nuevas, de origen "framework", como prevén §7 de esta fase y la tarea 5.0 del plan. Nacen en `bloque-4/05-modelo-c4.md` §2, donde se eligió el framework; el texto aprobado de esta fase no se toca.

**RES-18**
- Viene de: framework (`bloque-4/05-modelo-c4.md` §1.2). El contenedor de inyección permite que cualquier componente dependa de cualquier otro.
- Restricción: Como construimos sobre un framework cuyo contenedor de inyección conecta cualquier componente con cualquier otro, nuestro sistema **ya no puede** confiar en las carpetas para separar módulos y anillos: **siempre debe** verificar con una prueba automática que ningún módulo entra a otro fuera de su API y que el núcleo del saldo no depende de los adaptadores.
- Eje que afecta: código.

**RES-19**
- Viene de: framework (`bloque-4/05-modelo-c4.md` §1.2). La transacción declarada se abre solo cuando la llamada entra por el intermediario del framework [F51].
- Restricción: Como construimos sobre un framework que abre una transacción declarada solo cuando la llamada entra desde otro componente, el paso indivisible de RES-05 **ya no puede** depender de una anotación en el núcleo ni de una llamada interna del mismo componente: **siempre debe** abrirse de forma explícita en el adaptador de persistencia, detrás de un puerto que el caso de uso invoca.
- Eje que afecta: código.

**Resumen por eje, actualizado** (§2.1): código pasa a RES-06, RES-07, RES-08, RES-14, RES-18 y RES-19; los demás ejes no cambian. Total: 6 + 3 + 7 + 3 = 19 restricciones por eje principal.

**Correspondencia con la plantilla** (§6): RES-18 → R18 y RES-19 → R19.

**Archivos tocados:** `bloque-4/02-arqueologia.md` (esta sección), `bloque-4/03-matriz-y-retrato.md` §12 y `bloque-4/05-modelo-c4.md` §2 y §8.

---

## 11. Cambio posterior al punto de control (27 de noviembre de 2026)

**Qué cambia.** Entra una restricción nueva, de origen "tecnología". Nace en `bloque-4/06-diagrama-dinamico.md` §5.2 (hallazgo H2), al recorrer la operación de saldo con la caída del servidor que atiende; el equipo la aprobó en el punto de control de esa fase. El texto aprobado de esta fase no se toca.

**RES-20**
- Viene de: tecnología (`bloque-4/05-modelo-c4.md` §1.2, base del saldo). La base hace visible una transacción cuya espera de la réplica se cancela, sin que esté copiada [F47].
- Restricción: Como construimos sobre una base que hace visible una confirmación cuya espera de la réplica se cancela, nuestro sistema **ya no puede** cancelar desde la aplicación la espera de la confirmación, ni por un vencimiento propio ni porque el proveedor dejó de esperar: **siempre debe** dejar que la confirmación termine o que el servidor caiga.
- Eje que afecta: código.

**Resumen por eje, actualizado** (§2.1 y §10): código pasa a RES-06, RES-07, RES-08, RES-14, RES-18, RES-19 y RES-20; los demás ejes no cambian. Total: 7 + 3 + 7 + 3 = 20 restricciones por eje principal.

**Correspondencia con la plantilla** (§6): RES-20 → R20.

**Archivos tocados:** `bloque-4/02-arqueologia.md` (esta sección), `bloque-4/03-matriz-y-retrato.md` §13, `bloque-4/05-modelo-c4.md` §13 y `bloque-4/06-diagrama-dinamico.md` §5 y §9.

---

## 12. Cambio posterior al punto de control (27 de noviembre de 2026)

**Qué cambia.** Entra una restricción nueva, de origen "tecnología". Nace en `bloque-4/07-codigo-datos-comunicacion.md` §6.3 (hallazgo H3), al ponerle sus garantías a la copia y al reporte que leen la libreta; el equipo la aprobó en el punto de control de esa fase. El texto aprobado de esta fase no se toca.

**RES-21**
- Viene de: tecnología (`bloque-4/05-modelo-c4.md` §1.2, base del saldo). La base numera cada operación de la libreta dentro de su transacción, y las transacciones concurrentes no se confirman en el orden de esos números [F52].
- Restricción: Como construimos sobre una base que numera cada operación de la libreta antes de confirmarla, y las transacciones concurrentes no se confirman en el orden de esos números, nuestro sistema **ya no puede** avanzar la posición de la copia o del reporte por ese número: **siempre debe** leer solo las operaciones de transacciones que ya terminaron y avanzar en el orden de la transacción que las escribió.
- Eje que afecta: comunicación. También toca datos: cada operación de la libreta guarda la transacción que la escribió.

**Resumen por eje, actualizado** (§2.1, §10 y §11): comunicación pasa a RES-01, RES-04, RES-09, RES-10, RES-11, RES-15, RES-17 y RES-21; datos suma RES-21 entre las que también tocan el eje; los demás ejes no cambian. Total: 7 + 3 + 8 + 3 = 21 restricciones por eje principal.

**Correspondencia con la plantilla** (§6): RES-21 → R21.

**Archivos tocados:** `bloque-4/02-arqueologia.md` (esta sección), `bloque-4/03-matriz-y-retrato.md` §14, `bloque-4/05-modelo-c4.md` §14, `bloque-4/06-diagrama-dinamico.md` §11 y `bloque-4/07-codigo-datos-comunicacion.md` §6.3 y §11.
