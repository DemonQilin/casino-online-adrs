# Guion de sustentación del Bloque 4: el entregable

**Duración:** 10 minutos.
**Se proyecta:** `bloque-4/Casino-Andino-Bloque-4.html`.
**Fuente de las cifras:** `bloque-4/plantilla-entrega.md`, que es lo que lee el profesor y de donde saca las preguntas.
**Guion hermano:** `guion-sustentacion-c4.md`, otros 10 minutos con el visor C4. Las pestañas 5 · C4 y 6 · Dinámico se recorren allá; aquí solo se nombran.

## Cómo usar este guion

- **Se dice, no se lee.** En el Bloque 3 el profesor avisó: "Vamos a conversar sobre los números, no sobre el texto". El texto de cada bloque es una guía de lo que se dice, no un libreto.
- **Cualquier integrante recibe cualquier pregunta.** Lo dice el material del curso: la sustentación es por equipo y el docente pregunta desde la plantilla. El reparto de abajo es para exponer, no para responder.
- **Ritmo de referencia:** ~130 palabras por minuto. Cada bloque trae su tiempo; el total suma 10:00.
- **Cada bloque tiene la misma forma:** pestaña, qué señalar en pantalla, qué decir y la cuenta que el expositor debe poder rehacer en el tablero sin mirar.
- **"Qué cambió" va primero.** En el Bloque 2 el profesor abrió con esa pregunta. Si la hace aparte, el bloque 0 es la respuesta y el resto del guion se corre; si no la hace, se usa como apertura.
- **Identificadores.** La presentación dice `RES-05`; la plantilla, `R5`. Es la misma restricción. Al hablar se dice "R5".

## Resumen de tiempos

| # | Tiempo | Pestaña | Idea que tiene que quedar |
|---|--------|---------|---------------------------|
| 0 | 0:00–1:00 | 1 · Punto de partida | Qué cambió desde la entrega del Bloque 3 |
| 1 | 1:00–1:30 | 0 · Resumen | El estilo se deduce de las decisiones, no se escoge |
| 2 | 1:30–2:00 | 1 · Punto de partida | T2, cinco ADR, margen 3,3 y tres equipos |
| 3 | 2:00–3:30 | 2 · Arqueología | 21 restricciones; R5 y R13 explican casi todo |
| 4 | 3:30–4:30 | 3 · Matriz y retrato | Cada eje se lee de la matriz; dos frases sin presión |
| 5 | 4:30–5:45 | 4 · Estilo | Monolito modular; microservicios descartado con tres cifras |
| 6 | 5:45–6:30 | 7 · Código y datos | Las carpetas son el nivel 3 y una prueba lo verifica |
| 7 | 6:30–7:15 | 8 · Comunicación | Un log sin intermediario: no perder, no duplicar |
| 8 | 7:15–8:15 | 9 · ADR-06 | Umbrales en las dos direcciones: 75 % y 65 % |
| 9 | 8:15–9:20 | 10 · X1 y décima parte | X1 no cambia el estilo; la décima parte casi no devuelve nada |
| 10 | 9:20–10:00 | 11 · Punto débil | Contradice el mecanismo, no la medida |

---

## 0. Qué cambió (0:00–1:00)

**Pestaña:** 1 · Punto de partida, recuadros "Qué cambió desde la entrega del Bloque 3" y "Cifras que cambian". Si preguntan por las notas en los ADR, pestaña 9 · ADR-06, recuadro "Notas agregadas a los ADR del Bloque 3".

**Qué decir:**
Desde la entrega del Bloque 3 aplicamos sus cinco puntos. Uno: la línea base es la más simple que funcionaría. Dos: el límite de la base es un rango de 7.000 a 14.000 por segundo, y el tope de ADR-05 pasó de 7.500 fijo a una regla: el 65 % del límite medido, 6.500 con el de diseño, con margen 1,3. Tres: las copias por operación en un cambio de servidor pasaron de 3 sin fuente a 4, y el drenaje de ~39 a ~52 segundos. Cuatro: corregimos las inconsistencias. Cinco: quitamos la pestaña "Para sustentar". Las decisiones de ADR-01 a ADR-04 no cambiaron. Y el Bloque 4 agregó notas fechadas a ADR-02, ADR-03 y ADR-05, sin reescribirlos.

**Si piden el detalle:**

