# Corrección 2: el límite de la base como rango, y el tope de X1 como regla

**Fecha:** 26 de noviembre de 2026
**Punto del profesor:** 2 de `bloque-3/feedback.md`
**Qué supera:** la lectura de un solo número en `04` §2.1 (límite de diseño de ~10.000/s); el tope fijo de 7.500/s de `08` §8.2 y de ADR-05; la condición de revisión (a) de ADR-02 en `06` §3; la escalera de `08` §5. Esos archivos no se editan: esta corrección prevalece donde difieran.

**Insumo:** la corrección 3 (`03-supuestos-sin-fuente.md`), aprobada el 26 de noviembre de 2026, que fija 4 copias por operación [S46].

> **Lo que dijo el profesor.** "El límite de la base depende de un descuento propio. Los ~10.000 op/s salen de F34 con −30 % 'por criterio propio' (−15 % y −15 %). De ese número dependen el margen de 3,3, el tope de ADR-05 (7.500) y el margen de 1,07 en X1. Lo reconocen, bien, pero un margen de 1,07 sobre un número descontado a ojo no es un margen."

---

## 1. Qué se mantiene y qué cambia

**Se mantiene.** F34 sigue siendo la referencia (14.046 transacciones/s con 500 GB) y S36 sigue siendo un supuesto declarado. No hay una fuente pública que mida el efecto del índice del historial y de las lecturas de fondo sobre esta carga, y no se inventa una.

**Cambia la forma de usarlo.** Ninguna conclusión se apoya ya en el número exacto de S36:

1. Cada resultado se da con **tres valores del límite**: sin descuento, con el descuento de S36 y con un descuento pesimista (§2).
2. Se calcula **cuánto descuento haría falta** para que cambie cada conclusión (§3).
3. El tope de X1 deja de ser un número y pasa a ser **una regla sobre el límite medido**, con un margen que no depende de L (§4).
4. Se agrega una condición: **medir el límite en una prueba de capacidad antes de operar** (§5).

---

## 2. Tres valores del límite

| Caso | Descuento sobre F34 | L (op/s) | Uso en el pico (3.000) | Uso en la ráfaga (4.000) | Margen sobre el pico | Jugadores que aguanta (÷ 0,249) |
|------|---------------------|----------|------------------------|--------------------------|----------------------|---------------------------------|
| Referencia sin descuento [F34] | 0 % | 14.000 | 0,21 | 0,29 | **4,7** | ~56.000 |
| Diseño [F34][S36] | −30 % | 10.000 | 0,30 | 0,40 | **3,3** | ~40.000 |
| Pesimista | −50 % | 7.000 | 0,43 | 0,57 | **2,3** | ~28.000 |

**Por qué −50 % como pesimista.** Es casi el doble del descuento de S36 y deja la base por debajo de la mitad de lo que midió F34 con el mismo tamaño de servidor. No tiene fuente: es el caso que se usa para preguntar "¿y si nos equivocamos por mucho?".

**El margen sobre el pico deja de ser "3,3" y pasa a ser "entre 2,3 y 4,7"**, con 3,3 como valor de diseño.

---

## 3. Qué conclusión depende de cuánto descuento

| Conclusión | Se mantiene mientras… | Descuento que la rompe | Lectura |
|------------|----------------------|------------------------|---------|
| La base no se satura en el pico | L > 3.000 | **−79 %** (3.000 ÷ 14.046 = 0,21) | 2,6 veces el descuento de S36. Es la conclusión más robusta del bloque |
| La ráfaga cabe en la base | L > 4.000 | −72 % | Igual de robusta |
| La base es el **primer** componente que se satura | L < ~11.000 | Descuento **menor** que −22 % | El servidor de aplicación aguanta ~44.400 jugadores con TAC-07 (`06` ADR-04), que equivalen a 44.400 × 0,249 = ~11.100 op/s. **Con el límite de F34 sin descuento (14.000), el primero en saturarse sería el servidor de aplicación**, no la base |
| X1 rompe la base (uso > 1 con 15.000 op/s) | L < 15.000 | Cualquiera | Se cumple aun sin descuento: 15.000 ÷ 14.046 = 1,07 |

