# Fase 9 — Con la extensión y con la décima parte

**Proyecto:** Casino Andino, casino online regulado en Colombia
**Sección de la plantilla:** 13 (Con la extensión y con la décima parte)
**Criterio de la rúbrica:** Extensión y décima parte. Nivel "Logrado": "Con X1 dice si cambia el estilo y qué se separa primero; con la décima parte, qué se quita y qué se conserva y por qué." El nivel "En desarrollo" es "Se responde una de las dos, o sin decir qué parte cambia primero"; el nivel más bajo, "No se responde, o 'más servidores'".

**Insumos:**
- `bloque-4/08-adr-estilo.md`: ADR-06 (§2), cómo se leen los umbrales (§3) y lo que dejó para esta fase (§6).
- `bloque-4/01-punto-de-partida.md` §3 y §4: las cifras de X1 y de la décima parte, y los tres equipos [S51].
- `bloque-4/02-arqueologia.md` §2: el texto de RES-01 a RES-17; §10 a §12: RES-18 a RES-21.
- `bloque-4/03-matriz-y-retrato.md` §5.2: el filtro de separación de cada pieza.
- `bloque-4/05-modelo-c4.md` §4.1 y §4.4: los cuatro procesos, el reparto del tope en X1 y por qué los rechazos van a un archivo.
- `bloque-4/07-codigo-datos-comunicacion.md` §6.2 y §6.4: el log sin intermediario y las garantías de cada asincronía.
- `bloque-3/08-extension.md` §2, §4 y §8, y `bloque-3/correcciones-feedback/02-limite-de-la-base.md` §4 y §5: X1, el uso por componente y la Decision corregida de ADR-05.
- Material de clase: la tabla de revisión de la sesión 7 (`desarrollo/07-estilos-contraste.html`, momento 3, constante `REV`) y el ejemplo de ReservaLab (`entrega/widget_entrega.html`, "12, 13 y 15").

**Qué fija esta fase:**
1. Con X1: si el estilo cambia en algún eje y qué se agrega o se separa primero.
2. Con la décima parte: el veredicto de cada decisión (conservar, simplificar o devolver), con la presión que la justificó y si esa presión sigue.
3. La respuesta a "Con la mitad del equipo, ¿qué simplificarían primero?" (plan, §7).

El texto no nombra tecnologías ni productos (plan, §8, decisión 2). Cuando necesita uno, enlaza la fase 5.

---

## 1. X1: la carga copiada (tarea 9.1)

> **X1 · Crecimiento de la carga.** Un evento, una campaña o una alianza multiplica por 5 la tasa del pico de su operación crítica durante 2 horas. El resto del perfil de carga se mantiene.

| Cifra | Valor | Marca |
|-------|-------|-------|
| Tasa del pico | 5 × 3.000 = **15.000 operaciones de saldo/s** durante 2 h (7.200 s) | [S6] y enunciado X1 |
| Ráfaga | 5 × 4.000 = **20.000/s** | [S6] |
| Operaciones en las 2 h | 15.000 × 7.200 = **108 M** | Derivada |
| Uso de la base sin admisión | 15.000 ÷ 10.000 = **1,5** | [F34][S36] |
| Tope de ADR-05 | 65 % del límite medido: **6.500/s** con el límite de diseño | [S48] |
| Lo que cuesta el tope | 3.250 jugadas/s admitidas de 7.500; **57 % rechazadas, 30,6 M en 2 h** | [S48] |
| Uso de la base con el tope | 6.500 ÷ 10.000 = **0,65**, con la reconsulta en pausa | Corrección 2, §4.4 |
| Lo que agrega ADR-05 | Un segundo servidor de aplicación, porque rechazar también cuesta cómputo (0,52 de uso con dos) y la pausa de la reconsulta (3,9 h ≤ 6 h) | [S45][F41]; corrección 2, §4.4 |

**Las dos lecturas de X1.** Con los mismos 12.000 jugadores, 15.000/s exigen 1,25 operaciones/s por jugador, 3 veces el juego más rápido; la otra lectura son 60.000 jugadores al ritmo de siempre (`bloque-3/08-extension.md` §2). Las dos llevan la base al mismo uso, porque la base solo ve operaciones por segundo. La de 60.000 pesa además en el servidor de aplicación (1,35) y en el enlace a internet (1,2) (`bloque-3/08-extension.md` §4). Los dos se multiplican sin tocar ningún ADR, y ninguno cambia el estilo. Esta fase responde con la lectura literal.

---

## 2. ¿Cambia el estilo? Eje por eje

