# Corrección 3: supuestos sin fuente

**Fecha:** 26 de noviembre de 2026
**Punto del profesor:** 3 de `bloque-3/feedback.md`
**Qué supera:** la lectura de S37 en `05` §2.1 (TAC-01) y §7.2; las 3 copias por operación de `07` I1, `08` §8.2 y `09` R6; la falta de contraste de S5 y S6 en `03` §2.1. Esos archivos no se editan: esta corrección prevalece donde difieran.

> **Lo que dijo el profesor.** "Varias líneas base de tácticas descansan en supuestos sin fuente. El '~3.000 operaciones perdidas' depende de S37 (1 s de atraso en la copia; con 5 s serían 15.000), y las 3 copias por operación durante un cambio de servidor no están en ninguna fuente. Son justo las cifras que definen el ADR-02 y la ruptura en X1. Lo mismo vale para el reparto de jugadores entre juegos y el ritmo de cada uno: son supuestos que conviene poder defender."

**Método.** Para cada cifra: (1) se buscó una fuente pública primaria; (2) si existe, la cifra pasa a apoyarse en ella; (3) en todo caso se calcula cuánto cambia la conclusión si la cifra cambia. Una cifra defendible no es la que tiene fuente, sino aquella cuya conclusión se sabe cuánto aguanta.

---

## 1. Las copias por operación durante un cambio de servidor

### 1.1 Lo que dice la fuente que ya citábamos

F24 (documentación de la billetera de Hub88) sí documenta los reintentos. No se había leído esa parte:

| Petición | Qué hace el proveedor si no recibe respuesta [F24] |
|----------|----------------------------------------------------|
| Descuento (*bet*) | "En caso de falla de red (HTTP 502, *timeout*, *nxdomain*, etc.) reintentamos 3 veces con 1 s". Si no obtiene respuesta, cuenta el descuento como fallido y **genera una reversión**, que se reintenta "hasta 500 veces" con espera exponencial |
| Abono (*win*) | Los mismos 3 reintentos. "El resto de la lógica de reintento queda en el servidor del juego del proveedor: los reintentos pueden seguir indefinidamente o la jugada puede revertirse" |
| Unicidad | "Una acción con el mismo identificador de transacción no debe procesarse más de una vez" |

**Corrección:** cada operación sin respuesta llega **hasta 4 veces** (1 envío + 3 reintentos), no 3. Se registra como supuesto **S46**, porque F24 documenta a un solo integrador y el caso tiene 5 proveedores.

### 1.2 Qué cambia con 4 copias

La cuenta de `07` I1 supone que **todas** las copias llegan después de que vuelve la base. Es una cota pesimista: con reintentos separados por 1 s [F24], la mayoría de los reintentos de una operación caen dentro de los 30 s del cambio y no llegan a la base. Lo que sí llega después son las reversiones y los abonos que el proveedor siga reintentando. Se conserva la cota porque es la que no puede fallar por optimista.

```
operaciones sin respuesta en el cambio   3.000 /s × 30 s = 90.000                      [S6][S40]
drenaje con 4 copias (cota)              360.000 ÷ 6.900 /s = 52 s                     (antes, con 3: 39 s)
medida vigente                           300 s [S24]  → margen 300 ÷ 52 = 5,8          (antes 7,7)
copias que agotan los 5 min              300 × 6.900 ÷ 90.000 = 23                     (sin cambio)
```

**Conclusión para ADR-02 y ADR-03:** no cambia. Hasta 23 copias por operación se cumple la medida.

**Conclusión para X1 (ADR-05):** **sí cambia.** El tope de 7.500/s con 4 copias da `30 × 4 × 7.500 ÷ (9.900 − 7.500) = 375 s > 300 s`: **incumple**. El tope se rehace en la corrección 2 (`02-limite-de-la-base.md`), como regla y no como número fijo.

---

## 2. S37: el atraso de la copia al sistema alterno

### 2.1 Fuente

