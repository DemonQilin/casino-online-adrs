# Guion de sustentación del Bloque 3

**Duración:** 7 minutos.
**Se proyecta:** `bloque-3/Casino Andino.html`.
**Fuente de las cifras:** `bloque-3/plantilla-entrega.md` y `bloque-3/correcciones-feedback/` (donde una fase y una corrección difieren, prevalece la corrección).

## Cómo usar este guion

- **Se dice, no se lee.** El profesor avisó: "Vamos a conversar sobre los números, no sobre el texto". El texto de cada bloque es una guía de lo que se dice, no un libreto para leer.
- **Ritmo de referencia:** ~130 palabras por minuto. Cada bloque trae su tiempo; el total suma 7:00.
- **Cada bloque tiene la misma forma:** pestaña, qué señalar en pantalla, qué decir y la cuenta que el expositor debe poder rehacer en el tablero sin mirar.
- **"Qué cambió" va primero.** En el Bloque 2 el profesor abrió con esa pregunta. Si la hace aparte, el bloque 0 es la respuesta y el resto del guion se corre; si no la hace, se usa como apertura.

## Resumen de tiempos

| # | Tiempo | Pestaña | Idea que tiene que quedar |
|---|--------|---------|---------------------------|
| 0 | 0:00–0:50 | Autoevaluación | Qué cambió desde el Bloque 2 y por el feedback |
| 1 | 0:50–1:10 | 0 · Resumen | Las tácticas compran garantías, no capacidad |
| 2 | 1:10–1:25 | 1 · Punto de partida | La tensión T2 y los cuatro ADR que llegan |
| 3 | 1:25–1:50 | 2 · Línea base | La más simple que funciona, no la que pierde |
| 4 | 1:50–2:30 | 3 · Perfil de carga | De 12.000 jugadores a 2.992 operaciones/s |
| 5 | 2:30–3:20 | 4 · Cuello de botella | La base no se satura; el proveedor de listas sí |
| 6 | 3:20–5:00 | 5 · Tácticas y 6 · ADR | ADR-02 a fondo; una línea por los otros tres |
| 7 | 5:00–5:40 | 7 · Interacción y límites | El cambio de servidor crea el estímulo de E3 |
| 8 | 5:40–6:40 | 8 · Extensión X1 | Qué se rompe primero y por qué no más servidores |
| 9 | 6:40–7:00 | Autoevaluación | Lo que reconocemos y la pista para el Bloque 4 |

---

## 0. Qué cambió (0:00–0:50)

**Pestaña:** Autoevaluación, recuadro "Correcciones por la retroalimentación del profesor". Si preguntan por el Bloque 2, pestaña "1 · Punto de partida", recuadro "Qué cambió desde el Bloque 2".

**Qué decir:**
Desde el Bloque 2, por la retroalimentación de la exposición, Adecuación funcional subió de 1 a 2 y Fiabilidad bajó de 4 a 3; ninguna medida de un escenario cambió. Desde la entrega, corregimos sus cinco puntos. Uno: la línea base se justifica como la más simple que funciona. Dos: el límite de la base es un rango de 7.000 a 14.000 y el tope de X1 es el 65 % del límite medido. Tres: los supuestos sin fuente tienen fuente o sensibilidad, y las copias por operación pasan de 3 a 4. Cuatro: las inconsistencias quedaron corregidas. Cinco: quitamos la pestaña "Para sustentar". Las decisiones de los cuatro ADR no cambiaron.

**Si piden el detalle de un punto:**

| Punto | Cifra que cambió | Origen |
|-------|------------------|--------|
| 2 | Tope de X1: 7.500/s, margen 1,07 → 6.500/s, margen 1,3 | S48 |
| 3 | Copias por operación: 3 sin fuente → 4 (1 envío + 3 reintentos) | F24, S46 |
| 3 | Pérdida del sitio completo: ~3.000 → de 3.000 a 15.000 | F43, S37 |
| 4 | Drenaje: 6.900/s en todo; historial ~4.400 M y registro ~3.000 M, con nombre | S49, S50 para los tipos |

## 1. La tesis (0:50–1:10)

**Pestaña:** 0 · Resumen. **Señalar:** la regla de operaciones por segundo y los tres recuadros "Lo que compran", "Lo que cuestan" y "Lo que no resuelven".

**Qué decir:**
La conclusión del bloque es que las tácticas compran garantías, no capacidad. Con las diez tácticas el sistema sigue en ~10.000 operaciones por segundo, pero ya no pierde ni duplica dinero.

