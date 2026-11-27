# Fase 1 — Punto de partida

**Proyecto:** Casino Andino, casino online regulado en Colombia
**Sección de la plantilla:** 1 (Punto de partida, lo que viene de la entrega 3)
**Criterio de la rúbrica:** base de todos. Esta fase no tiene criterio propio, pero las cifras que fija son las que citan la matriz, el ADR de estilo y la extensión, y el reparto en equipos alimenta el filtro de separación de las sesiones 4 y 5.

**Insumos:**
- `bloque-3/plantilla-entrega.md` §1, §4, §5, §7, §8 y §10: lo entregado en el Bloque 3, ya actualizado con las correcciones.
- `bloque-3/correcciones-feedback/`: las cinco correcciones del 26 de noviembre de 2026. Donde difieran de una fase del Bloque 3, prevalecen.
- `bloque-3/08-extension.md` §11: el alcance aprobado de ADR-05.
- `bloque-2/02-ficha-contexto.md` §6: supuestos S9 y S11.
- `bloque-2/01-investigacion-dominio.md`: hallazgos de F1 sobre certificación y continuidad.

**Qué fija esta fase:**
1. La tensión dominante, sin cambios.
2. Los cinco ADR del Bloque 3 en una línea, y el estado de ADR-05.
3. Las cifras del sizing, después de las correcciones.
4. Quiénes construyen y operan el sistema (cifra nueva S51).
5. Lo que cambió desde la entrega del Bloque 3.

Ningún estilo se nombra en esta fase (principio 3 del plan). Las cifras se marcan como en los bloques anteriores: `F#` es referencia, `S#` es supuesto.

---

## 1. Tensión dominante

Se copia de `bloque-3/plantilla-entrega.md` §1, sin cambios:

> En este sistema, garantizar que ninguna operación de saldo confirmada se pierda choca con responder cada operación en p99 ≤ 250 ms con ~3.000 operaciones por segundo en el pico, porque asegurar cada operación, también en el sistema alterno, antes de confirmarla alarga cada respuesta y reduce cuántas caben por segundo.

Cifras: pérdida cero [S13][F1], p99 ≤ 250 ms [S14], ~3.000 operaciones por segundo [S6], sistema alterno al día de inmediato [F1]. Es la tensión T2 del Bloque 2, Fiabilidad × Eficiencia de desempeño.

---

## 2. ADR del Bloque 3 en una línea

### 2.1 Las cinco Decision

| Plantilla | Proyecto | Escenario | Decision en una línea | Tácticas |
|-----------|----------|-----------|-----------------------|----------|
| ADR-1 | ADR-01 | E1 (ESC-01) | Evaluaremos cada retiro contra una lista vigente propia, cargada en memoria desde el minuto en que llega la actualización, y limitaremos la reconsulta de las 350.000 cuentas a 50 por segundo contra esa lista; mientras la lista nueva carga, los retiros esperan (fallo cerrado). | TAC-09, TAC-10 |
| ADR-2 | ADR-02 | E2 (ESC-02) | Mantendremos una libreta de operaciones de solo agregar en tres servidores de base de datos y responderemos cuando dos de los tres la tengan en disco; detectaremos la caída con una señal de vida de 150 a 300 ms y los dos que quedan elegirán al que tiene la libreta completa. | TAC-01, TAC-02, TAC-03 |
| ADR-3 | ADR-03 | E3 (ESC-03) | Registraremos cada identificador procesado dentro de la misma transacción que cambia el saldo; ante una repetición devolveremos la respuesta guardada y, si llega con datos distintos, la rechazaremos y alertaremos; una pieza por proveedor traducirá su protocolo a una petición común. | TAC-04, TAC-05, TAC-06 |
| ADR-4 | ADR-04 | E5 (ESC-05) | Verificaremos la firma de cada petición en la pieza de su proveedor, con el esquema y la clave de ese proveedor, antes de que llegue al saldo, y agruparemos los rechazos por origen en ventanas de 1 minuto para alertar al equipo de seguridad. | TAC-06, TAC-07, TAC-08 |
| ADR-5 | ADR-05 | X1 (sin escenario) | Admitiremos operaciones de saldo hasta el 65 % del límite medido de la base (6.500/s con el de diseño) [S48] y, al llegar al tope, rechazaremos descuentos nuevos y seguiremos aceptando abonos y reversiones; mediremos el límite con una prueba de capacidad antes de operar. | Limitar la tasa de eventos y Priorizar eventos (sin `TAC-NN`) |