La documentación de una base de datos comercial con copia asíncrona a otra región dice que la copia llega "con una latencia típicamente menor a un segundo" [F43]. Esa copia usa infraestructura dedicada a nivel de almacenamiento; la de la línea base es un proceso que lee lo confirmado, que suele ser más lento. Por eso S37 conserva su rango de 1 a 5 s: **1 s queda como el extremo optimista, con referencia**, y 5 s como el pesimista.

### 2.2 Cuánto pesa en la conclusión

```
operaciones confirmadas perdidas = atraso × tasa
1 s × 3.000 /s = 3.000      [F43 · referencia, extremo optimista]
5 s × 3.000 /s = 15.000     [S37 · supuesto, extremo pesimista]
```

**La decisión de ADR-02 no depende de S37.** La medida de ESC-02 es **0** operaciones confirmadas perdidas. Con cualquier atraso mayor que cero la línea base incumple; el número solo dice **cuánto** incumple. S37 sí importa en un lugar: las Consequences de ADR-02, que dicen cuántas operaciones quedan en riesgo si se pierde el sitio completo. Ahí se reporta el rango, **3.000 a 15.000**, y no el número único.

---

## 3. S5 y S6: la mezcla y el ritmo de los juegos

### 3.1 Fuentes de contraste

| Cifra del proyecto | Fuente de contraste | Lectura |
|--------------------|---------------------|---------|
| Un giro de tragamonedas cada 5 s [S6] | El regulador del Reino Unido exige **un mínimo de 2,5 s** entre el inicio de un giro y el siguiente en tragamonedas en línea [F44] | 2,5 s es el piso físico: un jugador no puede girar más rápido. 5 s es el doble, con el tiempo que el jugador tarda en volver a apostar |
| 55 % de los jugadores en tragamonedas [S5] | En el mismo mercado, las tragamonedas generan **~84 %** del ingreso del casino en línea (£4,2 de £5,0 mil millones, abril 2024 a marzo 2025) [F45] | Es participación en ingreso, no en jugadores, pero apunta a que el 55 % es bajo, no alto |

No se encontró fuente pública para la ruleta, el *crash* ni el blackjack en vivo con calidad citable. Juntos producen 352 de las 2.992 operaciones/s (12 %): su efecto en la conclusión es menor que el de las tragamonedas.

### 3.2 Cuánto pesa en la conclusión

Las tragamonedas producen el 88 % de la carga (2.640 de 2.992 operaciones/s). Se recalcula la tasa del pico con los extremos que dan las fuentes:

| Caso | Tragamonedas | Otros juegos | Operaciones/s | Uso de la base con 10.000/s | Con 7.000/s (pesimista, corrección 2) |
|------|--------------|--------------|---------------|-----------------------------|----------------------------------------|
| Proyecto [S5][S6] | 6.600 jugadores, giro cada 5 s → 2.640 | 352 | **2.992** | 0,30 | 0,43 |
| Ritmo en el piso legal [F44] | 6.600, cada 2,5 s → 5.280 | 352 | **5.632** | 0,56 | 0,80 |
| Mezcla del ingreso [F45] | 10.080 (84 %), cada 5 s → 4.032 | 125 | **4.157** | 0,42 | 0,59 |
| Los dos extremos juntos | 10.080, cada 2,5 s → 8.064 | 125 | **8.189** | 0,82 | **1,17** |

```
otros juegos con 84 % en tragamonedas: el 16 % restante se reparte como en S5 (15 : 20 : 10)
ruleta 640 ÷ 30 × 2 = 43;  crash 853 ÷ 25 × 2 = 68;  blackjack 427 ÷ 60 × 2 = 14;  total 125
```

**Conclusión.** Con cualquiera de las dos fuentes por separado, la base sigue sin saturarse en el pico (uso ≤ 0,80 aun con el límite pesimista). Solo la combinación de los dos extremos con el límite pesimista la satura. Ese caso es el que sostiene la recomendación de la corrección 2: **medir el límite de la base antes de operar**. La conclusión de que el pico de diseño cabe en la base no depende de un número exacto de S5 o S6, pero sí de que no coincidan los dos extremos.

---

## 4. Cifras nuevas

### 4.1 Fuentes