## 2. Punto de partida (1:10–1:25)

**Pestaña:** 1 · Punto de partida.

**Qué decir:**
Llega la tensión T2: no perder ninguna operación confirmada choca con responder en p99 ≤ 250 ms a ~3.000 operaciones por segundo. Llegan cuatro ADR propuestos: E1, E2, E3 y E5.

## 3. Línea base (1:25–1:50)

**Pestaña:** 2 · Línea base. **Señalar:** "Operación de saldo, en orden".

**Qué decir:**
Hoy hay un servidor de aplicación y una base por sitio; se responde al grabar en el disco local y se copia al alterno después. Es la opción con menos piezas que cumple el reglamento y opera, no la más débil. Cada opción incumple por su mecanismo, y si cumpliera, la táctica sobraría.

**Cuenta:** ADR-01 A cumpliría con una sola reconsulta al mes: 19,4 h ÷ 720 h = 2,7 % < 5 %.

## 4. Perfil de carga (1:50–2:30)

**Pestaña:** 3 · Perfil de carga. **Señalar:** la cadena de carga.

**Qué decir:**
De 86.000 activos en el día pico salen 12.000 conectados por la ley de Little. La tasa sale de la mezcla de juegos: cada jugada son 2 operaciones, un descuento y un abono. Las tragamonedas ponen el 88 % de la carga. Si el giro baja a 2,5 s, el mínimo legal en el Reino Unido, la tasa sube a ~5.600 y la base sigue sin saturarse.

**Cuenta:** 6.600 ÷ 5 s × 2 = 2.640; + 120 + 192 + 40 = 2.992 ≈ 3.000/s. Llegadas: 4,44/s × 2.700 s = 12.000.

## 5. Cuello de botella (2:30–3:20)

**Pestaña:** 4 · Cuello de botella. **Señalar:** el uso de la base y el del proveedor de listas.

**Qué decir:**
La base única no se satura en el pico: uso 0,30. Su límite sale de una prueba pública con un descuento nuestro, así que lo damos como rango de 7.000 a 14.000: el margen va de 2,3 a 4,7, y para saturarse el descuento tendría que ser de −79 %. Lo que sí se satura hoy es el proveedor de listas: la reconsulta le pide 16,2 consultas por segundo contra 5, y tarda 19,4 horas en lugar de 6.

**Cuenta:** 3.000 ÷ 10.000 = 0,30; 350.000 ÷ 21.600 s = 16,2/s; 16,2 ÷ 5 = 3,24; 350.000 ÷ 5 = 70.000 s = 19,4 h.

## 6. Tácticas y ADR (3:20–5:00)

**Pestaña:** 6 · ADR, píldora ADR-02. Si preguntan por una ficha, pestaña 5 · Tácticas.

**Qué decir (ADR-02, a fondo):**
ADR-02 resuelve la tensión dominante. En la línea base, si cae el servidor de base de datos, se pierde lo que no alcanzó a copiarse: de 3.000 a 15.000 operaciones. Elegimos la opción C: tres servidores con una libreta de solo agregar; se confirma cuando dos de tres la grabaron (Redundancia activa). Un latido detecta la caída en ≤ 0,3 s y los dos que quedan eligen al nuevo en ≤ 30 s (Reconfiguración). Resultado: 0 operaciones perdidas y restablecimiento en 30 s en lugar de 10 a 30 minutos. Cuesta ~USD 24.000 al año, el 1,3 % del presupuesto de tecnología, y +1 ms por operación. No sube el límite: sigue en 10.000, porque todas las escrituras pasan por el servidor que atiende.

**Cuenta:** 1 s × 3.000/s = 3.000; 5 s × 3.000/s = 15.000; 2 × USD 1.002 × 12 = ~USD 24.000.

**Qué decir (los otros tres, una línea cada uno):**
- ADR-01: una lista vigente en memoria evalúa el retiro en ≤ 10 ms en lugar de 19,4 h.
- ADR-03: el registro de identificadores entra en la misma transacción del saldo, con clave única: 0 abonos duplicados.
- ADR-04: la firma de cada petición sube la batería de falsificación de 67 % a 100 % con +0,05 ms.

## 7. Interacción y límites (5:00–5:40)

**Pestaña:** 7 · Interacción y límites. **Señalar:** la fila de TAC-03 en la matriz y el resumen de límites.

