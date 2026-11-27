# Mapa de decisiones del Bloque 3

Las decisiones del Bloque 3, cada una con lo que se descartó, por qué y qué la reabriría, para responder en voz alta en unos 20 segundos.

**Para qué.** El profesor anunció cómo pregunta en la sustentación:

> A cada integrante le haré una pregunta del Bloque 3 y al menos dos del Bloque 4. Ninguna pregunta será sobre un dato exacto de una línea del escenario o de la plantilla. Les preguntaré cómo llegaron a sus decisiones: qué discutieron, qué descartaron y por qué.

Este archivo prepara esa pregunta. Las cuentas están en [`preguntas.md`](./preguntas.md) y el recorrido de la presentación en [`guion-sustentacion.md`](./guion-sustentacion.md).

**Fuente.** `bloque-3/plantilla-entrega.md` y `bloque-3/correcciones-feedback/`. Donde una fase y una corrección difieren, prevalece la corrección. Las rutas `archivo:línea` de cada entrada sirven para estudiar; no se citan en la sustentación.

**Qué es "lo que discutimos".** Lo que quedó escrito: las variantes de cada punto de control, las opciones descartadas de cada ADR y lo que cambió con el feedback. Los debates en persona que no quedaron escritos los agrega el equipo en [Lo que no quedó escrito](#lo-que-no-quedó-escrito).

## Cómo responder

- **Forma fija, tres frases.** "Decidimos X. Descartamos Y porque Z. Lo reabriría W." Si hay tiempo, una cuarta: qué cambió en el camino.
- **Unos 20 segundos.** Son ~45 palabras a 130 por minuto. El texto de **En 20 segundos** es una guía de lo que se dice, no un libreto.
- **Una cifra, solo si es el argumento.** El profesor no pregunta datos exactos. Una cifra entra cuando es la razón del descarte, no para mostrar que se sabe.
- **Si no se sabe, se dice de una vez.** "Eso no lo discutimos; lo que sí decidimos es…" o, sin más, "No lo sé". Después se calla.
- **Si interrumpe, se cierra.** Una frase con la decisión y se suelta la palabra. No se retoma el hilo anterior.
- **Al hablar se citan pestañas o secciones de la plantilla.** No se nombran archivos, fases, puntos de control ni hallazgos.

## Índice

| # | Grupo | Entradas |
|---|-------|----------|
| 1 | [Del caso al problema](#1-del-caso-al-problema) | D3-01 a D3-03 |
| 2 | [La línea base y el cuello](#2-la-línea-base-y-el-cuello) | D3-04 a D3-07 |
| 3 | [Las tácticas de cada ADR](#3-las-tácticas-de-cada-adr) | D3-08 a D3-12 |
| 4 | [Interacción y extensión X1](#4-interacción-y-extensión-x1) | D3-13 a D3-18 |
| — | [Lo que la plantilla dice que discutimos](#lo-que-la-plantilla-dice-que-discutimos) | Sección 10 de la plantilla |
| — | [Lo que no quedó escrito](#lo-que-no-quedó-escrito) | Para completar el equipo |

**Las más probables (★):** D3-01, D3-04, D3-05, D3-08 y D3-16. Son decisiones con variantes en la mesa o que el feedback tocó. Si el tiempo de estudio es poco, se empieza por estas.

**Convenciones.** `F#` es una referencia y `S#` un supuesto con su razón. Los identificadores `D3-NN` son estables: una entrada nueva va al final de su grupo con el número siguiente libre.

---

## 1. Del caso al problema

### D3-01. La tensión dominante es T2 ★

**Decidimos:** encabezar la entrega con T2, Fiabilidad × Eficiencia de desempeño. Que no se pierda ninguna operación de saldo confirmada choca con responder a tiempo en el pico.

**Descartamos:**
- **T1, Seguridad × Desempeño.** Une el atributo más alto con Desempeño, pero su ADR (ADR-01) vive en el camino del retiro, no en la operación de saldo, y el sizing quedaría desalineado de la tensión que lo encabeza (`01-punto-de-partida.md:46`).
- **T7, Seguridad × Compatibilidad.** Es un choque de integración, no de carga: con más operaciones por segundo no se agrava (`01-punto-de-partida.md:47`).

**Lo que cedimos:** T2 no incluye la Seguridad, el único atributo con 4 puntos (`01-punto-de-partida.md:40`).

**En el camino:** fue decisión del equipo entre las tres, con T2 como recomendación (`01-punto-de-partida.md:49`).

**En 20 segundos:** "Elegimos T2 porque vive en la operación de saldo, la misma que dimensionamos, y es la que más empeora con la carga. T1 la descartamos porque su ADR vive en el retiro, y T7 porque es de integración y no crece con la carga."

**Si repregunta:** B2-01, NEG-02.

### D3-02. Una sola operación crítica: el saldo

**Decidimos:** dimensionar una sola operación crítica, la operación de saldo que pide el proveedor de juego. El retiro de ADR-01 va como "otra dimensión que importa".

**Descartamos:**
- **Dos operaciones críticas, saldo y retiro.** La plantilla pide una sola cadena de cálculo, y la extensión X1 habría que aplicarla dos veces (`01-punto-de-partida.md:134`).

**Lo reabriría:** que la carga del retiro compitiera con la del saldo por el mismo componente.

**En 20 segundos:** "Elegimos el saldo porque es la de mayor volumen y tres de los cuatro ADR le agregan trabajo al mismo paso. El retiro no lo dejamos afuera: va como otra dimensión, porque se mide en consultas de la reconsulta y no en operaciones de saldo."

**Si repregunta:** NEG-02, NEG-07.

### D3-03. Copiar segundos después cumple el reglamento

**Decidimos:** leer el "de inmediato" de E1 como la forma mínima que cumple la norma. La línea base copia al alterno segundos después de confirmar (`02-linea-base.md:96`).

**Descartamos:**
- **Copiar antes de confirmar como piso.** Con esa lectura, la opción A de ADR-02 sería parte de la línea base y no una táctica (`02-linea-base.md:96`).
- **Un repuesto en frío.** Sería más simple, pero un alterno que se enciende cuando hace falta no recibe los cambios de inmediato y no cumple E1 (`02-linea-base.md:98`).

**Lo reabriría:** que el regulador lea "de inmediato" como "antes de confirmar".

**En 20 segundos:** "Leímos 'de inmediato' como la forma mínima que cumple: copiar segundos después. Si se lee como 'antes de confirmar', la copia en dos sitios deja de ser táctica y pasa a ser el piso. La diferencia entre las dos lecturas es justo la pérdida que mide ESC-02."

**Si repregunta:** MEC-02.

[↑ Volver al índice](#índice)

---

## 2. La línea base y el cuello

### D3-04. La línea base es la opción más simple de cada ADR ★

**Decidimos:** armar la línea base con un servidor de aplicación y una base. De cada ADR se tomó la opción con menos piezas que cumple el reglamento y opera.

**Descartamos:**
- **V2, dos servidores de aplicación.** Mete "Múltiples copias de cómputo", que es una táctica, dentro de la línea base (`02-linea-base.md:153`).
- **V3, consultar al proveedor de listas en cada retiro.** No es la más simple: agrega una dependencia externa en cada retiro y exige una respuesta en menos de 1 s que ninguna fuente da (`correcciones-feedback/01-linea-base-mas-simple.md:65`).

**En el camino:** el profesor señaló que la justificación sonaba a una base armada para perder (punto 1 del feedback). La corrección:
- se retiró la frase "si no, las tácticas no tendrían contra qué compararse";
- cada opción dice ahora en qué condición cumpliría (`correcciones-feedback/01-linea-base-mas-simple.md:26`);
- la segunda razón contra V3 se retiró: si una opción simple cumple, el ADR se cierra sin táctica, no se descarta la opción (`correcciones-feedback/01-linea-base-mas-simple.md:63`).

**Lo reabriría:** que una de las opciones simples cumpliera su medida. Entonces su táctica sobra.

**En 20 segundos:** "De cada ADR tomamos la opción con menos piezas que cumple el reglamento. No la armamos para perder: si alguna cumplía, la conclusión era que su táctica sobraba. Así lo corregimos con el feedback: ahora cada opción dice en qué condición cumpliría."

**Si repregunta:** FBK-02, MEC-01.

### D3-05. El cuello es la base única, y el proveedor de listas va como dependencia ★

**Decidimos:** variante A. La base única es el cuello de la operación de saldo, y el proveedor de listas va como la dependencia que ya se satura (`04-cuello-de-botella.md:224`).

**Descartamos:**
- **Variante B, el proveedor de listas como componente.** Responde de forma literal a "¿qué se satura primero hoy?". Pero la plantilla pide la carga en jugadores o en tasa, y el proveedor se mide en cuentas por reconsulta. Además separaba esa sección de las secciones 3, 7 y 8 (`04-cuello-de-botella.md:225`).

**Lo que cedimos:** el campo "componente que se satura primero" nombra un componente que en el pico no se satura. Hay que explicarlo de frente.

**En el camino:** con el feedback, el primer cuello quedó atado al descuento S36. Con el límite de diseño se satura primero la base; si rinde lo que midió la referencia, se satura antes el servidor de aplicación, y ese se resuelve comprando otro (`correcciones-feedback/02-limite-de-la-base.md:183`).

**En 20 segundos:** "Pusimos la base como cuello aunque en el pico no se satura, y el proveedor de listas como la dependencia que ya se satura. Descartamos poner al proveedor como componente porque se mide en cuentas por reconsulta, no en jugadores, y rompía la cadena con el resto."

**Si repregunta:** NUM-04, NUM-05, SEN-01.

### D3-06. El perfil de carga se queda con las cifras de la ficha

**Decidimos:** ~86.000 activos el día pico [S31] y la cota de ráfaga de ~4.000/s [S6] como cifra de diseño (`03-perfil-de-carga.md:268`).

**Descartamos:**
- **~60.000 activos con sesiones de ~65 min.** Queda registrada como variante (`03-perfil-de-carga.md:268`).
- **Reemplazar la cota por la reconstrucción de ~3.560/s.** No se cambia la ficha: la reconstrucción queda como prueba de que la cota es conservadora (`03-perfil-de-carga.md:269`).

**Lo reabriría:** una fuente que contradiga el ritmo de juego o la mezcla. Por eso se agregaron después F44 y F45 con su sensibilidad.

**En 20 segundos:** "Cuando reconstruimos la ráfaga nos dio menos que la cota de la ficha. No cambiamos la ficha: dejamos la cota como cifra de diseño y la reconstrucción como prueba de que es conservadora. Preferimos quedar del lado seguro antes que reescribir el Bloque 2."

**Si repregunta:** NUM-01, NUM-03, SEN-03.

### D3-07. El límite de la base es un rango, no un número

**Decidimos:** dar el límite de la base como un rango de 7.000 a 14.000/s, con 10.000/s de diseño, y comprobar cada conclusión con los tres valores (`correcciones-feedback/02-limite-de-la-base.md:182`).

**Descartamos:**
- **Un solo número de 10.000/s.** Así estaba en la entrega. Dependía de un descuento propio sin medir [S36] (punto 2 del feedback).
- **Caso pesimista de −40 %.** Se eligió −50 % (`correcciones-feedback/02-limite-de-la-base.md:182`).

**Lo reabriría:** la prueba de capacidad. Mide el límite real antes de operar y el tope de X1 se ajusta con esa medida.

**En 20 segundos:** "El límite sale de una prueba pública con un descuento nuestro que no medimos. Por eso lo damos como rango y cada conclusión se prueba con los tres valores. El rango cambia qué se satura primero, pero no cambia ninguna opción elegida."

**Si repregunta:** FBK-03, ORI-03, SEN-01.

[↑ Volver al índice](#índice)

---

## 3. Las tácticas de cada ADR

### D3-08. ADR-02: confirmar por mayoría de tres en el sitio principal ★

**Decidimos:** opción C, con TAC-01 (redundancia activa, 2 de 3), TAC-02 (latido) y TAC-03 (reconfiguración).

**Descartamos:**
- **A, confirmar en dos sitios.** Cumple la pérdida cero y la latencia, pero un solo enlace al 99,9 % [S39] deja 43,2 min al mes sin enlace, todo el margen de disponibilidad [S13] (`06-adrs.md:154`).
- **B, grabar local y copiar después.** Es la línea base y pierde operaciones confirmadas (`06-adrs.md:155`).

**En el camino:** como variantes quedaron "A sobre C" con dos enlaces y "A sola" (`05-tacticas-y-efecto.md:213`). Con el feedback, la condición (a) pasó de un número fijo a "el 75 % del límite medido", y la opción no cambió (`correcciones-feedback/02-limite-de-la-base.md:134`).

**Lo reabriría:**
- un pico sostenido sobre el 75 % del límite medido;
- más de 20 cambios de servidor al mes;
- una copia al alterno atrasada más de 5 s.

**En 20 segundos:** "Elegimos la mayoría de tres en el sitio principal. Confirmar en dos sitios cumplía la latencia, pero un solo enlace se come el margen de disponibilidad. Grabar y copiar después es la línea base: pierde operaciones. Lo reabre un pico sobre el 75 % del límite."

**Si repregunta:** DEC-01, DEC-02, MEC-04, SEN-07.

### D3-09. ADR-03: el registro de identificadores, con solo la traducción del protocolo

**Decidimos:** opción B (TAC-04, registro de identificadores) más la capa de traducción de C (TAC-05 y TAC-06).

**Descartamos:**
- **A, buscar en el historial.** Dos copias que se solapan pasan las dos la búsqueda antes de que alguna quede grabada (`06-adrs.md:237`).
- **La memoria de 24 h de C.** No ve una reversión reenviada días después, dentro de los 4 meses de conciliación [F24], y se borra si el traductor cae. De C solo se toma la traducción (`06-adrs.md:238`).

**En el camino:** las premisas de TAC-05 y TAC-06 pasaron a ser supuestos escritos, S49 y S50 (punto 4 del feedback).

**Lo reabriría:** datos o volumen diario por encima del umbral, más rechazos legítimos de los tolerados, o un proveedor que reutilice identificadores (`06-adrs.md:279`).

**En 20 segundos:** "Elegimos el registro de identificadores porque es lo único que da cero duplicados cuando dos copias llegan a la vez. De la otra opción solo tomamos la traducción: su memoria de un día no ve una reversión reenviada semanas después, y se borra si se cae."

**Si repregunta:** DEC-04, MEC-07, MEC-08.

### D3-10. ADR-04: firma por petición en la pieza de cada proveedor

**Decidimos:** opción B, con TAC-06, TAC-07 (verificar la firma) y TAC-08 (informar a los actores).

**Descartamos:**
- **A, la clave fija.** Deja pasar la copia con el monto modificado, ~67 % de la batería (`06-adrs.md:321`).
- **C, un esquema único del operador.** Los proveedores traen el suyo y no aceptan cambiarlo [S29]. Además, un certificado vencido cortaría a un proveedor completo (`06-adrs.md:322`).
- **La táctica "Detectar retraso del mensaje".** Necesita una hora firmada que S42 no garantiza, y el desfase de relojes rompería el límite de rechazos legítimos (`05-tacticas-y-efecto.md:249`).

**Lo reabriría:** un proveedor que no firme, más rechazos legítimos de los tolerados o una verificación demasiado lenta (`06-adrs.md:363`).

**En 20 segundos:** "Elegimos verificar la firma de cada proveedor en su propia pieza. La clave fija dejaba pasar el monto modificado, y un esquema único exigía que los proveedores cambiaran el suyo, cosa que no harían. Detectar retraso lo descartamos porque no hay hora firmada."

**Si repregunta:** DEC-05, MEC-11.

### D3-11. ADR-04: no se integra un proveedor que no firme

**Decidimos:** la Decision de ADR-04 dice que no se integra un proveedor que no firme el contenido de sus peticiones (`06-adrs.md:428`).

**Descartamos:**
- **Integrarlo con un tope de monto por abono y una alerta en cada abono atípico.** Exigiría un supuesto nuevo sin fuente (`06-adrs.md:383`).

**Lo reabriría:** es la condición de revisión (a) de ADR-04. La medida depende de S42 (a): que los 5 firmen, como las dos integraciones documentadas [F24][F26].

**En 20 segundos:** "Si un proveedor no firma, la copia con el monto modificado pasa y la batería no llega al cien por ciento. Integrarlo con tope y alerta pedía un supuesto que no teníamos. Preferimos una regla clara: no se integra."

**Si repregunta:** SEN-05.

### D3-12. ADR-01: lista propia en memoria y reconsulta a ritmo fijo

**Decidimos:** opción C, con TAC-09 (lista vigente en memoria) y TAC-10 (reconsulta limitada).

**Descartamos:**
- **A, retener el retiro hasta terminar la reconsulta.** El retiro espera hasta ~19,4 h (`06-adrs.md:72`).
- **B, consultar al proveedor en cada retiro.** El proveedor ya está saturado por la reconsulta y, con fallo cerrado, su caída detiene todos los retiros (`06-adrs.md:73`).

**En el camino:** como variantes quedaron reconsultar a 100/s y guardar la lista en la base (`05-tacticas-y-efecto.md:326`).

**Lo reabriría:** muchas más cuentas, una lista que tarde demasiado en cargar, o un proveedor que deje de entregar la lista completa (`06-adrs.md:112`).

**En 20 segundos:** "Elegimos tener la lista vigente en memoria. Retener el retiro lo dejaba esperando casi un día. Preguntarle al proveedor en cada retiro dependía de alguien ya saturado, y con fallo cerrado su caída frenaba todos los retiros."

**Si repregunta:** DEC-03, MEC-13, MEC-14, SEN-04.

[↑ Volver al índice](#índice)

---

## 4. Interacción y extensión X1

### D3-13. La interacción principal es I1

**Decidimos:** presentar I1, TAC-03 → ESC-03, como la interacción de la sección 6 de la plantilla. Es la única donde una táctica crea el estímulo de otro escenario: al cambiar de servidor, los reintentos de los proveedores llegan como copias. Las demás se listan en una frase (`07-interaccion-y-limites.md:282`).

**Descartamos:**
- **I3, el tiempo que suman las tácticas al saldo.** Es más fácil de defender, pero no muestra una interacción real entre ADR (`07-interaccion-y-limites.md:282`).

**En 20 segundos:** "Elegimos I1 porque es la única donde una táctica le crea trabajo a otro escenario: el cambio de servidor provoca reintentos que llegan como copias. La suma de milisegundos era más fácil de defender, pero no mostraba una interacción."

**Si repregunta:** MEC-06, SEN-06.

### D3-14. Un solo tope de alertas falsas para dos tácticas

**Decidimos:** el tope de 240 alertas falsas al día [S27] es común a TAC-05 y TAC-07. Las dos tácticas dejan sus rechazos en el mismo canal de alertas de TAC-08, que atiende el equipo de seguridad (`07-interaccion-y-limites.md:165`, `07-interaccion-y-limites.md:283`).

**Descartamos:**
- **Un tope por fuente.** Daría el doble al día, y las frases de cada ADR seguirían diciendo "hasta 240" (`07-interaccion-y-limites.md:283`).

**Lo que cedimos:** ninguna de las dos lecturas rompe el plazo de alerta de ≤ 5 min (`07-interaccion-y-limites.md:166`). La elección es de coherencia, no de capacidad.

**En 20 segundos:** "Las dos tácticas alertan por el mismo canal al mismo equipo de seguridad. Con un tope por fuente, el equipo recibía el doble y cada ADR seguía diciendo 240. Lo dejamos común para que el número escrito sea el que de verdad llega."

**Si repregunta:** MEC-12.

### D3-15. X1 se lee de forma literal y la otra lectura se muestra al lado

**Decidimos:** leer "el resto del perfil se mantiene" de forma literal: solo crece la tasa del saldo, con los mismos 12.000 conectados (`08-extension.md:256`).

**Descartamos:**
- **60.000 conectados como única lectura.** Es la coherente con nuestros números, porque con 12.000 cada jugador haría tres veces más operaciones que el juego más rápido. Pero no es lo que dice el enunciado. Se muestra al lado (`08-extension.md:256`).

**En 20 segundos:** "El enunciado dice que el resto del perfil se mantiene. Lo tomamos literal, aunque nuestros números sugieren más jugadores, y mostramos la otra lectura al lado. Lo dejamos escrito como algo que discutimos y no resolvimos: la base se satura igual en las dos."

**Si repregunta:** SEN-08.

### D3-16. Ante X1: admitir hasta un tope y priorizar abonos, no más servidores ★

**Decidimos:** dos tácticas de Controlar la demanda. Limitar la tasa de eventos fija un tope de admisión hacia la base. Priorizar eventos, al llegar al tope, rechaza descuentos nuevos y sigue aceptando abonos y reversiones.

**Descartamos:**
- **Comprar más servidores.** El servidor de aplicación se multiplica sin tocar un ADR, pero la base no: todas las escrituras del saldo pasan por un solo servidor (`08-extension.md:149`).
- **Un tope cerca de la saturación.** Rechaza menos jugadas, pero deja la base al límite y un cambio de servidor no drena nunca (`08-extension.md:257`).

**En el camino:** el tope se fijó primero en 7.500/s. Al leer completa la fuente de reintentos [F24], las copias por operación pasaron de 3 a 4 [S46] y 7.500 dejó de cumplir. El tope quedó como regla: el 65 % del límite medido (6.500/s con el de diseño), con margen 1,3 sin importar el descuento. Como variantes quedaron 0,70 y 0,60 del límite (`correcciones-feedback/02-limite-de-la-base.md:181`).

**Lo reabriría:** un límite medido por debajo del caso pesimista. Con él, el tope queda cerca del pico normal.

**En 20 segundos:** "Más servidores no sirve porque la base no se multiplica. Admitimos hasta un tope y rechazamos descuentos, no abonos: cada descuento crea un premio por pagar. Con el feedback el tope dejó de ser un número y pasó a ser el 65 % del límite medido."

**Si repregunta:** DEC-06, DEC-09, FBK-03, FBK-04.

### D3-17. La táctica que se rompe primero es TAC-03

**Decidimos:** declarar en la plantilla que la reconfiguración (TAC-03) es la que se rompe al subir la carga, y mencionar después la saturación de la base (`08-extension.md:258`).

**Descartamos:**
- **Decir solo que se saturan la base y TAC-01.** Era más simple e incondicional, pero no mostraba la interacción I1 llevada al límite (`08-extension.md:258`).

**En el camino:** con las 4 copias, el punto donde se rompe TAC-03 bajó de ~7.600/s a ~7.100/s.

**En 20 segundos:** "Antes de que la base se sature, se rompe la reconfiguración: con más carga, los reintentos de un cambio de servidor ya no drenan a tiempo. Lo elegimos porque muestra la misma interacción del punto anterior llevada al límite, y no solo que la base se llena."

**Si repregunta:** NUM-11.

### D3-18. ADR-05 se declara como ADR nuevo y solo se esboza

**Decidimos:** declarar la respuesta a X1 como un ADR nuevo, ADR-05, y esbozarlo sin tocar el Bloque 2. No reemplaza a ADR-02 (`08-extension.md:259`).

**Descartamos:**
- **Formalizarlo ahora con ESC-06 y su Context.** Propaga la cadena del Bloque 2 y choca con nuestro propio criterio de escenario crítico: ADR-05 sacrifica Adecuación funcional, que tiene 2 puntos (`08-extension.md:259`).
- **Reemplazar ADR-02.** ADR-02 sigue resolviendo la caída de un servidor; X1 dispara su condición (a), pero no la invalida.

**En 20 segundos:** "Lo declaramos como ADR nuevo porque responde otra pregunta: qué admitir bajo sobrecarga, no cómo sobrevivir a una caída. No lo formalizamos porque, con nuestro propio criterio, sacrificar adecuación funcional no lo hace crítico. Lo dejamos escrito como algo no resuelto."

**Si repregunta:** DEC-08.

[↑ Volver al índice](#índice)

---

## Lo que la plantilla dice que discutimos

La sección 10 de la plantilla tiene un campo "Lo que más discutimos como equipo y no resolvimos". Las dos respuestas ya escritas son D3-15 (cómo leer X1) y D3-18 (si X1 merece un ADR propio). Si el profesor pregunta "¿qué discutieron?", esas dos son la respuesta más directa, porque ya están en la entrega.

La misma sección lista los tres números de los que el equipo está menos seguro: el límite de la base (D3-07), las copias por operación (D3-16) y el límite del proveedor de listas (D3-12, SEN-04).

## Lo que no quedó escrito

**Decisión del equipo.** Este archivo solo trae lo que está en los documentos. La guía para discutir las decisiones ★ en una sesión de 60 minutos está en [`bloque-4/discusion-del-equipo.md`](../bloque-4/discusion-del-equipo.md); sus conclusiones se copian aquí. Si el equipo discutió en persona algo que no quedó escrito, lo agrega aquí, en el mismo formato: qué se discutió, quién lo planteó, qué se descartó y por qué. Ejemplos de preguntas que conviene tener resueltas:

- ¿Quién propuso T2 y qué argumento convenció al resto?
- ¿Hubo desacuerdo sobre leer X1 de forma literal?
- ¿Qué fue lo más difícil de aceptar del feedback?

| Decisión | Qué se discutió | Qué se descartó y por qué |
|----------|-----------------|---------------------------|
| | | |
