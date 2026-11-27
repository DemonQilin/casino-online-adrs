# Banco de preguntas del Bloque 3

Preguntas para preparar la sustentación del Bloque 3 de Casino Andino, agrupadas por la forma de entendimiento que ponen a prueba. Cada una trae su respuesta, la cuenta cuando hay números y dónde se ve en la entrega.

**Fuente de las cifras:** `bloque-3/plantilla-entrega.md` y `bloque-3/correcciones-feedback/`. Donde una fase y una corrección difieren, prevalece la corrección.

**Cómo usarlo.** Primero se intenta responder sin mirar; después se compara. Las respuestas se estudian y se rehacen, no se leen en la sustentación: el profesor avisó "Vamos a conversar sobre los números, no sobre el texto". Si alguien no puede rehacer una **Cuenta** en el tablero, esa es la parte que hay que estudiar.

## Índice

| # | Sección | Preguntas | Qué pone a prueba |
|---|---------|-----------|-------------------|
| 1 | [El negocio y el caso](#1-el-negocio-y-el-caso) | 8 | Entender el dominio sin hablar de tecnología |
| 2 | [Lo que llega del Bloque 2](#2-lo-que-llega-del-bloque-2) | 7 | La continuidad de la cadena y los cambios desde el Bloque 2 |
| 3 | [Cómo funciona](#3-cómo-funciona) | 14 | El mecanismo: qué componente, qué dato, en qué paso |
| 4 | [Rehacer la cuenta](#4-rehacer-la-cuenta) | 16 | Los números, de los jugadores a los límites |
| 5 | [Por qué esto y no lo otro](#5-por-qué-esto-y-no-lo-otro) | 10 | Defender cada decisión frente a sus opciones |
| 6 | [Y si cambia un supuesto](#6-y-si-cambia-un-supuesto) | 9 | Sensibilidad y hasta dónde llega cada conclusión |
| 7 | [De dónde sale cada cifra](#7-de-dónde-sale-cada-cifra) | 7 | Los tipos de cifra y su rastreo |
| 8 | [Lo que cambió con el feedback](#8-lo-que-cambió-con-el-feedback) | 9 | Las correcciones y lo que se aprendió |

**Convenciones.** `F#` es una referencia (fuente citable) y `S#` un supuesto con su razón. Los identificadores de pregunta (`NEG-01`, `NUM-07`…) son estables: si se agrega una pregunta, va al final de su sección.

---

## 1. El negocio y el caso

Entender qué hace el sistema y por qué importa, sin nombrar una sola táctica.

**NEG-01. ¿Qué es Casino Andino y qué hace el operador si no desarrolla juegos?**
Es un concesionario mediano de Coljuegos que ofrece solo juegos de casino: tragamonedas, ruleta, blackjack en vivo y un juego *crash*. Los juegos son de 5 proveedores externos certificados. El operador es dueño de la relación con el jugador y del dinero de su cuenta: cuentas, saldo, depósitos, retiros, riesgo de lavado y reporte al regulador.
**Dónde:** pestaña "1 · Punto de partida".

**NEG-02. ¿Cuál es la operación crítica y por qué esa?**
La operación de saldo que pide un proveedor de juego: descontar, abonar o revertir saldo en cada jugada. Es la de mayor volumen (~3.000/s en el pico) y cada una mueve dinero. Además, tres de los cuatro ADR (ADR-02, ADR-03 y ADR-04) agregan trabajo al mismo paso de escritura del saldo y comparten su presupuesto de 250 ms.
**Dónde:** pestaña "1 · Punto de partida", "Operación crítica".

**NEG-03. ¿Qué hace el proveedor si el operador tarda en responder?**
Espera ~3 s [S14]. Después da la operación por fallida y la revierte o la reenvía [F24]. Por eso las peticiones repetidas son parte normal de la operación y no un ataque: es el estímulo de ESC-03. También por eso los 3 s son el umbral en el que el jugador empieza a ver errores.

**NEG-04. ¿Qué exige el regulador que condiciona la arquitectura?**
Centro de datos Tier III, sistema alterno certificado con los cambios replicados de inmediato, sistema de inspección que recibe cada transacción, aviso a Coljuegos en ≤ 30 min ante una falla grave, que el jugador vea el resultado de su jugada incompleta al reconectarse y conservar el historial ≥ 6 meses [F1]. La línea base se construyó para cumplir esto con el menor número de piezas.

**NEG-05. ¿Por qué el laboratorio certificador entra en el costo de una táctica?**
Cada cambio crítico pasa por el laboratorio antes de operar, y cada validación tarda de 2 a 4 semanas [S10]. Por eso parte del costo de las tácticas se mide en recertificaciones: 5 piezas por proveedor que mantener (TAC-06), 5 claves que rotar (TAC-07) y tres servidores en lugar de uno (TAC-01).

**NEG-06. ¿Qué son las listas restrictivas y por qué hay que reconsultar 350.000 cuentas?**
Son listas de sanciones y de personas expuestas políticamente que el operador debe cruzar por su sistema antilavado (SARLAFT). Cambian varias veces al mes [S19], y cada cambio obliga a revisar todas las cuentas en ≤ 6 h. A una persona incluida en una lista ya recibida no se le puede pagar un retiro: es la medida de ESC-01.

**NEG-07. ¿Por qué ADR-01 se mide en otra dimensión?**
Porque vive en el camino del retiro, no en la operación de saldo. Su carga no son operaciones de saldo por segundo sino consultas por segundo de la reconsulta (16,2/s durante 6 h) y ~3.000 retiros al día. La plantilla prevé ese caso como "otra dimensión que importa", y la extensión X1 se aplica solo a la operación crítica.
**Cuenta:** 6 h × 3.600 s = 21.600 s; 350.000 ÷ 21.600 = 16,2 consultas/s.

**NEG-08. ¿Qué queda fuera del alcance y por qué importa decirlo?**
Las apuestas deportivas, los juegos propios, el póker entre jugadores, el bingo y las salas físicas. Como no hay juegos propios, el resultado de cada jugada lo decide el proveedor y el operador solo maneja el dinero. Por eso todas las tácticas protegen el saldo, el origen de las peticiones y los retiros, y ninguna toca la lógica del juego.

[↑ Volver al índice](#índice)

---

## 2. Lo que llega del Bloque 2

La continuidad de la cadena: qué se recibió, qué cambió y qué se mantuvo.

**B2-01. ¿Cuál es la tensión dominante y por qué esa?**
T2, Fiabilidad × Eficiencia de desempeño: garantizar que ninguna operación de saldo confirmada se pierda choca con responder en p99 ≤ 250 ms a ~3.000 operaciones/s, porque asegurar cada operación antes de confirmarla alarga la respuesta. Se eligió porque vive en la misma operación sobre la que se hace el sizing y es la que más se agrava con la carga. En contra: no incluye la Seguridad, el único atributo con 4 puntos.
**Dónde:** pestaña "0 · Resumen", "Tensión dominante".

**B2-02. ¿Por qué hay cuatro ADR y cuál nace de qué escenario?**
Hay un ADR por escenario crítico: su atributo dominante es alto y cumplirlo le cuesta a otro atributo alto. ADR-01 nace de E1 (Seguridad, paga Desempeño), ADR-02 de E2 (Fiabilidad, paga Desempeño), ADR-03 de E3 (Compatibilidad, paga Fiabilidad) y ADR-04 de E5 (Seguridad, paga Compatibilidad). ADR-04 nace de E5, no de E4.

**B2-03. ¿Por qué E4 no tiene ADR?**
Porque su costo cae en la Adecuación funcional, que con 2 puntos no está entre los atributos altos (el corte es 3). Aun así se revisó en la interacción de tácticas, porque una táctica de otro ADR podía empeorar su medida.

**B2-04. ¿Cómo quedó el reparto de 18 puntos?**
Seguridad 4, Fiabilidad 3, Compatibilidad 3, Desempeño 3, Adecuación funcional 2 y los otros tres atributos en 1. Cumple las reglas: suma exacta 18 y como máximo tres atributos en 4 o más (aquí, uno).
**Cuenta:** 4 + 3 + 3 + 3 + 2 + 1 + 1 + 1 = 18.

**B2-05. ¿Qué cambió en los puntajes y por qué el punto salió de Fiabilidad?**
El 13 de noviembre, por la retroalimentación de la exposición, Adecuación funcional subió de 1 a 2 y Fiabilidad bajó de 4 a 3. El operador calcula reglas que exige el reglamento (saldo nunca negativo, límites de depósito, autoexclusión, plazo del retiro, reglas fiscales). El punto salió de Fiabilidad porque el saldo nunca negativo estaba atribuido entero a ella. Fiabilidad sigue siendo alta (3), así que no cambian los escenarios críticos.

**B2-06. ¿Qué es S44 y por qué se agregó?**
Hasta el 30 % de los 2.400 jugadores de una ronda de *crash* se retira en el mismo segundo: 720 retiros. La cifra ya estaba en la ficha y en ESC-04, pero sin un supuesto que la definiera. No cambió ninguna medida.
**Cuenta:** 0,30 × 2.400 = 720.

**B2-07. ¿Qué no cambió desde el Bloque 2?**
Ninguna medida de un escenario, el texto de los cinco escenarios y de los cuatro ADR, las tensiones críticas y los cuatro atributos altos. Los ADR pasaron de Propuesto a Aceptado sin reescribirse: el Bloque 2 recibió una nota fechada. Lo nuevo en las reglas es que las tácticas se nombran con el catálogo del curso.

[↑ Volver al índice](#índice)

---

## 3. Cómo funciona

El mecanismo técnico: qué componente actúa, sobre qué dato y en qué paso de la operación.

**MEC-01. Recorre la línea base paso a paso.**
(1) El proveedor envía la petición con su protocolo y su identificador. (2) Llega cifrada por la red pública. (3) La entrada descarta direcciones no registradas. (4) El servidor de aplicación compara la clave fija, interpreta el protocolo y busca el identificador en el historial. (5) La base, en una transacción, comprueba el saldo, lo cambia y anota la operación. (6) Responde al proveedor. (7) Después copia al alterno y (8) extrae para Coljuegos. Los pasos 1 a 6 consumen los 250 ms.
**Dónde:** pestaña "2 · Línea base", "Operación de saldo, en orden".

**MEC-02. Si hay sistema alterno, ¿por qué la línea base pierde operaciones?**
Porque responde al proveedor en cuanto la escritura queda en el disco local, y la copia al alterno ocurre segundos después. Si el servidor cae en ese intervalo, lo confirmado y no copiado se pierde: el proveedor cree que se aplicó y el operador no lo tiene.

**MEC-03. ¿Cómo funciona la Redundancia activa de ADR-02 (TAC-01)?**
El sitio principal pasa de 1 a 3 servidores de base de datos. Cada transacción de saldo se anota en orden en una libreta de solo agregar que reciben los tres, y el servidor que atiende responde cuando al menos 2 de 3 la grabaron en disco. El saldo se calcula desde esa libreta, y el alterno sigue recibiendo la copia leyéndola.
**Dónde:** pestaña "5 · Tácticas", TAC-01.

**MEC-04. ¿Por qué tres servidores y no dos?**
Porque la confirmación es por mayoría. Con tres, la mayoría es 2 y el sistema tolera la caída de uno sin perder lo confirmado ni detenerse. Con dos, la mayoría serían los dos: cualquier caída detiene la confirmación. La tolerancia queda en 1 servidor de 3.

**MEC-05. ¿Qué hace el Latido (TAC-02) y por qué un intervalo aleatorio?**
El servidor que atiende envía una señal a los otros dos varias veces por segundo. Si un servidor deja de recibirla durante un intervalo de 150 a 300 ms, declara caído al que atendía. Ese intervalo es el que recomienda la referencia del algoritmo de consenso por mayoría [F40]; que sea aleatorio evita que los dos que quedan se postulen a la vez.

**MEC-06. ¿Qué pasa con las operaciones en curso durante la Reconfiguración (TAC-03)?**
Las que no alcanzaron a confirmarse no tienen efecto. El proveedor no recibe respuesta, así que revierte los descuentos y reenvía los abonos [F24]. En 30 s de cambio son hasta ~90.000 operaciones; sus repeticiones las absorbe TAC-04 sin abonar dos veces.

**MEC-07. ¿Cómo evita TAC-04 un doble abono si dos copias llegan a la vez?**
El registro de identificadores tiene clave única proveedor + jugador + identificador, y la clave se inserta en la misma transacción que cambia el saldo. Dos transacciones no pueden insertar la misma clave: la segunda falla, no toca el saldo y devuelve la respuesta guardada. No depende de la carga ni del momento en que llegan las copias.

**MEC-08. ¿Por qué la clave incluye al jugador?**
Porque en algunos protocolos el identificador de transacción es único solo por jugador [F26]. Sin el jugador en la clave, dos jugadores con el mismo identificador se confundirían y uno recibiría la respuesta del otro.

**MEC-09. ¿Qué compara Validar entradas (TAC-05)?**
Cuando la clave ya existe, compara un resumen de 32 bytes con el tipo y el monto de la petición guardada y de la nueva. Si son iguales, devuelve la respuesta guardada. Si difieren, rechaza sin tocar el saldo y deja un evento de alerta. Basta con tipo y monto porque son lo único que fija el efecto sobre el saldo [S49].

**MEC-10. ¿Qué hace la pieza por proveedor (TAC-06) y qué no hace?**
Cada una de las 5 piezas recibe el protocolo de su proveedor y entrega a la interfaz de saldo una petición común: proveedor, jugador, identificador, tipo, monto y resultado de la verificación de origen. Corre en el mismo proceso, sin salto de red (< 0,1 ms). No guarda memoria de repetidos: eso es TAC-04. La comparten ADR-03 y ADR-04.

**MEC-11. ¿Por qué la firma detecta el monto modificado y la clave fija no?**
La clave fija autentica quién envía, no qué envía: una copia legítima con el monto cambiado trae la misma clave y sale de la dirección correcta. La firma (TAC-07) se calcula sobre el contenido con el esquema y la clave de cada proveedor: si cambia el monto, la firma deja de corresponder. Por eso la batería pasa de 2 de 3 tipos a 3 de 3.

**MEC-12. ¿Cómo alerta Informar a los actores (TAC-08) sin inundar al equipo de seguridad?**
Cada rechazo de firma (TAC-07) o de datos distintos (TAC-05) deja un evento con el origen, el proveedor que dice ser y el motivo. Un proceso aparte los agrupa por origen en ventanas de 1 minuto: el primero abre un incidente y alerta; los siguientes del mismo origen se suman a ese incidente [S43].

**MEC-13. ¿Cómo funciona la lista vigente de ADR-01 (TAC-09) y qué pasa mientras carga?**
Cuando llega la actualización del proveedor, la lista completa se carga en la memoria del servidor de aplicación, indexada por documento. Solo reemplaza a la anterior cuando termina de cargarse; desde ahí cada retiro se evalúa contra la lista nueva, haya terminado o no la reconsulta. Mientras carga (≤ 1 min) los retiros esperan: fallo cerrado. Son ~2 retiros por actualización.
**Cuenta:** 3.000 retiros ÷ 24 h = 125 por hora; 125 ÷ 60 ≈ 2 por minuto.

**MEC-14. Si la reconsulta ya no le pregunta al proveedor, ¿para qué limitarla a 50 cuentas/s (TAC-10)?**
Porque sin tope leería tan rápido como responda la base: tomaría toda la capacidad libre (7.000 lecturas/s) y llevaría su uso de 0,30 a ~1,0, compitiendo con el saldo. Con 50/s suma solo +0,01 y aun así termina en ~1,9 h, dentro de las 6 h.
**Cuenta:** (50 + 50) ÷ 10.000 = 0,01; 350.000 ÷ 50 = 7.000 s = 1,94 h.

[↑ Volver al índice](#índice)

---

## 4. Rehacer la cuenta

Los números de punta a punta. Cada respuesta es una cuenta que debe poder hacerse en el tablero.

**NUM-01. ¿De dónde salen las ~3.000 operaciones de saldo por segundo?**
De la mezcla de juegos y el ritmo de cada uno, con 2 operaciones por jugada (un descuento y un abono) [S5][S6].
**Cuenta:** tragamonedas 6.600 ÷ 5 s × 2 = 2.640; ruleta 1.800 ÷ 30 s × 2 = 120; *crash* 2.400 ÷ 25 s × 2 = 192; blackjack 1.200 ÷ 60 s × 2 = 40. Total 2.992 ≈ 3.000/s.

**NUM-02. ¿De dónde salen los 12.000 jugadores conectados?**
De la ley de Little: llegadas por segundo × duración de la sesión.
**Cuenta:** 36.000 activos al día × 2,4 del día pico = 86.400; × 18,5 % en la hora pico ≈ 16.000 llegadas/h = 4,44/s; × 2.700 s (45 min) = 12.000.

**NUM-03. ¿Cuántas veces el promedio es el pico?**
Unas 11 veces. Por eso se dimensiona con el pico y no con el promedio.
**Cuenta:** 24 M operaciones al día ÷ 86.400 s ≈ 280/s; 3.000 ÷ 280 ≈ 11.

**NUM-04. ¿Qué uso tiene la base en el pico?**
0,30 sostenido y 0,40 en la ráfaga. No se satura.
**Cuenta:** 3.000 ÷ 10.000 = 0,30; 4.000 ÷ 10.000 = 0,40.

**NUM-05. ¿Hasta cuántos jugadores aguanta la línea base?**
~40.000 jugadores, 3,3 veces el pico; ~30.000 si la ráfaga también debe caber.
**Cuenta:** 10.000 ÷ 0,249 = 40.160; 40.000 ÷ 12.000 = 3,3. Ráfaga: 10.000 ÷ (4.000 ÷ 3.000) = 7.500/s; 7.500 ÷ 0,249 ≈ 30.000.

**NUM-06. ¿Por qué la reconsulta tarda 19,4 h en la línea base?**
Porque va al ritmo del proveedor de listas, que admite 5 consultas/s [F37], y para terminar en 6 h necesitaría 16,2/s: uso 3,24. Con ese ritmo, la línea base cumple las 6 h solo hasta 108.000 cuentas.
**Cuenta:** 350.000 ÷ 21.600 s = 16,2/s; 16,2 ÷ 5 = 3,24; 350.000 ÷ 5 = 70.000 s = 19,4 h; 5 × 21.600 = 108.000 cuentas.

**NUM-07. ¿Cuántas operaciones confirmadas se pierden si cae el servidor en la línea base?**
De 3.000 a 15.000: el atraso de la copia por la tasa. 1 s es el extremo optimista [F43] y 5 s el pesimista [S37].
**Cuenta:** 1 s × 3.000/s = 3.000; 5 s × 3.000/s = 15.000; en la ráfaga, 1 s × 4.000/s = 4.000.

**NUM-08. ¿Cuánto cuesta ADR-02?**
~USD 24.000 al año por 2 servidores más, ~COP 96 M, el 1,3 % del presupuesto de tecnología. Además, +~1 ms por operación y ~17 Mbit/s de red interna.
**Cuenta:** 2 × USD 1.002 × 12 = USD 24.048 [F41]; × COP 4.000 [S9] ≈ COP 96 M; 96 ÷ 7.300 = 1,3 %. Red: 3.000/s × 350 bytes × 2 copias = 2,1 MB/s ≈ 17 Mbit/s.

**NUM-09. ¿En cuánto se restablece el saldo con ADR-02 y qué margen deja?**
En ≤ 30 s frente a ≤ 15 min de la medida: margen de 30 veces.
**Cuenta:** detección ≤ 0,3 s + elección < 1 s [F40] + reconexión, ≤ 30 s en total [S40]; 15 min ÷ 0,5 min = 30.

**NUM-10. ¿Cuánto tarda en volver a p99 ≤ 250 ms después de un cambio de servidor?**
13,0 s si cada operación llega una vez y ~52 s si llega 4 veces, frente a 300 s de la medida (5 min): margen 5,8.
**Cuenta:** 3.000/s × 30 s = 90.000 sin respuesta. Capacidad libre: 10.000 − 3.000 − 100 de la reconsulta = 6.900/s. 90.000 ÷ 6.900 = 13,0 s; 90.000 × 4 ÷ 6.900 = 52 s; 300 ÷ 52 = 5,8.

**NUM-11. ¿Desde qué tasa se rompe la Reconfiguración (TAC-03)?**
Desde ~7.100 operaciones/s: por encima, un cambio de servidor ya no se drena en 5 min.
**Cuenta:** cola = 30 s × 4 copias × R = 120 R; capacidad libre = 9.900 − R (la reconsulta usa 100/s). 120 R ÷ (9.900 − R) ≤ 300 → 120 R ≤ 2.970.000 − 300 R → R ≤ 7.071.

**NUM-12. ¿Qué tope de admisión propone ADR-05 y qué margen deja?**
El 65 % del límite medido: 6.500/s con el de diseño. Un cambio de servidor drena en 229 s, margen 1,3.
**Cuenta:** 0,65 × 10.000 = 6.500; 30 × 4 × 6.500 ÷ (9.900 − 6.500) = 780.000 ÷ 3.400 = 229 s; 300 ÷ 229 = 1,3.

**NUM-13. ¿Cuántas jugadas se rechazan en X1?**
El 57 %: 30,6 M de jugadas en las 2 horas.
**Cuenta:** llegan 15.000 ÷ 2 = 7.500 jugadas/s; se admiten 6.500 ÷ 2 = 3.250; se rechazan 4.250 ÷ 7.500 = 57 %; 4.250 × 7.200 s = 30,6 M.

**NUM-14. ¿Cuánto cuesta verificar la firma de cada petición?**
0,045 ms por petición: 0,8 % del servidor de aplicación en el pico, y cabe 400 veces en el presupuesto de 20 ms.
**Cuenta:** 1 ÷ 22.220 verificaciones/s = 0,045 ms [F36]; 3.000/s × 0,045 ms = 135 ms por segundo = 0,135 núcleos; 0,135 ÷ 16 = 0,8 %; 20 ÷ 0,05 = 400.

**NUM-15. ¿Por qué el margen de volumen es 1,8 y no 3,3?**
El 3,3 es de tasa. El de volumen mide los datos: con el registro de ADR-03 la base llega a 1,4 TB, y el descuento de S36 se calculó para hasta 2,5 TB. Equivale a ~43 M de operaciones al día.
**Cuenta:** registro 24 M × 122 días ≈ 3.000 M × ~100 bytes = ~300 GB; 1,1 TB de historial + 0,3 TB = 1,4 TB; 2,5 ÷ 1,4 = 1,8; 24 M × 1,8 ≈ 43 M al día.

**NUM-16. ¿Cuántas cuentas aguanta la reconsulta con las tácticas de ADR-01?**
1.080.000 cuentas en 6 h, 3,1 veces las de hoy. La reconsulta de hoy tarda ~1,9 h.
**Cuenta:** 50/s × 21.600 s = 1.080.000; 1.080.000 ÷ 350.000 = 3,1; 350.000 ÷ 50 = 7.000 s = 1,94 h.

[↑ Volver al índice](#índice)

---

## 5. Por qué esto y no lo otro

Defender cada decisión frente a las opciones que se descartaron, con la medida del escenario como criterio.

**DEC-01. En ADR-02, ¿por qué no confirmar en dos sitios (opción A)?**
A cumple la pérdida cero y la latencia (~10 ms de ida y vuelta [F39][S38]), pero incumple la disponibilidad. Con un solo enlace al 99,9 % [S39] hay 43,2 min al mes sin enlace, exactamente el margen de 99,9 % del juego y el saldo [S13]. En esos minutos se detiene el juego o se vuelve a la línea base.
**Cuenta:** 0,001 × 43.200 min = 43,2 min.

**DEC-02. En ADR-02, ¿por qué no grabar local y copiar después (opción B)?**
Es la línea base: confirma antes de que exista una segunda copia y pierde de 3.000 a 15.000 operaciones, y restablece a mano en 10 a 30 min [S40] frente a ≤ 15 min. No existe una versión de B que cumpla: con atraso cero, B se convierte en A o en C.

**DEC-03. En ADR-01, ¿por qué la lista propia (C) y no las otras dos?**
A (retener hasta terminar la reconsulta) deja esperando el retiro hasta ~19,4 h y retiene ~2.430 retiros por reconsulta. B (consultar al proveedor en cada retiro) choca con un proveedor que ya está en uso 3,24 por la reconsulta, y con fallo cerrado una caída suya detiene todos los retiros. C evalúa en ≤ 10 ms sin depender de un tercero.

**DEC-04. En ADR-03, ¿por qué B con la traducción de C?**
A (buscar en el historial) falla cuando dos copias se solapan: las dos pasan la búsqueda antes de que alguna quede grabada. C filtra repetidos con una memoria de 24 h que no ve una reversión reenviada días después, dentro de los 4 meses de conciliación [F24], y que se borra si el traductor cae. Se toma B para garantizar 0 duplicados, y de C solo la traducción del protocolo.

**DEC-05. En ADR-04, ¿por qué la firma por proveedor (B) y no un esquema único (C)?**
A deja pasar la copia con el monto modificado (~67 % de la batería). C exige que los 5 proveedores adopten el esquema del operador, y cada uno trae el suyo y no acepta cambiarlo [S29]: quizá ninguno lo aceptaría. Además, un certificado vencido cortaría a un proveedor completo.

**DEC-06. ¿Por qué no simplemente más servidores?**
Porque el servidor de aplicación se multiplica sin tocar ningún ADR, pero la base no: todas las escrituras del saldo pasan por el servidor que atiende. Los otros dos de TAC-01 reciben la libreta sin sumar capacidad de escritura. Comprar servidores resuelve el ~14.200/s del servidor de aplicación y deja el ~10.000/s de la base donde está.

**DEC-07. ¿Por qué las tácticas no suben el límite del sistema?**
Porque compran garantías, no capacidad. TAC-01 no lo mueve: la prueba de referencia ya confirmaba cada transacción tras recibirla una réplica [F34], y la espera suma ~1 ms. TAC-04 agrega una inserción, pero la transacción sigue haciendo menos trabajo que la de la prueba [F35]. TAC-07 gasta CPU del servidor de aplicación, no de la base. El límite queda en ~10.000/s.

**DEC-08. ¿Por qué X1 lleva a un ADR nuevo y no a reemplazar ADR-02?**
ADR-02 sigue resolviendo la caída de un servidor; X1 dispara su condición de revisión (a) pero no la invalida. La respuesta a X1 es otra decisión: qué admitir bajo sobrecarga. Lo que el equipo reconoce: ADR-05 sacrifica Adecuación funcional (2 puntos), así que por el criterio propio del Bloque 2 no sería un escenario crítico; se declara como ADR nuevo sin formalizarlo.

**DEC-09. En X1, ¿por qué rechazar descuentos y seguir aceptando abonos?**
Cada descuento admitido crea la obligación de un abono. Rechazar descuentos nuevos acota la carga futura y anula jugadas que todavía no empezaron; seguir aceptando abonos y reversiones evita dejar premios sin pagar. Es la táctica Priorizar eventos, junto con Limitar la tasa de eventos para el tope.

**DEC-10. ¿Qué atributo paga cada ADR?**
ADR-01: Mantenibilidad (dos procesos coherentes) y Desempeño (~500 MB de memoria, reconsulta más lenta). ADR-02: Desempeño (recursos, +1 ms) y Mantenibilidad (tres servidores que recertificar). ADR-03: Desempeño (~300 GB, +3.000 inserciones/s), Compatibilidad (rechazos si un proveedor reutiliza identificadores) y Mantenibilidad (5 piezas). ADR-04: Mantenibilidad (claves y validaciones) y, en mínima parte, Desempeño.

[↑ Volver al índice](#índice)

---

## 6. Y si cambia un supuesto

Hasta dónde llega cada conclusión cuando un número resulta distinto.

**SEN-01. ¿Y si la base no rinde 10.000/s sino 7.000 o 14.000?**
La base sigue sin saturarse en el pico: el margen va de 2,3 a 4,7, y para saturarla el descuento sobre la prueba tendría que ser de −79 %. Lo que cambia es cuál componente se satura primero: con 14.000/s sería el servidor de aplicación (~44.400 jugadores), que se resuelve comprando otro.
**Cuenta:** 7.000 ÷ 3.000 = 2,3; 14.000 ÷ 3.000 = 4,7; 3.000 ÷ 14.046 = 0,21 → −79 %.

**SEN-02. ¿Y si la copia al alterno se atrasa más de 1 s?**
Con 5 s se pierden 15.000 operaciones en la línea base. La decisión de ADR-02 no depende del valor: la medida es 0 y cualquier atraso mayor que cero incumple. Sí importa para la pérdida del sitio completo, que ADR-02 no resuelve; por eso su condición de revisión (c) es un atraso de más de 5 s.

**SEN-03. ¿Y si los jugadores giran más rápido o hay más en tragamonedas?**
Las tragamonedas ponen el 88 % de la carga. Con un giro cada 2,5 s (el mínimo legal en el Reino Unido [F44]) la tasa sube a ~5.600/s; con el 84 % de jugadores en tragamonedas [F45], a ~4.200/s. Con cualquiera de los dos la base sigue sin saturarse, aun con el límite pesimista; solo los dos juntos y el límite pesimista la saturan.
**Cuenta:** 2.640 ÷ 2.992 = 88 %; 8.189 ÷ 7.000 = 1,17.

**SEN-04. ¿Y si el proveedor de listas solo admite 1 consulta/s?**
En la línea base la reconsulta tardaría ~97 h y superaría el máximo legal de 72 h para pagar un retiro. Con las tácticas de ADR-01 no cambia nada, porque la reconsulta ya no le pregunta al proveedor.
**Cuenta:** 350.000 ÷ 1 = 350.000 s ÷ 3.600 = 97 h.

**SEN-05. ¿Y si un proveedor no firma el contenido de sus peticiones?**
Para él la copia con el monto modificado pasaría, y la batería no llegaría al 100 %. Por eso la Decision de ADR-04 dice que no se integra un proveedor que no firme, y eso es su condición de revisión (a). La medida depende de S42 (a): que los 5 firmen, como lo hacen las dos integraciones documentadas [F24][F26].

**SEN-06. ¿Cuántas copias por operación aguanta un cambio de servidor?**
Hasta 23 a la carga del pico. Con las 4 documentadas sobra margen; el problema aparece al subir la tasa (NUM-11).
**Cuenta:** 90.000 × k ÷ 6.900 ≤ 300 → k ≤ 23.

**SEN-07. ¿Y si cae un segundo servidor o el sitio completo?**
Con dos caídos queda 1 de 3, no hay mayoría y el juego se detiene: ADR-02 tolera una sola falla hasta que se reponga el servidor. Si cae el sitio completo, el alterno recibe la copia con atraso y quedan de 3.000 a 15.000 operaciones en riesgo. Las dos cosas están en el "No resuelve" de ADR-02.

**SEN-08. ¿Y si X1 se lee como 60.000 jugadores y no como 12.000?**
El enunciado dice que el resto del perfil se mantiene; con 12.000 jugadores, cada uno haría 1,25 operaciones/s, tres veces más que el juego más rápido. La lectura coherente es que lleguen ~60.000 jugadores. Se eligió la literal porque es lo que dice el enunciado, y la otra se muestra al lado.
**Cuenta:** 15.000 ÷ 12.000 = 1,25/s; tragamonedas 2 ÷ 5 s = 0,4/s; 1,25 ÷ 0,4 ≈ 3; 15.000 ÷ 0,249 ≈ 60.000.

**SEN-09. ¿Qué obliga a revisar cada decisión?**
ADR-01: más de ~1.000.000 de cuentas, una lista de más de 1 M de registros o que tarde más de 1 min en cargar, o que el proveedor deje de entregar la lista completa. ADR-02: pico > 75 % del límite medido, más de 20 cambios de servidor al mes o atraso de copia > 5 s. ADR-03: datos > 2,5 TB o > ~43 M operaciones al día, más de 240 rechazos legítimos al día, o un proveedor que reutilice identificadores. ADR-04: un proveedor que no firme, más de 240 rechazos legítimos al día o una verificación > 20 ms.

[↑ Volver al índice](#índice)

---

## 7. De dónde sale cada cifra

Los tipos de cifra y cómo se rastrea cada número hasta su origen.

**ORI-01. ¿Qué es un dato, un supuesto y una referencia?**
"Dato" son solo las definiciones del caso: 5 proveedores, 4 tipos de juego, 5 medios de pago, año 3. Una referencia (`F#`) tiene una fuente citable. Un supuesto (`S#`) es una cifra propia con su razón escrita.

**ORI-02. ¿Qué tipo tiene una cifra derivada?**
El de su insumo más débil. Las 3.000 operaciones/s salen de 12.000 conectados [S4] × 0,249 por jugador [S5][S6]: son supuesto. El límite de 10.000/s parte de una referencia [F34] con un descuento propio [S36]: es supuesto sobre referencia.

**ORI-03. ¿De dónde sale el límite de 10.000/s?**
De una prueba pública con carga tipo TPC-B en un servidor de 16 núcleos y 128 GB con 500 GB de datos: 14.046 transacciones/s [F34][F35]. Se le resta un 30 % porque los datos son 2,2 veces más grandes y la búsqueda del identificador y las lecturas de fondo usan la misma base [S36]. Como el descuento no se midió, todo se comprueba también con 7.000 y 14.000.
**Cuenta:** 14.046 × 0,7 = 9.832 ≈ 10.000.

**ORI-04. ¿De dónde sale el atraso de 1 a 5 s de la copia?**
1 s viene de una referencia: una copia asíncrona entre regiones llega "típicamente en menos de un segundo" con infraestructura dedicada [F43]. 5 s es el supuesto pesimista [S37]: la línea base copia con un proceso que lee lo ya confirmado, más lento.

**ORI-05. ¿De dónde salen las 4 copias por operación?**
De la documentación de la billetera de un integrador de juegos [F24]: 3 reintentos después de una falla de red, es decir, 1 envío + 3 reintentos. Es supuesto (S46) porque documenta a un solo integrador y el caso tiene 5 proveedores. La cuenta supone que las 4 llegan después del cambio: es una cota pesimista.

**ORI-06. ¿Por qué "razonamiento sobre el mecanismo" no es un tipo de cifra?**
Porque es una forma de estimar, no un origen. La premisa de la que parte el razonamiento se escribe como supuesto: S49 (el efecto sobre el saldo lo fijan solo el tipo y el monto) para TAC-05, y S50 (un proveedor nuevo usa las mismas tres operaciones) para TAC-06.

**ORI-07. ¿Qué tan confiable es el límite de 5 consultas/s del proveedor de listas?**
Es una referencia débil [F37]: lo dijo el personal técnico del proveedor en su foro de desarrolladores, no en la documentación formal, y otra respuesta del mismo foro dice 1/s. Por eso está entre los tres números de los que el equipo reconoce estar menos seguro (SEN-04).

[↑ Volver al índice](#índice)

---

## 8. Lo que cambió con el feedback

Las correcciones a los cinco puntos del profesor y lo que dejan aprendido.

**FBK-01. ¿Qué reconoció el profesor como lo más fuerte de la entrega?**
La conclusión "las tácticas compran garantías, no capacidad", sostenida por los números; la cadena sin saltos de jugadores a operaciones; que cada límite tenga fuente; buscar el límite en otra dimensión (el proveedor de listas) cuando la base no se saturaba; la matriz táctica × escenario y la interacción I1; y la respuesta a X1 con control de admisión y no con más servidores.

**FBK-02. Punto 1: ¿la línea base se armó para perder?**
No. Es la opción con menos piezas que cumple el reglamento y opera; se comparó después con la medida, y si cumpliera, la táctica sobraría. Cada opción incumple por su mecanismo y tiene una condición en la que cumpliría: ADR-03 A mientras las copias no se solapen; ADR-01 A con una sola reconsulta al mes. Se retiró la frase que decía que debían incumplir.
**Cuenta:** 19,4 h ÷ 720 h = 2,7 % < 5 %; con dos reconsultas, 38,8 ÷ 720 = 5,4 %, ya incumple.

**FBK-03. Punto 2: ¿qué se hizo con el límite que dependía de un descuento propio?**
Se da como rango de 7.000 a 14.000, con 10.000 de diseño, y cada conclusión se comprueba con los tres valores. El tope de X1 dejó de ser un número (7.500/s, margen 1,07) y pasó a ser una regla: el 65 % del límite medido, que drena en ~230 s con cualquier límite. El margen 1,3 ya no depende del descuento. Se agregó medir el límite con una prueba de capacidad antes de operar.
**Cuenta:** 30 × 4 × 4.550 ÷ (6.900 − 4.550) = 232 s; 30 × 4 × 9.100 ÷ (13.900 − 9.100) = 228 s.

**FBK-04. ¿Por qué el 65 % y no otro porcentaje?**
Es la fracción redonda más alta que deja un margen de al menos 1,3 con 4 copias. Con el 70 % el margen baja a 1,04; con el 60 % sube a 1,6, pero se rechazan más jugadas. El tope máximo teórico (7.071) cumple con margen 1,0, y usarlo repetiría el error que señaló el profesor.

**FBK-05. Punto 3: ¿qué fuentes se agregaron para los supuestos?**
F43 para el atraso de la copia (1 s como extremo optimista, 5 s como S37). La parte de F24 sobre reintentos, que no se había leído: 4 copias por operación y no 3 (S46). F44 (2,5 s entre giros) y F45 (84 % del ingreso en tragamonedas) para contrastar la mezcla y el ritmo, con sensibilidad (SEN-03).

**FBK-06. Punto 4: ¿cuáles eran las inconsistencias?**
(1) El drenaje usaba 6.900/s en una sección y 7.000/s en otra: queda 6.900/s, porque descuenta los 100/s de la reconsulta. (2) ~4.400 M y ~3.000 M parecían la misma cifra: son el historial de 6 meses y el registro de identificadores de 4 meses, y ahora cada una lleva su nombre. (3) "Razonamiento sobre el mecanismo" no es un tipo: pasa a supuesto con S49 y S50. La sección 11 de la plantilla ahora las lista.

**FBK-07. Punto 5: ¿qué pasó con la pestaña "Para sustentar"?**
Se quitó de la presentación. Su contenido quedó como material de estudio del equipo, con una cuenta para rehacer en cada respuesta, porque el profesor quiere conversar sobre los números y no sobre un texto preparado.

**FBK-08. ¿Qué cifras cambiaron y qué no?**
Cambiaron: copias por operación, de 3 a 4; drenaje, de ~39 s a ~52 s; TAC-03 se rompe desde ~7.100/s y no desde ~7.600; tope de X1, de 7.500/s a 6.500/s, con margen de 1,07 a 1,3; jugadas rechazadas, de 50 % a 57 %; pérdida del sitio completo, de ~3.000 a 3.000–15.000. No cambiaron las opciones elegidas de ADR-01 a ADR-04, sus tácticas, la conclusión, la matriz, I1 ni la respuesta a X1.

**FBK-09. ¿Qué aprendió el equipo de las correcciones?**
*Respuesta propuesta; cada integrante debería decirla con sus palabras.* Que un margen solo vale tanto como el número sobre el que se calcula: si ese número no se midió, hay que dar el rango y mostrar qué conclusión cambia con él. Y que leer completa una fuente ya citada puede mover una decisión: los reintentos de F24 obligaron a bajar el tope de X1.

[↑ Volver al índice](#índice)