**Propuesta: no cambia en ningún eje.** X1 se responde con ADR-05: admitir hasta un tope y priorizar los abonos. El estilo no compra capacidad (ADR-06, "No resuelve") y X1 no trae ninguna presión nueva que lo mueva.

| Eje | Estilo (ADR-06) | ¿Cambia con X1? | Por qué |
|-----|-----------------|-----------------|---------|
| Código | Saldo en hexagonal, con una capa anticorrupción por proveedor y el orden fijo pieza → admisión → núcleo | **No** | La admisión ya está en su lugar del orden (RES-14) y ya rechaza por tipo de operación. X1 no trae un protocolo nuevo ni una regla nueva: trae más operaciones de los mismos 5 proveedores [S11] |
| Despliegue | Monolito modular: una imagen en cuatro procesos sobre una base de tres servidores | **No** | X1 agrega una **instancia**, no un despliegue: el segundo servidor corre la misma imagen con el mismo proceso de peticiones (fase 5, §4.1). La base queda en 0,65, por debajo del umbral para separar más, el 75 % del límite medido (ADR-06). Por construcción: el tope de ADR-05 (65 %) queda 10 puntos por debajo de ese umbral (75 %) |
| Comunicación | Pregunta en el camino del saldo y del retiro; avisa desde la libreta, sin intermediario | **No** | El proveedor sigue esperando los 2 de 3 en disco (RES-01). Los consumidores de la libreta siguen siendo 2, la copia y el reporte, así que la condición (c) de ADR-06 no se dispara. El ritmo de cambios tampoco se mueve: la condición (b) sigue en 4 a 6 cambios al año |

**Lo que sí cambia, sin cambiar el estilo:** la configuración. Son 2 servidores de aplicación en lugar de 1, el tope repartido entre los dos procesos de peticiones (§4.1) y la reconsulta en pausa durante el evento.

---

## 3. Qué se agrega o se separa primero, y por qué esa parte

### 3.1 Lo primero que se agrega: la segunda instancia del proceso de peticiones

Es lo que ya pide ADR-05. No compra capacidad de escritura: paga el costo de rechazar a tiempo. Con un solo servidor, rechazar 8.500 operaciones/s lo deja en 0,77 si cada rechazo cuesta 0,5 ms, y en 1,03 si cuesta 1 ms [S45]. Con dos, queda en 0,52 (corrección 2, §4.4). Cuesta ~USD 12.000 al año [F41].

**Por qué esta respuesta no es "más servidores".** El servidor de más no atiende la carga de X1: la base sigue en ~10.000/s y el sistema sigue rechazando el 57 % de las jugadas. Lo que responde a X1 es la regla de ADR-05: un tope en la puerta y prioridad para los abonos. El segundo servidor solo sostiene esa regla.

### 3.2 Lo primero que se separaría: la base del saldo, repartida por cuenta

**Solo si el negocio decide atender X1 completo** y no rechazar, es decir, si 15.000/s pasan a ser un pico sostenido que se atiende. Entonces se cruza el umbral de ADR-06 (15.000 > 7.500), y lo primero que se separa es lo que el umbral nombra: **el saldo, con sus integraciones y su registro de identificadores, se aparta de cuenta y cumplimiento, y la base del saldo se reparte por cuenta en varios grupos de tres servidores.** Es la pista que el Bloque 3 dejó para este bloque (fase 1, §3).

**Cuántos grupos.** Cada grupo debe atender su parte del pico sin pasar del 65 % de su límite, para que su tope de ADR-05 no rechace nada y su cambio de servidor drene con margen 1,3 (corrección 2, §4.3):

```
grupos necesarios     15.000 ÷ 6.500 = 2,3   →  3 grupos
pico por grupo        15.000 ÷ 3 = 5.000/s   (0,50 del límite)
ráfaga por grupo      20.000 ÷ 3 = 6.667/s   (0,67 del límite: cabe)
con 2 grupos          7.500/s por grupo, ráfaga 10.000/s = 1,00 del límite: no cabe
servidores de base    3 grupos × 3 = 9, frente a 3 hoy
costo de los 6 nuevos 6 × ~USD 12.024 al año = ~USD 72.000 al año     [F41][S32]
```

El sistema alterno recibe las mismas escrituras [S32], así que con 15.000/s también queda en 1,5 (`bloque-3/08-extension.md` §4) y tendría que repartirse igual.