| ID | Fuente | Qué aporta |
|----|--------|------------|
| F43 | Amazon Web Services, "Using Amazon Aurora Global Database", *Amazon Aurora User Guide*. https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html | La copia asíncrona a otra región llega "con una latencia típicamente menor a un segundo" |
| F44 | UK Gambling Commission, *Online games design and reverse withdrawals*, resumen de respuestas: "Introducing speed of play limits". https://www.gamblingcommission.gov.uk/consultation-response/online-games-design-and-reverse-withdrawals/summary-of-responses-introducing-speed-of-play-limits | Mínimo de 2,5 s entre el inicio de un giro de tragamonedas en línea y el siguiente |
| F45 | UK Gambling Commission, *Industry statistics: annual report, financial year April 2024 to March 2025*. https://www.gamblingcommission.gov.uk/statistics-and-research/publication/industry-statistics-annual-report-financial-year-april-2024-to-march-2025 | Casino en línea: £5,0 mil millones de ingreso bruto de juego, de los cuales £4,2 mil millones son tragamonedas |

F24 no es nueva: se cita la parte sobre reintentos, que no se había usado.

### 4.2 Supuestos

| ID | Supuesto | Razón |
|----|----------|-------|
| S46 | Durante un cambio de servidor, cada operación sin respuesta llega **hasta 4 veces** (1 envío + 3 reintentos) | Es la política que documenta F24 para descuentos y abonos. Es supuesto porque F24 cubre a un solo integrador y el caso tiene 5 proveedores. Reemplaza el "3 copias" de `07` I1, que no tenía fuente |

S37 no cambia de valor: su extremo de 1 s queda apoyado en F43 y la cifra se reporta como rango (§2.2).

---

## 5. Dónde se propaga

| Destino | Qué cambia |
|---------|------------|
| `plantilla-entrega.md` ADR-2 | Drenaje con 4 copias (~52 s); pérdida del sitio completo como rango 3.000 a 15.000 [S37][F43] |
| `plantilla-entrega.md` §3 | Sensibilidad de la tasa del pico (§3.2) |
| `plantilla-entrega.md` §6, §8 y §10 | 4 copias en I1 y en X1; el punto débil 2 cita F24 |
| `Casino Andino.html` | `INTER` (I1), `TACS` (TAC-01), `ADR` (ADR-02), `X1STEP`, `SUPS` (S46), `SRCS` (F43 a F45), bloque de cálculo de I1 |

---

## 6. Verificación

| Comprobación | Estado |
|--------------|--------|
| Las cuentas cuadran | ✔ 3.000 × 30 = 90.000; × 4 = 360.000; ÷ 6.900 = 52,2 s ≈ 52 s; 300 ÷ 52 = 5,8; 300 × 6.900 ÷ 90.000 = 23; 30 × 4 × 7.500 ÷ 2.400 = 375 s; 6.600 ÷ 2,5 × 2 = 5.280; 5.280 + 352 = 5.632; 12.000 × 0,84 = 10.080; ÷ 5 × 2 = 4.032; 4.032 + 125 = 4.157; 10.080 ÷ 2,5 × 2 = 8.064; 8.064 + 125 = 8.189; 8.189 ÷ 7.000 = 1,17 |
| Cada fuente nueva tiene enlace | ✔ F43 a F45 |
| Cada supuesto nuevo tiene razón | ✔ S46 |
| Ningún archivo de fase se editó | ✔ Solo se crea este archivo |

---

## 7. Punto de control (cerrado el 26 de noviembre de 2026)

**Aprobado por el equipo:** las recomendaciones de cada decisión. Las variantes quedan registradas.

**Decisiones del equipo:**

1. **Adoptar F43 a F45 y S46.** Variante: no usar F45, porque mide ingreso y no jugadores.
2. **4 copias como cota pesimista** (todas llegan después del cambio). Variante: modelar solo las reversiones y los abonos que siguen tras los 30 s (~1 a 2 copias), más realista pero sin fuente que lo cuantifique.
3. **Aceptar que X1 incumple con el tope de 7.500/s** y rehacer el tope en la corrección 2.