**Qué decir:**
La interacción más fuerte es I1: un cambio de servidor deja ~90.000 operaciones sin respuesta que los proveedores reenvían, que es justo el estímulo de E3. ADR-03 evita los duplicados; el tiempo se acepta porque se drena en ~52 segundos con 4 copias por operación, frente a 300 de la medida de E2. El límite con todas las tácticas sigue en 10.000 por segundo.

**Cuenta:** 3.000/s × 30 s = 90.000; 90.000 × 4 ÷ 6.900/s = 52 s; 300 ÷ 52 = 5,8.

## 8. Extensión X1 (5:40–6:40)

**Pestaña:** 8 · Extensión X1. **Señalar:** "A qué tasa deja de alcanzar cada cosa" y el recuadro del 65 %.

**Qué decir:**
X1 multiplica el pico por 5: 15.000 operaciones por segundo durante 2 horas. La primera en romperse es la Reconfiguración, desde ~7.100 por segundo: con 4 copias por operación, un cambio de servidor ya no se drena en 5 minutos. A 15.000, además, la base queda en 1,5 de uso. La respuesta no son más servidores, porque la base única no se multiplica sin cambiar ADR-02 y ADR-03. Es ADR-05: admitir hasta el 65 % del límite medido, 6.500 con el de diseño, y priorizar abonos. Drena en 229 segundos, con margen 1,3 sea cual sea el límite real. El costo es rechazar el 57 % de las jugadas.

**Cuenta:** 120 R ÷ (9.900 − R) ≤ 300 → R ≤ 7.071. Con el tope: 30 × 4 × 6.500 ÷ (9.900 − 6.500) = 229 s; 300 ÷ 229 = 1,3. Rechazadas: (15.000 − 6.500) ÷ 15.000 = 57 %.

## 9. Cierre (6:40–7:00)

**Pestaña:** Autoevaluación, recuadro "Lo que el equipo reconoce".

**Qué decir:**
El número del que menos estamos seguros es el límite de la base, y por eso cada conclusión se comprueba con 7.000, 10.000 y 14.000. Para pasar ese límite, las escrituras del saldo no pueden pasar todas por un solo servidor: esa es la pista para el Bloque 4.

---

## Si el tiempo aprieta

Cortar en este orden, sin tocar los bloques 0, 5, 6 (ADR-02) y 8:

1. Bloque 4: la sensibilidad con el giro de 2,5 s (ahorra ~10 s).
2. Bloque 3: la cuenta de ADR-01 A (ahorra ~10 s).
3. Bloque 6: las líneas de ADR-03 y ADR-04 (ahorra ~15 s).

## Si preguntan por fuera del guion

Las respuestas están en `bloque-3/correcciones-feedback/05-para-sustentar.md`, cada una con su "Rehacer la cuenta". No se leen: se estudian antes.

| Pregunta probable | Sección |
|-------------------|---------|
| ¿Ese número es dato, supuesto o referencia? | §1 |
| ¿Qué se satura primero y con cuánta carga? | §2 |
| ¿Cuánto mueve la táctica la métrica y cómo lo estimaron? | §3 |
| ¿Qué se rompe primero con X1? | §4 |
| ¿Qué haría falta para pasar el siguiente cuello? | §5 |
| ¿Por qué no simplemente más servidores? | §6 |
| ¿Por qué el margen de volumen es 1,8 y no 3,3? | §7 |
| ¿La línea base no se armó para perder? ¿Y si el límite no es 10.000? ¿De dónde salen las 4 copias? | §8 |

**¿Cambiaron los ADR después de la entrega?** Las decisiones no. El Bloque 4 agregó notas fechadas a ADR-02, ADR-03 y ADR-05 que los enlazan con el estilo arquitectónico (ADR-06); el texto original sigue igual, porque los ADR no se reescriben.

## Reparto entre los integrantes

**Decisión del equipo.** Propuesta: bloques contiguos, para que cada uno sustente sus cuentas sin pasar la palabra a mitad de una idea.

| Integrante | Bloques | Tiempo |
|------------|---------|--------|
| A | 0, 1 y 2 | 1:25 |
| B | 3, 4 y 5 | 1:55 |
| C | 6 | 1:40 |
| D | 7, 8 y 9 | 2:00 |

Variante: si una sola persona responde "Qué cambió" cuando el profesor lo pregunta, el bloque 0 queda fuera del reparto y A abre con el bloque 1.