**Por qué esa parte y no otra:**
- **Es el siguiente cuello y la única parte con una cifra de carga** que la desborda: 1,5 de uso sin admisión. El servidor de aplicación se multiplica sin tocar ningún ADR (`bloque-3/08-extension.md` §8.1).
- **Cuenta y cumplimiento no lo necesita.** Mueve ≈ 0,17 operaciones/s, unas 17.000 veces menos que el saldo en el pico (fase 3, §5.2).
- **ADR-03 sigue en pie dentro de cada grupo.** Cada operación de saldo toca una sola cuenta, así que el identificador y el saldo siguen en el mismo paso indivisible (RES-05) dentro de su grupo. La saga solo la necesitan los depósitos y los retiros, ≈ 0,17/s (ADR-06, umbral para separar más).
- **El código de cuenta no se rehace.** El retiro y el depósito ya usan su identificador como clave de la operación de saldo (fase 7, §4.2).

**Lo que cuesta, además de los servidores.** La copia y el reporte leen tres libretas en lugar de una, con una posición por grupo y la regla de RES-21 en cada una. El tope deja de ser un conteo único: cada grupo cuenta el suyo (RES-13 se lee por grupo). Y la guardia de 4 [S51] opera tres elecciones en lugar de una.

**Mismo patrón que ReservaLab:** "Lo primero sería partir las franjas por laboratorio para repartir las escrituras, no separar servicios". Aquí se reparten las cuentas, no los servicios.

### 3.3 Lo que no se separa primero

| Candidato | Por qué no |
|-----------|-----------|
| Las piezas de proveedor en un despliegue aparte | No mueven la base. Por ellas pasan las mismas operaciones que llegan al saldo (fase 3, §5.2) |
| Microservicios (el estilo tentador de la fase 4) | Separar el saldo del registro exige una saga en cada una de las 15.000 operaciones/s (RES-05). El reparto de §3.2 consigue la capacidad sin esa saga |
| Un intermediario de mensajes | X1 no agrega consumidores: la condición (c) no se dispara |

---

## 4. Lo que X1 revisa por dentro

Los dos pendientes de la fase 8 (§6).

### 4.1 El tope repartido entre dos procesos

Con dos servidores de aplicación, el tope de 6.500/s se reparte fijo: **3.250/s en cada proceso de peticiones** (fase 5, §4.1). Es una de las dos lecturas que la fase 2 dio a RES-13: "el tope de cada uno tiene que salir de un conteo común o de un reparto fijo del total".

| Qué pasa | Efecto | ¿Cumple RES-13? |
|----------|--------|-----------------|
| Carga pareja | 3.250 + 3.250 = 6.500/s hacia la base | Sí |
| Carga despareja (p. ej., 4.000 llegan a uno y 2.500 al otro) | El primero rechaza 750/s mientras el segundo tiene 750/s libres: se rechaza más del 57 % | Sí: la suma nunca pasa de 6.500 |
| Cae uno de los dos servidores | El que queda admite 3.250/s y rechaza el resto | Sí, del lado seguro: la base queda en 0,33 |

**Lo que cuesta:** el reparto fijo nunca deja pasar de más. Lo que paga es rechazar de más cuando la carga llega despareja, y su ventaja es que no necesita un contador compartido. El conteo común lo evitaría a cambio de una pieza más en el camino de cada operación. Sin una cifra de cuánto se desbalancea la carga entre los dos servidores, se mantiene el reparto fijo de la fase 5.

### 4.2 La lectura de la libreta con 6.500 operaciones/s

Con el tope, la copia al alterno y el reporte a la inspección leen 6.500 filas/s cada uno, más del doble que en el pico normal.

```
enlace de la copia      6.500 × 250 bytes = 1,6 MB/s = 13 Mbit/s    [S34]  (6 Mbit/s en el pico normal, `bloque-3/04` §2.6)
uso del enlace          13 ÷ 1.000 = 0,013                          [S35]
en riesgo si se pierde  6.500 × 1 a 5 s de atraso = 6.500 a 32.500 operaciones   [S37]
el sitio completo       (3.000 a 15.000 en el pico normal, RES-04)
```

**El enlace no es el problema:** usa el 1,3 %. El atraso lo fija el proceso de copia, no la red (S37). Con el mismo atraso en segundos, el doble de operaciones por segundo deja el doble de operaciones en riesgo si se pierde el sitio completo. ADR-02 ya deja ese caso sin resolver.

### 4.3 Hallazgo H4 · La prueba de capacidad debe correr con las lecturas a la tasa del tope

**Qué se encontró.** El límite de ~10.000/s descuenta un 15 % por "el índice del historial y las lecturas de fondo" [S36], y ese descuento se estimó con las lecturas del pico normal: 2 × 3.000 = 6.000 filas leídas/s. En X1, las lecturas pasan a 2 × 6.500 = 13.000 filas/s. ADR-05 dice que el límite se mide "con la carga de la operación de saldo, los datos del año 3 y las lecturas de fondo" (corrección 2, §5), pero no dice a qué tasa leen.