Fuente de cada línea: la Decision de `bloque-3/plantilla-entrega.md` §5 (ADR-1 a ADR-4) y la Decision corregida de `bloque-3/correcciones-feedback/02-limite-de-la-base.md` §5 (ADR-5). Las líneas resumen; el texto completo sigue en esos archivos y no se modifica. TAC-06 es una sola táctica que comparten ADR-03 y ADR-04.

Las dos tácticas de ADR-05 no tienen `TAC-NN` porque nacieron en la extensión y no en la fase 5 del Bloque 3. Se les asigna identificador en la fase 2 de este bloque solo si producen una restricción; si es así, continúan la serie (`TAC-11`, `TAC-12`).

### 2.2 Estado de ADR-05

En el Bloque 3 hay dos textos que parecen decir cosas distintas:

| Dónde | Qué dice |
|-------|----------|
| `bloque-3/correcciones-feedback/02-limite-de-la-base.md` §5 | ADR-05 es un ADR nuevo, en estado **Aceptado**, con su Decision corregida y una condición de revisión: revisar si el límite medido de la base queda por debajo de 7.000/s [S47] |
| `bloque-3/plantilla-entrega.md` §10 | "Lo declaramos como ADR nuevo sin formalizarlo" |
| `bloque-3/08-extension.md` §11, decisión 4 | Se aprobó "declararlo y esbozarlo aquí, sin tocar el Bloque 2"; la variante descartada era "formalizarlo ahora (ESC-06 y ADR-05 con su Context)" |

**Lectura propuesta:** no se contradicen. "Sin formalizarlo" quiere decir **sin escenario propio** (no hay ESC-06) y, por eso, sin Context copiado de un escenario ni sección en `bloque-3/06-adrs.md`. La decisión sí está tomada: tiene estado Aceptado, Decision en voz activa y condición de revisión. Para este bloque, ADR-05 cuenta como una decisión vigente y entra al inventario de la fase 2 con el mismo peso que los otros cuatro.

**Por qué importa aquí:** ADR-05 pone una regla en la puerta del saldo (admitir hasta un tope y priorizar abonos) que puede convertirse en restricción. Si se dejara fuera por no estar formalizado, la arqueología perdería la única decisión que nace de la carga y no de un escenario.

**Variante:** tratar ADR-05 como borrador y no derivar restricciones de él hasta que exista ESC-06. Se descarta porque formalizarlo exige reabrir la cadena del Bloque 2, y el punto de control de `08-extension.md` §11 ya lo decidió así.

---

## 3. Cifras que vienen del sizing

Copiadas de `bloque-3/plantilla-entrega.md` §4, §7 y §8, con las correcciones del 26 de noviembre de 2026 ya aplicadas.

| Campo de la plantilla | Valor | Marca |
|-----------------------|-------|-------|
| Carga del pico de la operación crítica | 3.000 operaciones de saldo por segundo (4.000 en la ráfaga), con 12.000 jugadores conectados | [S4][S6] |
| Límite con todas las tácticas | ~10.000 operaciones de saldo/s, ~40.000 jugadores conectados, el mismo de la línea base; entre 7.000 y 14.000/s según cuánto rinda la base frente a la prueba de referencia | [F34][F35][S36][S47] |
| Margen sobre el pico | 10.000 ÷ 3.000 = 3,3 (2,5 en la ráfaga); entre 2,3 y 4,7 con el límite entre 7.000 y 14.000 | Derivada de las anteriores |
| Siguiente componente que se satura | La base de datos única, el servidor que atiende todas las escrituras del saldo. Si la base rindiera lo que midió la prueba sin descuento (14.000/s), el primero sería el servidor de aplicación (~44.400 jugadores), que se multiplica sin tocar ningún ADR | [F34][S36] |
| Pista para el Bloque 4 (copiada) | "que las escrituras del saldo no pasen todas por un solo servidor de base de datos, por ejemplo repartiendo las cuentas de los jugadores entre varios grupos de servidores; pista para el Bloque 4, no una decisión." | `bloque-3/plantilla-entrega.md` §7 |

Cifras que también se citarán en las fases siguientes:

