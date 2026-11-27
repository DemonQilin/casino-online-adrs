# Corrección 4: inconsistencias entre secciones

**Fecha:** 26 de noviembre de 2026
**Punto del profesor:** 4 de `bloque-3/feedback.md`
**Qué supera:** la sección 11 de `plantilla-entrega.md` ("Ninguna detectada"); el drenaje de `06` ADR-02 (7.000/s y 12,9 s); la columna "Quién lo usa" de `03` §5.1 para los ~3.000 M de identificadores; el campo "Tipo de la estimación" de TAC-05 y TAC-06 en `05` §2.2 y de TAC-06 en `06` ADR-04. Esos archivos no se editan: esta corrección prevalece donde difieran.

> **Lo que dijo el profesor.** "La sección 11 dice 'Ninguna detectada', pero hay inconsistencias. En la sección 6 los reenvíos se drenan a 6.900/s y en el ADR-2 a 7.000/s; el ADR-3 habla de ~4.400 M de registros en el historial y la sección 3 de ~3.000 M de identificadores; y varios 'tipos de la estimación' dicen 'razonamiento sobre el mecanismo', que no es dato, supuesto ni referencia."

---

## 1. I1 · El drenaje: 6.900/s, no 7.000/s

**Qué pasaba.** `06` ADR-02 calculó la vuelta a p99 ≤ 250 ms con la capacidad libre de la base sin la reconsulta: 10.000 − 3.000 = 7.000/s, 12,9 s. La fase 7 agregó la reconsulta con tope (TAC-10, +100/s) y usó 6.900/s, 13,0 s. La nota 3 de `07` §8 lo explicaba, pero la plantilla conservó las dos cifras en secciones distintas.

**Corrección.** Una sola cifra en toda la entrega, la que cuenta todas las tácticas:

```
capacidad libre tras un cambio   10.000 − 3.000 − 100 (TAC-10) = 6.900 /s
drenaje con 1 copia              90.000 ÷ 6.900 = 13,0 s
drenaje con 4 copias [S46]       360.000 ÷ 6.900 = 52 s        (corrección 3)
```

**Lugares:** plantilla ADR-2 ("Hasta dónde llegan" y medida p99) y §6; HTML, `ADR` (ADR-02) e `INTER` (I1).

---

## 2. I2 · Dos volúmenes con nombres que se confunden

**Qué pasaba.** Son dos cifras correctas de dos cosas distintas, pero ningún texto decía cuál es cuál, y `03` §5.1 asignaba mal la de 3.000 M ("la búsqueda del identificador recorre este volumen"):

| Volumen | Cuenta | Qué es | Quién lo usa |
|---------|--------|--------|--------------|
| **~4.400 M de operaciones** | 24 M/día × 183 días | El **historial** que C11 obliga a conservar ≥ 6 meses [F1] | La **línea base** (opción A de ADR-03): busca el identificador en este historial |
| **~3.000 M de identificadores** | 24 M/día × 122 días | El **registro de identificadores** de TAC-04, que se conserva los 4 meses de conciliación [F24] y se borra por días | La **táctica** TAC-04 (opción B de ADR-03): su volumen da los ~300 GB [S41] |

**Corrección.** `03` §5.1, fila de los ~3.000 M: "Quién lo usa" pasa a decir "ADR-03, TAC-04: volumen del registro de identificadores (~300 GB)". En la plantilla y en el HTML, cada vez que aparece uno de los dos se nombra: "historial de 6 meses" o "registro de identificadores de 4 meses".

**Lectura que conviene decir en la sustentación.** La táctica no solo evita el duplicado: busca en un volumen más chico (3.000 M frente a 4.400 M) porque el registro guarda solo lo que la conciliación necesita, y por menos tiempo.

**Lugares:** plantilla §3 ("Otra dimensión") y ADR-3 (opción A); HTML, tabla de volúmenes de la pestaña "3 · Perfil de carga" y `ADR` (ADR-03).

---

## 3. I3 · "Razonamiento sobre el mecanismo" no es un tipo de cifra

**Qué pasaba.** La plantilla admite tres tipos: dato, supuesto y referencia (`01` §5). Tres fichas usaban un cuarto, "razonamiento sobre el mecanismo", para cifras que salen de cómo funciona la táctica. El razonamiento es legítimo como **forma de estimar** (va en "Cómo se estimó"), pero el **tipo** tiene que decir en qué premisa descansa la cifra. Esa premisa existía y no estaba escrita.

| Ficha | Cifra | Premisa que la sostiene | Tipo corregido |
|-------|-------|-------------------------|----------------|
| TAC-05 · Validar entradas (ADR-3) | 100 % de misma clave con datos distintos rechazadas | Que todo cambio que altere el saldo cambie el tipo o el monto, los dos campos del resumen | **Supuesto [S49]** para el 100 %; **supuesto [S43]** para la alerta en ≤ 1 min |
| TAC-06 · Usar un intermediario (ADR-3 y ADR-4) | 1 pieza nueva y 0 cambios en la interfaz de saldo por proveedor nuevo | Que el proveedor nuevo pida las mismas tres operaciones de saldo que la petición común ya sabe representar | **Supuesto [S50]** para los 0 cambios; **supuesto [S11]** para los 1 o 2 proveedores al año |

