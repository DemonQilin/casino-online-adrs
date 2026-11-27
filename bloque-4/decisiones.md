# Mapa de decisiones del Bloque 4

Cada decisión del Bloque 4 con lo que se descartó, por qué y qué la reabriría. Sirve para responder en voz alta en unos 20 segundos.

**Para qué.** El profesor anunció cómo pregunta en la sustentación:

> A cada integrante le haré una pregunta del Bloque 3 y al menos dos del Bloque 4. Ninguna pregunta será sobre un dato exacto de una línea del escenario o de la plantilla. Les preguntaré cómo llegaron a sus decisiones: qué discutieron, qué descartaron y por qué.

El Bloque 4 pesa el doble que el Bloque 3 en la sustentación. Este archivo se lee solo: el caso está resumido en [El caso en un minuto](#el-caso-en-un-minuto) y cada identificador está en el [Glosario](#glosario). Las cuentas completas están en [`preguntas.md`](./preguntas.md) y los recorridos en [`guion-sustentacion-entregable.md`](./guion-sustentacion-entregable.md) y [`guion-sustentacion-c4.md`](./guion-sustentacion-c4.md), pero no hace falta abrirlos para entender lo que sigue.

**Fuente.** `bloque-4/plantilla-entrega.md` y `bloque-4/10-revision.md`. Donde una fase y la revisión difieren, prevalece la revisión. Las rutas `archivo:línea` de cada entrada sirven para estudiar; no se citan en la sustentación.

**Qué es "lo que discutimos".** Lo que quedó escrito: las variantes de cada punto de control y las alternativas de ADR-06. Los debates en persona que no quedaron escritos los agrega el equipo en [Lo que no quedó escrito](#lo-que-no-quedó-escrito).

## Cómo responder

- **Forma fija, tres frases:** "Decidimos X. Descartamos Y porque Z. Lo reabriría W." Si hay tiempo, una cuarta: qué cambió en el camino.
- **Unos 20 segundos.** Son unas 45 palabras a 130 por minuto. El texto de **En 20 segundos** es una guía de lo que se dice, no un libreto.
- **Una cifra, solo si es el argumento.** El profesor no pregunta datos exactos. Una cifra entra cuando es la razón del descarte, no para mostrar que se sabe.
- **Si no se sabe, se dice de una vez:** "Eso no lo discutimos; lo que sí decidimos es…" o, sin más, "No lo sé". Después se calla.
- **Si interrumpe, se cierra.** Una frase con la decisión y se suelta la palabra. No se retoma el hilo anterior.
- **Al hablar** se citan pestañas o secciones de la plantilla. No se nombran archivos, fases, puntos de control ni hallazgos. Las restricciones se dicen como en la plantilla: "R5", no "RES-05".

## El caso en un minuto

**El negocio.** Casino Andino es un casino en línea regulado en Colombia. No desarrolla juegos: integra los de cinco **proveedores de juego** externos, cada uno con su propio protocolo, y llegan 1 o 2 nuevos al año. En cada jugada el proveedor le pide a la billetera del operador **descontar** el saldo, **abonar** un premio o **revertir** una operación. Esa es la **operación de saldo**: ~3.000 por segundo en el pico, con meta de respuesta p99 ≤ 250 ms. Si el operador tarda, el proveedor reintenta y la misma operación llega varias veces.

**El regulador.** Coljuegos exige un **sistema alterno** en otro sitio, al día "de inmediato"; un **sistema de inspección** que reciba toda operación sin huecos; **fallo cerrado** en los retiros (si no se puede revisar al jugador contra las listas restrictivas, no se paga); y que todo cambio en un elemento crítico pase antes por un **laboratorio** certificador, que tarda de 2 a 4 semanas.

**Lo que llega del Bloque 3.** Cinco decisiones aceptadas:
- **ADR-01:** cada retiro se evalúa contra una copia propia de la lista restrictiva, en memoria, y la reconsulta de las 350.000 cuentas va a 50 por segundo.
- **ADR-02:** la base del saldo tiene tres servidores y confirma cuando dos de los tres grabaron; si cae el que atiende, los otros dos eligen a uno y siguen en ≤ 30 s.
- **ADR-03:** cada identificador de operación se anota en la misma transacción que cambia el saldo, y una repetición recibe la respuesta guardada.
- **ADR-04:** una pieza por proveedor traduce su protocolo y verifica la firma de cada petición.
- **ADR-05:** ante la extensión X1 (el pico multiplicado por 5 durante 2 horas), se admite hasta el 65 % del límite de la base y se rechazan descuentos nuevos antes que abonos.

El límite de la base es de 10.000 operaciones/s de diseño, en un rango de 7.000 a 14.000. Las tácticas del Bloque 3 compraron garantías, no capacidad: el siguiente cuello sigue siendo la base única.

**Qué pide el Bloque 4.** Bajar cada decisión a restricciones ("ya no podemos…", "siempre debemos…"), que quedaron numeradas R1 a R21. Ver qué **eje** empuja cada una: código, despliegue, comunicación o datos. Deducir el estilo de esas restricciones, modelarlo en C4 (niveles 1 a 3 y un diagrama dinámico) y escribir el ADR del estilo, ADR-06, con un umbral para separar y otro para volver a juntar.

**El equipo.** 14 personas de ingeniería en tres equipos: saldo e integraciones (5), cuenta y cumplimiento (5), y plataforma, operación y seguridad (4). Este último hace **la guardia**: con 4 personas, cada una está de guardia una semana de cada cuatro, sin margen para vacaciones.

**El resultado.** Un **monolito modular**: una sola aplicación, desplegada como una imagen en cuatro procesos (peticiones; copia y reporte; reconsulta; alertas) sobre una base PostgreSQL de tres servidores. El saldo va en **hexagonal**, con una **capa anticorrupción** por proveedor. En el camino del saldo y del retiro se pregunta y se espera; fuera de él, el alterno y la inspección leen lo que ya pasó desde la libreta.

**Ojo con las palabras.**
- **"La base"** es la base de datos del saldo, con sus tres servidores.
- **"La libreta"** es el registro de operaciones de solo agregar del que sale cada saldo. Ya guarda cada operación en orden, así que funciona como un log.
- **"El laboratorio"** es la validación previa del regulador a todo cambio crítico.
- **"La guardia"** es el equipo de 4 que opera el sistema fuera de horario: cada pieza nueva que operar es carga para esas 4 personas.

## Índice

| # | Grupo | Entradas |
|---|-------|----------|
| — | [El caso en un minuto](#el-caso-en-un-minuto) | Contexto mínimo |
| 1 | [Método](#1-método) | D4-01 a D4-05 |
| 2 | [El estilo](#2-el-estilo) | D4-06 a D4-10 |
| 3 | [Tecnología y C4](#3-tecnología-y-c4) | D4-11 a D4-15 |
| 4 | [El diagrama dinámico](#4-el-diagrama-dinámico) | D4-16 a D4-18 |
| 5 | [Código, datos y comunicación](#5-código-datos-y-comunicación) | D4-19 a D4-25 |
| 6 | [ADR-06](#6-adr-06) | D4-26 a D4-28 |
| 7 | [Extensión X1 y la décima parte](#7-extensión-x1-y-la-décima-parte) | D4-29 a D4-31 |
| 8 | [Lo que reconocemos](#8-lo-que-reconocemos) | D4-32 y D4-33 |
| — | [Lo que no quedó escrito](#lo-que-no-quedó-escrito) | Para completar el equipo |
| — | [Glosario](#glosario) | Cada identificador y término |

**Las más probables (★):** D4-07, D4-08, D4-10, D4-12, D4-13, D4-21, D4-27 y D4-32. Son las decisiones que sostienen el estilo y las que el equipo marcó como débiles. A "¿cómo llegaron al estilo?" se responde con D4-06.

**Convenciones:**
- `F#` es una fuente citable, `S#` un supuesto con su razón y `R#` una restricción de la sección 2 de la plantilla. Los tres están en el [Glosario](#glosario), igual que ESC-NN, ADR-NN y TAC-NN. La presentación y el visor escriben las restricciones `RES-NN` (R5 = RES-05).
- Los identificadores `D4-NN` son estables: una entrada nueva va al final de su grupo con el número siguiente libre.
- **Si repregunta** lista las preguntas del banco (`preguntas.md`) que conviene repasar si el profesor insiste. Cada código va con el texto de su pregunta. El prefijo dice de qué sección del banco es:

| Prefijo | Sección del banco de preguntas |
|---------|--------------------------------|
| B3 | Lo que llega del Bloque 3 |
| ORI | ¿De dónde sale? (el origen de una caja, una flecha o una frase) |
| GAN | ¿Para qué? (qué gana cada decisión y qué paga) |
| UMB | ¿Qué cifra lo cambiaría? (los umbrales) |
| YSI | ¿Y si…? (variaciones en vivo) |
| MEC | Cómo funciona (el mecanismo) |
| C4 | Leer el C4 |
| NUM | Rehacer la cuenta |
| DEB | El punto débil y lo que reconocemos |

---

## 1. Método

### D4-01. Tecnologías reales en el C4

**Decidimos:** nombrar productos reales en tres lugares: el campo tecnología del C4, la estructura de carpetas y la herramienta que verifica las dependencias. Cada uno va con el mecanismo que garantiza. Restricciones, retrato (la descripción del sistema por ejes, sección 4 de la plantilla), matriz y ADR siguen sin marcas (`00-plan-de-trabajo.md:320`).

**Descartamos:**
- **Categorías genéricas, como "base de datos relacional".** Arriesgaban quedar en "En desarrollo" en el criterio de C4 de la rúbrica. Además dejaban implícita la cadena con la prueba de referencia que midió el límite de la base, hecha sobre PostgreSQL [F34] (`00-plan-de-trabajo.md:320`).

**En 20 segundos:** "Nombramos productos reales solo donde el material los pide, y cada uno con el mecanismo que garantiza. Una categoría genérica escondía algo importante: nuestro límite de la base sale de una prueba hecha sobre un producto concreto, y elegir otro la dejaba sin fuente."

**Si repregunta:**
- B3-08: ¿Por qué ahora aparecen nombres de tecnologías si antes estaban prohibidos?

### D4-02. Tres equipos de 5, 5 y 4

**Decidimos:** organizar a las 14 personas en tres equipos [S51]: uno por cada fuente de cambio del caso, más la guardia. Las fuentes de cambio son los proveedores (protocolos nuevos) y el reglamento (cuenta y cumplimiento).

**Descartamos:**
- **A, un solo equipo de 14.** Tiene 91 pares de coordinación, y las fuentes de cambio (proveedores y reglamento) comparten una sola fila de trabajo (`01-punto-de-partida.md:133`).
- **B, dos equipos de 7.** El equipo de producto mezcla las dos fuentes de cambio (`01-punto-de-partida.md:134`).

**Lo reabriría:** la mitad del equipo, la variación que propone el material (¿y si fueran 7 personas?). Con 7 personas vuelve la forma de B, y se simplifica la organización, no la arquitectura (`09-extension-y-decima-parte.md:211`).

**Regla de método:** si el filtro de separación (las preguntas del material para decidir si una pieza se despliega aparte, como si tiene otro ritmo de entrega u otro equipo, siempre con cifra) necesita una cifra que este reparto no da, la respuesta es "no separa", no cambiar el reparto (`01-punto-de-partida.md:144`).

**En 20 segundos:** "Partimos por fuente de cambio: los proveedores cambian por su lado y el reglamento por el suyo. Un solo equipo los ponía en la misma fila de trabajo; dos equipos los mezclaban en producto. Con la mitad de la gente volveríamos a dos, sin tocar la arquitectura."

**Si repregunta:**
- B3-06: ¿De dónde salen los tres equipos?
- YSI-01: "Con la mitad del equipo, ¿qué simplificarían primero?" (ejemplo del curso)

### D4-03. Del reglamento entran solo las reglas que tocan un eje

**Decidimos:** incluir tres restricciones que vienen del reglamento y no de un ADR, marcadas "Viene de: reglamento" (`02-arqueologia.md:302`):
- R15, fallo cerrado: sin evaluación disponible, el retiro espera;
- R16, el laboratorio: lo que se despliega junto con algo crítico pasa por su validación;
- R17, la inspección: toda operación confirmada se reporta al regulador, sin huecos.

**Descartamos:**
- **B, solo tácticas y ADR.** Pierde R16, la validación del laboratorio, que pesa en el despliegue (`02-arqueologia.md:302`).
- **C, toda la frontera regulatoria.** Mete cuatro filas que no empujan ningún eje (`02-arqueologia.md:302`).

**Lo que cedimos:** el primer punto del autochequeo de la plantilla ("Cada restricción viene de un ADR o táctica de la entrega 3") quedó sin marcar, porque R15 a R21 no vienen de un ADR: R15 a R17 son del reglamento, R18 y R19 del framework y R20 y R21 de la base elegida. Lo dijimos en la plantilla en lugar de marcarlo.

**En 20 segundos:** "Del reglamento tomamos solo lo que mueve un eje del estilo. Sin él perdíamos la validación del laboratorio, que pesa en el despliegue. Con todo el reglamento entraban filas que no deciden nada. Y por eso dejamos sin marcar un punto del autochequeo."

**Si repregunta:**
- ORI-11: R18 a R21 no vienen de un ADR. ¿De dónde salen?
- DEB-04: ¿Por qué dejaron sin marcar el primer punto del autochequeo?

### D4-04. Las 17 restricciones se quedan separadas

**Decidimos:** conservar las 17 restricciones que salieron de bajar los ADR y el reglamento (R1 a R17), aunque cuatro pares se parecen (`02-arqueologia.md:303`). R18 a R21 llegaron después, al elegir la tecnología.

**Descartamos:**
- **Fusionar los cuatro pares y quedar en 13.** Cada restricción del par empuja un eje distinto, y al fusionarlas se pierde esa distinción (`02-arqueologia.md:237`).

**En 20 segundos:** "Había cuatro pares que se parecían. No los fusionamos porque cada uno empuja un eje distinto, y la matriz tiene que mostrar qué restricción decide cada eje. Fusionarlos dejaba más corta la tabla, pero más pobre."

**Si repregunta:**
- ORI-12: ¿Qué decisiones no producen restricción, y por qué?

### D4-05. Las alertas no son críticas: van en un proceso aparte del mismo despliegue

**Decidimos:** no tratar como crítica la agrupación de alertas (la que junta los rechazos por origen y avisa al equipo de seguridad), porque no cambia dinero ni reporta al regulador, y ponerla en un proceso aparte dentro del mismo despliegue (`03-matriz-y-retrato.md:274`).

**Descartamos:**
- **Que todo sea crítico.** Entonces R16, la validación del laboratorio, no empujaría ninguna separación (`03-matriz-y-retrato.md:274`).
- **Un despliegue aparte, con su propio ritmo y sin laboratorio.** Exigía una cifra que no tenemos, cuántas veces cambian las reglas de alerta, y un despliegue más para la guardia de 4 [S51] (`03-matriz-y-retrato.md:275`).

**Lo que cedimos:** cada cambio de reglas de alerta espera de 2 a 4 semanas de laboratorio [S10] para salir con la aplicación.

**Lo reabriría:** la condición (b) de ADR-06: más cambios al año de los que el laboratorio puede validar uno tras otro.

**En 20 segundos:** "Las alertas no mueven dinero, así que no son críticas, pero tampoco les dimos un despliegue propio, porque no teníamos una cifra de cuánto cambian. Quedaron en su propio proceso, que aísla el fallo sin sumarle un despliegue a la guardia."

**Si repregunta:**
- GAN-08: ¿Para qué cuatro procesos, si los cuatro corren en el mismo servidor?

[↑ Volver al índice](#índice)

---

## 2. El estilo

### D4-06. El estilo se deduce de las restricciones, no se escoge

**Decidimos:** sacar cada eje (código, despliegue, comunicación) de las filas de la matriz, la tabla que une cada restricción con su táctica y con el estilo que empuja. "La restricción decide, no el nombre" (`03-matriz-y-retrato.md:118`). Dos ejemplos:
- TAC-06 se llama "Usar un intermediario", pero lo que impone es una capa anticorrupción por proveedor, no eventos.
- TAC-10 (la reconsulta a ritmo fijo) y TAC-11 (la admisión de ADR-05) se llaman igual, "Limitar la tasa de eventos", pero solo la reconsulta es una cola: en la admisión, lo que sobra se rechaza.

**Descartamos:**
- **Partir de un estilo y justificarlo después.** Es lo que la rúbrica castiga: "El estilo se deduce de la matriz; no lo escogimos antes" es un punto del autochequeo.

**Lo que cedimos:** el monolito modular no aparece con ese nombre en ninguna fila. Sale de tres restricciones juntas, y lo dijimos en la plantilla:
- R2: el saldo sale solo de la libreta, con un solo dueño;
- R5: el registro de identificadores y el saldo cambian en el mismo paso, en la misma base;
- R13: la admisión cuenta la tasa total hacia la base, en un solo punto.

**En 20 segundos:** "No elegimos un estilo y lo justificamos. Bajamos cada ADR a restricciones y vimos qué eje empujaba cada una. El monolito modular no aparece en ninguna fila: sale de tres restricciones juntas, y eso lo dejamos escrito."

**Si repregunta:**
- ORI-09: La frase del retrato "se despliega como una sola aplicación", ¿qué presión tiene?
- ORI-10: ¿De qué restricción sale que cuenta y cumplimiento no tenga hexagonal?

### D4-07. Código: hexagonal en el saldo y una capa anticorrupción por proveedor ★

**Decidimos:** hexagonal en el módulo de saldo e integraciones, con una capa anticorrupción por proveedor. Cuenta y cumplimiento quedan sin estilo impuesto. Las restricciones que lo piden:
- R6: la decisión sobre una repetición vive en el núcleo del saldo, no en la pieza del proveedor;
- R7: el saldo no conoce el protocolo de ningún proveedor, solo una petición común (esta es la que pide la capa anticorrupción);
- R8: ninguna petición llega al núcleo sin la firma verificada en la entrada;
- R14: la admisión conoce el tipo de operación antes del núcleo.

**Descartamos:**
- **Capas en el saldo.** Cada protocolo nuevo, 1 o 2 al año [S11], tocaría la presentación, y R7 lo prohíbe (`08-adr-estilo.md:74`).
- **Limpia.** Agrega anillos (entidades, casos de uso…) que ninguna fila pide: las reglas son de frontera, no de casos de uso (`08-adr-estilo.md:75`).
- **Hexagonal en todos los módulos.** Sería un estilo sin restricción detrás, y "¿de qué restricción sale?" no tendría respuesta (`04-estilo-deducido.md:227`).

**En 20 segundos:** "En el saldo, hexagonal, porque cada proveedor trae su protocolo y no puede tocar el núcleo. En capas, un protocolo nuevo tocaba la presentación. En cuenta no impusimos nada: no hay restricción que lo pida, y hexagonal en todo no tenía de dónde salir."

**Si repregunta:**
- GAN-02: ¿Qué gana la hexagonal en el saldo?
- GAN-03: ¿Para qué una capa anticorrupción por proveedor, si son solo cinco?
- ORI-10: ¿De qué restricción sale que cuenta y cumplimiento no tenga hexagonal?

### D4-08. Despliegue: monolito modular ★

**Decidimos:** una sola aplicación, desplegada como una imagen en varios procesos sobre una base. La sostienen R2 (un solo dueño del saldo), R5 (identificador y saldo en el mismo paso) y R13 (un solo conteo para la admisión).

**Descartamos:**
- **Basada en servicios, con las piezas de proveedor desplegadas aparte.**
  - Cabe en el tiempo, pero ninguna fila la pide: las piezas no tienen carga ni ritmo distintos y son del mismo equipo de 5 [S51], que operaría un despliegue más (`04-estilo-deducido.md:228`).
  - Lo crítico espera de 2 a 4 semanas de laboratorio [S10] junto o separado (R16).

**Lo reabriría:** la condición (b) de ADR-06: más de ~13 cambios al año que deban pasar por el laboratorio, más de los que un despliegue puede validar uno tras otro. Hoy son de 4 a 6. Lleva a basada en servicios.

**En 20 segundos:** "Elegimos monolito modular porque separar no compraba nada con cifra. Las piezas de proveedor no tienen otra carga ni otro ritmo, el laboratorio tarda lo mismo junto o separado, y la guardia es de cuatro personas. Lo que sí pedimos son módulos con frontera verificada."

**Si repregunta:**
- GAN-01: ¿Qué gana el monolito modular y qué paga?
- UMB-05: ¿Qué cifra los llevaría a basada en servicios?

### D4-09. Comunicación: preguntar y esperar en el saldo y el retiro, avisar fuera de ellos

**Decidimos:**
- **Se pregunta y se espera** donde hay dinero: el proveedor espera a que la operación esté en 2 de 3 servidores (R1) y el retiro espera su evaluación (R15).
- **Se avisa** fuera de ese camino: el alterno (R4), las alertas (R10) y la inspección (R17) leen lo que ya pasó. R21 fija cómo leer: solo transacciones terminadas.

**Descartamos:**
- **Fijar ya en el estilo "sin intermediario de mensajes".** Adelantaba una decisión sin el contraste de volumen, orden, relectura y operación. Esa decisión se tomó después, en el mapa de comunicación (D4-21) (`04-estilo-deducido.md:229`).

**En 20 segundos:** "Donde hay dinero en juego, se espera: el proveedor no recibe el sí hasta que la operación está en dos servidores. Todo lo demás llega después y lee lo que ya pasó. No decidimos el mecanismo en el estilo; eso lo decidimos aparte, con números."

**Si repregunta:**
- GAN-06: ¿Por qué preguntar y esperar en el camino del saldo, si avisar sería más rápido?

### D4-10. Microservicios: el estilo tentador que no elegimos ★

**Decidimos:** no elegir microservicios, y escribir el umbral que los traería.

**Por qué tienta:** cinco proveedores con protocolo propio [S11], tres equipos [S51], X1 por encima del límite de la base [F34][S36] y la pista que dejó el Bloque 3: repartir las cuentas entre varios grupos de servidores de base.

**Por qué no:**
- Separar el saldo de su registro de identificadores exige una saga (una cadena de transacciones con compensaciones) en cada una de las ~3.000 operaciones/s [S6]. R5 pide que cambien en el mismo paso.
- El siguiente cuello es la base única, que no se mueve al partir la aplicación.
- El tope de admisión de ADR-05 [S48] necesita un solo conteo (R13).
- El laboratorio aplica igual, junto o separado (R16), y la guardia es de 4.

**Lo que reconocimos:** la latencia no los descarta: la operación usa ~43 ms de los 250 ms (`04-estilo-deducido.md:148`). Lo dijimos en lugar de usarla como argumento.

**Lo reabriría:** un pico sostenido que el negocio decida atender por encima del 75 % del límite medido de la base (D4-27).

**En 20 segundos:** "Tientan por los cinco proveedores y por la carga de X1. Pero separar el saldo de su registro pide una saga en cada jugada, y el cuello es la base, que no se mueve al partir la aplicación. No usamos la latencia como excusa: cabía."

**Si repregunta:**
- UMB-01: "¿Por qué no microservicios? ¿Qué cifra de su sizing lo descarta?" (ejemplo del curso)
- UMB-02: ¿Qué cifra los haría separar?

[↑ Volver al índice](#índice)

---

## 3. Tecnología y C4

### D4-11. Java 21, Spring Boot y Spring Modulith

**Decidimos:** este lenguaje y este framework para los cuatro procesos. Los criterios fueron tres: reglas de dependencia verificables, transacciones explícitas y un solo lenguaje para los cuatro procesos (`05-modelo-c4.md:48`). Spring Modulith es la extensión que define módulos de aplicación y prueba que no se crucen.

**Descartamos:**
- **C# con ASP.NET Core y NetArchTest.** Cumple igual los tres criterios, pero no trae la noción de módulo de aplicación, y habría que escribir las reglas una por una (`05-modelo-c4.md:518`).
- **Python con Django e import-linter, como el ejemplo de clase.** El costo por petición de ~1 ms [S33] es el supuesto más débil del sizing y no tiene fuente para Python (`05-modelo-c4.md:518`).

**En 20 segundos:** "Pedíamos tres cosas: verificar la frontera entre módulos, abrir transacciones explícitas y un solo lenguaje. C# cumplía, pero no trae la noción de módulo. Python era el del ejemplo de clase, pero nuestro costo por petición no tiene fuente para Python."

**Si repregunta:**
- MEC-01: Su retrato dice "monolito modular". ¿Qué verifica que los módulos no se crucen? (ejemplo del curso)
- MEC-08: ¿Por qué la transacción se abre en el adaptador y no con una anotación en el caso de uso?

### D4-12. PostgreSQL con Patroni y etcd, aunque la caída se declare en ~25 s ★

**Decidimos:** PostgreSQL, la base que midió la prueba de referencia [F34][F35], con Patroni como gestor de la elección por mayoría y etcd como el registro donde los servidores acuerdan quién atiende. Cumple las dos medidas de ADR-02, volver a atender en ≤ 30 s [S40] y no perder nada confirmado, pero no el latido de 150 a 300 ms que ADR-02 describe como mecanismo: la caída se declara en ~25 s (`05-modelo-c4.md:520`).

**Descartamos:**
- **Una base con consenso sobre sus propios datos, que detecta la caída tan rápido como dice el latido de ADR-02 (TAC-02).** El límite de la base, el margen y el tope de ADR-05 se quedaban sin fuente, y había que rehacer el sizing del Bloque 3 (`05-modelo-c4.md:520`).

**En el camino:** el hallazgo se escribió como nota fechada en ADR-02, sin reescribirlo, y se convirtió en la pregunta que más tememos (D4-32).

**En 20 segundos:** "Elegimos la base que midió nuestra prueba de referencia, aunque detecta la caída más lento de lo que dice ADR-02. Una base más rápida para detectar dejaba sin fuente todo el sizing. Preferimos cumplir la medida con un mecanismo distinto antes que perder la fuente."

**Si repregunta:**
- DEB-01: "ADR-02 dice que la caída se detecta con una señal de vida de 150 a 300 ms. Con la base que eligieron, la caída se declara en ~25 s y la elección completa toma ≈ 28 s. ¿El modelo no contradice a su propio ADR?"
- MEC-05: ¿Cómo se elige el servidor nuevo y por qué no se pierde nada?
- NUM-03: ¿De dónde salen los ≈ 28 s de la elección?

### D4-13. Cuatro procesos de una misma imagen ★

**Decidimos:** cuatro procesos de la misma aplicación, cada uno con su tarea:
- **peticiones**, que atiende al proveedor y al jugador;
- **copia y reporte**, que lee la libreta y la envía al alterno y al sistema de inspección;
- **reconsulta**, que recorre las cuentas contra la lista restrictiva;
- **alertas**, que agrupa los rechazos y avisa al equipo de seguridad.

**Descartamos:**
- **Dos procesos, peticiones y uno de fondo, como en ReservaLab, el ejemplo resuelto del material de clase.**
  - Un fallo de la agrupación de alertas detendría la copia al alterno, que exige el reglamento [F1].
  - Un proceso de fondo tendría dueños de dos equipos (`05-modelo-c4.md:519`).

**Lo reabriría:** con la mitad del equipo cae la razón de los dueños, pero se sostiene la del fallo (`09-extension-y-decima-parte.md:213`).

**En 20 segundos:** "Los separamos por fallo, no por carga. Si juntábamos todo el fondo en un proceso, un error en las alertas paraba la copia al alterno, que es reglamento. Con la mitad del equipo cae la razón de los dueños, pero la del fallo sigue en pie."

**Si repregunta:**
- GAN-08: ¿Para qué cuatro procesos, si los cuatro corren en el mismo servidor?
- C4-03: Cuatro procesos de una imagen, ¿son cuatro contenedores o uno?
- YSI-02: Con la mitad del equipo, ¿no juntarían los cuatro procesos en dos?

### D4-14. Los rechazos van a un archivo local, no a una tabla

**Decidimos:** guardar el evento de cada petición rechazada (firma inválida o repetición con otro monto) en un archivo de solo agregar, en el disco local. De ahí lo lee el proceso de alertas (`05-modelo-c4.md:521`).

**Descartamos:**
- **Una tabla en la base del saldo.** Es más simple de leer y de respaldar. Pero cada petición falsa costaría una escritura en la base, que es el siguiente cuello, y un ataque consumiría la capacidad del saldo (`05-modelo-c4.md:521`).

**Lo que cedimos:** las líneas que todavía no llegaron al disco se pierden si el proceso cae.

**En 20 segundos:** "Una tabla era más cómoda, pero cada petición falsa le costaba una escritura a la base, que es nuestro cuello. Un ataque se habría comido la capacidad del saldo. El archivo local lo evita, y aceptamos perder las últimas líneas si el proceso cae."

**Si repregunta:**
- ORI-04: El registro de rechazos, ¿de dónde sale y por qué es un archivo y no una tabla?

### D4-15. Qué no se dibuja y cómo se dibuja

**Decidimos:**
- **Lo que no tiene ADR ni restricción no es una caja.** Así quedan afuera el distribuidor de entrada, el intermediario de mensajes, el correo, los nodos de etcd, el interior del alterno y una aplicación del jugador aparte. Cada omisión tiene su razón escrita (`05-modelo-c4.md:302`).
- **Cada vista va en un visor aparte, con SVG ubicado a mano** (`13-visor-c4.md:27`).

**Descartamos:**
- **La sintaxis C4 de Mermaid, la herramienta que dibuja diagramas desde texto.** Encimaba las etiquetas y no deja mover las cajas.
- **Mermaid con otro estilo.** Se ve mejor, pero el layout, que es lo que enredaba el nivel 2, sigue siendo el de Mermaid (`13-visor-c4.md:27`).
- **Dejar los diagramas en la presentación con un botón de ampliar** (`13-visor-c4.md:28`).

**En 20 segundos:** "Si una pieza no sale de un ADR o de una restricción, no la dibujamos: el balanceador o el correo no deciden nada. Y redibujamos a mano porque la herramienta automática cruzaba las flechas del nivel 2 y no dejaba leerlo."

**Si repregunta:**
- C4-01: ¿Qué significan la línea continua y la punteada?
- C4-02: ¿Cuál es el límite del sistema en el nivel 1 y por qué el juego queda afuera?
- C4-08: ¿Por qué hay relaciones que no citan ADR ni restricción?

[↑ Volver al índice](#índice)

---

## 4. El diagrama dinámico

### D4-16. El dinámico recorre ESC-02, en dos partes

**Decidimos:** recorrer ESC-02, el escenario de la tensión dominante: cae por hardware el servidor de saldo en el pico. La primera parte sigue un abono en el pico; la segunda, la misma operación cuando cae el servidor que atiende (`06-diagrama-dinamico.md:338`).

**Descartamos:**
- **ESC-03, el abono que llega tres veces.** Recorre ADR-03 y ADR-04 igual de bien, pero no es la tensión dominante y no muestra la espera de la réplica como riesgo.
- **La operación sin escenario.** Sin escenario, la secuencia no tiene contra qué marcar dónde se cumple la medida.
- **ESC-05, la petición falsificada.** Es de seguridad y casi no toca la base.

**En 20 segundos:** "Elegimos ESC-02 porque es la tensión dominante y obliga a mostrar la espera de la réplica y la caída del servidor. El de duplicados recorría bien los ADR, pero no mostraba ese riesgo, y sin escenario no había contra qué marcar dónde se cumple la medida."

**Si repregunta:**
- DEB-09: ¿Qué arriesga la medida de ESC-02 en la secuencia?

### D4-17. Sin réplica disponible, la base deja de confirmar

**Decidimos:** modo estricto. Si no hay un segundo servidor que grabe la copia, la base no confirma (`06-diagrama-dinamico.md:339`).

**Descartamos:**
- **Seguir confirmando con una sola copia.** Mantiene el tiempo de respuesta si caen dos servidores, pero rompe R1 (responder solo cuando 2 de 3 grabaron) y la medida de cero operaciones confirmadas perdidas (`06-diagrama-dinamico.md:339`).

**Lo que cedimos:** con dos servidores caídos, el juego se detiene.

**En 20 segundos:** "Si no hay a quién copiar, preferimos que la base deje de confirmar antes que confirmar algo que se puede perder. Seguir con una copia mantenía el tiempo de respuesta, pero rompía la promesa de cero operaciones perdidas, que es la razón de ADR-02."

**Si repregunta:**
- GAN-07: ¿Qué gana el modo estricto de la base y qué cuesta?
- MEC-04: ¿Qué pasa si caen dos de los tres servidores de base?

### D4-18. La espera cancelada se volvió una restricción, R20

**Decidimos:** registrar como R20, con origen "tecnología", que la aplicación no puede cancelar la espera de la confirmación, ni por un vencimiento propio ni porque el proveedor dejó de esperar. Con PostgreSQL, una confirmación cuya espera de la réplica se cancela queda visible sin estar copiada [F47] (`06-diagrama-dinamico.md:340`).

**Descartamos:**
- **Anotarlo solo como configuración del adaptador.** Es más liviano, pero la regla quedaría fuera de la matriz y de la trazabilidad (`06-diagrama-dinamico.md:340`).

**Lo que cedimos:** R20 cubre lo que controla la aplicación, no un fallo del propio proceso de la base. Ese riesgo queda escrito en ADR-06.

**En 20 segundos:** "Encontramos que, si la aplicación cancela la espera, un reenvío puede ver como confirmada una operación que no se copió. Dejarlo como configuración era más liviano, pero nadie lo vería en la matriz. Lo volvimos restricción para que tenga dueño."

**Si repregunta:**
- MEC-09: ¿Por qué la aplicación no puede cancelar la espera de la confirmación?
- DEB-05: Si la espera de la réplica se cancela por un fallo de la base y no de la aplicación, ¿no queda una operación visible sin copiar?

[↑ Volver al índice](#índice)

---

## 5. Código, datos y comunicación

### D4-19. La regla de dependencias la verifican cuatro mecanismos

**Decidimos:** repartir la regla entre cuatro mecanismos (`07-codigo-datos-comunicacion.md:166`):
- `verify()` de Spring Modulith revisa que ningún módulo entre a otro fuera de su API;
- ArchUnit, una biblioteca de pruebas de arquitectura, revisa los anillos de la hexagonal: el núcleo no depende de los adaptadores;
- el compilador impone el orden fijo pieza de proveedor → admisión → núcleo;
- los roles de la base imponen un esquema por módulo.

Corren en cada integración, antes del laboratorio. Es lo que pide R18: el framework conecta cualquier componente con cualquier otro, así que las carpetas no bastan para separar.

**Descartamos:**
- **Correr las reglas de jMolecules dentro de `verify()`.** jMolecules es una biblioteca que expresa la arquitectura con anotaciones. Hace lo mismo, pero preferimos la prueba explícita, porque se lee en la sustentación sin conocer esa biblioteca (`07-codigo-datos-comunicacion.md:170`).

**En 20 segundos:** "Ninguna herramienta sola cubre la regla. Una prueba revisa las fronteras entre módulos, otra los anillos de la hexagonal, y el compilador y los permisos de la base cierran el resto. Si una falla, el cambio ni siquiera llega al laboratorio."

**Si repregunta:**
- MEC-01: Su retrato dice "monolito modular". ¿Qué verifica que los módulos no se crucen? (ejemplo del curso)
- C4-06: ¿El nivel 3 coincide con las carpetas?
- DEB-06: ¿Qué no puede detectar ninguna de sus pruebas?

### D4-20. Una base, con un esquema por módulo

**Decidimos:** una sola base con un esquema y un rol por módulo: cada módulo solo puede leer y escribir sus propias tablas (`07-codigo-datos-comunicacion.md:210`).

**Descartamos:**
- **Una segunda base para cuenta y cumplimiento.** Mueve ≈ 0,17 operaciones/s (12.000 depósitos [S7] y ~3.000 retiros [S8] al día), no le quita carga a la base del saldo y suma 3 servidores con su elección (`08-adr-estilo.md:77`).

**Lo reabriría:** separar el saldo, si se cruza el umbral de ADR-06 (75 % del límite medido). Retiros y depósitos ya no abren una transacción entre módulos, así que la base de cuenta se separa sin rehacer el código.

**En 20 segundos:** "Una segunda base para cuenta no aliviaba en nada a la del saldo, porque cuenta casi no mueve carga, y le sumaba a la guardia tres servidores y una elección. Separamos por esquema y por permisos, para que separar la base después no exija reescribir código."

**Si repregunta:**
- GAN-04: ¿Qué gana una sola base y qué paga?
- NUM-06: ¿Cuánto mueve cuenta y cumplimiento?

### D4-21. La libreta ya es el log: sin intermediario y sin outbox ★

**Decidimos:** el alterno y el reporte al regulador leen la libreta de la base, cada uno desde su propia posición, como en un log (`07-codigo-datos-comunicacion.md:292`).

**Descartamos:**
- **Un intermediario de mensajes.** Es una pieza crítica más para la guardia de 4 y pasa por laboratorio.
- **Outbox (escribir cada evento en una tabla, en la misma transacción, para publicarlo después).** Lleva de 6.000 a 12.000 escrituras/s al componente que se satura primero, la base (`08-adr-estilo.md:76`).
- **Un bus de eventos dentro del proceso.** Pierde el evento si el proceso cae, y el registro de publicaciones de Spring Modulith que lo evita es, en realidad, un outbox (`07-codigo-datos-comunicacion.md:274`).

**Lo reabriría:** la condición (c) de ADR-06: más de 2 consumidores de la libreta, o uno fuera del despliegue. Cada consumidor nuevo lee ~3.000 filas/s de la base que se satura primero.

**En 20 segundos:** "La base ya guarda cada operación en orden; eso es un log. Un intermediario era una pieza más para la guardia y para el laboratorio, y un outbox duplicaba las escrituras en nuestro cuello. Lo reabriríamos con un tercer consumidor."

**Si repregunta:**
- GAN-05: ¿Qué gana leer la libreta en lugar de usar un intermediario de mensajes o un outbox?
- UMB-06: ¿Qué cifra los haría poner un intermediario de mensajes?
- NUM-05: ¿Cuántas escrituras por segundo agregaría el outbox?

### D4-22. La copia lee la libreta por la API de saldo

**Decidimos:** el proceso de copia lee a través de un puerto de salida nuevo de la API de saldo, `LecturaDeLibreta` (`07-codigo-datos-comunicacion.md:433`).

**Descartamos:**
- **Lectura directa de la base, de solo lectura, dentro del módulo de copia.** Rompe la regla de que ningún módulo entra a otro sino por su API, y `verify()` no ve la excepción porque es SQL. Un cambio en la libreta rompería el código de otro equipo (`07-codigo-datos-comunicacion.md:433`).

**En 20 segundos:** "Leer la base directo era más rápido de escribir, pero rompía la frontera sin que la prueba lo viera, porque es SQL. Y el día que el saldo cambie su libreta, se rompe el código de otro equipo. Por la API, la frontera se puede verificar."

**Si repregunta:**
- MEC-10: ¿Por qué la copia no avanza por el número de la libreta?

### D4-23. Solo se leen transacciones terminadas, con R21

**Decidimos:** leer solo operaciones de transacciones terminadas, usando el `xmin` de la instantánea (el identificador de la transacción abierta más vieja) [F52], y registrar R21. La base numera cada operación antes de confirmarla, y las transacciones concurrentes no se confirman en el orden de esos números, así que avanzar por el número podría saltarse una operación (`07-codigo-datos-comunicacion.md:434`).

**Descartamos:**
- **Decodificar el registro de transacciones de la base (CDC, captura de cambios).** Entrega en orden de confirmación, pero agrega ranuras de replicación que deben sobrevivir a la elección: una pieza más que operar y que certificar en el laboratorio (R16) (`07-codigo-datos-comunicacion.md:434`).

**Lo que cedimos:** la copia y el reporte van detrás de la transacción abierta más vieja: milisegundos, con operaciones de ~43 ms.

**En 20 segundos:** "El problema era leer una operación que todavía no terminó. La captura de cambios lo resolvía, pero agregaba una pieza que tiene que sobrevivir a cada elección del servidor y pasar por el laboratorio. Con leer solo lo terminado bastaba."

**Si repregunta:**
- MEC-10: ¿Por qué la copia no avanza por el número de la libreta?
- MEC-11: ¿Cómo no se pierde lo que se copia al alterno?

### D4-24. Lo que falla siempre se aparta y el canal sigue

**Decidimos:** después de 3 intentos con espera creciente [S53], apartar la operación a pendientes, alertar y seguir con las demás (`07-codigo-datos-comunicacion.md:435`).

**Descartamos:**
- **Detener el canal hasta que alguien lo resuelva.** Una operación mala dejaría atrasado todo el alterno, y con él la continuidad que exige el reglamento [F1] (`07-codigo-datos-comunicacion.md:435`).

**Lo que reconocimos:** los 3 intentos se tomaron de un caso de clase. Es uno de los números débiles de la sección 16 de la plantilla (Lo que el equipo reconoce).

**En 20 segundos:** "Si una operación falla siempre, la apartamos y avisamos, pero el canal sigue. Detenerlo dejaba al alterno atrasado por una sola operación mala, y el alterno es reglamento. Los tres intentos los reconocemos como un número débil."

**Si repregunta:**
- MEC-12: ¿Qué pasa con un mensaje que falla siempre?
- MEC-02: "Esta flecha es asíncrona. ¿Qué pasa si el mensaje llega dos veces?" (ejemplo del curso)

### D4-25. En la inspección, la jugada no espera y el reporte sí

**Decidimos:** el proceso de reporte espera el acuse del sistema de inspección del regulador para avanzar su posición. La jugada no lo espera (`07-codigo-datos-comunicacion.md:257`).

**Descartamos:**
- **Enviar sin acuse.** Los huecos no se verían, y R17 (toda operación confirmada llega a la inspección) no admite ninguno (`07-codigo-datos-comunicacion.md:436`).

**En el camino:** el diagrama dinámico decía "no espera" en ese paso. Se corrigió con una nota fechada, sin tocar el texto aprobado.

**En 20 segundos:** "El jugador no puede esperar al regulador, así que la jugada sigue. Pero el proceso de reporte sí espera el acuse antes de avanzar, porque sin acuse un hueco en la inspección no se ve, y el reglamento no admite huecos."

**Si repregunta:**
- ORI-08: Esta flecha punteada, proceso de copia y reporte → sistema alterno, ¿de dónde sale?

[↑ Volver al índice](#índice)

---

## 6. ADR-06

### D4-26. ADR-06 no tiene escenario

**Decidimos:** escribir el Context de ADR-06 con las cifras del sizing corregido, las del equipo [S51] y las restricciones que deciden cada eje, no con un escenario copiado (`08-adr-estilo.md:27`).

**Por qué:** en los demás ADR el Context es su escenario copiado tal cual. ADR-06 no responde a una tensión entre atributos: responde a todas las decisiones anteriores juntas, y la plantilla pide para él un "Contexto (con cifras de la entrega 3 y del equipo)". ADR-05, que responde a X1, ya era la primera excepción a la regla.

**Lo que reconocimos:** su Context no lista R12 (la reconsulta a ritmo fijo), R18 ni R19 (las dos reglas del framework), que también sostienen la Decision. No se reescribió; quedó señalado en la sección 17 de la plantilla (Inconsistencias detectadas por la IA).

**En 20 segundos:** "Los demás ADR nacen de un escenario. El de estilo no: responde a todas las decisiones juntas. Por eso su contexto son las cifras del sizing, las del equipo y las restricciones de cada eje, y lo dejamos dicho en la plantilla."

**Si repregunta:**
- B3-05: ¿Por qué ADR-05 cuenta como un ADR más si no tiene escenario?

### D4-27. Umbral para separar en 75 % y para juntar en 65 % ★

**Decidimos:**
- **Separar** el saldo y repartir su base por cuenta si el pico sostenido que el negocio decide atender supera el 75 % del límite medido de la base (~7.500/s con el límite de diseño). Es la condición (a) de ADR-06. Hay dos condiciones más hacia el mismo lado: (b) más de ~13 cambios al año que pasen por el laboratorio y (c) más de 2 consumidores de la libreta.
- **Volver a juntar** por debajo del 65 % [S48], ~6.500/s, donde una base vuelve a atender la ráfaga. Los 10 puntos de diferencia evitan ir y venir con cada temporada (`08-adr-estilo.md:106`).

**Descartamos:**
- **El ritmo como umbral principal.** Hoy queda lejos (4 a 6 cambios al año), no viene del sizing y lleva a basada en servicios, no al estilo tentador (`08-adr-estilo.md:249`).
- **Un umbral para juntar los cuatro procesos.** No hay cifra de carga detrás, porque se separaron por fallo. Había que inventar un supuesto (`08-adr-estilo.md:250`).

**En 20 segundos:** "Separamos si el pico pasa del 75 % del límite medido: ahí una base ya no alcanza. Juntamos por debajo del 65 %, y la diferencia evita ir y venir con cada temporada. El ritmo quedó como condición secundaria porque no sale del sizing."

**Si repregunta:**
- UMB-02: ¿Qué cifra los haría separar?
- UMB-03: ¿Y qué cifra los haría volver a juntar?
- UMB-04: ¿Por qué dos umbrales distintos y no uno?
- UMB-07: ¿Qué pasa con los umbrales si el límite real es el pesimista?

### D4-28. Notas solo en ADR-02, ADR-03 y ADR-05

**Decidimos:** dejar notas fechadas solo en los ADR del Bloque 3 que el modelo cambia, sin reescribirlos (`08-adr-estilo.md:251`). Los ADR no se reescriben: cambian de estado o reciben una nota que los enlaza.

**Descartamos:**
- **Notas en los cinco.** ADR-01 y ADR-04 se cumplen tal cual, y sus notas solo dirían en qué proceso corren, que ya está en el nivel 2 del C4 (`08-adr-estilo.md:251`).

**En 20 segundos:** "Los ADR no se reescriben: se les agrega una nota. La pusimos solo donde el modelo cambia algo, como el tiempo de detección en ADR-02. En los otros dos la nota solo habría repetido lo que ya muestra el diagrama."

**Si repregunta:**
- B3-02: ¿Cambiaron los ADR del Bloque 3?

[↑ Volver al índice](#índice)

---

## 7. Extensión X1 y la décima parte

### D4-29. X1 no cambia el estilo en ningún eje

**Decidimos:** X1 (15.000 operaciones de saldo/s durante 2 h) es un evento corto y lo responde ADR-05, no el estilo. La base queda en el tope del 65 %, por debajo del umbral de 75 % de ADR-06 (`09-extension-y-decima-parte.md:254`).

**Descartamos:**
- **Tratar X1 como pico sostenido y repartir la base desde ya.** Suma 6 servidores de base, ~USD 72.000 al año [F41] y tres elecciones para la guardia de 4, para 2 horas. Es separar sin que el negocio haya decidido atender X1 (`09-extension-y-decima-parte.md:254`).

**En 20 segundos:** "X1 dura dos horas y la responde la admisión, no el estilo. Repartir la base costaba seis servidores y tres elecciones más para la guardia, todo el año, por un evento de dos horas. Si el negocio decide atenderlo completo, el umbral ya dice qué hacer."

**Si repregunta:**
- YSI-03: Con X1, ¿cambia el estilo?
- NUM-08: ¿Cuántas jugadas se rechazan en X1?

### D4-30. Qué va primero si crece la carga

**Decidimos:**
- **Primero se agrega** una segunda instancia del proceso de peticiones, en otro servidor de aplicación. El tope de admisión se reparte entre las dos (R13 exige un conteo total).
- **Solo si el negocio decide atender todo X1, se separa** la base del saldo, repartida por cuenta en 3 grupos: 15.000 ÷ 6.500 ≈ 2,3 (`09-extension-y-decima-parte.md:255`).

**Descartamos:**
- **Separar primero las piezas de proveedor.** No mueve la base, que es el cuello: por las piezas pasan las mismas operaciones. Sería responder con "separar servicios", lo que el ejemplo de ReservaLab descarta (`09-extension-y-decima-parte.md:255`).

**En 20 segundos:** "Primero otra instancia del mismo proceso. Si el negocio decide atender todo X1, se reparte la base por cuenta, porque es el cuello. Separar las piezas de proveedor era tentador, pero no le quita ni una escritura a la base."

**Si repregunta:**
- YSI-04: ¿Y si el negocio decide atender los 15.000/s de X1?
- NUM-09: ¿Cuántos grupos de base harían falta para atender X1?

### D4-31. Con la décima parte, se quita lo que compró capacidad

La décima parte es la otra variación que pide la plantilla: el pico baja a ~300 operaciones de saldo/s.

**Decidimos:**
- **Devolver** el segundo servidor de aplicación y la pausa de la reconsulta.
- **Simplificar** la admisión (queda en el código, pero ya no se alcanza) y el tamaño de los servidores.
- **Conservar** lo de dinero (los 2 de 3, el identificador en la misma transacción), reglamento (alterno, inspección, fallo cerrado), proveedores y ataques (capa anticorrupción y firma), y organización del código.
- **Revisarlo con 14 personas**, y la mitad del equipo va en una sección aparte (`09-extension-y-decima-parte.md:256`).

**Descartamos:**
- **Devolver también la admisión.** Ahorra poco, porque el conteo está en el código, y un evento sin tope llegaría a la base sin rechazo a tiempo (`09-extension-y-decima-parte.md:256`).
- **Revisarlo con un equipo menor.** Exigía un supuesto nuevo sin fuente sobre el costo de una persona (`09-extension-y-decima-parte.md:257`).

**En 20 segundos:** "Con menos carga devolvemos lo que compró capacidad y conservamos lo que protege el dinero y el reglamento, porque un abono perdido es dinero a cualquier tasa. El estilo no compró plataforma, así que casi no hay nada que devolver."

**Si repregunta:**
- YSI-05: Con la décima parte de la carga, ¿qué quitan y qué conservan?
- YSI-01: "Con la mitad del equipo, ¿qué simplificarían primero?" (ejemplo del curso)

[↑ Volver al índice](#índice)

---

## 8. Lo que reconocemos

### D4-32. El punto débil: el latido de ADR-02 frente a la elección real ★

**Decidimos:** declarar como la pregunta que más tememos (sección 15 de la plantilla, El punto débil) que ADR-02 promete detectar la caída en 150 a 300 ms, y la base elegida la declara en ~25 s, con una elección completa de ≈ 28 s (`11-integracion.md:132`).

**Descartamos como pregunta temida:**
- **"¿Por qué no microservicios?"** Tiene respuesta con cifra (D4-10).
- **"Si cuenta y cumplimiento falla, ¿se cae el saldo?"** Quedó como la decisión menos segura (D4-33) (`11-integracion.md:132`).

**Nuestra respuesta:** contradice el mecanismo, no la medida. La caída la declara el vencimiento de un candado de 20 s, no la señal de vida. El servidor vuelve a atender en ≤ 30 s [S40] y no se pierde nada confirmado, porque la base no promueve a un servidor sin la libreta completa [F47]. Quedan ~2 s de margen, y dependen de un supuesto sin fuente: los ~3 s de promoción y conexión [S52].

**En 20 segundos:** "Contradice el mecanismo, no la medida. ADR-02 promete volver en menos de 30 segundos sin perder nada, y eso se cumple. Lo que no se cumple es el latido rápido. Lo escribimos como nota en el ADR en lugar de esconderlo, y el margen es poco."

**Si repregunta:**
- DEB-01: "ADR-02 dice que la caída se detecta con una señal de vida de 150 a 300 ms. Con la base que eligieron, la caída se declara en ~25 s y la elección completa toma ≈ 28 s. ¿El modelo no contradice a su propio ADR?"
- YSI-06: ¿Y si la elección del servidor nuevo tarda el doble?
- NUM-03: ¿De dónde salen los ≈ 28 s de la elección?

### D4-33. La decisión menos segura: cuenta y cumplimiento en el mismo proceso que el saldo

**Decidimos:** reconocer como la decisión de estilo menos segura (sección 16 de la plantilla) que cuenta y cumplimiento compartan proceso con el saldo. Comparten el fallo: un error que tumbe el proceso en el módulo de cuenta deja sin atender también el saldo (`11-integracion.md:133`).

**Descartamos como decisión menos segura:**
- **Leer la libreta en lugar de usar un intermediario.**
- **Guardar los rechazos en un archivo local.**

Las dos tienen una cifra que las sostiene (`11-integracion.md:133`).

**La defensa:** no hay incidente ni cifra que pida separarlos. El requisito de disponibilidad más bajo, 99,5 %, se cumple junto al más alto, 99,9 % del juego y el saldo [S13]. Si apareciera la cifra, la base de cuenta se separa sin rehacer el código (D4-20).

**En 20 segundos:** "Cuenta y saldo comparten proceso, así que un error en cuenta puede tumbar el saldo. No los separamos porque no hay una cifra que lo pida, y los dejamos listos para separarlos sin rehacer código. Es lo que cedemos a conciencia."

**Si repregunta:**
- DEB-02: ¿De qué decisión de estilo están menos seguros?

[↑ Volver al índice](#índice)

---

## Lo que no quedó escrito

**Decisión del equipo.** Este archivo solo trae lo que está en los documentos. La guía para discutir las decisiones ★ en una sesión de 60 minutos está en [`discusion-del-equipo.md`](./discusion-del-equipo.md); sus conclusiones se copian aquí. Si el equipo discutió en persona algo que no quedó escrito, lo agrega aquí, con el mismo formato: qué se discutió, quién lo planteó, qué se descartó y por qué. Conviene tener resueltas estas preguntas:

- ¿Quién defendió microservicios, aunque fuera para probar el argumento, y qué lo convenció?
- ¿Hubo desacuerdo sobre los cuatro procesos o sobre la base elegida, frente a los ~25 s?
- ¿Qué decisión cambiarían hoy, con lo que saben?

| Decisión | Qué se discutió | Qué se descartó y por qué |
|----------|-----------------|---------------------------|
| | | |

---

## Glosario

Todo lo que el archivo nombra con un identificador o con un término del curso. Donde una fase y la revisión difieren, aquí va la cifra de la revisión.

### Restricciones

Cada ADR, táctica, regla del reglamento o tecnología elegida se bajó a una frase "ya no podemos… / siempre debemos…". Cada una empuja uno de los cuatro **ejes**: código, despliegue, comunicación o datos.

| ID | Viene de | Qué obliga o impide | Eje |
|----|----------|---------------------|-----|
| R1 | ADR-02, TAC-01 | La respuesta al proveedor espera a que 2 de los 3 servidores de base graben la operación | Comunicación |
| R2 | ADR-02, TAC-01; reglamento | El saldo sale solo de la libreta; no se guarda un saldo aparte que no salga de ella | Datos |
| R3 | ADR-02, TAC-02 y TAC-03 | La aplicación se reconecta al servidor elegido y trata como sin efecto lo que estaba en curso sin confirmar | Despliegue |
| R4 | ADR-02 | Ninguna operación de saldo espera al sistema alterno: el alterno lee la libreta después | Comunicación |
| R5 | ADR-03, TAC-04; reglamento | El registro de identificadores y el saldo van en la misma base y cambian en el mismo paso indivisible | Datos (y despliegue) |
| R6 | ADR-03, TAC-05 | Aceptar o rechazar una repetición se decide dentro de la transacción del saldo, no en la pieza del proveedor | Código |
| R7 | ADR-03 y ADR-04, TAC-06 | El saldo no conoce el protocolo de ningún proveedor: recibe una petición común | Código |
| R8 | ADR-04, TAC-07 | Ninguna petición llega al saldo sin su firma verificada con el esquema de su proveedor | Código |
| R9 | ADR-04 | No se integra un proveedor que no firme el contenido de sus peticiones | Comunicación |
| R10 | ADR-04 y ADR-03, TAC-08 | El rechazo responde sin esperar la alerta; si la agrupación falla, el saldo sigue | Comunicación (y despliegue) |
| R11 | ADR-01, TAC-09 | El retiro se evalúa contra la lista propia, nunca consultando al proveedor de listas | Comunicación (y datos) |
| R12 | ADR-01, TAC-10 | La reconsulta no pasa de 50 cuentas/s, para no tomar la capacidad libre de la base | Datos |
| R13 | ADR-05, TAC-11 | La admisión cuenta la tasa total hacia la base, no la de cada servidor de aplicación | Despliegue |
| R14 | ADR-05, TAC-12 | El tipo de operación se conoce en el punto de admisión, antes de la base | Código |
| R15 | Reglamento | Fallo cerrado: si la evaluación del retiro no está disponible, el retiro espera | Comunicación |
| R16 | Reglamento | Lo que se despliega junto con un elemento crítico pasa por el laboratorio | Despliegue |
| R17 | Reglamento | Toda operación confirmada se reporta al sistema de inspección, sin huecos | Comunicación |
| R18 | Framework | Una prueba automática verifica que ningún módulo entre a otro fuera de su API y que el núcleo no dependa de los adaptadores | Código |
| R19 | Framework | La transacción de R5 se abre de forma explícita en el adaptador de persistencia, no con una anotación en el núcleo | Código |
| R20 | Tecnología (la base) | La aplicación no cancela la espera de la confirmación | Código |
| R21 | Tecnología (la base) | La copia y el reporte leen solo transacciones terminadas y no avanzan por el número de la libreta | Comunicación |

### Escenarios y ADR

| ID | Qué es |
|----|--------|
| ESC-01 | Retiro de un jugador que entró a una lista restrictiva hace 30 min, con la reconsulta en curso. Lo responde ADR-01 |
| ESC-02 | Cae por hardware el servidor de saldo en el pico: 0 operaciones confirmadas perdidas y p99 ≤ 250 ms a los 5 min. Es la tensión dominante. Lo responde ADR-02 |
| ESC-03 | Un proveedor envía 3 veces el mismo abono: 0 duplicados. Lo responde ADR-03 |
| ESC-05 | Abono falsificado a nombre de un proveedor: 100 % de las peticiones falsas de prueba rechazadas. Lo responde ADR-04 |
| ADR-01 | Lista vigente propia en memoria y reconsulta a ritmo fijo (TAC-09, TAC-10) |
| ADR-02 | Tres servidores de base; se confirma con 2 de 3; latido y elección del que tiene la libreta completa (TAC-01 a TAC-03) |
| ADR-03 | Registro de identificadores en la transacción del saldo y una pieza por proveedor que traduce su protocolo (TAC-04 a TAC-06) |
| ADR-04 | Firma de cada petición verificada en la pieza de su proveedor y alertas agrupadas (TAC-06 a TAC-08) |
| ADR-05 | Ante X1: admitir hasta el 65 % del límite medido y priorizar abonos y reversiones (TAC-11, TAC-12). Sin escenario propio |
| ADR-06 | El estilo: monolito modular con el saldo en hexagonal, que pregunta en el camino del saldo y avisa desde la libreta. Sin escenario propio |

**Condiciones de ADR-06.** Para separar: (a) un pico sostenido que el negocio decide atender sobre el 75 % del límite medido (~7.500/s); (b) más de ~13 cambios al año que pasen por el laboratorio (hoy, de 4 a 6); (c) más de 2 consumidores de la libreta, o uno fuera del despliegue. Para volver a juntar: un pico bajo el 65 % (~6.500/s).

### Tácticas

| TAC | Nombre en el catálogo | Qué hace aquí |
|-----|-----------------------|---------------|
| TAC-01 | Redundancia activa | Tres servidores de base; se confirma cuando 2 de 3 grabaron en disco |
| TAC-02 | Latido | Señal periódica entre los servidores; ADR-02 la describe con 150 a 300 ms |
| TAC-03 | Reconfiguración | Los dos que quedan eligen al que tiene la libreta completa y siguen en ≤ 30 s |
| TAC-04 | Transacciones | Registro de identificadores en la misma transacción del saldo |
| TAC-05 | Validar entradas | El mismo identificador con otro tipo o monto se rechaza y se alerta |
| TAC-06 | Usar un intermediario | Una pieza por proveedor traduce su protocolo a la petición común |
| TAC-07 | Verificar integridad del mensaje | Verifica la firma del contenido con el esquema y la clave de cada proveedor |
| TAC-08 | Informar a los actores | Agrupa los rechazos por origen en ventanas de 1 min y alerta al equipo de seguridad |
| TAC-09 | Múltiples copias de datos | Lista vigente en la memoria del servidor de aplicación |
| TAC-10 | Limitar la tasa de eventos | La reconsulta recorre las cuentas a 50 cuentas/s |
| TAC-11 | Limitar la tasa de eventos | La admisión deja pasar hacia la base hasta el 65 % del límite medido |
| TAC-12 | Priorizar eventos | Al llegar al tope, se rechazan descuentos nuevos y siguen los abonos y las reversiones |

### Fuentes y supuestos

| ID | Qué dice |
|----|----------|
| F1 | Requerimientos técnicos de Coljuegos para juegos operados por internet: sistema alterno, sistema de inspección, laboratorio |
| F34 | Prueba pública de rendimiento de PostgreSQL en disco NVMe: ~14.000 transacciones/s. De ella sale el límite de la base |
| F35 | Documentación de pgbench: qué hace cada transacción de esa prueba (actualiza tres saldos, lee uno y agrega una fila al historial) |
| F41 | Calculadora de precios de servidores en la nube: ~USD 1.002 al mes por servidor del tamaño de la base |
| F47 | Documentación de Patroni: el candado que declara la caída, que no promueve un servidor sin la libreta completa y que una espera de réplica cancelada deja visible la confirmación |
| F52 | Documentación de PostgreSQL sobre transacciones e instantáneas: cómo saber qué transacciones siguen abiertas (`xmin`) |
| S6 | Ritmo de juego por tipo, con cada jugada como un descuento más un abono: ~3.000 operaciones de saldo/s en el pico y ráfaga de ~4.000 |
| S7 | 3 depósitos al mes por jugador activo: ~12.000 al día |
| S8 | 1 retiro por cada 4 depósitos: ~3.000 al día |
| S9 | 14 personas de ingeniería |
| S10 | El laboratorio tarda de 2 a 4 semanas por validación; el equipo quiere entregar cada 2 semanas |
| S11 | ~20 juegos nuevos al mes y 1 o 2 proveedores nuevos al año |
| S13 | Disponibilidad: 99,9 % para el juego y el saldo; el requisito más bajo es 99,5 % |
| S33 | Cada petición cuesta ~1 ms de cómputo en el servidor de aplicación. Sin fuente pública: el supuesto más débil del sizing |
| S36 | Límite de la base: la prueba F34 con un descuento propio de −30 %, ~10.000/s de diseño, en un rango de 7.000 a 14.000 |
| S40 | Esperar la grabación en un segundo servidor suma ~1 ms; con la mayoría de tres, la aplicación vuelve a atender ≤ 30 s después de la caída |
| S48 | El tope de admisión de ADR-05 es el 65 % del límite medido: deja vaciar los reintentos de un cambio de servidor con margen 1,3 |
| S51 | Tres equipos: saldo e integraciones (5), cuenta y cumplimiento (5), y plataforma, operación y seguridad (4), que hace la guardia |
| S52 | Configuración de la elección: candado de 20 s, vuelta cada 5 s y ~3 s de promoción y conexión, peor caso ≈ 28 s. Los ~3 s no tienen fuente |
| S53 | 3 intentos con espera creciente antes de apartar una operación que el receptor rechaza. Tomado de un caso de clase |

### Procesos y piezas del C4

| Pieza | Qué es |
|-------|--------|
| Proceso de peticiones | Atiende al proveedor y al jugador. Contiene las piezas de proveedor, la admisión, el núcleo del saldo y el módulo de cuenta y cumplimiento |
| Proceso de copia y reporte | Lee la libreta y la envía al sistema alterno y al sistema de inspección |
| Proceso de reconsulta | Recorre las 350.000 cuentas contra la lista propia a 50 cuentas/s |
| Proceso de alertas | Lee el registro de rechazos, los agrupa y alerta al equipo de seguridad |
| Pieza de proveedor | La capa anticorrupción de cada proveedor: traduce su protocolo y verifica su firma |
| Admisión | El punto que aplica el tope y la prioridad de ADR-05, entre la pieza de proveedor y el núcleo |
| Lista vigente | Copia de la lista restrictiva en la memoria del servidor de aplicación |
| Registro de rechazos | Archivo local de solo agregar con cada petición rechazada |
| `LecturaDeLibreta` | Puerto de salida de la API de saldo por el que el proceso de copia lee la libreta |
| `verify()` | Prueba de Spring Modulith que falla si un módulo entra a otro fuera de su API |
| ArchUnit | Biblioteca de pruebas que verifica que el núcleo del saldo no dependa de los adaptadores |
| Patroni y etcd | Patroni gestiona la elección del servidor de base que atiende; etcd es el registro donde los servidores acuerdan quién es |

### Estilos

| Estilo | Qué es |
|--------|--------|
| Monolito modular | Una sola aplicación desplegada junta, dividida en módulos con fronteras verificadas |
| Hexagonal | El núcleo de negocio en el centro; se entra y se sale por puertos, y los adaptadores (protocolos, base) dependen del núcleo, no al revés |
| Capas | Presentación, negocio y datos, cada una dependiendo de la de abajo |
| Limpia | Variante de la hexagonal con más anillos: entidades, casos de uso, adaptadores |
| Capa anticorrupción | Un traductor entre el modelo de un sistema externo y el propio, para que el externo no se filtre al núcleo |
| Basada en servicios | Pocos servicios grandes desplegados aparte, que suelen compartir la base |
| Microservicios | Muchos servicios pequeños, cada uno con su base y su despliegue propios |
| Orientada a eventos, modelo log | Los interesados leen lo que ya pasó desde un registro ordenado, cada uno con su posición |

### Términos

| Término | Qué significa aquí |
|---------|--------------------|
| Autochequeo | La lista de 10 puntos de la sección 16 de la plantilla, que el equipo marca si se cumplen |
| CDC (captura de cambios) | Leer los cambios decodificando el registro interno de transacciones de la base |
| El laboratorio | La validación del regulador a todo cambio en un elemento crítico, antes de producción: de 2 a 4 semanas |
| Filtro de separación | Las preguntas del material para decidir si una pieza se despliega aparte (otro ritmo de entrega, otro equipo, otra carga), siempre con cifra |
| Intermediario de mensajes | Un servidor aparte que recibe eventos y los reparte a quien los consume |
| La base | La base de datos del saldo, con sus tres servidores |
| La décima parte | Variación de la plantilla: la carga baja a la décima parte, ~300 operaciones de saldo/s en el pico |
| La guardia | Las 4 personas de plataforma, operación y seguridad que operan el sistema fuera de horario, una semana de cada cuatro |
| La libreta | El registro de operaciones de solo agregar del que sale cada saldo |
| La mitad del equipo | Variación del material: ¿qué cambia con 7 personas en lugar de 14? |
| Límite de diseño y límite medido | El de diseño es 10.000 operaciones de saldo/s (rango de 7.000 a 14.000). El medido es el que dé la prueba de capacidad antes de operar; los umbrales y el tope se expresan como porcentaje de él |
| Matriz | La tabla de la sección 3 de la plantilla: cada restricción con su atributo, su táctica, el estilo que empuja y su eje |
| Modo estricto | La base no confirma si no hay un segundo servidor que grabe la copia |
| Outbox | Escribir cada evento en una tabla, en la misma transacción del cambio, para publicarlo después. Duplica las escrituras |
| Preguntar y esperar, avisar | Preguntar y esperar: quien llama espera la respuesta (síncrono). Avisar: el otro se entera después (asíncrono) |
| ReservaLab | El ejemplo resuelto del material de clase, con niveles C4 y un proceso de fondo |
| Retrato | La descripción del sistema por ejes, sección 4 de la plantilla |
| Saga | Una cadena de transacciones locales, cada una con su compensación, que reemplaza a una sola transacción entre servicios |
| X1 | La extensión del Bloque 3: "Un evento, una campaña o una alianza multiplica por 5 la tasa del pico de su operación crítica durante 2 horas". Aquí, 15.000 operaciones de saldo/s |

### Secciones de la plantilla

| Sección | Título |
|---------|--------|
| 2 | Arqueología: de las decisiones a las restricciones |
| 3 | Matriz táctica → restricción → estilo |
| 4 | Retrato del sistema por ejes |
| 5 | Estilo deducido y alternativa descartada |
| 6 a 8 | C4 niveles 1 (contexto), 2 (contenedores) y 3 (componentes) |
| 9 | Diagrama dinámico de la operación crítica |
| 10 | Código y datos |
| 11 | Mapa de comunicación |
| 12 | ADR de estilo |
| 13 | Con la extensión y con la décima parte |
| 15 | El punto débil |
| 16 | Lo que el equipo reconoce |
| 17 | Inconsistencias detectadas por la IA |

[↑ Volver al índice](#índice)