**Por qué importa.** Si la prueba mide con la copia y el reporte al ritmo del pico normal, el límite medido sale más alto que el que hay en X1. Entonces el tope del 65 % también queda alto, y el cambio de servidor podría drenar en más de 300 s, que es el error que corrigió la corrección 2.

**Qué se propone.** La prueba de capacidad corre con la copia y el reporte leyendo **a la tasa del tope**, y mide también el atraso de la copia en segundos. No cambia ninguna Decision: la prueba es una práctica de operación (fase 2, §3) y esto precisa cómo se corre. Dónde se registra es la **decisión 5 del equipo** (§12).

---

## 5. La décima parte: las cifras (tarea 9.2)

La plantilla dice "la décima parte de la carga o de los usuarios". En este sistema son lo mismo: la carga del saldo sale de los jugadores conectados [S6], así que la décima parte de los jugadores es la décima parte de la carga.

| Cifra | Hoy | Con la décima parte | Cuenta |
|-------|-----|---------------------|--------|
| Pico de la operación de saldo | ~3.000/s (4.000 en la ráfaga) [S6] | **~300/s** (400 en la ráfaga) | 3.000 ÷ 10 (fase 1, §3); coincide con el promedio de un día normal, ~280/s |
| Jugadores conectados en el pico | 12.000 [S4] | 1.200 | 12.000 ÷ 10 |
| Uso de la base | 0,30 | **0,03** (0,04 en la ráfaga) | 300 ÷ 10.000 [F34][S36] |
| Margen sobre el pico | 3,3 | **33** | 10.000 ÷ 300 |
| Uso del servidor de aplicación | ~0,27 | **0,027** | (300 × 1,045 + 1.200 × 0,1 × 1 ms) ÷ 16.000 [S33] |
| Operaciones reenviadas en un cambio de servidor | ~90.000 [F24] | **~9.000** | 300 × 30 s [S40] |
| X1 a la décima parte | 15.000/s | **1.500/s**, el 15 % del límite | 5 × 300; por debajo del tope de 6.500 |
| Uso del servidor de aplicación en X1 | 0,52 con dos | **0,105** con uno | (1.500 × 1,045 + 120) ÷ 16.000 |
| Cuentas que recorre la reconsulta | 350.000, en ~1,9 h | **35.000, en ~12 min** | 35.000 ÷ 50/s [S42] = 700 s |

**Lo que no baja con los usuarios:** los 5 proveedores y los 1 o 2 nuevos al año [S11], el laboratorio de 2 a 4 semanas [S10], el reglamento (sistema alterno, inspección, fallo cerrado), las listas restrictivas (hasta 1 M de registros [S42]) y los ataques con peticiones falsas.

---

## 6. Tabla de revisión

Con el formato de la sesión 7: decisión, de dónde viene, la presión que la justificó, si sigue con ~300 operaciones/s y el veredicto. El equipo se mantiene en 14 personas; la variante con menos personas está en §8 y es la **decisión 4 del equipo** (§12).