**Barrido.** Se revisaron los 11 campos "Tipo de la estimación" de la plantilla y los 10 `typ:` del HTML. Solo estos tres usaban el tipo inválido (TAC-06 aparece dos veces en la plantilla, en ADR-3 y en ADR-4). Los demás ya decían supuesto o referencia.

**Lugares:** plantilla ADR-3 (T2 y T3) y ADR-4 (T1); HTML, `TACS` (TAC-05 y TAC-06).

---

## 4. Cifras nuevas

| ID | Supuesto | Razón |
|----|----------|-------|
| S49 | Dos peticiones con la misma clave (proveedor, jugador, identificador) que cambiarían el saldo de forma distinta **difieren en el tipo o en el monto** | El efecto de una operación sobre el saldo lo fijan solo su tipo (descuento, abono o reversión) y su monto. Un cambio en otro campo, por ejemplo la ronda, no mueve el saldo: no es el ataque que mide ESC-03. Si un proveedor mandara un campo más que cambie el saldo (por ejemplo, la moneda), habría que agregarlo al resumen |
| S50 | Un proveedor nuevo pide al operador **las mismas tres operaciones de saldo** (descuento, abono y reversión), con los datos de la petición común | Es el modelo de la integración documentada [F24] y el de los 5 proveedores del caso. Si un proveedor trajera una operación distinta, por ejemplo un bono que paga el proveedor, cambiaría la petición común y con ella la interfaz de saldo: el "0 cambios" dejaría de valer para ese proveedor |

---

## 5. Inconsistencias que aparecieron al aplicar las correcciones

Al recalcular para las correcciones 1 a 3 se encontraron tres más. Ninguna la había señalado el profesor.

| # | Dónde | Qué decía | Qué es correcto | Corrección |
|---|-------|-----------|-----------------|------------|
| I4 | Plantilla ADR-2, "Hasta dónde llegan"; HTML `ADR` | "~39 s si cada operación llega 3 veces" | ~52 s con 4 copias [S46] | 3 |
| I5 | Plantilla §8 y §10; `08` §5; HTML `X1STEP` | TAC-03 deja de alcanzar desde ~7.600/s y el tope de 7.500 cumple con margen 1,07 | TAC-03 desde ~7.100/s; el tope de 7.500 incumple (375 s) | 2 y 3 |
| I6 | `02` §8, variante V3 | Descartaba V3 porque "ADR-01 perdería contra qué compararse" | Es el mismo argumento que señaló el profesor en el punto 1 | 1 |

---

## 6. Texto que reemplaza la sección 11 de la plantilla

*Para transcribir en `plantilla-entrega.md` §11.*

> - **Drenaje tras un cambio de servidor (corregida el 26 de noviembre de 2026).** La sección 6 usaba 6.900/s y el ADR-2 7.000/s. Queda 6.900/s, 13,0 s con 1 copia y ~52 s con 4 copias, porque incluye los 100/s de la reconsulta (TAC-10). `correcciones-feedback/04-inconsistencias.md` §1.
> - **Volúmenes del historial y del registro (corregida el 26 de noviembre de 2026).** El ADR-3 hablaba de ~4.400 M y la sección 3 de ~3.000 M sin decir que son dos cosas distintas: el historial de 6 meses donde busca la línea base y el registro de identificadores de 4 meses de TAC-04. Ahora cada cifra lleva su nombre. §2.
> - **Tipo de la estimación (corregida el 26 de noviembre de 2026).** TAC-05 y TAC-06 decían "razonamiento sobre el mecanismo", que no es un tipo de cifra. Pasan a supuesto, con las premisas S49 y S50 escritas. §3.
> - **Copias por operación y tope de X1 (corregida el 26 de noviembre de 2026).** La fuente F24 documenta 3 reintentos, es decir, hasta 4 envíos y no 3. Con 4, el tope de 7.500/s incumple; queda en el 65 % del límite medido de la base (6.500/s), con margen 1,3. `correcciones-feedback/02-limite-de-la-base.md` y `03-supuestos-sin-fuente.md`.

---

## 7. Verificación

| Comprobación | Estado |
|--------------|--------|
| Las cuentas cuadran | ✔ 10.000 − 3.000 − 100 = 6.900; 90.000 ÷ 6.900 = 13,04; 360.000 ÷ 6.900 = 52,2; 24 × 183 = 4.392 ≈ 4.400; 24 × 122 = 2.928 ≈ 3.000 |
| Ningún "Tipo de la estimación" usa un tipo fuera de dato, supuesto o referencia | ✔ §3, barrido de 11 + 10 campos |
| Cada supuesto nuevo tiene razón | ✔ S49 y S50 |
| Ningún archivo de fase se editó | ✔ |

---

## 8. Punto de control (cerrado el 26 de noviembre de 2026)

**Aprobado por el equipo:** las recomendaciones de cada decisión. Las variantes quedan registradas.

**Decisiones del equipo:**

1. **S49 y S50 como premisas de TAC-05 y TAC-06.** Variante para TAC-06: dejar "0 cambios" como referencia a F24 sin supuesto. Se descarta porque F24 documenta a un proveedor, no al sexto.
2. **Texto de la sección 11** (§6). La plantilla dice "solo la IA diligencia; no corrija lo anterior": se cumple, porque la sección lista lo detectado y la corrección vive en otros archivos, pero se declara que las secciones 1 a 10 sí se actualizaron.