| Cifra | Antes | Ahora | Origen |
|-------|-------|-------|--------|
| Tope de ADR-05 | 7.500/s, margen 1,07 | 65 % del límite medido, 6.500/s, margen 1,3 | S48 |
| Copias por operación | 3, sin fuente | 4 (1 envío + 3 reintentos) | F24, S46 |
| Drenaje de un cambio de servidor | ~39 s | 13,0 s, ~52 s con 4 copias | F24, S46 |
| TAC-03 deja de alcanzar desde | ~7.600/s | ~7.100/s | corrección 2 |
| Jugadas rechazadas en X1 | 50 %, 27 M en 2 h | 57 %, 30,6 M en 2 h | S48 |
| Pérdida del sitio completo | ~3.000 | 3.000 a 15.000 | F43, S37 |

## 1. La tesis (1:00–1:30)

**Pestaña:** 0 · Resumen. **Señalar:** el título, la regla "Operaciones de saldo por segundo frente a los umbrales" y los recuadros "Lo que se elige", "Lo que se descarta" y "Lo que no resuelve".

**Qué decir:**
No escogimos un estilo: lo leímos de nuestras decisiones. Cada ADR del Bloque 3 se volvió una restricción, y las restricciones juntas dan esto: un monolito modular, desplegado como una imagen en varios procesos sobre una base, con el saldo en hexagonal y una capa anticorrupción por proveedor, que pregunta y espera en el camino del saldo y del retiro, y avisa desde la libreta a quienes llegan después.

## 2. Punto de partida (1:30–2:00)

**Pestaña:** 1 · Punto de partida. **Señalar:** "Cifras que vienen del sizing" y "Quiénes construyen y operan el sistema".

**Qué decir:**
Llega la tensión T2, sin cambios: no perder ninguna operación confirmada choca con responder en p99 ≤ 250 ms a ~3.000 por segundo. Llegan cinco ADR; ADR-05 sin escenario propio. El pico es 3.000 sobre un límite de ~10.000: margen 3,3. El siguiente cuello es la base única. Y lo construyen 14 personas en tres equipos, uno por fuente de cambio, con una guardia de 4.

**Cuenta:** 10.000 ÷ 3.000 = 3,3; en la ráfaga, 10.000 ÷ 4.000 = 2,5; con el rango, 7.000 ÷ 3.000 = 2,3 y 14.000 ÷ 3.000 = 4,7. Equipos: 5 + 5 + 4 = 14 [S51].

## 3. Arqueología (2:00–3:30)

**Pestaña:** 2 · Arqueología. **Señalar:** "Las 21 restricciones" (R5 y R13) y "Decisiones que no producen restricción".

**Qué decir:**
Sacamos 21 restricciones, todas en la forma "ya no puede, siempre debe", cada una con su eje: 7 de código, 3 de despliegue, 8 de comunicación y 3 de datos. Dos explican casi todo el estilo. R5, de ADR-03: el registro de identificadores y el saldo van en la misma base y cambian en el mismo paso indivisible; por eso hay 0 abonos duplicados, incluidos los ~90.000 reenvíos de un cambio de servidor. R13, de ADR-05: la admisión cuenta la tasa total que llega a la base, no la de cada servidor; si no, el tope de 6.500 no es un tope. Sobre el origen, con honestidad: R1 a R14 vienen de ADR y tácticas; R15 a R17, del reglamento; R18 y R19, del framework; R20 y R21, de la tecnología de la base. Por eso dejamos sin marcar el primer punto del autochequeo. Y cuatro decisiones no producen restricción, cada una con su razón: TAC-02 sola, las piezas en el mismo proceso, la prueba de capacidad y la clave fija con la lista de direcciones.

**Cuenta:** 7 + 3 + 8 + 3 = 21. Reenvíos: 3.000/s × 30 s = 90.000.

## 4. Matriz y retrato (3:30–4:30)

**Pestaña:** 3 · Matriz y retrato. **Señalar:** "Lectura por eje" y "Frases sin presión, dichas con honestidad".

**Qué decir:**
La matriz dice qué estilo empuja cada restricción. En código, R6, R8, R14, R19 y R20 empujan hexagonal en el saldo, y R7 una capa anticorrupción por proveedor. En despliegue, R5 pide una base y un despliegue para el saldo, y R13 un solo punto de admisión: el nombre "monolito modular" sale de leerlas juntas. En comunicación, R1 y R15 obligan a esperar; R4, R10 y R21 piden avisar. El retrato tiene tres frases, una por eje, cada una con su presión. Y decimos dos partes que no la tienen: la organización interna de cuenta y cumplimiento, que ninguna restricción fija, y que la inspección "avisa": R17 prohíbe los huecos, no obliga a esperar.

## 5. Estilo y alternativa descartada (4:30–5:45)

**Pestaña:** 4 · Estilo. **Señalar:** "La combinación, en una frase", "Qué lo descarta", "Lo que no lo descarta, dicho con honestidad" y "Umbral para elegirlo".