| Cifra | Valor | Marca | Fase que la usa |
|-------|-------|-------|-----------------|
| Tiempo de la operación de saldo con tácticas | ~43 ms de 250 ms | [S14] y `bloque-3/plantilla-entrega.md` §6 | 6 (diagrama dinámico) |
| Extensión X1 | 15.000 operaciones de saldo/s durante 2 h (ráfagas de 20.000/s) | Enunciado X1 | 9 |
| Tope de ADR-05 | 65 % del límite medido: 6.500/s; drenaje de un cambio de servidor en 229 s ≤ 300 s, margen 1,3 | [S48][F24][S46] | 8 y 9 |
| Costo del tope en X1 | 57 % de las jugadas rechazadas, 30,6 M en 2 h | [S48] | 9 |
| Desde dónde deja de alcanzar TAC-03 | ~7.100 operaciones/s | [F24][S46] | 8 y 9 |
| Décima parte del pico | ~300 operaciones de saldo/s | Derivada de [S6] | 9 |
| Proveedores de juego | 5 hoy, 1 o 2 nuevos al año | [S11] | 2, 3 y 5 |

La décima parte se redondea de 3.000 ÷ 10; coincide con el promedio de un día normal (~280/s, `bloque-3/plantilla-entrega.md` §3).

---

## 4. Quiénes construyen y operan el sistema

> **Decisión del equipo.** Es el punto de control de esta fase.

### 4.1 Lo que ya dice el caso

| Hecho | Marca | Qué implica para el reparto |
|-------|-------|-----------------------------|
| 14 personas de ingeniería, dentro de un presupuesto de tecnología del 15 % del ingreso bruto del juego | [S9] | Es el total; la ficha no lo reparte |
| Un equipo de seguridad recibe las alertas de firmas rechazadas y de peticiones repetidas con datos distintos | ADR-03 y ADR-04 (TAC-05, TAC-08) | Ya existe un grupo con responsabilidad propia de seguridad |
| Operación continua, con sistema alterno al día y un sistema de inspección del regulador que lee las transacciones | [F1] | Alguien atiende la operación y la guardia, no solo el desarrollo |
| 1 o 2 proveedores nuevos al año, y ~20 juegos nuevos al mes que llegan por esos proveedores | [S11] | La integración con proveedores es una fuente de cambio propia y con frecuencia conocida |
| Retiros, listas restrictivas, límites de depósito y reporte al regulador cambian cuando cambia el reglamento | Ficha del Bloque 2 y ADR-01 | Otra fuente de cambio, sin cifra de frecuencia |
| Toda modificación que afecte un elemento crítico la valida un laboratorio autorizado antes de salir a producción, y hay recertificación integral cada 12 meses | [F1] (`bloque-2/01-investigacion-dominio.md`, hallazgo 2) | El ritmo de entrega no lo fija solo el equipo: lo que toca un elemento crítico espera la certificación. Se usa en la fase 3, tarea 3.2 |

### 4.2 Propuesta: tres equipos, uno por fuente de cambio

| Equipo | Personas | Qué construye y opera | Qué lo hace cambiar | Decisiones del Bloque 3 que le tocan |
|--------|---------:|------------------------|---------------------|--------------------------------------|
| Saldo e integraciones | 5 | La operación de saldo, las piezas de cada proveedor, el registro de identificadores y la admisión bajo sobrecarga | La entrada de un proveedor (1 o 2 al año [S11]) y la carga | ADR-02, ADR-03, ADR-04 (TAC-06, TAC-07), ADR-05 |
| Cuenta y cumplimiento | 5 | Registro, depósitos, retiros, listas restrictivas, límites del jugador y reporte al regulador | El reglamento | ADR-01 |
| Plataforma, operación y seguridad | 4 | Servidores, sistema alterno, guardia, monitoreo y atención de alertas | Los incidentes y la capacidad | ADR-02 (operación de los tres servidores), ADR-04 (TAC-08) |
| **Total** | **14** | | | |

**Cifra nueva:**

| ID | Supuesto | Razón |
|----|----------|-------|
| S51 | Las 14 personas de ingeniería [S9] se reparten en **tres equipos**: saldo e integraciones (5), cuenta y cumplimiento (5), y plataforma, operación y seguridad (4) | Cada equipo sigue una fuente de cambio que el caso ya distingue: los proveedores [S11], el reglamento (ADR-01) y la operación continua [F1]. El equipo de seguridad ya aparece en ADR-03 y ADR-04. Equipos de 4 a 5 personas mantienen la coordinación dentro de cada uno; uno de 14 tiene 91 pares de personas que coordinar (14 × 13 ÷ 2), uno de 5 tiene 10 |