**Hallazgo que se declara.** La identidad del primer cuello de botella **sí** depende de S36. Con el descuento de diseño es la base (~40.000 jugadores frente a ~44.400 del servidor de aplicación); sin descuento sería el servidor de aplicación (~44.400 frente a ~56.000). En los dos casos el sistema aguanta más de 3 veces el pico de 12.000 jugadores, y en los dos casos el componente que **no se puede multiplicar** sin tocar un ADR es la base (`08` §8.1). Por eso la conclusión de diseño no cambia: el servidor de aplicación se resuelve comprando otro; la base, no.

---

## 4. El tope de X1: de número a regla

### 4.1 La cuenta

Durante un cambio de servidor (30 s [S40]) las operaciones admitidas, a la tasa del tope `c`, no reciben respuesta y llegan hasta `k` veces [S46]. Después, la base las drena con su capacidad libre, que es el límite `L` menos el tope y menos la reconsulta (100/s, `07` I4). La medida de ESC-02 da 300 s para volver a p99 ≤ 250 ms [S24].

```
cola tras el cambio     30 s × k × c
capacidad libre         (L − 100) − c
tiempo de drenaje       30 × k × c ÷ (L − 100 − c)  ≤ 300 s
tope máximo             c ≤ 10 × (L − 100) ÷ (10 + k)
```

Con L = 10.000 y k = 4: `10 × 9.900 ÷ 14 = 7.071/s`. **El tope de 7.500 de `08` incumple**: drena en 375 s (corrección 3, §1.2).

### 4.2 El tope máximo según L y k

| k (copias por operación) | L = 7.000 | L = 10.000 | L = 14.000 |
|--------------------------|-----------|------------|------------|
| 1 | 6.273 | 9.000 | 12.636 |
| 2 | 5.750 | 8.250 | 11.583 |
| 3 (lo que usaba `08`) | 5.308 | 7.615 | 10.692 |
| **4 [S46]** | **4.929** | **7.071** | **9.929** |
| 6 | 4.312 | 6.188 | 8.688 |

El tope máximo cumple la medida **justo**: tiene margen 1,0 por construcción. Usarlo repetiría el error que señaló el profesor.

### 4.3 La regla: tope = 0,65 × L

**Propuesta: el tope de admisión es el 65 % del límite medido de la base.**

```
L = 10.000   tope 6.500   drenaje con k = 4:  30 × 4 × 6.500 ÷ (9.900 − 6.500)  = 780.000 ÷ 3.400 = 229 s
L =  7.000   tope 4.550   drenaje con k = 4:  30 × 4 × 4.550 ÷ (6.900 − 4.550)  = 546.000 ÷ 2.350 = 232 s
L = 14.000   tope 9.100   drenaje con k = 4:  30 × 4 × 9.100 ÷ (13.900 − 9.100) = 1.092.000 ÷ 4.800 = 228 s
```

**Por qué esta regla responde al profesor.** Con el tope proporcional a L, el drenaje queda en ~230 s **sea cual sea L**: el margen es **300 ÷ 230 = 1,3** con el límite pesimista, el de diseño o el de F34 sin descuento. El margen ya no depende del descuento de S36.

Y ese 1,3 se mide contra una cota pesimista: supone que las 4 copias llegan después del cambio, cuando con reintentos separados por 1 s [F24] la mayoría cae dentro de los 30 s (corrección 3, §1.2). Con 2 copias, el drenaje con el tope de 6.500 baja a 115 s: margen 2,6.

**Por qué 0,65 y no otro valor.** Es la fracción redonda más alta que deja un margen de al menos 1,3 con k = 4. Con 0,70 el margen baja a 1,04; con 0,60 sube a 1,6, pero se rechazan más jugadas (§4.4).

### 4.4 Qué cambia en X1 con el tope de 6.500