**Qué decir:**
Por eje: en código, hexagonal en saldo e integraciones, con una capa anticorrupción por proveedor; cuenta y cumplimiento, sin estilo impuesto. En despliegue, monolito modular: una imagen en cuatro procesos sobre una base. En comunicación, pregunta y espera en el camino del saldo y del retiro, y avisa fuera de él. El estilo tentador es microservicios: cinco proveedores con protocolo propio, tres equipos, X1 a 15.000 y una pista del Bloque 3 que habla de repartir. Lo descartan tres cifras: separar saldo y registro exige una saga en cada una de las ~3.000 operaciones por segundo; el siguiente cuello es la base, ~10.000, que no se mueve al partir la aplicación; y el tope de 6.500 necesita un solo conteo. Lo que no lo descarta es la latencia: un salto de red cabe en ~43 ms de 250. Lo elegiríamos si el pico sostenido que se decide atender supera el 75 % del límite medido, ~7.500 por segundo; ahí se separa primero el saldo, y la saga solo cuesta en los ≈ 0,17 depósitos y retiros por segundo.

**Cuenta:** la ráfaga es 4.000 ÷ 3.000 = 4/3 del pico; 10.000 ÷ 4/3 = 7.500 = 75 %. Depósitos y retiros: (12.000 + 3.000) ÷ 86.400 s = 0,17/s.

## 6. Código y datos (5:45–6:30)

**Pestaña:** 7 · Código y datos. **Señalar:** "Componente por componente con el nivel 3", "Regla de dependencias y cómo se verifica" y "Una base o varias".

**Qué decir:**
Las carpetas cuentan la misma historia que el nivel 3: cada uno de los 11 componentes tiene su carpeta o archivo. La regla de dependencias no la sostienen las carpetas, porque el framework conecta cualquier componente con cualquier otro (R18): la sostienen dos pruebas en cada integración, `verify()` de Spring Modulith para las fronteras de módulo y ArchUnit para los anillos. Si una falla, el cambio no llega al laboratorio. Hay una sola base con tres esquemas, saldo, cuenta y copia: R5 la obliga, y cuenta y cumplimiento mueve ≈ 0,17 operaciones por segundo, que no pagan una segunda base de tres servidores.

## 7. Comunicación (6:30–7:15)

**Pestaña:** 8 · Comunicación. **Señalar:** "Un log, sin intermediario: la libreta ya es el log" y "Las tres garantías de cada asincronía".

**Qué decir:**
Son doce interacciones: se pregunta donde se necesita la respuesta y se avisa donde no. La asincronía es un log, y la libreta ya lo es: la copia y el reporte la leen por posición. Descartamos el outbox, que llevaría de 6.000 a 12.000 escrituras por segundo en el componente que se satura primero, y un intermediario, que es una pieza crítica más para la guardia de 4. Para no perder, la posición se guarda después del acuse y solo se leen transacciones terminadas (R21). Para no duplicar, el número de libreta es clave única en el receptor. Lo que falla siempre va a pendientes tras 3 intentos, con alerta a la guardia.

**Cuenta:** 2 escrituras × 3.000/s = 6.000/s; con outbox, 4 × 3.000/s = 12.000/s, por encima del límite de ~10.000.

## 8. ADR-06 (7:15–8:15)

**Pestaña:** 9 · ADR-06. **Señalar:** "Decision", "Umbral para separar más", "Umbral para volver a juntar" y "Otras dos condiciones de revisión".

**Qué decir:**
ADR-06 no tiene escenario, como ADR-05: lo originan R1 a R21. Decision: usaremos un monolito modular, una imagen en cuatro procesos sobre una base de tres servidores, con un esquema por módulo y acceso solo por API, verificado en cada integración; el saldo en hexagonal; preguntaremos en el camino del saldo y avisaremos desde la libreta. Tiene umbrales en las dos direcciones. Para separar: pico sostenido sobre el 75 % del límite medido, ~7.500. Para volver a juntar: bajo el 65 %, 6.500, donde una base vuelve a atender la ráfaga. Los 10 puntos entre los dos evitan ir y venir con cada temporada. Hay dos condiciones más: más de ~13 cambios al año por el laboratorio llevaría a basada en servicios, y más de 2 consumidores de la libreta, a evaluar un intermediario.

**Cuenta:** 6.500 × 4/3 ≈ 8.667 < 10.000. Ritmo: 52 semanas ÷ 4 = 13 cambios al año; hoy, de 4 a 6. Con el límite pesimista (7.000/s): 5.250 y 4.550/s.

## 9. X1 y décima parte (8:15–9:20)

