# Corrección 5: "Para sustentar" sale de la presentación

**Fecha:** 26 de noviembre de 2026
**Punto del profesor:** 5 de `bloque-3/feedback.md`
**Qué supera:** la pestaña "Para sustentar" de `Casino Andino.html` (constante `QA`). La pestaña se quita; su contenido queda aquí, como material de estudio del equipo, con las cifras de las correcciones 1 a 4.

> **Lo que dijo el profesor.** "La pestaña con respuestas preparadas a las preguntas de la sustentación no reemplaza poder explicarlas. Vamos a conversar sobre los números, no sobre el texto."

**Decisión del equipo:** quitar la pestaña del HTML y conservar el contenido como un markdown más (26 de noviembre de 2026).

**Cómo usar este archivo.** No es para leerlo en la sustentación. Cada respuesta termina con **"Rehacer la cuenta"**: el cálculo que cada integrante debe poder hacer en el tablero sin mirar el texto. Si alguien no puede rehacerlo, esa es la parte que hay que estudiar.

---

## 1. ¿De dónde sale este número? ¿Es dato, supuesto o referencia?

`F#` es referencia, `S#` es supuesto, y "dato" son solo las definiciones del caso (5 proveedores, 4 tipos de juego, 5 medios de pago, año 3). Una cifra derivada toma el tipo de su insumo más débil. "Razonamiento" no es un tipo: es una forma de estimar, y la premisa de la que parte se escribe como supuesto (corrección 4, §3).

**Ejemplos.** 3.000 operaciones/s = 12.000 conectados [S4] × 0,249 operaciones/s por jugador [S5][S6]: supuesto. El límite de 10.000/s es la prueba pública F34 con un descuento de −30 % [S36]: supuesto sobre referencia, y por eso se da como rango de 7.000 a 14.000 (corrección 2).

**Rehacer la cuenta.** 6.600 tragamonedas ÷ 5 s × 2 = 2.640; + 120 + 192 + 40 = 2.992 ≈ 3.000/s.

## 2. ¿Qué componente se satura primero hoy y con cuánta carga?

La base única, con el límite de diseño de ~10.000 transacciones de saldo/s [F34][S36]. En el pico recibe 3.000/s: uso 0,30 (0,40 en la ráfaga). No se satura en el pico: aguanta ~40.000 jugadores, 3,3 veces el pico, y entre 2,3 y 4,7 veces según el límite real. Para que se saturara, el descuento sobre F34 tendría que ser de −79 %.

**Matiz que conviene decir antes de que lo pregunten.** Si la base rinde lo que midió F34 (14.000/s), el primero en saturarse es el servidor de aplicación (~44.400 jugadores). Ese se resuelve comprando otro; la base no (corrección 2, §3).

En la otra dimensión, el proveedor de listas ya está saturado: la reconsulta le pide 16,2 consultas/s contra 5/s [F37], uso 3,24, y tarda ~19,4 h en lugar de 6 h.

**Rehacer la cuenta.** 3.000 ÷ 10.000 = 0,30; 10.000 ÷ 0,249 = 40.160; 350.000 ÷ 21.600 = 16,2; 350.000 ÷ 5 = 70.000 s = 19,4 h.

## 3. ¿Cuánto mueve su táctica esa métrica y cómo lo estimaron?

- **TAC-01** lleva las operaciones confirmadas perdidas de 3.000 a 15.000 a 0. En la línea base se pierde lo no copiado: atraso × tasa, con 1 s (referencia F43, extremo optimista) a 5 s [S37]. La decisión no depende del número: la medida es 0 y cualquier atraso mayor que cero incumple.
- **TAC-07** lleva la batería de 67 % a 100 % recorriendo los tres tipos contra el mecanismo, con 0,045 ms por verificación [F36].
- **TAC-09** lleva la evaluación del retiro de ~19,4 h a ≤ 10 ms porque deja de esperar a la reconsulta.

**Rehacer la cuenta.** 1 s × 3.000/s = 3.000; 5 s × 3.000/s = 15.000; 1 ÷ 22.220 = 0,045 ms.