| Decisión | Desde | Presión que la justificó | ¿Sigue con ~300/s? | Veredicto | Qué queda |
|----------|-------|--------------------------|--------------------|-----------|-----------|
| Saldo en hexagonal, con una capa anticorrupción por proveedor | ADR-03, ADR-04; RES-07 | 5 protocolos y 1 o 2 nuevos al año [S11] | **Sí**: los proveedores no bajan con los jugadores | **Conservar** | No cuesta operación |
| Firma verificada antes del núcleo | ADR-04; RES-08 | La batería de falsificación pasa de ~67 % a 100 % [F36] | **Sí**: un ataque no depende del tamaño | **Conservar** | — |
| Identificador y saldo en la misma transacción | ADR-03; RES-05 | 0 abonos duplicados con los reenvíos de un cambio de servidor [F24] | **Sí**: bajan de ~90.000 a ~9.000, pero un abono doble sigue siendo dinero | **Conservar** | — |
| Módulos con su API y dos pruebas de frontera en cada integración | ADR-06; RES-02, RES-18 | Tres equipos [S51] y la frontera entre saldo y cuenta | **Sí** | **Conservar** | Es lo que haría barato separar o volver a juntar |
| Una base con un esquema y un rol por módulo | ADR-06; fase 7, §4 | Dueño de cada dato | **Sí** | **Conservar** | — |
| Tres servidores de base y respuesta con 2 de 3 en disco | ADR-02; RES-01 | 0 operaciones confirmadas perdidas | **Sí**: es dinero y reglamento. Con dos servidores no hay mayoría y no se elige solo | **Conservar** | — |
| Elección automática del que atiende, en ≤ 30 s | ADR-02; RES-03 | 99,9 % para juego y saldo [S13] | **Sí**: el requisito no depende del tamaño | **Conservar** | — |
| Admisión hasta el 65 % del límite y prioridad de abonos | ADR-05; RES-13, RES-14 | X1 supera el límite de la base | **No**: X1 a la décima parte son 1.500/s, el 15 % del límite. El tope nunca se alcanza | **Simplificar** | Se conservan el conteo y la prioridad en el código, que no cuestan operación; se devuelven el segundo servidor y la pausa (filas siguientes). La prueba de capacidad se mantiene: es la que mide el límite de los servidores menores (fila del tamaño de los servidores) |
| Segundo servidor de aplicación en X1 | ADR-05; corrección 2, §4.4 | Rechazar 8.500/s no cabe en un servidor | **No**: en X1 a la décima parte un servidor queda en 0,105 | **Devolver** | Se quita; ahorra ~USD 12.000 al año [F41] |
| Pausa de la reconsulta durante X1 | ADR-05; `bloque-3/08-extension.md` §8.2 | Quitarle 100/s a una base ya cargada | **No**: la base queda en 0,15 | **Devolver** | La reconsulta corre también durante el evento |
| Servidores de 16 núcleos y 128 GB | S32 | Uno de 4 núcleos quedaba por debajo de la ráfaga y la prueba F34 midió ese tamaño | **No**: la ráfaga es de 400/s con un margen de 33 | **Simplificar** | Servidores menores, con el límite medido por la prueba de capacidad de ADR-05: se pierde F34 como fuente y se mide el sistema propio |
| Reconsulta a 50 cuentas/s, en su propio proceso | ADR-01; RES-12 | Que no tome la capacidad libre de la base: sin el ritmo, la base llegaba a ~1,0 | **Sí**: sin ritmo, la reconsulta sigue tomando toda la capacidad libre, sea cual sea el tamaño. Solo cambia el tiempo: ~12 min | **Conservar** | El ritmo se puede subir si la lista nueva tiene que terminar antes: hoy no hay una cifra que lo pida |
| Lista vigente en la memoria del servidor de aplicación | ADR-01; RES-11 | El retiro no consulta al proveedor de listas; evaluación en ≤ 10 ms [S42] | **Sí**: la lista no depende de los jugadores | **Conservar** | — |
| Copia y reporte en su propio proceso, desde la libreta | ADR-02; RES-04, RES-17, RES-21 | Ninguna jugada espera al alterno; la inspección sin huecos | **Sí**: el reglamento no depende del tamaño | **Conservar** | — |
| Alertas en su propio proceso, agrupadas por ventana de 1 min | ADR-03, ADR-04; RES-10 | Si fallan, el saldo sigue; alerta en ≤ 1 min [S43] | **Sí**: los ataques no bajan con los jugadores | **Conservar** | — |
| Rechazos en un archivo local, no en la base | Fase 5, §4.4 | Un ataque no debe gastar la capacidad del saldo | **En parte**: la base tiene capacidad de sobra, pero la presión es el ataque, y ese no baja | **Conservar** | Si un ataque llegara al límite con la base en 0,03, el problema no sería el archivo |
| Log sin intermediario de mensajes | ADR-06; fase 7, §6.2 | El saldo no publica; el outbox duplicaba las escrituras en el cuello | **Sí**, con más razón: menos volumen | **Conservar** | — |
| Cuatro procesos de una imagen | ADR-06; fase 5, §4.1 | Fallos que no deben arrastrarse entre sí, no carga (ADR-06, §3) | **Sí**: el fallo no depende del tamaño | **Conservar** | Con menos personas, ver §8 |

**Recuento:** 14 conservar, 2 simplificar y 2 devolver.

---

## 7. Lo que se quita y lo que se conserva

**Lo que se quita.** El segundo servidor de aplicación y la pausa de la reconsulta, que solo pagaba X1. Se simplifican el tamaño de los servidores, porque la cifra que lo pagaba era la ráfaga, y la admisión, que se queda en el código sin servidores que la sostengan. Todo lo que se quita compraba capacidad, y con la décima parte la capacidad sobra.

**Lo que se conserva, y por qué.** Todo lo demás, porque su presión no depende del tamaño:
- **El dinero:** 2 de 3 en disco y el identificador en la misma transacción. Un abono perdido o duplicado pesa igual con 300 que con 3.000 operaciones/s.
- **El reglamento:** el alterno, la inspección sin huecos, el fallo cerrado y el laboratorio.
- **Los proveedores:** siguen siendo 5, con su protocolo cada uno.
- **Los ataques:** la firma y las alertas.
- **La organización del código:** hexagonal, los módulos con su API y las pruebas de frontera. No cuesta operación, y es lo que haría barato cambiar después, como dice la sesión 7.