**Pestaña:** 10 · X1 y décima parte. **Señalar:** "¿Cambia el estilo? No, en ningún eje", "Lo primero que se separaría" y "Lo que se quita y lo que se conserva".

**Qué decir:**
Con X1 llegan 15.000 por segundo durante 2 horas. El estilo no cambia en ningún eje: la admisión ya está en su orden fijo, la base queda en 0,65, debajo del umbral de 75 %, y la libreta sigue con 2 consumidores. Lo primero que agregamos es un segundo servidor de aplicación con el mismo proceso, para pagar el costo de rechazar a tiempo; el tope se reparte en 3.250 por proceso. Si el negocio decidiera atender los 15.000, separaríamos primero la base del saldo, repartida por cuenta en 3 grupos: repartir cuentas, no servicios. Con la décima parte, ~300 por segundo, quitamos el segundo servidor y la pausa de la reconsulta. Conservamos los 2 de 3 en disco, el identificador en la misma transacción, el alterno, la firma y los cuatro procesos, porque un abono perdido es dinero a cualquier tasa.

**Cuenta:** sin tope, 15.000 ÷ 10.000 = 1,5; con tope, 6.500 ÷ 10.000 = 0,65; 6.500 ÷ 2 = 3.250; 15.000 ÷ 6.500 = 2,3 → 3 grupos. Décima: 10.000 ÷ 300 = 33 y 10.000 ÷ 400 = 25.

## 10. Punto débil (9:20–10:00)

**Pestaña:** 11 · Punto débil, recuadros "El punto débil: la pregunta que más tememos" y "Qué cifra o evidencia la respalda".

**Qué decir:**
La pregunta que más tememos: ADR-02 dice que la caída se detecta en 150 a 300 ms, y con la base elegida se declara en ~25 s. Nuestra respuesta: contradice el mecanismo, no la medida. La caída la declara el vencimiento de un candado de 20 s; la elección completa toma ≈ 28 s, dentro de los 30 que mide ESC-02, y no se pierde nada confirmado. Lo dejamos en una nota fechada en ADR-02, sin reescribirlo. Aunque tardara 60 s, el drenaje tomaría ~104 s, debajo de 300.

**Cuenta:** 20 + 5 + ~3 = 28 s ≤ 30 s [S52][S40]. A 60 s: 3.000 × 60 = 180.000; × 4 = 720.000; ÷ 6.900/s ≈ 104 s < 300 s.

---

## Si el tiempo aprieta

Cortar en este orden, sin tocar los bloques 0, 5, 8 (los umbrales) y 10:

1. Bloque 9: la décima parte (ahorra ~15 s).
2. Bloque 3: las cuatro decisiones que no producen restricción (ahorra ~15 s).
3. Bloque 8: las condiciones de revisión (b) y (c) (ahorra ~15 s).
4. Bloque 7: lo que falla siempre (ahorra ~10 s).

## Si preguntan por fuera del guion

Las respuestas están en `bloque-4/preguntas.md`. No se leen: se estudian antes.

| Pregunta probable | Sección |
|-------------------|---------|
| ¿Qué cambió desde el Bloque 3? ¿Cambiaron los ADR? | 1. Lo que llega del Bloque 3 |
| Esta caja, flecha o frase, ¿de qué decisión sale? | 2. ¿De dónde sale? |
| ¿Qué se gana con esto y qué atributo lo paga? | 3. ¿Para qué? |
| ¿Qué cifra los haría separar o volver a juntar? | 4. ¿Qué cifra lo cambiaría? |
| ¿Y con la mitad del equipo? ¿Y si el límite es 7.000? | 5. ¿Y si…? |
| ¿Cómo garantiza la base los 2 de 3? ¿Qué verifica los módulos? | 6. Cómo funciona |
| ¿Por qué esta flecha es punteada? ¿El nivel 3 coincide con las carpetas? | 7. Leer el C4 |
| ¿De dónde salen los 43 ms, los 28 s, los 52 s? | 8. Rehacer la cuenta |
| ¿El modelo no contradice al ADR-02? ¿De qué están menos seguros? | 9. El punto débil y lo que reconocemos |

## Reparto entre los integrantes

**Decisión del equipo.** Propuesta: bloques contiguos, para que cada uno sustente sus cuentas sin pasar la palabra a mitad de una idea.

| Integrante | Bloques | Tiempo |
|------------|---------|--------|
| A | 0, 1 y 2 | 2:00 |
| B | 3 y 4 | 2:30 |
| C | 5, 6 y 7 | 2:45 |
| D | 8, 9 y 10 | 2:45 |

Variante: si el mismo equipo expone también el C4, quien expone el nivel 2 en el otro guion toma aquí el bloque 6, porque las carpetas y la verificación son la misma historia.
