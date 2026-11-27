# Mapa de decisiones del Bloque 3

Las decisiones del Bloque 3, cada una con lo que se descartó, por qué y qué la reabriría, para responder en voz alta en unos 20 segundos.

**Para qué.** El profesor anunció cómo pregunta en la sustentación:

> A cada integrante le haré una pregunta del Bloque 3 y al menos dos del Bloque 4. Ninguna pregunta será sobre un dato exacto de una línea del escenario o de la plantilla. Les preguntaré cómo llegaron a sus decisiones: qué discutieron, qué descartaron y por qué.

Este archivo prepara esa pregunta y se lee solo: el caso está resumido en [El caso en un minuto](#el-caso-en-un-minuto) y cada identificador está en el [Glosario](#glosario). Las cuentas completas están en [`preguntas.md`](./preguntas.md) y el recorrido de la presentación en [`guion-sustentacion.md`](./guion-sustentacion.md), pero no hace falta abrirlos para entender lo que sigue.

**Fuente.** `bloque-3/plantilla-entrega.md` y `bloque-3/correcciones-feedback/`. Donde una fase y una corrección difieren, prevalece la corrección. Las rutas `archivo:línea` de cada entrada sirven para estudiar; no se citan en la sustentación.

**Qué es "lo que discutimos".** Lo que quedó escrito: las variantes de cada punto de control, las opciones descartadas de cada ADR y lo que cambió con el feedback. Los debates en persona que no quedaron escritos los agrega el equipo en [Lo que no quedó escrito](#lo-que-no-quedó-escrito).

## Cómo responder

- **Forma fija, tres frases.** "Decidimos X. Descartamos Y porque Z. Lo reabriría W." Si hay tiempo, una cuarta: qué cambió en el camino.
- **Unos 20 segundos.** Son ~45 palabras a 130 por minuto. El texto de **En 20 segundos** es una guía de lo que se dice, no un libreto.
- **Una cifra, solo si es el argumento.** El profesor no pregunta datos exactos. Una cifra entra cuando es la razón del descarte, no para mostrar que se sabe.
- **Si no se sabe, se dice de una vez.** "Eso no lo discutimos; lo que sí decidimos es…" o, sin más, "No lo sé". Después se calla.
- **Si interrumpe, se cierra.** Una frase con la decisión y se suelta la palabra. No se retoma el hilo anterior.
- **Al hablar se citan pestañas o secciones de la plantilla.** No se nombran archivos, fases, puntos de control ni hallazgos.

## El caso en un minuto

**El negocio.** Casino Andino es un casino en línea regulado en Colombia. No desarrolla juegos: integra los de **proveedores de juego** externos, cinco en total. Cada jugada pasa por la billetera del operador. El proveedor pide **descontar** el saldo al apostar, **abonar** al pagar un premio o **revertir** una operación anulada. Esa petición es la **operación de saldo**: ~3.000 por segundo en el pico, con una meta de respuesta p99 ≤ 250 ms. Si el operador tarda, el proveedor **reintenta** y la misma operación llega varias veces.

**El regulador.** Coljuegos exige un **sistema alterno** certificado, en un sitio separado del **sitio principal**, que reciba todo cambio "de inmediato" (obligación E1). También exige registrar cada operación y avisar ante una falla grave.

**Los retiros.** Antes de pagar un retiro, el operador revisa al jugador contra las **listas restrictivas** (sanciones y personas expuestas políticamente). Las entrega un **proveedor de listas** externo, que admite 5 consultas por segundo. Si el control no está disponible, no se paga ningún retiro: eso es **fallo cerrado**. Cuando llega una lista nueva, la **reconsulta** vuelve a revisar las 350.000 cuentas en ≤ 6 h.

**La línea base.** Es el sistema más simple que cumple el reglamento y opera, antes de aplicar tácticas. El sitio principal tiene un servidor de aplicación y un servidor de base de datos [S30], y el alterno repite esa composición. De cada ADR se toma la opción más simple. Contra esa línea base se mide si cada táctica hace falta.

**Ojo con "la base".** En este archivo, "la base" o "la base única" es **el servidor de base de datos**. "La línea base" es otra cosa: el conjunto de opciones más simples.

## Índice

| # | Grupo | Entradas |
|---|-------|----------|
| — | [El caso en un minuto](#el-caso-en-un-minuto) | Contexto mínimo |
| 1 | [Del caso al problema](#1-del-caso-al-problema) | D3-01 a D3-03 |
| 2 | [La línea base y el cuello](#2-la-línea-base-y-el-cuello) | D3-04 a D3-07 |
| 3 | [Las tácticas de cada ADR](#3-las-tácticas-de-cada-adr) | D3-08 a D3-12 |
| 4 | [Interacción y extensión X1](#4-interacción-y-extensión-x1) | D3-13 a D3-18 |
| — | [Lo que la plantilla dice que discutimos](#lo-que-la-plantilla-dice-que-discutimos) | Sección 10 de la plantilla |
| — | [Lo que no quedó escrito](#lo-que-no-quedó-escrito) | Para completar el equipo |
| — | [Glosario](#glosario) | Cada identificador y término |

**Las más probables (★):** D3-01, D3-04, D3-05, D3-08 y D3-16. Son decisiones con variantes en la mesa o que el feedback tocó. Si el tiempo de estudio es poco, se empieza por estas.

**Convenciones.**
- `F#` es una fuente citable y `S#` un supuesto con su razón. Los dos están en el [Glosario](#glosario), igual que T#, ESC-NN, ADR-NN, TAC-NN, V#, I# y X1.
- Los identificadores `D3-NN` son estables: una entrada nueva va al final de su grupo con el número siguiente libre.
- **Si repregunta** lista las preguntas del banco (`preguntas.md`) que conviene repasar si el profesor insiste. Cada código va con el texto de su pregunta. El prefijo dice de qué sección del banco es:

| Prefijo | Sección del banco de preguntas |
|---------|--------------------------------|
| NEG | El negocio y el caso |
| B2 | Lo que llega del Bloque 2 |
| MEC | Cómo funciona (el mecanismo) |
| NUM | Rehacer la cuenta |
| DEC | Por qué esto y no lo otro |
| SEN | Y si cambia un supuesto (sensibilidad) |
| ORI | De dónde sale cada cifra (origen) |
| FBK | Lo que cambió con el feedback |

---

## 1. Del caso al problema

### D3-01. La tensión dominante es T2 ★

**Decidimos:** encabezar la entrega con T2, Fiabilidad × Eficiencia de desempeño. Que no se pierda ninguna operación de saldo confirmada choca con responder a tiempo en el pico.

**Descartamos:**
- **T1, Seguridad × Desempeño.** Une el atributo más alto con Desempeño: revisar listas en cada retiro y hacer la reconsulta sin frenar el pico. Pero su ADR (ADR-01) vive en el camino del retiro, no en la operación de saldo, y el sizing quedaría desalineado de la tensión que lo encabeza (`01-punto-de-partida.md:46`).
- **T7, Seguridad × Compatibilidad.** Quien se haga pasar por un proveedor crea saldo, y cada proveedor trae su propio esquema de autenticación. Es un choque de integración, no de carga: con más operaciones por segundo no se agrava (`01-punto-de-partida.md:47`).

**Lo que cedimos:** T2 no incluye la Seguridad, el único atributo con 4 puntos (`01-punto-de-partida.md:40`).

**En el camino:** fue decisión del equipo entre las tres, con T2 como recomendación (`01-punto-de-partida.md:49`).

**En 20 segundos:** "Elegimos T2 porque vive en la operación de saldo, la misma que dimensionamos, y es la que más empeora con la carga. T1 la descartamos porque su ADR vive en el retiro, y T7 porque es de integración y no crece con la carga."

**Si repregunta:**
- B2-01: ¿Cuál es la tensión dominante y por qué esa?
- NEG-02: ¿Cuál es la operación crítica y por qué esa?

### D3-02. Una sola operación crítica: el saldo

**Decidimos:** dimensionar una sola operación crítica, la operación de saldo que pide el proveedor de juego. El retiro de ADR-01 va como "otra dimensión que importa".

**Descartamos:**
- **Dos operaciones críticas, saldo y retiro.** La plantilla pide una sola cadena de cálculo, y la extensión X1 (el pico multiplicado por 5) habría que aplicarla dos veces (`01-punto-de-partida.md:134`).

**Lo reabriría:** que la carga del retiro compitiera con la del saldo por el mismo componente.

**En 20 segundos:** "Elegimos el saldo porque es la de mayor volumen y tres de los cuatro ADR le agregan trabajo al mismo paso. El retiro no lo dejamos afuera: va como otra dimensión, porque se mide en consultas de la reconsulta y no en operaciones de saldo."

**Si repregunta:**
- NEG-02: ¿Cuál es la operación crítica y por qué esa?
- NEG-07: ¿Por qué ADR-01 se mide en otra dimensión?

### D3-03. Copiar segundos después cumple el reglamento

**Decidimos:** leer el "de inmediato" de E1 (el reglamento exige un sistema alterno que reciba todo cambio "de inmediato") como la forma mínima que cumple la norma. La línea base copia al alterno segundos después de confirmar (`02-linea-base.md:96`).

**Descartamos:**
- **Copiar antes de confirmar como piso.** Con esa lectura, la opción A de ADR-02 (confirmar solo después de grabar en los dos sitios) sería parte de la línea base y no una táctica (`02-linea-base.md:96`).
- **Un repuesto en frío.** Sería más simple, pero un alterno que se enciende cuando hace falta no recibe los cambios de inmediato y no cumple E1 (`02-linea-base.md:98`).

**Lo reabriría:** que el regulador lea "de inmediato" como "antes de confirmar".

**En 20 segundos:** "Leímos 'de inmediato' como la forma mínima que cumple: copiar segundos después. Si se lee como 'antes de confirmar', la copia en dos sitios deja de ser táctica y pasa a ser el piso. La diferencia entre las dos lecturas es justo la pérdida que mide ESC-02."

**Si repregunta:**
- MEC-02: Si hay sistema alterno, ¿por qué la línea base pierde operaciones?

[↑ Volver al índice](#índice)

---

## 2. La línea base y el cuello

### D3-04. La línea base es la opción más simple de cada ADR ★

**Decidimos:** armar la línea base con un servidor de aplicación y un servidor de base de datos. De cada ADR se tomó la opción con menos piezas que cumple el reglamento y opera. Esa es la variante V1.

**Descartamos:**
- **V2, dos servidores de aplicación detrás de un distribuidor de entrada.** Se parece más a una plataforma real, pero mete "Múltiples copias de cómputo", que es una táctica, dentro de la línea base (`02-linea-base.md:153`).
- **V3, consultar al proveedor de listas en cada retiro** (opción B de ADR-01 en lugar de la A). No es la más simple: agrega una dependencia externa en cada retiro y exige una respuesta en menos de 1 s que ninguna fuente da (`correcciones-feedback/01-linea-base-mas-simple.md:65`).

**En el camino:** en el punto 1 del feedback, el profesor señaló que "la línea base se armó para perder". La corrección:
- se retiró la frase "si no, las tácticas no tendrían contra qué compararse";
- cada opción dice ahora en qué condición cumpliría (`correcciones-feedback/01-linea-base-mas-simple.md:26`);
- la segunda razón contra V3 se retiró: si una opción simple cumple, el ADR se cierra sin táctica, no se descarta la opción (`correcciones-feedback/01-linea-base-mas-simple.md:63`).

**Lo reabriría:** que una de las opciones simples cumpliera su medida. Entonces su táctica sobra.

**En 20 segundos:** "De cada ADR tomamos la opción con menos piezas que cumple el reglamento. No la armamos para perder: si alguna cumplía, la conclusión era que su táctica sobraba. Así lo corregimos con el feedback: ahora cada opción dice en qué condición cumpliría."

**Si repregunta:**
- FBK-02: Punto 1: ¿la línea base se armó para perder?
- MEC-01: Recorre la línea base paso a paso.

### D3-05. El cuello es la base única, y el proveedor de listas va como dependencia ★

**Decidimos:** variante A. La base única (el servidor de base de datos, al 30 % de uso en el pico) es el cuello de la operación de saldo. El proveedor de listas va como la dependencia que ya se satura: la reconsulta le pide más de tres veces lo que admite (`04-cuello-de-botella.md:224`).

**Descartamos:**
- **Variante B, el proveedor de listas como componente.** Responde de forma literal a "¿qué se satura primero hoy?". Pero la plantilla pide la carga en jugadores o en tasa, y el proveedor se mide en cuentas por reconsulta. Además separaba esa sección de las secciones de Perfil de carga, Resumen de límites y Extensión (3, 7 y 8) (`04-cuello-de-botella.md:225`).

**Lo que cedimos:** el campo "componente que se satura primero" nombra un componente que en el pico no se satura. Hay que explicarlo de frente.

**En el camino:** con el feedback, el primer cuello quedó atado a S36, el descuento propio de −30 % sobre una prueba pública de la base. Con el límite de diseño se satura primero la base. Si rinde lo que midió la prueba pública, se satura antes el servidor de aplicación, y ese se resuelve comprando otro (`correcciones-feedback/02-limite-de-la-base.md:183`).

**En 20 segundos:** "Pusimos la base como cuello aunque en el pico no se satura, y el proveedor de listas como la dependencia que ya se satura. Descartamos poner al proveedor como componente porque se mide en cuentas por reconsulta, no en jugadores, y rompía la cadena con el resto."

**Si repregunta:**
- NUM-04: ¿Qué uso tiene la base en el pico?
- NUM-05: ¿Hasta cuántos jugadores aguanta la línea base?
- SEN-01: ¿Y si la base no rinde 10.000/s sino 7.000 o 14.000?

### D3-06. El perfil de carga se queda con las cifras de la ficha

**Decidimos:** ~86.000 activos el día pico [S31] y la cota de ráfaga de ~4.000 operaciones de saldo por segundo [S6] como cifra de diseño (`03-perfil-de-carga.md:268`).

**Descartamos:**
- **~60.000 activos con sesiones de ~65 min.** Queda registrada como variante (`03-perfil-de-carga.md:268`).
- **Reemplazar la cota por la reconstrucción de ~3.560/s.** La reconstrucción rehace la cuenta juego por juego. No se cambia la ficha: la reconstrucción queda como prueba de que la cota es conservadora (`03-perfil-de-carga.md:269`).

**Lo reabriría:** una fuente que contradiga el ritmo de juego o la mezcla. Por eso se agregaron después F44 (el tiempo mínimo entre giros de tragamonedas) y F45 (el peso de las tragamonedas en el ingreso), con su sensibilidad.

**En 20 segundos:** "Cuando reconstruimos la ráfaga nos dio menos que la cota de la ficha. No cambiamos la ficha: dejamos la cota como cifra de diseño y la reconstrucción como prueba de que es conservadora. Preferimos quedar del lado seguro antes que reescribir el Bloque 2."

**Si repregunta:**
- NUM-01: ¿De dónde salen las ~3.000 operaciones de saldo por segundo?
- NUM-03: ¿Cuántas veces el promedio es el pico?
- SEN-03: ¿Y si los jugadores giran más rápido o hay más en tragamonedas?

### D3-07. El límite de la base es un rango, no un número

**Decidimos:** dar el límite de la base como un rango de 7.000 a 14.000 operaciones/s, con 10.000/s de diseño, y comprobar cada conclusión con los tres valores (`correcciones-feedback/02-limite-de-la-base.md:182`).

**Descartamos:**
- **Un solo número de 10.000/s.** Así estaba en la entrega. Dependía de un descuento propio sin medir [S36]. Es el punto 2 del feedback: "el límite de la base depende de un descuento propio".
- **Caso pesimista de −40 %.** Se eligió −50 % (`correcciones-feedback/02-limite-de-la-base.md:182`).

**Lo reabriría:** la prueba de capacidad. Mide el límite real antes de operar, y el tope de X1 se ajusta con esa medida.

**En 20 segundos:** "El límite sale de una prueba pública con un descuento nuestro que no medimos. Por eso lo damos como rango y cada conclusión se prueba con los tres valores. El rango cambia qué se satura primero, pero no cambia ninguna opción elegida."

**Si repregunta:**
- FBK-03: Punto 2: ¿qué se hizo con el límite que dependía de un descuento propio?
- ORI-03: ¿De dónde sale el límite de 10.000/s?
- SEN-01: ¿Y si la base no rinde 10.000/s sino 7.000 o 14.000?

[↑ Volver al índice](#índice)

---

## 3. Las tácticas de cada ADR

### D3-08. ADR-02: confirmar por mayoría de tres en el sitio principal ★

**Decidimos:** opción C. El sitio principal tiene tres servidores de base de datos y confirma una operación cuando dos de los tres la grabaron. Usa tres tácticas: TAC-01 (redundancia activa, 2 de 3), TAC-02 (latido, que detecta en milisegundos al servidor caído) y TAC-03 (reconfiguración, que hace que los dos que quedan elijan al que tiene todo y sigan en ≤ 30 s).

**Descartamos:**
- **A, confirmar en dos sitios.** Cumple la pérdida cero y la latencia. Pero un solo enlace entre sitios al 99,9 % [S39] deja 43,2 min al mes sin enlace, y ese es todo el margen de disponibilidad [S13] (`06-adrs.md:154`).
- **B, grabar local y copiar después.** Es la línea base y pierde operaciones confirmadas (`06-adrs.md:155`).

**En el camino:** como variantes quedaron "A sobre C" con dos enlaces y "A sola" (`05-tacticas-y-efecto.md:213`). Con el feedback, la condición de revisión (a) del ADR pasó de un número fijo a "el 75 % del límite medido", y la opción no cambió (`correcciones-feedback/02-limite-de-la-base.md:134`).

**Lo reabriría** (son las condiciones de revisión del ADR):
- un pico sostenido sobre el 75 % del límite medido;
- más de 20 cambios de servidor al mes;
- una copia al alterno atrasada más de 5 s.

**En 20 segundos:** "Elegimos la mayoría de tres en el sitio principal. Confirmar en dos sitios cumplía la latencia, pero un solo enlace se come el margen de disponibilidad. Grabar y copiar después es la línea base: pierde operaciones. Lo reabre un pico sobre el 75 % del límite."

**Si repregunta:**
- DEC-01: En ADR-02, ¿por qué no confirmar en dos sitios (opción A)?
- DEC-02: En ADR-02, ¿por qué no grabar local y copiar después (opción B)?
- MEC-04: ¿Por qué tres servidores y no dos?
- SEN-07: ¿Y si cae un segundo servidor o el sitio completo?

### D3-09. ADR-03: el registro de identificadores, con solo la traducción del protocolo

**Decidimos:** opción B, más la capa de traducción de C. TAC-04 es el registro de identificadores: se anota en la misma transacción que cambia el saldo, y una repetición recibe la respuesta guardada. TAC-05 rechaza y alerta si llega el mismo identificador con otro tipo o monto. TAC-06 es la pieza por proveedor que traduce su protocolo.

**Descartamos:**
- **A, buscar en el historial.** Dos copias que se solapan pasan las dos la búsqueda antes de que alguna quede grabada (`06-adrs.md:237`).
- **La memoria de 24 h de C.** No ve una reversión reenviada días después, dentro de los 4 meses de conciliación [F24], y se borra si el traductor cae. De C solo se toma la traducción (`06-adrs.md:238`).

**En el camino:** las premisas de TAC-05 y TAC-06 pasaron a ser supuestos escritos, S49 y S50. Viene del punto 4 del feedback: la plantilla decía "Ninguna detectada" en inconsistencias, y las había.

**Lo reabriría:** datos o volumen diario por encima del umbral, más rechazos legítimos de los tolerados, o un proveedor que reutilice identificadores (`06-adrs.md:279`).

**En 20 segundos:** "Elegimos el registro de identificadores porque es lo único que da cero duplicados cuando dos copias llegan a la vez. De la otra opción solo tomamos la traducción: su memoria de un día no ve una reversión reenviada semanas después, y se borra si se cae."

**Si repregunta:**
- DEC-04: En ADR-03, ¿por qué B con la traducción de C?
- MEC-07: ¿Cómo evita TAC-04 un doble abono si dos copias llegan a la vez?
- MEC-08: ¿Por qué la clave incluye al jugador?

### D3-10. ADR-04: firma por petición en la pieza de cada proveedor

**Decidimos:** opción B. La pieza de cada proveedor (TAC-06) verifica la firma del contenido de cada petición con el esquema de ese proveedor (TAC-07). Los rechazos se agrupan y se avisan al equipo de seguridad (TAC-08, informar a los actores).

**Descartamos:**
- **A, la clave fija.** Deja pasar la copia legítima con el monto modificado. Rechaza solo 2 de las 3 peticiones falsas de la batería de prueba, ~67 % (`06-adrs.md:321`).
- **C, un esquema único del operador.** Los proveedores traen el suyo y no aceptan cambiarlo [S29]. Además, un certificado vencido cortaría a un proveedor completo (`06-adrs.md:322`).
- **La táctica "Detectar retraso del mensaje".** Necesita una hora firmada, y S42 solo garantiza que se firma el contenido, no la hora. El desfase de relojes rompería el límite de rechazos legítimos (`05-tacticas-y-efecto.md:249`).

**Lo reabriría:** un proveedor que no firme, más rechazos legítimos de los tolerados o una verificación demasiado lenta (`06-adrs.md:363`).

**En 20 segundos:** "Elegimos verificar la firma de cada proveedor en su propia pieza. La clave fija dejaba pasar el monto modificado, y un esquema único exigía que los proveedores cambiaran el suyo, cosa que no harían. Detectar retraso lo descartamos porque no hay hora firmada."

**Si repregunta:**
- DEC-05: En ADR-04, ¿por qué la firma por proveedor (B) y no un esquema único (C)?
- MEC-11: ¿Por qué la firma detecta el monto modificado y la clave fija no?

### D3-11. ADR-04: no se integra un proveedor que no firme

**Decidimos:** la Decision de ADR-04 dice que no se integra un proveedor que no firme el contenido de sus peticiones (`06-adrs.md:428`).

**Descartamos:**
- **Integrarlo con un tope de monto por abono y una alerta en cada abono atípico.** Exigiría un supuesto nuevo sin fuente (`06-adrs.md:383`).

**Lo reabriría:** es la condición de revisión (a) de ADR-04. La medida depende de S42 (a): que los 5 proveedores firmen, como en las dos integraciones documentadas [F24][F26].

**En 20 segundos:** "Si un proveedor no firma, la copia con el monto modificado pasa y la batería no llega al cien por ciento. Integrarlo con tope y alerta pedía un supuesto que no teníamos. Preferimos una regla clara: no se integra."

**Si repregunta:**
- SEN-05: ¿Y si un proveedor no firma el contenido de sus peticiones?

### D3-12. ADR-01: lista propia en memoria y reconsulta a ritmo fijo

**Decidimos:** opción C. Con TAC-09, el servidor de aplicación guarda en memoria la lista vigente, y cada retiro se evalúa contra ella aunque la reconsulta no haya terminado. Con TAC-10, la reconsulta recorre las cuentas contra esa lista propia a un ritmo fijo de 50 cuentas/s.

**Descartamos:**
- **A, retener el retiro hasta terminar la reconsulta.** El retiro espera hasta ~19,4 h: 350.000 cuentas a las 5 consultas/s que admite el proveedor de listas (`06-adrs.md:72`).
- **B, consultar al proveedor en cada retiro.** El proveedor ya está saturado por la reconsulta y, con fallo cerrado, su caída detiene todos los retiros (`06-adrs.md:73`).

**En el camino:** como variantes quedaron reconsultar a 100/s y guardar la lista en la base (`05-tacticas-y-efecto.md:326`).

**Lo reabriría:** muchas más cuentas, una lista que tarde demasiado en cargar, o un proveedor que deje de entregar la lista completa (`06-adrs.md:112`).

**En 20 segundos:** "Elegimos tener la lista vigente en memoria. Retener el retiro lo dejaba esperando casi un día. Preguntarle al proveedor en cada retiro dependía de alguien ya saturado, y con fallo cerrado su caída frenaba todos los retiros."

**Si repregunta:**
- DEC-03: En ADR-01, ¿por qué la lista propia (C) y no las otras dos?
- MEC-13: ¿Cómo funciona la lista vigente de ADR-01 (TAC-09) y qué pasa mientras carga?
- MEC-14: Si la reconsulta ya no le pregunta al proveedor, ¿para qué limitarla a 50 cuentas/s (TAC-10)?
- SEN-04: ¿Y si el proveedor de listas solo admite 1 consulta/s?

[↑ Volver al índice](#índice)

---

## 4. Interacción y extensión X1

### D3-13. La interacción principal es I1

**Decidimos:** presentar I1 como la interacción de la sección 6 de la plantilla (Interacción entre las tácticas). En I1, TAC-03 alimenta a ESC-03: mientras se reconfigura la base (≤ 30 s sin saldo), los proveedores reintentan, y esos reintentos llegan como copias, que es justo el estímulo de ESC-03. Es la única interacción donde una táctica crea el estímulo de otro escenario. Las demás se listan en una frase (`07-interaccion-y-limites.md:282`).

**Descartamos:**
- **I3, el tiempo que suman las tácticas al saldo** (~2 ms de los 250). Es más fácil de defender, pero no muestra una interacción real entre ADR (`07-interaccion-y-limites.md:282`).

**En 20 segundos:** "Elegimos I1 porque es la única donde una táctica le crea trabajo a otro escenario: el cambio de servidor provoca reintentos que llegan como copias. La suma de milisegundos era más fácil de defender, pero no mostraba una interacción."

**Si repregunta:**
- MEC-06: ¿Qué pasa con las operaciones en curso durante la Reconfiguración (TAC-03)?
- SEN-06: ¿Cuántas copias por operación aguanta un cambio de servidor?

### D3-14. Un solo tope de alertas falsas para dos tácticas

**Decidimos:** el tope de 240 alertas falsas al día [S27] es común a TAC-05 (rechazo de repeticiones con otro monto) y TAC-07 (rechazo de firmas). Las dos tácticas dejan sus rechazos en el mismo canal de alertas de TAC-08, que atiende el equipo de seguridad (`07-interaccion-y-limites.md:165`, `07-interaccion-y-limites.md:283`).

**Descartamos:**
- **Un tope por fuente.** Daría el doble al día, y las frases de cada ADR seguirían diciendo "hasta 240" (`07-interaccion-y-limites.md:283`).

**Lo que cedimos:** ninguna de las dos lecturas rompe el plazo de alerta de ≤ 5 min (`07-interaccion-y-limites.md:166`). La elección es de coherencia, no de capacidad.

**En 20 segundos:** "Las dos tácticas alertan por el mismo canal al mismo equipo de seguridad. Con un tope por fuente, el equipo recibía el doble y cada ADR seguía diciendo 240. Lo dejamos común para que el número escrito sea el que de verdad llega."

**Si repregunta:**
- MEC-12: ¿Cómo alerta Informar a los actores (TAC-08) sin inundar al equipo de seguridad?

### D3-15. X1 se lee de forma literal y la otra lectura se muestra al lado

X1 es la extensión que puso el profesor: "Un evento, una campaña o una alianza multiplica por 5 la tasa del pico de su operación crítica durante 2 horas. El resto del perfil de carga se mantiene." En nuestro caso, el saldo pasa de ~3.000 a ~15.000 operaciones/s.

**Decidimos:** leer "el resto del perfil se mantiene" de forma literal: solo crece la tasa del saldo, con los mismos 12.000 conectados (`08-extension.md:256`).

**Descartamos:**
- **60.000 conectados como única lectura.** Es la coherente con nuestros números, porque con 12.000 cada jugador haría tres veces más operaciones que el juego más rápido. Pero no es lo que dice el enunciado. Se muestra al lado (`08-extension.md:256`).

**En 20 segundos:** "El enunciado dice que el resto del perfil se mantiene. Lo tomamos literal, aunque nuestros números sugieren más jugadores, y mostramos la otra lectura al lado. Lo dejamos escrito como algo que discutimos y no resolvimos: la base se satura igual en las dos."

**Si repregunta:**
- SEN-08: ¿Y si X1 se lee como 60.000 jugadores y no como 12.000?

### D3-16. Ante X1: admitir hasta un tope y priorizar abonos, no más servidores ★

**Decidimos:** dos tácticas de Controlar la demanda. Limitar la tasa de eventos fija un tope de admisión hacia la base. Priorizar eventos, al llegar al tope, rechaza descuentos nuevos y sigue aceptando abonos y reversiones.

**Descartamos:**
- **Comprar más servidores.** El servidor de aplicación se multiplica sin tocar un ADR, pero la base no: todas las escrituras del saldo pasan por un solo servidor (`08-extension.md:149`).
- **Un tope cerca de la saturación.** Rechaza menos jugadas, pero deja la base al límite y la cola de reintentos de un cambio de servidor no se vacía nunca (`08-extension.md:257`).

**En el camino:** el tope se fijó primero en 7.500/s. Al leer completa la fuente de reintentos [F24], las copias por operación pasaron de 3 a 4 [S46]: una operación sin respuesta llega hasta 4 veces. Con eso, 7.500 dejó de cumplir. El tope quedó como regla: el 65 % del límite medido, que es 6.500/s con el de diseño. Así los reintentos de un cambio de servidor se vacían con margen 1,3 sin importar el descuento: tardan ~229 s de los 300 s permitidos. Como variantes quedaron 0,70 y 0,60 del límite (`correcciones-feedback/02-limite-de-la-base.md:181`).

**Lo reabriría:** un límite medido por debajo del caso pesimista. Con él, el tope queda cerca del pico normal.

**En 20 segundos:** "Más servidores no sirve porque la base no se multiplica. Admitimos hasta un tope y rechazamos descuentos, no abonos: cada descuento crea un premio por pagar. Con el feedback el tope dejó de ser un número y pasó a ser el 65 % del límite medido."

**Si repregunta:**
- DEC-06: ¿Por qué no simplemente más servidores?
- DEC-09: En X1, ¿por qué rechazar descuentos y seguir aceptando abonos?
- FBK-03: Punto 2: ¿qué se hizo con el límite que dependía de un descuento propio?
- FBK-04: ¿Por qué el 65 % y no otro porcentaje?

### D3-17. La táctica que se rompe primero es TAC-03

**Decidimos:** declarar en la plantilla que la reconfiguración (TAC-03) es la que se rompe al subir la carga, y mencionar después la saturación de la base (`08-extension.md:258`).

**Descartamos:**
- **Decir solo que se saturan la base y TAC-01.** Era más simple e incondicional, pero no mostraba la interacción I1 llevada al límite (`08-extension.md:258`).

**En el camino:** con las 4 copias, el punto donde se rompe TAC-03 bajó de ~7.600/s a ~7.100/s.

**En 20 segundos:** "Antes de que la base se sature, se rompe la reconfiguración: con más carga, los reintentos de un cambio de servidor ya no drenan a tiempo. Lo elegimos porque muestra la misma interacción del punto anterior llevada al límite, y no solo que la base se llena."

**Si repregunta:**
- NUM-11: ¿Desde qué tasa se rompe la Reconfiguración (TAC-03)?

### D3-18. ADR-05 se declara como ADR nuevo y solo se esboza

**Decidimos:** declarar la respuesta a X1 como un ADR nuevo, ADR-05 ("Admisión de operaciones de saldo bajo sobrecarga"), y esbozarlo sin tocar el Bloque 2. No reemplaza a ADR-02 (`08-extension.md:259`).

**Descartamos:**
- **Formalizarlo ahora con un escenario propio (ESC-06) y su Context.** Propaga la cadena del Bloque 2 y choca con nuestro propio criterio de escenario crítico: un escenario es crítico si cumplirlo le cuesta a otro atributo alto, y ADR-05 sacrifica Adecuación funcional, que tiene 2 puntos (`08-extension.md:259`).
- **Reemplazar ADR-02.** ADR-02 sigue resolviendo la caída de un servidor; X1 dispara su condición de revisión (a), pero no la invalida.

**En 20 segundos:** "Lo declaramos como ADR nuevo porque responde otra pregunta: qué admitir bajo sobrecarga, no cómo sobrevivir a una caída. No lo formalizamos porque, con nuestro propio criterio, sacrificar adecuación funcional no lo hace crítico. Lo dejamos escrito como algo no resuelto."

**Si repregunta:**
- DEC-08: ¿Por qué X1 lleva a un ADR nuevo y no a reemplazar ADR-02?

[↑ Volver al índice](#índice)

---

## Lo que la plantilla dice que discutimos

La sección 10 de la plantilla, "Lo que el equipo reconoce", tiene un campo "Lo que más discutimos como equipo y no resolvimos". Las dos respuestas ya escritas son D3-15 (cómo leer X1) y D3-18 (si X1 merece un ADR propio). Si el profesor pregunta "¿qué discutieron?", esas dos son la respuesta más directa, porque ya están en la entrega.

La misma sección lista los tres números de los que el equipo está menos seguro: el límite de la base (D3-07), las copias por operación (D3-16) y el límite del proveedor de listas (D3-12, SEN-04).

## Lo que no quedó escrito

**Decisión del equipo.** Este archivo solo trae lo que está en los documentos. La guía para discutir las decisiones ★ en una sesión de 60 minutos está en [`bloque-4/discusion-del-equipo.md`](../bloque-4/discusion-del-equipo.md); sus conclusiones se copian aquí. Si el equipo discutió en persona algo que no quedó escrito, lo agrega aquí, en el mismo formato: qué se discutió, quién lo planteó, qué se descartó y por qué. Ejemplos de preguntas que conviene tener resueltas:

- ¿Quién propuso T2 y qué argumento convenció al resto?
- ¿Hubo desacuerdo sobre leer X1 de forma literal?
- ¿Qué fue lo más difícil de aceptar del feedback?

| Decisión | Qué se discutió | Qué se descartó y por qué |
|----------|-----------------|---------------------------|
| | | |

---

## Glosario

Todo lo que el archivo nombra con un identificador. Donde una fase y una corrección difieren, aquí va la cifra de la corrección.

### Atributos y tensiones

Reparto de los 18 puntos entre los ocho atributos ISO 25010: Seguridad 4, Fiabilidad 3, Desempeño (Eficiencia de desempeño) 3, Compatibilidad 3, Adecuación funcional 2, y Usabilidad, Mantenibilidad y Portabilidad 1 cada uno. Un atributo es alto con 3 o más puntos.

| ID | Atributos | Qué choca |
|----|-----------|-----------|
| T1 | Seguridad × Desempeño | Revisar listas en cada retiro y hacer la reconsulta de 350.000 cuentas en ≤ 6 h, sin degradar el pico de saldo |
| T2 | Fiabilidad × Desempeño | Ninguna operación confirmada se pierde y el alterno queda al día "de inmediato", pero la respuesta sigue en p99 ≤ 250 ms |
| T3 | Compatibilidad × Fiabilidad | Los proveedores reintentan a su manera y una repetición no puede cobrar ni pagar dos veces |
| T7 | Seguridad × Compatibilidad | Quien se haga pasar por un proveedor crea saldo, y cada proveedor trae su propio esquema de autenticación |

### Escenarios (Bloque 2)

| ID | Tensión | Estímulo | Medida principal |
|----|---------|----------|------------------|
| ESC-01 | T1 | Retiro de un jugador que entró a una lista hace 30 min, con la reconsulta en curso | 0 retiros pagados a listados; evaluación p95 ≤ 1 s; reconsulta ≤ 6 h |
| ESC-02 | T2 | Cae por hardware el servidor de saldo en el pico | 0 operaciones confirmadas perdidas; servicio restablecido ≤ 15 min; p99 ≤ 250 ms a los 5 min |
| ESC-03 | T3 | Un proveedor envía 3 veces el mismo abono | 0 duplicados; respuestas idénticas en p99 ≤ 250 ms; datos distintos rechazados con alerta ≤ 5 min |
| ESC-04 | T6, no crítico | 720 abonos de un juego en el mismo segundo | p99 ≤ 250 ms |
| ESC-05 | T7 | Abono falsificado a nombre de un proveedor | 100 % de la batería rechazada; ≤ 0,001 % de legítimas rechazadas; alerta ≤ 5 min |

ESC-06 no existe: es el escenario propio de ADR-05, que se descartó (D3-18).

### ADR y sus opciones

| ADR | Qué decide | A | B | C | Elegida |
|-----|------------|---|---|---|---------|
| ADR-01 | Cómo evaluar retiros contra una lista recién recibida | Retener los retiros hasta que termine la reconsulta | Consultar al proveedor de listas en cada retiro | Lista vigente propia, separada de la reconsulta | C (TAC-09, TAC-10) |
| ADR-02 | Que lo confirmado sobreviva a la caída de un servidor | Confirmar tras grabar en los dos sitios | Grabar local y copiar al alterno después | Confirmar por mayoría de 3 servidores en el sitio principal | C (TAC-01 a TAC-03) |
| ADR-03 | Qué hacer con las peticiones repetidas | Buscar el identificador en el historial | Registro de identificadores en la misma transacción del saldo | Traductor por proveedor que filtra repetidos de las últimas 24 h | B con la traducción de C (TAC-04 a TAC-06) |
| ADR-04 | Cómo verificar que una petición viene del proveedor | Clave fija y direcciones de red permitidas | Firma de cada petición, verificada en una pieza por proveedor | Un esquema único del operador para todos | B (TAC-06 a TAC-08) |
| ADR-05 | Qué admitir bajo sobrecarga (X1) | — | — | — | Tope del 65 % del límite medido y prioridad a abonos y reversiones; solo esbozado |

Las **condiciones de revisión** son lo que obligaría a reabrir un ADR. La (a) de ADR-02 es un pico sostenido sobre el 75 % del límite medido (~7.500/s con el de diseño). La (a) de ADR-04 es un proveedor que no firme el contenido de sus peticiones.

### Tácticas

| TAC | Nombre en el catálogo | Qué hace aquí |
|-----|-----------------------|---------------|
| TAC-01 | Redundancia activa | Tres servidores de base de datos; se confirma cuando 2 de 3 grabaron en disco |
| TAC-02 | Latido | Señal periódica entre los tres; si falta durante 150 a 300 ms, el que atiende se declara caído |
| TAC-03 | Reconfiguración | Los dos que quedan eligen al que tiene el registro completo y siguen; ≤ 30 s sin saldo |
| TAC-04 | Transacciones | Registro de identificadores (proveedor + jugador + identificador) en la misma transacción del saldo; una repetición recibe la respuesta guardada |
| TAC-05 | Validar entradas | El mismo identificador con otro tipo o monto se rechaza y se alerta |
| TAC-06 | Usar un intermediario | Una pieza por proveedor traduce su protocolo a la petición común; la usan ADR-03 y ADR-04 |
| TAC-07 | Verificar integridad del mensaje | Verifica la firma del contenido con el esquema y la clave de cada proveedor |
| TAC-08 | Informar a los actores | Agrupa los rechazos por origen en ventanas de 1 min y alerta al equipo de seguridad |
| TAC-09 | Múltiples copias de datos | Lista vigente en la memoria del servidor de aplicación; los retiros se evalúan contra ella |
| TAC-10 | Limitar la tasa de eventos | La reconsulta recorre las cuentas contra la lista propia a 50 cuentas/s (~1,9 h) |

Las dos tácticas de X1, Limitar la tasa de eventos y Priorizar eventos, son de ADR-05 y no llevan número TAC.

### Variantes e interacciones

| ID | Qué es |
|----|--------|
| V1 | Línea base elegida: la opción más simple de cada ADR, con un servidor de aplicación y uno de base de datos |
| V2 | Dos servidores de aplicación detrás de un distribuidor de entrada |
| V3 | La V1, pero consultando al proveedor de listas en cada retiro |
| Variante A del cuello | La base es el cuello del saldo y el proveedor de listas es la dependencia que ya se satura (elegida) |
| Variante B del cuello | El proveedor de listas como cuello principal |
| I1 | El cambio de servidor de TAC-03 deja una cola de reintentos que es el estímulo de ESC-03; con 4 copias por operación se vacía en ~52 s |
| I2 | El latido puede declarar caído a un servidor sano ante una pausa de red de más de 300 ms: ~30 s sin saldo |
| I3 | Las tácticas suman ~2 ms a la respuesta del saldo, de los 250 ms de meta |
| I4 | La reconsulta a ritmo fijo sube el uso de la base del 30 % al 31 % |
| I5 | TAC-05 y TAC-07 alimentan a TAC-08 con hasta 240 alertas falsas al día |
| I6 | Si se multiplican los servidores de aplicación, también se multiplica la lista en memoria de TAC-09 |

En las correcciones del feedback, "I1" a "I6" nombran otra cosa: las inconsistencias que señaló el punto 4.

### Obligación, fuentes y supuestos

| ID | Qué dice |
|----|----------|
| E1 | Obligación del reglamento: sistema alterno con la misma certificación, al que se replica "de inmediato" todo cambio |
| F1 | Requerimientos técnicos de Coljuegos para juegos operados por internet (resolución de 2016, modificada en 2022) |
| F24 | Documentación de la billetera de un agregador de juegos: 3 reintentos con 1 s de espera y conciliación de 4 meses |
| F26 | Documentación de la billetera de otro proveedor: los identificadores son únicos solo por jugador |
| F44 | Regulador británico: mínimo 2,5 s entre giros de tragamonedas |
| F45 | Regulador británico: las tragamonedas son ~84 % del ingreso del casino en línea |
| S6 | Ritmo de juego por tipo (tragamonedas cada 5 s, ruleta 30 s…), con cada jugada como un descuento más un abono: ~3.000 operaciones/s y ráfaga de ~4.000 |
| S13 | Disponibilidad del 99,9 % para el juego y el saldo: 43,2 min al mes de margen |
| S27 | Se tolera rechazar ≤ 0,001 % de las peticiones legítimas: ~240 al día |
| S29 | Cada uno de los 5 proveedores trae su esquema de autenticación y no lo cambia |
| S30 | Línea base con 1 servidor de aplicación y 1 de base de datos, igual en el alterno |
| S31 | El día pico es 2,4 veces el promedio: ~86.000 jugadores activos |
| S36 | Límite de la base: una prueba pública de rendimiento (~14.000 transacciones/s) con un descuento propio de −30 %, ~10.000/s |
| S39 | El enlace entre los dos sitios tiene 99,9 % de disponibilidad |
| S42 | (a) los 5 proveedores firman el contenido de sus peticiones, pero no la hora; (b) a (d) tamaño y carga de la lista, tiempo de evaluación y ritmo de la reconsulta |
| S46 | Una operación sin respuesta llega hasta 4 veces: el envío y 3 reintentos [F24] |
| S49 | Una repetición que cambia el saldo difiere en tipo o monto (premisa de TAC-05) |
| S50 | Un proveedor nuevo usa las mismas 3 operaciones de saldo (premisa de TAC-06) |

### X1 y retroalimentación

**X1**, texto del enunciado: "Un evento, una campaña o una alianza multiplica por 5 la tasa del pico de su operación crítica durante 2 horas. El resto del perfil de carga se mantiene."

| Punto del feedback | Qué señaló el profesor |
|--------------------|------------------------|
| 1 | "La línea base se armó para perder" |
| 2 | "El límite de la base depende de un descuento propio" |
| 3 | Varias líneas base de tácticas descansaban en supuestos sin fuente |
| 4 | La sección de inconsistencias decía "Ninguna detectada", pero las había |
| 5 | El apartado "Para sustentar" no reemplaza poder explicar las decisiones |

### Términos

| Término | Qué significa aquí |
|---------|--------------------|
| Activos y conectados | Activos son los jugadores que juegan en un día: ~86.000 el día pico. Conectados son los que juegan a la vez: 12.000 en el pico de diseño |
| Batería | Las 3 peticiones falsas con que se prueba ESC-05: sin credencial, con la credencial de otro proveedor y una copia legítima con el monto modificado |
| Copias por operación | Cuántas veces llega una misma operación sin respuesta durante un cambio de servidor: 4 [S46] |
| Cuello de botella | El componente que se satura primero cuando crece la carga |
| Drenar | Vaciar la cola de reintentos con la capacidad libre de la base después de un cambio de servidor |
| Límite de diseño | 10.000 operaciones/s de la base, la cifra de S36. El rango usado es 7.000, 10.000 y 14.000 |
| Límite medido | El que dé la prueba de capacidad. Los topes y las condiciones de revisión se expresan como porcentaje de él |
| Margen 1,3 | Con el tope de X1 al 65 %, la cola de un cambio de servidor se vacía en ~229 s de los 300 s permitidos: 300 ÷ 229 ≈ 1,3 |
| Prueba de capacidad | Medir el límite real de la base con la carga del saldo y los datos del año 3, antes de operar y tras cada cambio de servidor o de tamaño de los datos |
| Reconsulta | Volver a revisar todas las cuentas cuando llega una lista restrictiva nueva |

### Secciones de la plantilla

| Sección | Título |
|---------|--------|
| 3 | Perfil de carga |
| 6 | Interacción entre las tácticas |
| 7 | Resumen de límites |
| 8 | Extensión |
| 10 | Lo que el equipo reconoce |

[↑ Volver al índice](#índice)