**La lectura de fondo.** FleetCore, en la sesión 7, devolvió casi toda su plataforma: la malla de servicios, el intermediario, el gateway y los servicios pequeños. Casino Andino no tiene esa plataforma que devolver, porque el estilo deducido no la compró: la matriz no la pedía (fase 4). Por eso la décima parte casi no cambia nada. Es la otra cara del descarte de los microservicios.

---

## 8. Con la mitad del equipo

La pregunta de la sustentación es "Con la mitad del equipo, ¿qué simplificarían primero?" (plan, §7). La mitad son 7 personas.

**Lo primero que se simplifica es la organización, no la arquitectura.** Los tres equipos pasan a dos: producto (saldo, cuenta y cumplimiento) y plataforma (operación y seguridad). Es la forma de la variante B de la fase 1 (§4.3). Los módulos se conservan, porque no cuestan operación y siguen marcando la frontera entre saldo y cuenta.

**Lo que aprieta es la guardia.** Con la guardia de 4 [S51], hoy 4 de 14 personas (29 %) hacen guardia. Con 7, serían 4 de 7 (57 %). La arquitectura no tiene nada que quitarle: ya no tiene intermediario, ni segunda base, ni otro despliegue. Lo que la guardia opera son los tres servidores de base con su elección, el servidor de aplicación y el sistema alterno, y quitar cualquiera rompe ADR-02 o el reglamento.

**Lo que no se simplifica, aunque tiente:** juntar los cuatro procesos en dos, como ReservaLab. La fase 5 (§12, decisión 2) dio dos razones para separarlos, y con la mitad del equipo cae solo una. Los dueños dejan de ser dos equipos distintos. Pero sigue la otra: un fallo de las alertas no puede detener la copia al alterno, que exige el reglamento.

**Por qué se pregunta junto con la décima parte.** Con la décima parte de los jugadores, el presupuesto de tecnología también baja a la décima parte: es el 15 % del ingreso bruto del juego [S9], de ~COP 7.290 M a ~COP 729 M al año (48.600 × 0,15 ÷ 10). El caso no da el costo de una persona, así que no se puede decir cuántas pagaría. Por eso la tabla de §6 deja el equipo en 14, y esta sección da la respuesta con la mitad.

---

## 9. Cifras y fuentes nuevas

Ninguna. La última cifra sigue siendo S53 y la última fuente F53. Las cifras de esta fase se derivan de las del Bloque 3 corregido y de las fases anteriores (§1, §3, §4 y §5). El hallazgo de §4.3 es H4, que sigue a H3 de la fase 7.

---

## 10. Las preguntas de la sustentación que responde

| Pregunta | Respuesta |
|----------|-----------|
| "Con la extensión, ¿cambia el estilo?" | No, en ningún eje. X1 la responde ADR-05, y su tope (65 %) queda por debajo del umbral para separar más (75 %) (§2) |
| "¿Qué separarían primero?" | Nada mientras X1 se responda con la admisión. Si se decide atender los 15.000/s, se reparte la base del saldo por cuenta, en 3 grupos, y se aparta de cuenta y cumplimiento; no se separan servicios (§3.2) |
| "¿No basta con más servidores?" | No. El servidor de más solo paga el costo de rechazar; la base sigue en ~10.000/s (§3.1) |
| "Con la décima parte, ¿qué quitarían?" | El segundo servidor y la pausa de X1; servidores menores y una admisión que se queda en el código. Se conserva lo que no depende del tamaño: dinero, reglamento, proveedores, ataques y la organización del código (§6 y §7) |
| "Con la mitad del equipo, ¿qué simplificarían primero?" | La organización: dos equipos en lugar de tres. La arquitectura no tiene plataforma que devolver; lo que aprieta es la guardia, 4 de 7 (§8) |

---

## 11. Lo que queda para otras fases

| Qué | Dónde | Por qué allá |
|-----|-------|--------------|
| H4 en la lista de riesgos de la sustentación, junto con el desbalance del tope repartido (§4.1) | Fase 10 | La revisión recoge los hallazgos de todas las fases |
| La sección 13 de la plantilla y su lámina en la presentación | Fase 11 | Se transcriben desde §13 |

---

## 12. Punto de control (cerrado el 27 de noviembre de 2026)

**Decisiones del equipo:** se aprueban las propuestas. Las variantes quedan registradas.