**Lo que cuesta:** la guardia queda en 4 personas, es decir, una semana de cada cuatro por persona, sin margen para vacaciones. Los dos equipos de producto tienen que acordar la frontera entre saldo y cuenta (el retiro descuenta saldo y lo decide cumplimiento).

### 4.3 Variantes

| Variante | Reparto | Qué gana | Qué pierde |
|----------|---------|----------|------------|
| **A. Un solo equipo** | 14 personas con roles (desarrollo, operación, seguridad) y un solo ritmo de entrega | La más simple de coordinar entre equipos: no hay fronteras que acordar | 91 pares de coordinación dentro del equipo; las fuentes de cambio distintas (proveedores, reglamento) comparten una sola fila de trabajo |
| **B. Dos equipos de 7** | Producto (saldo, cuenta y cumplimiento) y plataforma (operación, seguridad y guardia) | Guardia con 7 personas, una semana de cada siete; una sola frontera | El equipo de producto mezcla las dos fuentes de cambio del caso |

### 4.4 Qué responde cada opción en las fases siguientes

El reparto alimenta dos preguntas del material, y la respuesta se da en la fase que corresponde, no aquí:

| Pregunta | Fase | Propuesta (3 equipos) | A (1 equipo) | B (2 equipos) |
|----------|------|-----------------------|--------------|---------------|
| ¿Hay equipos con ritmos de entrega distintos? (filtro de las sesiones 4 y 5) | 3, tarea 3.2 | Posible entre saldo e integraciones y cuenta y cumplimiento; hay que mostrarlo con cifra, y solo los proveedores la tienen [S11]. La certificación previa [F1] puede igualar los ritmos o separarlos, según qué cambio toque un elemento crítico | No: un solo ritmo | Solo entre producto y plataforma, y plataforma no entrega funcionalidad al jugador |
| Con la mitad del equipo (7 personas), ¿qué simplificarían primero? | 9 | Se juntan los dos equipos de producto | Sigue siendo un equipo | Queda el equipo de producto y la plataforma pasa a ser rol |

**Advertencia de método.** El reparto sale de lo que dice el caso, no del estilo que se quiera obtener. Si en la fase 3 el filtro de separación pide una cifra que este reparto no da, la respuesta es "no separa", no cambiar el reparto.

---

## 5. Qué cambió desde la entrega del Bloque 3

El 26 de noviembre de 2026 el equipo aplicó la retroalimentación del profesor en `bloque-3/correcciones-feedback/`. Los archivos de fase del Bloque 3 no se editaron; la plantilla y la presentación sí.

| Corrección | Qué corrige |
|------------|-------------|
| 1 · `01-linea-base-mas-simple.md` | La línea base es la más simple que funcionaría; cada opción incumple por su mecanismo y tiene una condición en la que cumpliría |
| 2 · `02-limite-de-la-base.md` | El límite de la base como rango (7.000 a 14.000/s); el tope de X1 como regla, 65 % del límite medido, con margen 1,3 que no depende del descuento sobre la prueba |
| 3 · `03-supuestos-sin-fuente.md` | Fuentes para la copia entre regiones (F43), las copias por operación (F24 → 4 copias, S46) y la mezcla y el ritmo de los juegos (F44, F45) |
| 4 · `04-inconsistencias.md` | 6.900/s en todo el drenaje; los dos volúmenes con nombre; tipos de estimación válidos (S49, S50) |
| 5 · `05-para-sustentar.md` | La pestaña "Para sustentar" sale de la presentación y queda como material de estudio |

**Cifras que cambian:**

| Cifra | Antes | Ahora | Corrección |
|-------|-------|-------|------------|
| Límite de la base | ~10.000/s (rango declarado pero no usado) | 10.000/s de diseño; resultados con 7.000, 10.000 y 14.000 | 2 |
| Margen sobre el pico | 3,3 | 3,3 (de 2,3 a 4,7) | 2 |
| Copias por operación en un cambio de servidor | 3, sin fuente | 4 [F24][S46] | 3 |
| Drenaje tras un cambio de servidor | 12,9 s / 13 s; ~39 s con 3 copias | 13,0 s; ~52 s con 4 copias | 3 y 4 |
| TAC-03 deja de alcanzar desde | ~7.600/s | ~7.100/s | 2 |
| Tope de ADR-05 | 7.500/s, margen 1,07 | 65 % del límite medido: 6.500/s, margen 1,3 | 2 |
| Jugadas rechazadas en X1 | 50 %, 27 M en 2 h | 57 %, 30,6 M en 2 h | 2 |
| Pérdida del sitio completo (ADR-02, "No resuelve") | ~3.000 operaciones | 3.000 a 15.000 [F43][S37] | 3 |
| Condición de revisión (a) de ADR-02 | pico > ~7.500/s | pico > 75 % del límite medido (~7.500/s) | 2 |