| Cifra de `08` §8.2 | Con 7.500 (antes) | Con 6.500 (ahora) | Cuenta |
|--------------------|-------------------|-------------------|--------|
| Jugadas admitidas | 3.750/s | **3.250/s** | 6.500 ÷ 2 (1 descuento + 1 abono por jugada [S6]) |
| Jugadas rechazadas | 50 % · 27 M en 2 h | **57 % · 30,6 M en 2 h** | (7.500 − 3.250) ÷ 7.500 = 0,567; 4.250 × 7.200 = 30,6 M |
| Uso de la base | 0,75 | **0,65** | 6.500 ÷ 10.000 (la reconsulta se pausa durante el evento, `08` §8.2) |
| Drenaje tras un cambio de servidor | 281 s (3 copias), **375 s con 4** | **229 s** (4 copias) | §4.3 |
| Margen frente a 300 s | 1,07 (3 copias), **incumple con 4** | **1,3** | 300 ÷ 229 |
| Servidor de aplicación, rechazar a 0,5 ms [S45] | 0,80 | **0,77** | (6.500 × 1,045 + 8.500 × 0,5 + 1.200) ÷ 16.000 |
| Servidor de aplicación, rechazar a 1 ms | 1,03 | **1,03** | (6.500 × 1,045 + 8.500 × 1 + 1.200) ÷ 16.000 |
| Con un segundo servidor de aplicación | 0,52 | **0,52** | ÷ 32.000 |
| Costo máximo de rechazar que cabe en un servidor | 0,93 ms | **0,94 ms** | (16.000 − 1.200 − 6.792,5) ÷ 8.500 |

**Se mantiene:** hace falta el segundo servidor de aplicación (~USD 12.000 al año [F41]) y la pausa de la reconsulta (3,9 h ≤ 6 h). **Cambia:** se rechaza un 7 % más de jugadas (57 % en lugar de 50 %), a cambio de que el cambio de servidor drene con margen.

### 4.5 La escalera de X1, rehecha

Reemplaza la tabla de `08` §5. Valores con L = 10.000.

| Tasa (op/s) | Qué deja de alcanzar | Cuenta |
|-------------|----------------------|--------|
| **~7.100** | TAC-03 deja de volver a p99 ≤ 250 ms en 5 min con **4 copias** por operación | 120 R ÷ (9.900 − R) ≤ 300 → R ≤ 2.970.000 ÷ 420 = 7.071 |
| **~7.500** | La ráfaga de 4/3 deja de caber en la base (condición de revisión (a) de ADR-02) | 10.000 ÷ (4.000 ÷ 3.000) = 7.500 |
| ~9.000 | TAC-03, lo mismo con 1 copia | 30 R ÷ (9.900 − R) ≤ 300 → R ≤ 9.000 |
| ~9.900 | Se satura el único servidor que escribe | 10.000 − 100 de la reconsulta |
| ~14.200 | Se satura el servidor de aplicación (lectura literal) | (16.000 − 1.200) ÷ 1,045 |

**Cambio de orden.** Antes, lo primero que dejaba de alcanzar era la ráfaga (7.500) y TAC-03 venía después (7.600). Con 4 copias, **TAC-03 es lo primero que se rompe, desde ~7.100/s**. La respuesta de `08` §6 ("la que se rompe primero es TAC-03") se mantiene y queda más clara.

---

## 5. Decisión corregida de ADR-05 y condición de ADR-02

**ADR-05, Decision (texto que reemplaza el tope fijo):**

> Admitiremos operaciones de saldo hacia la base hasta un tope del **65 % del límite medido de la base** (6.500 operaciones/s con el límite de diseño de 10.000/s) y, al llegar al tope, rechazaremos descuentos nuevos y seguiremos aceptando abonos y reversiones. Mediremos el límite de la base con una prueba de capacidad con la carga de la operación de saldo, los datos del año 3 y las lecturas de fondo, antes de operar y después de cada cambio en el servidor de base de datos o en el tamaño de los datos, y ajustaremos el tope con esa medida.

**ADR-05, condición de revisión nueva:** revisar si el límite medido de la base queda por debajo de 7.000/s (el caso pesimista del §2), porque con él el tope baja a 4.550/s, más cerca del pico normal de 3.000/s.

**ADR-02, condición de revisión (a):** pasa de "el pico sostenido supera ~7.500 operaciones/s" a "el pico sostenido supera **el 75 % del límite medido** de la base (~7.500/s con el de diseño)". La cuenta es la misma, 10.000 ÷ (4/3); solo deja de depender del número exacto.

**ADR-02 no cambia de opción ni de tácticas.** ADR-05 sigue siendo un ADR nuevo, en estado Aceptado; su Decision se corrige por un error de cálculo (las copias), no porque cambie la decisión: sigue siendo admitir hasta un tope y priorizar abonos.

---

## 6. Dónde se propaga