| # | Decisión | Aprobado | Variante | Qué cuesta la variante |
|---|----------|-----------|----------|------------------------|
| 1 | ¿X1 cambia el estilo? | **No, en ningún eje** (§2): X1 es un evento de 2 h y lo responde ADR-05 | Sí en el despliegue: tratar X1 como pico sostenido y repartir la base desde ya | 6 servidores de base más, ~USD 72.000 al año [F41], tres elecciones para la guardia de 4 y el alterno repartido, para 2 horas. Es separar sin que el negocio haya decidido atender X1 |
| 2 | Qué se agrega y qué se separa primero | **Agregar la segunda instancia del proceso de peticiones; separar primero la base del saldo, repartida por cuenta en 3 grupos**, solo si se decide atender X1 completo (§3) | Separar primero las piezas de proveedor | No mueve la base, que es el cuello: por las piezas pasan las mismas 15.000 operaciones/s. Respondería la pregunta con "separar servicios", que es lo que el ejemplo de ReservaLab descarta |
| 3 | Veredictos discutibles de la décima parte | **Simplificar** la admisión y el tamaño de los servidores; **devolver** el segundo servidor y la pausa; **conservar** la reconsulta (§6) | Devolver también la admisión | Se ahorra poco, porque el conteo está en el código. Pero un evento sin tope llegaría a la base sin rechazo a tiempo, y ADR-05 tendría que volver a escribirse si la carga crece |
| 4 | Con cuántas personas se revisa la décima parte | **Con 14**, y la mitad del equipo en una sección aparte (§8) | Con un equipo menor, como hace la sesión 7 ("300 vehículos y 5 personas") | El caso no da el costo de una persona, así que el tamaño del equipo sería un supuesto nuevo (S54) sin fuente. Y los veredictos de §6 no cambian: la única decisión que dependía de los equipos, los cuatro procesos, se sostiene por fallo (§8) |
| 5 | Dónde queda H4 (§4.3) | **En esta fase y en la revisión de la fase 10**, sin tocar `bloque-3/06-adrs.md` | Una línea más en la nota de ADR-05 de `bloque-3/06-adrs.md` §10 | Esa sección ya se cerró en la fase 8. Agregar la línea cambia texto aprobado, y H4 no cambia la Decision de ADR-05: solo precisa cómo se corre la prueba |

La fase 10 (revisión integral) puede arrancar.

---

## 13. Correspondencia con la plantilla

Borrador de los campos de la sección 13, para transcribir en la fase 11. La numeración R# es la de la fase 2, §6 (RES-01 → R1 … RES-21 → R21).

**Con la carga de la extensión X1 de la entrega 3:**
- **Nueva carga del pico (copiada de la entrega 3):** 5 × 3.000 = 15.000 operaciones de saldo/s durante 2 h, con ráfagas de 20.000/s: 108 M de operaciones. La base quedaría en 1,5 de uso; ADR-05 admite hasta el 65 % del límite medido (6.500/s) y rechaza el 57 % de las jugadas (30,6 M en 2 h).
- **¿Cambia el estilo en algún eje? (sí | no) ¿Cuál y por qué?:** No. El código ya tiene la admisión en su orden fijo (R14); el despliegue agrega una instancia de la misma imagen, no otro despliegue, y la base queda en 0,65, por debajo del umbral de 75 % del ADR-06; la comunicación sigue preguntando en el camino del saldo, con los mismos 2 consumidores de la libreta. X1 la responde ADR-05, no el estilo.
- **Qué separarían o agregarían primero, y por qué esa parte:** Agregaríamos primero un segundo servidor de aplicación con el mismo proceso de peticiones, que paga el costo de rechazar a tiempo y reparte el tope en 3.250/s por proceso (R13). Si el negocio decidiera atender los 15.000/s, lo primero que separaríamos es la base del saldo, repartida por cuenta en 3 grupos (15.000 ÷ 6.500 = 2,3), con su registro de identificadores, apartada de cuenta y cumplimiento. Esa parte, porque es el siguiente cuello y la única con una cifra que la desborda; cuenta y cumplimiento mueve ≈ 0,17/s. Repartir cuentas, no servicios.

**Con la décima parte de la carga o de los usuarios:**
- **Qué quitarían o simplificarían:** Quitaríamos el segundo servidor de aplicación de X1 (un servidor queda en 0,105) y la pausa de la reconsulta. Simplificaríamos el tamaño de los servidores (la ráfaga baja a 400/s, con margen de 33), midiendo el límite con la prueba de capacidad, y la admisión, que queda en el código pero ya no se alcanza (X1 a la décima parte son 1.500/s, el 15 % del límite).
- **Qué conservarían aunque la carga baje, y por qué:** Los 2 de 3 en disco y el identificador en la misma transacción (R1, R5), porque un abono perdido o duplicado es dinero a cualquier tasa; el alterno, la inspección sin huecos y el fallo cerrado (R4, R15, R17), porque son reglamento; la capa anticorrupción por proveedor y la firma (R7, R8), porque los 5 proveedores y los ataques no bajan con los jugadores; los cuatro procesos, porque se separaron por fallo y no por carga; y los módulos con su API y sus pruebas, que no cuestan operación. El estilo no compró plataforma, así que casi no hay nada que devolver.