**Cifras nuevas del Bloque 3 corregido:** F43, F44, F45 y S46 a S50 (`bloque-3/correcciones-feedback/00-indice.md`).

**Lo que no cambia:** las opciones elegidas de ADR-01 a ADR-04 y sus tácticas; la conclusión "las tácticas compran garantías, no capacidad"; la respuesta a X1 (admitir hasta un tope y priorizar abonos, no más servidores).

**Texto para la plantilla (campo "Qué cambió desde la entrega 3 y por qué"):** se transcribe en la fase 11 desde esta sección, con una línea por corrección y las cifras de la tabla.

---

## 6. Ejercicios de clase

El equipo no llenó las hojas de las sesiones 1 a 7 (`bloque-4/00-plan-de-trabajo.md` §8, decisión 5). Sus preguntas se responden donde el plan las ubica:

| Hoja | Qué pregunta | Dónde se responde |
|------|--------------|-------------------|
| Sesiones 1 y 7 | Retrato del sistema por ejes | Fase 3, tarea 3.3 |
| Sesiones 4 y 5 | Módulos y filtro de separación por pieza | Fase 3, tarea 3.2, con el reparto de §4 |
| Sesión 4 | Modelo C4 | Fase 5 |
| Sesión 6 | Preguntar o avisar | Fase 7, tarea 7.5 |
| Sesión 7 | Revisión con la décima parte | Fase 9, tarea 9.2 |

---

## 7. Verificación de la fase

| Comprobación | Estado |
|--------------|--------|
| La tensión dominante es la misma del Bloque 3 | ✔ Copiada de `bloque-3/plantilla-entrega.md` §1 |
| Las cinco Decision coinciden con el Bloque 3 corregido | ✔ ADR-1 a ADR-4 de `plantilla-entrega.md` §5; ADR-5 de la corrección 2 §5 |
| Cada cifra del sizing coincide con el Bloque 3 corregido | ✔ 3.000, 4.000, 12.000, ~10.000 (7.000 a 14.000), 3,3 (2,5; 2,3 a 4,7), ~44.400, 6.500, 229 s, 57 %, 30,6 M y ~7.100 contra `plantilla-entrega.md` §4, §7 y §8 y `correcciones-feedback/00-indice.md` |
| Las cuentas cuadran | ✔ 10.000 ÷ 3.000 = 3,3; 10.000 ÷ 4.000 = 2,5; 7.000 ÷ 3.000 = 2,3; 14.000 ÷ 3.000 = 4,7; 0,65 × 10.000 = 6.500; 14 × 13 ÷ 2 = 91; 5 × 4 ÷ 2 = 10; 5 + 5 + 4 = 14 |
| Cada cifra tiene `F#` o `S#` | ✔ Las derivadas indican de cuáles salen |
| La única cifra nueva está registrada con su razón | ✔ S51 en §4.2; S51 no existía en el proyecto |
| Lo que cambió desde el Bloque 3 está declarado | ✔ §5, las cinco correcciones y las nueve cifras que cambian |
| No se nombran estilos ni tecnologías | ✔ Solo tácticas del catálogo, que entraron en el Bloque 3 |
| Ningún archivo del Bloque 3 se tocó | ✔ |

---

## 8. Punto de control (cerrado el 26 de noviembre de 2026)

**Decisiones del equipo:** se aprueban las dos propuestas. Las variantes quedan registradas.

| # | Decisión | Aprobado | Variantes |
|---|----------|----------|-----------|
| 1 | Reparto de las 14 personas (S51) | **Tres equipos por fuente de cambio**: saldo e integraciones (5), cuenta y cumplimiento (5), y plataforma, operación y seguridad (4) (§4.2) | A, un solo equipo de 14; B, dos equipos de 7 (§4.3) |
| 2 | Estado de ADR-05 | **Aceptado y vigente** para este bloque, sin escenario propio; entra a la arqueología como los otros cuatro (§2.2) | Tratarlo como borrador hasta que exista ESC-06 |

La fase 2 (arqueología) puede arrancar.