## 4. Con la extensión, ¿qué táctica se rompe primero y qué ve el usuario?

TAC-03 (Reconfiguración), desde ~7.100 operaciones/s, porque cada operación sin respuesta llega hasta 4 veces durante un cambio de servidor (1 envío + 3 reintentos [F24][S46]). A 15.000/s entran 5.000/s más de las que salen; en 6 s la cola supera los ~3 s de espera del proveedor y desde ahí las jugadas fallan y se revierten.

La respuesta es ADR-05: admitir hasta el 65 % del límite medido de la base (6.500/s con el de diseño) y priorizar abonos. Rechaza el 57 % de las jugadas durante las 2 h y deja drenar un cambio de servidor en ~229 s, con margen 1,3 frente a los 300 s, sea cual sea el límite real.

**Rehacer la cuenta.** 120 R ÷ (9.900 − R) ≤ 300 → R ≤ 7.071. Con el tope: 30 × 4 × 6.500 ÷ (9.900 − 6.500) = 229 s.

## 5. ¿Qué haría falta para pasar el siguiente cuello de botella?

Que las escrituras del saldo no pasen todas por un solo servidor de base de datos: por ejemplo, repartir las cuentas entre varios grupos de tres servidores. Cada grupo repite el costo de TAC-01 y las operaciones entre cuentas de grupos distintos dejan de ser una sola transacción. Cuál estilo lo resuelve es del Bloque 4.

## 6. ¿Por qué no simplemente más servidores?

Porque el servidor de aplicación se multiplica sin tocar ningún ADR, pero la base única no: todas las escrituras del saldo pasan por el servidor que atiende, y los otros dos de TAC-01 reciben la libreta sin sumar capacidad de escritura. Comprar servidores resuelve el ~14.200/s del servidor de aplicación y deja el ~10.000/s de la base donde está.

## 7. ¿Por qué el margen de volumen es 1,8 y no 3,3?

El 3,3 es de tasa (10.000 ÷ 3.000). El de volumen mide los datos: con el registro de ADR-03 la base llega a 1,4 TB, y el descuento de S36 cubre hasta 2,5 TB. A ~43 M de operaciones al día los datos llegan a ese escalón. Crecer más no rompe la base, pero el límite de 10.000/s deja de tener sustento en F34.

**Rehacer la cuenta.** 2,5 ÷ 1,4 = 1,8; 24 M × 1,8 = 43 M.

## 8. Preguntas nuevas, que salen de la retroalimentación

**¿La línea base no se armó para perder?** No. Es la opción con menos piezas que cumple el reglamento y opera. Las cuatro incumplen por su mecanismo, y cada una tiene una condición en la que cumpliría: ADR-03 A cumple mientras las copias no se solapen; ADR-01 A cumpliría con una sola reconsulta al mes (19,4 h de 720 h = 2,7 % < 5 %). Si se diera esa condición, la táctica sobraría (corrección 1).

**¿Cuánto cambia todo si el límite de la base no es 10.000?** La base sigue sin saturarse en el pico hasta un descuento de −79 %. El tope de X1 se calcula como 65 % del límite medido, así que su margen no cambia. Lo que sí cambia es cuál componente se satura primero (pregunta 2).

**¿De dónde salen las 4 copias?** De la documentación de la billetera de Hub88 [F24]: 3 reintentos después de una falla de red. Es supuesto (S46) porque documenta a un integrador y el caso tiene 5 proveedores. La cuenta las cuenta todas después del cambio, lo que es una cota pesimista.

---

## Verificación

| Comprobación | Estado |
|--------------|--------|
| Las 7 preguntas de `QA` están, en el mismo orden | ✔ §1 a §7 |
| Las cifras coinciden con las correcciones 1 a 4 | ✔ rango 7.000–14.000, −79 %, 3.000–15.000, ~7.100, 4 copias, 6.500, 57 %, 229 s, 1,3 |
| La pestaña ya no está en el HTML | Se comprueba al integrar el HTML (`00-indice.md`, verificación) |