---

## 14. Verificación de la fase

| Comprobación | Estado |
|--------------|--------|
| Con X1 se dice si cambia el estilo, eje por eje | ✔ §2: no, en código, despliegue y comunicación, cada uno con su razón |
| Con X1 se dice qué se agrega y qué se separa primero, y por qué esa parte | ✔ §3: la segunda instancia; la base del saldo repartida en 3 grupos, si se atiende X1 completo |
| Ninguna respuesta se reduce a "más servidores" | ✔ §3.1: el servidor de más solo sostiene la regla de ADR-05; §3.2 reparte las cuentas, con la cuenta y su costo |
| Con la décima parte se dice qué se quita, qué se conserva y por qué | ✔ §6: 18 decisiones con presión y veredicto; §7: la síntesis |
| La mitad del equipo tiene respuesta | ✔ §8 |
| Los pendientes de la fase 8 quedan resueltos | ✔ El reparto del tope (§4.1), el atraso de la libreta (§4.2) y los procesos con la décima parte (§6, última fila) |
| Las cuentas cuadran | ✔ 5 × 3.000 = 15.000; 5 × 4.000 = 20.000; 15.000 × 7.200 = 108 M; 15.000 ÷ 10.000 = 1,5; 6.500 ÷ 2 = 3.250; (7.500 − 3.250) ÷ 7.500 = 0,567; 4.250 × 7.200 = 30,6 M; 15.000 ÷ 6.500 = 2,3; 15.000 ÷ 3 = 5.000; 20.000 ÷ 3 = 6.667; 20.000 ÷ 2 = 10.000; 1.002 × 12 = 12.024; 6 × 12.024 = 72.144; 3.250 ÷ 10.000 ≈ 0,33; 6.500 × 250 = 1.625.000 bytes/s = 13 Mbit/s; 3.000 × 250 = 750.000 bytes/s = 6 Mbit/s; 13 ÷ 1.000 = 0,013; 6.500 × 1 = 6.500 y × 5 = 32.500; 2 × 3.000 = 6.000; 2 × 6.500 = 13.000; 3.000 ÷ 10 = 300; 12.000 ÷ 10 = 1.200; 300 ÷ 10.000 = 0,03; 400 ÷ 10.000 = 0,04; 10.000 ÷ 300 = 33; (300 × 1,045 + 120) ÷ 16.000 = 0,027; 300 × 30 = 9.000; 5 × 300 = 1.500; 1.500 ÷ 10.000 = 0,15; (1.500 × 1,045 + 120) ÷ 16.000 = 0,105; 35.000 ÷ 50 = 700 s; 350.000 ÷ 50 = 7.000 s = 1,94 h; 4 ÷ 14 = 29 %; 4 ÷ 7 = 57 %; 48.600 × 0,15 = 7.290; 7.290 ÷ 10 = 729 |
| Cada cifra coincide con los bloques anteriores y lleva marca | ✔ 3.000 y 4.000/s [S6]; 12.000 jugadores [S4]; ~10.000/s [F34][S36]; 6.500/s, 57 % y 30,6 M [S48]; 0,77, 1,03 y 0,52 [S45] (corrección 2, §4.4); ~USD 1.002 al mes [F41]; tamaño de los servidores [S32]; 1,35 y 1,2 con 60.000 (`bloque-3/08-extension.md` §4); ~90.000 [F24]; 30 s [S40]; 250 bytes [S34]; 1 Gbit/s [S35]; 1 a 5 s [S37]; 50 cuentas/s y 1 M de registros [S42]; 5 proveedores [S11]; 2 a 4 semanas [S10]; ≤ 1 min [S43]; 99,9 % [S13]; ~67 % a 100 % [F36]; guardia de 4 [S51]; COP 48.600 M y 15 % [S9] |
| Sin cifras nuevas | ✔ La última sigue siendo S53 y F53 (§9) |
| El texto no nombra tecnologías ni productos | ✔ Se buscó Java, Spring, PostgreSQL, Patroni, etcd, ArchUnit y JDBC: no aparecen. FleetCore y ReservaLab son los casos de clase |
| El texto aprobado de otros archivos no se tocó | ✔ Esta fase solo agrega `bloque-4/09-extension-y-decima-parte.md` |