| Destino | Qué cambia |
|---------|------------|
| `plantilla-entrega.md` §4 | Límite como rango con los tres casos; margen 2,3 a 4,7 |
| `plantilla-entrega.md` §5, ADR-2 | Margen como rango; condición de revisión (a) como 75 % del límite medido |
| `plantilla-entrega.md` §7 | Margen sobre el pico como rango; primer componente que se satura, con la salvedad del §3 |
| `plantilla-entrega.md` §8 | TAC-03 desde ~7.100/s con 4 copias; tope de 6.500/s (65 % de L), 57 % rechazadas, drenaje 229 s, margen 1,3 |
| `plantilla-entrega.md` §10 | Puntos débiles 1 y 2 reescritos: el límite ya no sostiene un margen; las copias tienen fuente |
| `Casino Andino.html` | `LIM`, `X1STEP`, `X1TAC`, `ADR` (ADR-02 condición (a)), bloque del tope de X1, `RULER_MAIN` y `RULER_X1` (marca de 6.500 en lugar de 7.500 como tope de ADR-05; la de 7.500 se queda como condición (a) de ADR-02: "ADR-02 (a)" en `RULER_MAIN`, "deja de caber la ráfaga" en `RULER_BASE` y en la escalera `X1STEP`; en `RULER_X1` no cabe junto a la de ~7.100), y el encabezado de la regla de la portada pasa a "límite 7.000–14.000 /s (diseño 10.000)", resumen de la portada |

---

## 7. Verificación

| Comprobación | Estado |
|--------------|--------|
| Las cuentas cuadran | ✔ 3.000 ÷ 7.000 = 0,43; 4.000 ÷ 7.000 = 0,57; 7.000 ÷ 3.000 = 2,3; 14.000 ÷ 3.000 = 4,7; 7.000 ÷ 0,249 = 28.112; 14.000 ÷ 0,249 = 56.225; 3.000 ÷ 14.046 = 0,21; 44.400 × 0,249 = 11.056; 10 × 9.900 ÷ 14 = 7.071; 780.000 ÷ 3.400 = 229,4; 546.000 ÷ 2.350 = 232,3; 1.092.000 ÷ 4.800 = 227,5; 300 ÷ 229 = 1,31; 390.000 ÷ 3.400 = 114,7; 6.500 ÷ 2 = 3.250; 4.250 ÷ 7.500 = 0,567; 4.250 × 7.200 = 30,6 M; (6.792,5 + 4.250 + 1.200) ÷ 16.000 = 0,77; (6.792,5 + 8.500 + 1.200) ÷ 16.000 = 1,03; 16.492,5 ÷ 32.000 = 0,52; 2.970.000 ÷ 420 = 7.071 |
| Tabla del §4.2 | ✔ 10 × (L − 100) ÷ (10 + k) para cada celda |
| Ninguna cifra nueva sin tipo | ✔ S47 y S48, §7 bis |
| Ningún archivo de fase se editó | ✔ |

---

## 7 bis. Cifras nuevas

| ID | Supuesto | Razón |
|----|----------|-------|
| S47 | Caso pesimista del límite de la base: **−50 %** sobre F34, ~7.000 transacciones/s | Casi el doble del descuento de S36. No tiene fuente: es el caso para medir cuánto aguantan las conclusiones si S36 se queda corto por mucho (§2) |
| S48 | El tope de admisión de ADR-05 es el **65 % del límite medido** de la base | Es la fracción redonda más alta que deja un drenaje de ~230 s con 4 copias [S46], margen 1,3 frente a los 300 s de ESC-02, para cualquier valor del límite (§4.3) |

---

## 8. Punto de control (cerrado el 26 de noviembre de 2026)

**Aprobado por el equipo:** las recomendaciones de cada decisión. Las variantes quedan registradas.

**Decisiones del equipo:**

1. **Tope de ADR-05 = 0,65 × L** (6.500/s con L = 10.000). Variantes: 0,70 × L (7.000/s, margen 1,04, rechaza 53 %) o 0,60 × L (6.000/s, margen 1,6, rechaza 60 %).
2. **Caso pesimista de −50 %** (L = 7.000). Variante: −40 % (L = 8.400).
3. **Declarar que el primer cuello depende de S36** (§3). Es un hallazgo, no una opción, pero cambia cómo se responde "¿qué se satura primero?" en la sustentación: "la base con el límite de diseño; el servidor de aplicación si la base rinde lo que midió F34, y ese se resuelve comprando otro".
