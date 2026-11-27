# Banco de preguntas del Bloque 4

Preguntas para preparar la sustentación del Bloque 4 de Casino Andino: el entregable y el modelo C4. Cada una trae su respuesta, la cuenta cuando hay números y dónde se ve en la entrega.

**Fuente de las cifras:** `bloque-4/plantilla-entrega.md`, que es lo que lee el profesor. El material del curso dice que "el docente hace las preguntas a partir de la plantilla en texto plano".

**Cómo usarlo.** Primero se intenta responder sin mirar; después se compara. Las respuestas se estudian y se rehacen, no se leen en la sustentación: en el Bloque 3 el profesor avisó "Vamos a conversar sobre los números, no sobre el texto". Si alguien no puede rehacer una **Cuenta** en el tablero, esa es la parte que hay que estudiar. Cualquier integrante puede recibir cualquier pregunta.

**Por qué estas secciones.** El material del curso anuncia cuatro formas de preguntar: "¿De dónde sale?", "¿Para qué?", "¿Qué cifra lo cambiaría?" y "¿Y si…?". Son las secciones 2 a 5. Las demás sostienen esas cuatro: lo que llega del Bloque 3, el mecanismo, la lectura de los diagramas, las cuentas y el punto débil. Las cinco preguntas de ejemplo del material están marcadas **(ejemplo del curso)**.

## Índice

| # | Sección | Preguntas | Qué pone a prueba |
|---|---------|-----------|-------------------|
| 1 | [Lo que llega del Bloque 3](#1-lo-que-llega-del-bloque-3) | 8 | La continuidad de la cadena y lo que cambió |
| 2 | [¿De dónde sale?](#2-de-dónde-sale) | 12 | Señalar una caja, una flecha o una frase y dar su ADR, restricción o cifra |
| 3 | [¿Para qué?](#3-para-qué) | 8 | Qué gana cada decisión y qué atributo lo paga |
| 4 | [¿Qué cifra lo cambiaría?](#4-qué-cifra-lo-cambiaría) | 7 | Los umbrales para separar y para volver a juntar |
| 5 | [¿Y si…?](#5-y-si) | 11 | Variaciones en vivo: X1, la décima parte, el equipo, los supuestos |
| 6 | [Cómo funciona](#6-cómo-funciona) | 12 | El mecanismo de cada tecnología y de cada garantía |
| 7 | [Leer el C4](#7-leer-el-c4) | 9 | Notación, límites, niveles y coherencia con las carpetas |
| 8 | [Rehacer la cuenta](#8-rehacer-la-cuenta) | 11 | Los números del bloque, de los 43,1 ms a los umbrales |
| 9 | [El punto débil y lo que reconocemos](#9-el-punto-débil-y-lo-que-reconocemos) | 9 | Las secciones 15 a 17 de la plantilla y los números débiles |

**Convenciones.** `R#` es una restricción, como en la plantilla; la presentación y el visor la escriben `RES-NN` (R5 = RES-05). `F#` es una referencia (fuente citable) y `S#` un supuesto con su razón. Los identificadores de pregunta (`ORI-03`, `NUM-07`…) son estables: si se agrega una pregunta, va al final de su sección.

---

## 1. Lo que llega del Bloque 3

La continuidad de la cadena: qué se recibió, qué cambió y qué se mantuvo.

**B3-01. ¿Qué cambió desde la entrega del Bloque 3?**
Se aplicaron los cinco puntos del profesor el 26 de noviembre. Uno: la línea base es la más simple que funcionaría. Dos: el límite de la base es un rango de 7.000 a 14.000/s, y el tope de ADR-05 pasó de 7.500/s a una regla, el 65 % del límite medido (6.500/s con el de diseño), con margen 1,3. Tres: las copias por operación en un cambio de servidor pasan de 3 sin fuente a 4 [F24][S46]. Cuatro: inconsistencias corregidas. Cinco: la pestaña "Para sustentar" salió de la presentación. No cambian las opciones elegidas de ADR-01 a ADR-04 ni la conclusión "las tácticas compran garantías, no capacidad".
**Dónde:** pestaña "1 · Punto de partida", "Qué cambió desde la entrega del Bloque 3" y "Cifras que cambian".

**B3-02. ¿Cambiaron los ADR del Bloque 3?**
Las decisiones no, y el texto tampoco: los ADR no se reescriben. Se les agregaron notas fechadas el 27 de noviembre. ADR-02: la caída se declara en ~25 s y no en 150 a 300 ms; con dos de tres servidores caídos la base deja de confirmar; la aplicación no cancela la espera de la confirmación; su condición de revisión (a) es el umbral para separar de ADR-06. ADR-03: su paso indivisible fija una base y un despliegue; si se separa, el registro de identificadores se reparte con el saldo, por la misma cuenta. ADR-05: su 65 % es el umbral para volver a juntar.
**Dónde:** pestaña "9 · ADR-06", "Notas agregadas a los ADR del Bloque 3".

**B3-03. ¿Cuál era la pista para el Bloque 4 y qué hicieron con ella?**
"Que las escrituras del saldo no pasen todas por un solo servidor de base de datos, por ejemplo repartiendo las cuentas de los jugadores entre varios grupos de servidores; pista para el Bloque 4, no una decisión." No se sigue hoy: con 3.000/s sobre ~10.000 no hace falta. Es lo que se haría al cruzar el umbral del 75 %, y es la respuesta a X1 si el negocio decide atenderla: repartir cuentas, no servicios.

**B3-04. ¿Qué cifras del sizing sostienen este bloque?**
Pico de 3.000 operaciones de saldo/s (4.000 en la ráfaga) con 12.000 jugadores [S4][S6]; límite de ~10.000/s (7.000 a 14.000) y ~40.000 jugadores; margen 3,3; ~43 ms de 250 ms por operación [S14]; X1 a 15.000/s durante 2 h; tope de 6.500/s; ~90.000 operaciones por cambio de servidor [F24].
**Cuenta:** 10.000 ÷ 3.000 = 3,3.

**B3-05. ¿Por qué ADR-05 cuenta como un ADR más si no tiene escenario?**
Nació de la extensión X1 del Bloque 3 corregido y quedó Aceptado y vigente: admitir hasta el 65 % del límite medido y priorizar abonos. Sus dos tácticas se registran en este bloque como TAC-11 (Limitar la tasa de eventos) y TAC-12 (Priorizar eventos), y producen R13 y R14, que son dos de las restricciones que deciden el despliegue y el orden del código.

**B3-06. ¿De dónde salen los tres equipos?**
Del supuesto S51: las 14 personas de ingeniería [S9] se reparten por fuente de cambio. Saldo e integraciones (5) sigue a los proveedores; cuenta y cumplimiento (5), al reglamento; plataforma, operación y seguridad (4) opera. La guardia queda en 4 personas, una semana de cada cuatro por persona, sin margen para vacaciones.
**Cuenta:** 5 + 5 + 4 = 14.

**B3-07. ¿Qué cifras nuevas trae el Bloque 4?**
Tres supuestos: S51 (los tres equipos), S52 (la configuración de la elección: candado de 20 s, vuelta de 5 s y ~3 s de promoción; ≈ 28 s) y S53 (3 intentos con espera creciente). Ocho fuentes, todas documentación de las tecnologías elegidas: replicación síncrona de la base (F46), el elector (F47), el consenso (F48), el controlador de conexión (F49), el verificador de módulos (F50), la transacción del framework (F51), la información de transacciones de la base (F52) y la prueba de arquitectura (F53).
**Dónde:** pestaña "Anexo".

**B3-08. ¿Por qué ahora aparecen nombres de tecnologías si antes estaban prohibidos?**
Porque el material del Bloque 4 pide tecnología en cada caja del nivel 2, una estructura de carpetas y una herramienta que verifique la regla de dependencias. Se nombran solo en esos tres lugares, siempre con el mecanismo que garantizan y, cuando existe, con la fuente que los midió. Restricciones, retrato, matriz y ADR siguen sin marcas.

[↑ Volver al índice](#índice)

---

## 2. ¿De dónde sale?

El profesor señala una caja, una flecha o una frase del retrato y pide el ADR, la restricción o la cifra. La respuesta corta es siempre: "sale de [ADR], por [restricción], y si la quitamos deja de cumplirse [medida]".

**ORI-01. "Este contenedor, ¿de qué ADR sale? Si lo quitamos, ¿qué medida deja de cumplirse?" (ejemplo del curso)**
Por contenedor:
- **Proceso de peticiones:** ADR-01 a ADR-05; R2, R5, R11 y R13. Sin él no hay operación de saldo.
- **Proceso de copia y reporte:** ADR-02 (R4) y el reglamento (R17). Sin él, el alterno deja de estar al día y la inspección queda con huecos; si se mete en el camino del saldo, la jugada espera por el alterno, que es lo que R4 prohíbe.
- **Proceso de reconsulta:** ADR-01 (R12). Sin él no se reconsultan las 350.000 cuentas en ≤ 6 h; sin su ritmo de 50 cuentas/s, la base pasa de 0,31 a ~1,0 de uso.
- **Proceso de alertas:** ADR-04 y ADR-03 (R10). Sin él no hay alerta al equipo de seguridad en ≤ 1 min [S43].
**Dónde:** visor C4, "Nivel 2 · Contenedores"; clic en la caja.

**ORI-02. La base del saldo con 3 servidores, ¿de dónde sale? ¿Y si quitamos uno?**
De ADR-02 (TAC-01): confirmar cuando 2 de 3 tienen la operación en disco (R1), con el saldo calculado desde la libreta (R2) y el registro de identificadores en el mismo paso (R5, ADR-03). Con dos servidores, la caída de cualquiera deja a la base sin réplica, y con el modo estricto deja de confirmar: el sistema se detiene. Con tres se tolera la caída de uno sin perder lo confirmado ni detenerse.

**ORI-03. La lista vigente, ¿de dónde sale?**
De ADR-01 (TAC-09) y R11: el retiro se evalúa contra una copia propia, cargada en memoria, y nunca contra el proveedor de listas en el camino del retiro. Sin ella, la evaluación vuelve a depender de la reconsulta, que tarda hasta ~19,4 h en lugar de ≤ 10 ms.

**ORI-04. El registro de rechazos, ¿de dónde sale y por qué es un archivo y no una tabla?**
De R10 (ADR-04, TAC-08; también ADR-03, TAC-05): el rechazo deja un evento y responde, sin esperar la alerta. Es un archivo de solo agregar porque no guarda nada que deba cambiar en el mismo paso que el saldo: no es una segunda base.

**ORI-05. Las piezas de proveedor, ¿de dónde salen?**
De TAC-06, la única táctica que comparten ADR-03 y ADR-04 (R7), y de TAC-07 (R8): cada pieza traduce el protocolo de su proveedor a la petición común y verifica su firma. R9 obliga a que todo proveedor firme. Un proveedor nuevo es 1 pieza nueva y 0 cambios en la interfaz de saldo [S11]; la batería de falsificación pasa de ~67 % a 100 % [F36].

**ORI-06. La admisión, ¿de dónde sale?**
De ADR-05: TAC-11 cuenta la tasa total hacia la base y no deja pasar más de 6.500/s (R13); TAC-12 rechaza los descuentos nuevos y deja pasar abonos y reversiones, así que tiene que conocer el tipo de cada operación antes de la base (R14).

**ORI-07. Esta flecha continua, proceso de peticiones → base del saldo, ¿de dónde sale?**
De R1: la respuesta al proveedor espera a que 2 de 3 tengan la operación en disco. También R2 (todo cambio de saldo va por la libreta), R3 (el controlador se reconecta al servidor elegido) y R5 (operación, identificador y saldo en un paso). Es síncrona porque la respuesta solo es verdad con la operación copiada.

**ORI-08. Esta flecha punteada, proceso de copia y reporte → sistema alterno, ¿de dónde sale?**
De R4 (ADR-02): ninguna operación de saldo espera por el alterno. "Avisa" respecto a la jugada; el proceso de copia sí espera el acuse del alterno para avanzar su posición. La de la inspección sale de R17: sin huecos, pero sin esperar.

**ORI-09. La frase del retrato "se despliega como una sola aplicación", ¿qué presión tiene?**
R5 (identificadores y saldo en el mismo paso: 0 abonos duplicados con ~3.000 operaciones/s), R13 (un conteo total para el tope de 6.500/s), R4, R10 y R12 (lo que corre fuera del camino no hace esperar al saldo), y el filtro de separación: ninguna pieza muestra con cifra una carga, un ritmo o un equipo que pida un despliegue aparte.
**Dónde:** pestaña "3 · Matriz y retrato", "Retrato del sistema por ejes" y "Filtro de separación por pieza".

**ORI-10. ¿De qué restricción sale que cuenta y cumplimiento no tenga hexagonal?**
De ninguna, y lo decimos: es una de las dos frases del retrato sin presión. Ninguna restricción fija su organización interna. Ponerle hexagonal sería un estilo sin restricción detrás, y por eso "hexagonal en todos los módulos" es una alternativa descartada en ADR-06. Lo que sí tiene presión es su borde: pide los cambios de saldo a la API del saldo (R2) y evalúa retiros contra la copia propia (R11, R15).

**ORI-11. R18 a R21 no vienen de un ADR. ¿De dónde salen?**
De lo elegido en el C4. R18 y R19, del framework: su inyección conecta cualquier componente con cualquier otro, y su transacción declarada solo se abre si la llamada entra por su intermediario [F51]. R20 y R21, de la base: hace visible una confirmación cuya espera de la réplica se cancela [F47], y numera las operaciones antes de confirmarlas, fuera de orden [F52]. Las impone la tecnología elegida para cumplir ADR-02 y ADR-03. Cada una dice su origen en la sección 2 y no se disfraza de táctica.

**ORI-12. ¿Qué decisiones no producen restricción, y por qué?**
Cuatro. TAC-02 sola: la señal de vida la intercambian los servidores de base, y lo que impone al resto (reconectarse) ya está en R3. Las piezas en el mismo proceso: es un detalle del costeo, porque un salto de red cabría en ~43 ms de 250. La prueba de capacidad de ADR-05: es una práctica de operación, no prohíbe ni obliga nada. La clave fija y la lista de direcciones: vienen de la línea base por el reglamento, no de ADR-04.
**Dónde:** pestaña "2 · Arqueología", "Decisiones que no producen restricción".

[↑ Volver al índice](#índice)

---

## 3. ¿Para qué?

Qué se gana con cada decisión y qué atributo lo paga. Cada respuesta dice las dos cosas.

**GAN-01. ¿Qué gana el monolito modular y qué paga?**
Gana: 0 abonos duplicados sin saga, también con los ~90.000 reenvíos de un cambio de servidor; un tope que es un tope, con un solo conteo; ninguna pieza nueva para la guardia de 4: ni intermediario, ni segunda base, ni otro despliegue. Paga la Mantenibilidad: todo sale junto y espera el laboratorio, de 2 a 4 semanas [S10]; la frontera entre módulos la sostienen pruebas y roles de la base, no la red; y cuenta y cumplimiento comparte el fallo del proceso que atiende el saldo.

**GAN-02. ¿Qué gana la hexagonal en el saldo?**
Compatibilidad: un proveedor nuevo es 1 pieza nueva y 0 cambios en la interfaz del saldo, con 1 o 2 al año [S11]. Seguridad: la firma se verifica en el adaptador, antes del núcleo (R8). Y deja las reglas de la base (R19, R20) en el adaptador de salida, donde el núcleo no sabe que existen. Paga con un puerto y un adaptador por cada salida, y con pruebas que deben correr en cada integración; en tiempo, la llamada dentro del proceso cuesta < 0,1 ms.

**GAN-03. ¿Para qué una capa anticorrupción por proveedor, si son solo cinco?**
Para que el saldo no conozca ningún protocolo (R7). Cada protocolo nuevo, si se colara, tocaría el código que mueve el dinero. Paga con 5 piezas que mantener, cada una con su esquema de firma y su clave, y que pasan por el laboratorio como elemento crítico.

**GAN-04. ¿Qué gana una sola base y qué paga?**
Gana: R5 sin saga, y depósitos y retiros heredan la confirmación en 2 de 3 sin costo nuevo. Paga: la reconsulta comparte la base con el saldo y por eso va limitada a 50 cuentas/s (R12); los esquemas se separan solo con reglas (sin llaves foráneas entre esquemas, un rol por módulo) y no con la red.

**GAN-05. ¿Qué gana leer la libreta en lugar de usar un intermediario de mensajes o un outbox?**
Gana Eficiencia de desempeño y operación: 0 escrituras extra en el componente que se satura primero (el outbox llevaría de 6.000 a 12.000 escrituras/s) y 0 piezas nuevas para la guardia. Paga: un consumidor nuevo exige desplegar el monolito y pasar por el laboratorio, y la copia y el reporte van detrás de la transacción abierta más vieja (R21): milisegundos, con operaciones de ~43 ms.

**GAN-06. ¿Por qué preguntar y esperar en el camino del saldo, si avisar sería más rápido?**
Porque la respuesta al proveedor solo es verdad con 2 de 3 en disco (R1): la pérdida de lo confirmado pasa de ~3.000 operaciones a 0. Lo paga la Eficiencia de desempeño: +~1 ms por operación [S40]. Es la tensión T2 resuelta a favor de la Fiabilidad.

**GAN-07. ¿Qué gana el modo estricto de la base y qué cuesta?**
Gana: la base nunca confirma con una sola copia; si no hay réplica, deja de confirmar [F47]. Cuesta disponibilidad: con dos de tres servidores caídos, el saldo se detiene en lugar de seguir con riesgo de perder. Se elige así porque ESC-02 exige 0 operaciones confirmadas perdidas.

**GAN-08. ¿Para qué cuatro procesos, si los cuatro corren en el mismo servidor?**
Para aislar fallos, no carga. Si la agrupación de alertas falla, "los rechazos y el saldo siguen, sin alerta" (R10), pero la copia al alterno no puede detenerse con ella, porque el alterno lo exige el reglamento (E1 [F1]). Paga: más procesos que operar para la guardia de 4.

[↑ Volver al índice](#índice)

---

## 4. ¿Qué cifra lo cambiaría?

Los umbrales, en las dos direcciones. Todos son proporciones del límite medido con la prueba de capacidad de ADR-05.

**UMB-01. "¿Por qué no microservicios? ¿Qué cifra de su sizing lo descarta?" (ejemplo del curso)**
Tres cifras. Separar saldo y registro exige una saga en cada una de las ~3.000 operaciones/s [S6] (R5). El siguiente cuello es la base única, ~10.000/s [F34][S36], que no se mueve al partir la aplicación. Y el tope de 6.500/s [S48] necesita un solo conteo (R13). Lo que no lo descarta, dicho con honestidad, es la latencia: un salto de red cabe en ~43 ms de 250.
**Dónde:** pestaña "4 · Estilo", "Qué lo descarta" y "Lo que no lo descarta, dicho con honestidad".

**UMB-02. ¿Qué cifra los haría separar?**
Que el pico sostenido que el negocio decide atender supere el 75 % del límite medido de la base, ~7.500 operaciones de saldo/s con el de diseño. Entonces se separa primero el saldo, con sus integraciones y su registro de identificadores, de cuenta y cumplimiento, y se reparte la base del saldo por cuenta. La saga solo cuesta en depósitos y retiros, ≈ 0,17/s.
**Cuenta:** la ráfaga es 4.000 ÷ 3.000 = 4/3 del pico; 10.000 ÷ 4/3 = 7.500: es el pico en que la ráfaga deja de caber.

**UMB-03. ¿Y qué cifra los haría volver a juntar?**
Que el pico sostenido baje del 65 % del límite medido de una base, 6.500/s con el de diseño: ahí una base vuelve a atender la ráfaga.
**Cuenta:** 6.500 × 4/3 ≈ 8.667 < 10.000.

**UMB-04. ¿Por qué dos umbrales distintos y no uno?**
Para no ir y venir con cada temporada. Los 10 puntos entre 65 % y 75 % son una banda: una temporada que sube a 7.000 no obliga a separar, y una que baja a 7.000 no obliga a juntar.

**UMB-05. ¿Qué cifra los llevaría a basada en servicios?**
El ritmo: más de ~13 cambios al año que deban pasar por el laboratorio. Hoy son de 4 a 6: 1 o 2 proveedores nuevos [S11] y 3 o 4 cambios del reglamento al año [F13][F14][F15]. Lleva a basada en servicios, no a microservicios, porque el problema sería el ritmo de entrega, no la carga.
**Cuenta:** 52 semanas ÷ 4 semanas por validación [S10] = 13.

**UMB-06. ¿Qué cifra los haría poner un intermediario de mensajes?**
Más de 2 consumidores de la libreta, o 1 consumidor fuera del despliegue. El límite de la base solo descontó las dos lecturas de fondo de hoy, la copia y el reporte [S36]; un tercer lector ya no está en la cuenta.

**UMB-07. ¿Qué pasa con los umbrales si el límite real es el pesimista?**
Como son proporciones, se mueven con él: con 7.000/s, separar es 5.250/s y volver a juntar es 4.550/s. Por eso se miden con la prueba de capacidad de ADR-05 y no se fijan en un número.
**Cuenta:** 0,75 × 7.000 = 5.250; 0,65 × 7.000 = 4.550.

[↑ Volver al índice](#índice)

---

## 5. ¿Y si…?

Variaciones que el profesor puede plantear en vivo. Se responde con la cifra que cambia y lo que hace el sistema.

**YSI-01. "Con la mitad del equipo, ¿qué simplificarían primero?" (ejemplo del curso)**
La organización, no la arquitectura. Con 7 personas, los tres equipos pasan a dos: producto (saldo, cuenta y cumplimiento) y plataforma (operación y seguridad). Los módulos se conservan, porque no cuestan operación y siguen marcando la frontera entre saldo y cuenta. Lo que aprieta es la guardia: hoy 4 de 14 personas hacen guardia; con 7, serían 4 de 7. La arquitectura no tiene plataforma que devolver: no tiene intermediario, ni segunda base, ni otro despliegue.
**Cuenta:** 4 ÷ 14 = 29 %; 4 ÷ 7 = 57 %.
**Dónde:** pestaña "10 · X1 y décima parte", "Con la mitad del equipo (7 personas)".

**YSI-02. Con la mitad del equipo, ¿no juntarían los cuatro procesos en dos?**
No. Había dos razones para separarlos: dueños distintos y fallos que no deben arrastrarse. Con la mitad del equipo cae la primera, pero sigue la segunda: un fallo de las alertas no puede detener la copia al alterno, que exige el reglamento.

**YSI-03. Con X1, ¿cambia el estilo?**
No, en ningún eje. El código ya tiene la admisión en su orden fijo (R14). El despliegue agrega una instancia de la misma imagen, no otro despliegue, y la base queda en 0,65 de uso, debajo del umbral de 75 %. La comunicación sigue preguntando en el camino del saldo, con los mismos 2 consumidores de la libreta. X1 la responde ADR-05, no el estilo.
**Cuenta:** 6.500 ÷ 10.000 = 0,65; sin el tope, 15.000 ÷ 10.000 = 1,5.

**YSI-04. ¿Y si el negocio decide atender los 15.000/s de X1?**
Lo primero que se separa es la base del saldo, repartida por cuenta en 3 grupos, con su registro de identificadores, apartada de cuenta y cumplimiento. Es el siguiente cuello y la única parte con una cifra que la desborda; cuenta y cumplimiento mueve ≈ 0,17/s. Repartir cuentas, no servicios.
**Cuenta:** 15.000 ÷ 6.500 = 2,3 → 3 grupos.

**YSI-05. Con la décima parte de la carga, ¿qué quitan y qué conservan?**
Se quitan el segundo servidor de aplicación de X1 (uno queda en 0,105) y la pausa de la reconsulta. Se simplifican el tamaño de los servidores y la admisión, que queda en el código pero ya no se alcanza. Se conservan los 2 de 3 en disco y el identificador en la misma transacción, porque un abono perdido o duplicado es dinero a cualquier tasa; el alterno, la inspección sin huecos y el fallo cerrado, porque son reglamento; la capa anticorrupción y la firma, porque los 5 proveedores y los ataques no bajan con los jugadores; y los cuatro procesos, porque se separaron por fallo y no por carga. El estilo no compró plataforma, así que casi no hay nada que devolver.
**Cuenta:** pico de 300/s y ráfaga de 400/s: márgenes 10.000 ÷ 300 = 33 y 10.000 ÷ 400 = 25. X1 a la décima parte: 1.500/s, el 15 % del límite.

**YSI-06. ¿Y si la elección del servidor nuevo tarda el doble?**
Con 60 s quedarían 180.000 operaciones sin respuesta; con 4 envíos cada una son 720.000, que drenan en ~104 s, por debajo de los 300 s que ESC-02 da para volver a p99 ≤ 250 ms. La medida de restablecimiento en ≤ 15 min tampoco se arriesga.
**Cuenta:** 3.000 × 60 = 180.000; × 4 = 720.000; ÷ 6.900/s ≈ 104 s.

**YSI-07. ¿Y si el límite real de la base es 7.000/s?**
El margen sobre el pico baja a 2,3 y el sistema sigue sin saturarse. El tope de ADR-05 es el 65 % del límite medido: 4.550/s, y el cambio de servidor drena en ~232 s, dentro de 300. Los umbrales de ADR-06 pasan a 5.250 y 4.550/s.
**Cuenta:** 7.000 ÷ 3.000 = 2,3; 0,65 × 7.000 = 4.550; 30 × 4 × 4.550 ÷ (6.900 − 4.550) ≈ 232 s.

**YSI-08. ¿Y si en X1 la carga llega despareja entre los dos servidores de aplicación?**
El tope se reparte fijo, 3.250/s por proceso. Si llegan 4.000 a uno y 2.500 al otro, el primero rechaza 750/s mientras el segundo tiene 750/s libres: se rechaza más del 57 %, pero la suma nunca pasa de 6.500 y R13 se cumple. Un conteo común lo evitaría a cambio de una pieza más en el camino de cada operación; sin una cifra del desbalance, se mantiene el reparto fijo.

**YSI-09. ¿Y si en X1 cae uno de los dos servidores de aplicación?**
El que queda admite 3.250/s y rechaza el resto. Es el lado seguro: la base queda en 0,33 de uso.

**YSI-10. ¿Y si llega un sexto proveedor?**
Es 1 pieza nueva en `saldo/entrada/proveedores/` y 0 cambios en la interfaz del saldo (R7). Debe firmar el contenido de cada petición (R9). Como la pieza va en la misma imagen que el saldo, el despliegue pasa por el laboratorio, de 2 a 4 semanas (R16); cuenta como uno de los cambios del año en la condición de revisión (b).

**YSI-11. ¿Y si el sistema alterno no responde?**
Un canal caído no es un mensaje que falla siempre: la copia reintenta sin fin, no avanza su posición y alerta a la guardia después de 3 intentos [S53]. La jugada no espera (R4). Lo que se arriesga mientras dure es la pérdida del sitio completo, de 3.000 a 15.000 operaciones, que ADR-02 ya deja sin resolver.

[↑ Volver al índice](#índice)

---

## 6. Cómo funciona

El mecanismo: qué hace cada tecnología, qué garantiza y qué lo verifica.

**MEC-01. Su retrato dice "monolito modular". ¿Qué verifica que los módulos no se crucen? (ejemplo del curso)**
Cuatro cosas, porque el framework conecta cualquier componente con cualquier otro y las carpetas no bastan (R18). Una: `verify()` de Spring Modulith rechaza ciclos entre módulos y referencias a paquetes internos de otro módulo [F50]. Dos: ArchUnit prueba que el núcleo del saldo no importa el framework, JDBC, los adaptadores ni los protocolos [F53]. Tres: el compilador impide saltarse el orden fijo, porque `Admision` y `OperacionDeSaldo` no son públicos. Cuatro: en la base, un rol por módulo con permisos solo sobre su esquema. Las pruebas corren en cada integración; si una falla, el cambio no llega al laboratorio.
**Dónde:** pestaña "7 · Código y datos", "Regla de dependencias y cómo se verifica".

**MEC-02. "Esta flecha es asíncrona. ¿Qué pasa si el mensaje llega dos veces?" (ejemplo del curso)**
Nada: todas las asincronías son al menos una vez, y cada receptor descarta lo que ya tiene. En el alterno y en el capturador de la inspección, el número de libreta es clave única. En la reconsulta, la marca es un estado. En la notificación de la pasarela, el identificador del pago es el identificador de la operación de saldo, y ADR-03 devuelve la respuesta guardada. En las alertas, un duplicado son dos correos iguales que no cambian nada.
**Dónde:** pestaña "8 · Comunicación", "Las tres garantías de cada asincronía".

**MEC-03. ¿Cómo garantiza la base los 2 de 3?**
Con replicación síncrona en quórum `ANY 1` y `synchronous_commit = on`: la confirmación espera a que al menos una de las dos réplicas tenga el registro en disco [F46]. Con el servidor que atiende, son 2 de 3. La espera cuesta ~1 ms dentro del mismo centro de datos [S40].

**MEC-04. ¿Qué pasa si caen dos de los tres servidores de base?**
La base deja de confirmar. Con `synchronous_mode_strict` activado, si no hay réplica disponible no confirma con una sola copia [F47]. Se pierde disponibilidad, no dinero confirmado.

**MEC-05. ¿Cómo se elige el servidor nuevo y por qué no se pierde nada?**
Patroni guarda en etcd quién atiende, con un candado que vence a los 20 s; etcd decide con un consenso por mayoría con líder [F48]. Cuando vence el candado, las réplicas lo notan en la siguiente vuelta (≤ 5 s) y Patroni promueve a la que tiene la libreta completa: no promueve una réplica a la que le falte una transacción confirmada [F47]. Como lo confirmado ya estaba en 2 de 3, la promovida lo tiene.

**MEC-06. ¿Cómo sabe la aplicación a qué servidor hablarle después de la elección?**
El controlador JDBC recibe los 3 servidores con destino primario: los prueba en orden y solo se queda con el que acepta escrituras (`targetServerType=primary` [F49]). Es R3: la aplicación no depende de un servidor fijo.

**MEC-07. ¿Qué pasa con la operación que estaba en curso cuando cayó el servidor?**
No se había confirmado, así que no tiene efecto. El proveedor no recibe respuesta y reenvía con el mismo identificador, hasta 4 envíos [F24][S46]. En la réplica promovida: si el original no se había confirmado, no está en la libreta y se aplica una vez (R3); si se había confirmado y solo se perdió la respuesta, está en la libreta y se devuelve la respuesta guardada, sin aplicarla otra vez (ADR-03).

**MEC-08. ¿Por qué la transacción se abre en el adaptador y no con una anotación en el caso de uso?**
Por R19: la transacción declarada del framework solo se abre cuando la llamada entra por su intermediario, desde otro componente [F51]; una llamada interna la saltaría sin aviso. Además, el núcleo no puede importar el framework (R7). Por eso `LibretaEnPostgres` abre la transacción de forma explícita, detrás del puerto `LibretaEnUnPaso`.

**MEC-09. ¿Por qué la aplicación no puede cancelar la espera de la confirmación?**
Por R20: si se cancela la espera de la réplica, la base hace visible la transacción aunque no esté copiada [F47]. Un reenvío vería confirmada una operación que se perdería con la caída. Se verifica con ArchUnit, que prohíbe llamar a `Statement.cancel` y `Statement.setQueryTimeout`, y con el rol del saldo sin límite de tiempo por sentencia.

**MEC-10. ¿Por qué la copia no avanza por el número de la libreta?**
Por R21: la base numera cada operación dentro de su transacción, y las transacciones concurrentes no se confirman en el orden de esos números [F52]. Leer por número dejaría huecos: la 101 confirmada antes que la 100. La copia lee solo las transacciones ya terminadas, con el `xmin` de la instantánea, y avanza en el orden de la transacción que escribió.
**Dónde:** pestaña "8 · Comunicación", "Leer la libreta por número deja huecos".

**MEC-11. ¿Cómo no se pierde lo que se copia al alterno?**
La posición se guarda después del acuse, en la base, con 2 de 3. Si el proceso cae antes del acuse, al volver lee de nuevo desde la última posición guardada y reenvía; el alterno descarta lo que ya tiene por el número de libreta.

**MEC-12. ¿Qué pasa con un mensaje que falla siempre?**
Tras 3 intentos con espera creciente [S53] va a la tabla de pendientes, con alerta a la guardia, que es su dueña; la copia sigue con los demás. El reporte a la inspección no se da por cumplido mientras quede un pendiente. En las alertas, una línea ilegible va a un archivo de ilegibles; en la reconsulta, una cuenta que no se puede evaluar queda "sin evaluar" y sus retiros se retienen (R15).

[↑ Volver al índice](#índice)

---

## 7. Leer el C4

La notación y la coherencia entre los diagramas y el código.

**C4-01. ¿Qué significan la línea continua y la punteada?**
Continua: una interacción que espera la respuesta. Punteada: una que no espera. En el dinámico, la continua con punta llena es un mensaje que espera, la punteada es su respuesta, la punta abierta es un mensaje que no espera y la X es un mensaje que no llega.

**C4-02. ¿Cuál es el límite del sistema en el nivel 1 y por qué el juego queda afuera?**
La caja "Casino Andino": cuentas, saldo, pagos y cumplimiento de un casino online con juegos de terceros. El juego corre en el cliente del proveedor, dentro del navegador: el resultado lo decide el proveedor y el operador solo maneja el dinero. Por eso el jugador tiene una flecha directa a los proveedores.

**C4-03. Cuatro procesos de una imagen, ¿son cuatro contenedores o uno?**
Cuatro. Un contenedor del C4 es lo que se ejecuta aparte, y los procesos de fondo se ejecutan aparte y tienen su propio fallo, como el worker de ReservaLab ("mismo código · otro proceso"). Lo que se despliega junto sí va en un solo contenedor: los módulos de saldo y de cuenta van dentro del proceso de peticiones.

**C4-04. ¿Por qué el nivel 3 es del proceso de peticiones y no de otro?**
Porque es el que más reglas tiene, y dentro de él el módulo de saldo e integraciones: R5, R6, R7, R8, R13, R14 y R19. Es el único con un estilo deducido en el eje de código. Cuenta y cumplimiento queda sin dibujar porque no tiene estilo impuesto.

**C4-05. ¿Qué muestran los recuadros del nivel 3 y hacia dónde van las dependencias?**
Los anillos: adaptadores de entrada, núcleo (aplicación y dominio) y adaptadores de salida; el núcleo sombreado es lo que no importa el framework, JDBC ni protocolos. Las flechas "implementa" van del adaptador al puerto, en el sentido de la dependencia del código: hacia adentro. El dominio no depende de nada del módulo.

**C4-06. ¿El nivel 3 coincide con las carpetas?**
Sí: cada uno de los 11 componentes tiene su carpeta o archivo, y no hay carpetas del módulo de saldo que no sean un componente. `EventoDeRechazo` es un tipo, no un componente: el formato de la línea del registro de rechazos, que va en el paquete base porque es parte de la API del módulo.
**Dónde:** pestaña "7 · Código y datos", "Componente por componente con el nivel 3".

**C4-07. ¿Cómo comprueban que no hay una flecha síncrona donde una restricción dice que nadie espera?**
Las cuatro reglas de aviso (R4, R10, R12, R17) quedan en flechas punteadas, y las dos de pregunta y espera (R1, R15) en continuas. Ninguna flecha continua cruza una regla de aviso.

**C4-08. ¿Por qué hay relaciones que no citan ADR ni restricción?**
Porque no nacen de una decisión: son lo que el negocio hace. En el nivel 1 son cuatro (jugador → Casino Andino, lanzamiento de juego, confirmación de la pasarela y personal de operación → Casino Andino), y en el nivel 2 tres (jugador → proceso de peticiones, lanzamiento de juego y confirmación de la pasarela). La regla del material pide la cita en "cada flecha importante".

**C4-09. En el nivel 2, ¿dónde quedaron el oficial de cumplimiento y el equipo de seguridad?**
En "Personal del operador", que reúne a las tres personas del nivel 1: las tres entran por el mismo panel. La alerta del proceso de alertas va al equipo de seguridad.

[↑ Volver al índice](#índice)

---

## 8. Rehacer la cuenta

Cada cifra que el profesor puede pedir que se rehaga en el tablero.

**NUM-01. ¿De dónde salen los ~43 ms de la operación de saldo?**
Firma, 0,045 ms [F36]; llamada dentro del proceso, < 0,1 ms; interpretar, admitir y armar la respuesta, ~1 ms [S33]; el paso indivisible en la base saturada (cota), < 40 ms [F34]; la inserción del identificador, ≤ 1 ms [S41]; la espera de la segunda copia, ~1 ms [S40].
**Cuenta:** 40 + 1 + 1 + 1 + 0,045 + 0,1 = 43,1 ms de 250 ms.

**NUM-02. ¿Por qué dicen que los pasos 4 a 7 ponen el 97 %?**
Son la base (40 ms), la inserción del identificador (1 ms) y la espera de la réplica (1 ms).
**Cuenta:** 40 + 1 + 1 = 42; 42 ÷ 43,1 = 97 %.

**NUM-03. ¿De dónde salen los ≈ 28 s de la elección?**
El candado vence a los 20 s, las réplicas lo notan en la siguiente vuelta, ≤ 5 s, y la promoción y la conexión nueva toman ~3 s [S52].
**Cuenta:** 20 + 5 + 3 = 28 s ≤ 30 s [S40]; quedan ~2 s de margen.

**NUM-04. ¿Cuántas operaciones quedan sin respuesta en un cambio de servidor y en cuánto drenan?**
**Cuenta:** 3.000/s × 30 s = 90.000. La capacidad libre es 9.900 − 3.000 = 6.900/s; 90.000 ÷ 6.900 = 13,0 s; con 4 envíos por operación, ~52 s, contra 300 s de ESC-02.

**NUM-05. ¿Cuántas escrituras por segundo agregaría el outbox?**
**Cuenta:** hoy, 2 escrituras por operación × 3.000/s = 6.000/s; con outbox, 4 × 3.000 = 12.000/s, en el componente que se satura primero (~10.000 operaciones/s).

**NUM-06. ¿Cuánto mueve cuenta y cumplimiento?**
**Cuenta:** 12.000 depósitos ÷ 86.400 s = 0,14/s; ~3.000 retiros ÷ 86.400 s = 0,035/s; total ≈ 0,17/s, unas 17.000 veces menos que el saldo en el pico.

**NUM-07. ¿Cómo queda el tope con dos servidores de aplicación?**
**Cuenta:** 6.500 ÷ 2 = 3.250/s por proceso. Con uno caído: 3.250 ÷ 10.000 = 0,33 de uso de la base.

**NUM-08. ¿Cuántas jugadas se rechazan en X1?**
**Cuenta:** (15.000 − 6.500) ÷ 15.000 = 57 %. En 2 h: 8.500/s × 7.200 s = 61,2 M operaciones rechazadas, que son 30,6 M jugadas de 2 operaciones cada una.

**NUM-09. ¿Cuántos grupos de base harían falta para atender X1?**
**Cuenta:** 15.000 ÷ 6.500 = 2,3 → 3 grupos, cada uno bajo su propio 65 %.

**NUM-10. ¿Cuánto tarda la reconsulta y cuánto usa de la base?**
**Cuenta:** 350.000 cuentas ÷ 50/s = 7.000 s ≈ 1,9 h ≤ 6 h. Uso de la base: de 0,30 a 0,31 con el ritmo limitado, frente a ~1,0 sin él.

**NUM-11. ¿Cómo se reparte la arqueología por eje?**
**Cuenta:** código 7 (R6, R7, R8, R14, R18, R19, R20) + despliegue 3 (R3, R13, R16) + comunicación 8 (R1, R4, R9, R10, R11, R15, R17, R21) + datos 3 (R2, R5, R12) = 21.

[↑ Volver al índice](#índice)

---

## 9. El punto débil y lo que reconocemos

Las secciones 15 a 17 de la plantilla. El material del curso lo avisa: la pregunta que más se teme "suele ser la que se hace".

**DEB-01. "ADR-02 dice que la caída se detecta con una señal de vida de 150 a 300 ms. Con la base que eligieron, la caída se declara en ~25 s y la elección completa toma ≈ 28 s. ¿El modelo no contradice a su propio ADR?"**
Contradice el mecanismo, no la medida. Con la tecnología elegida, la caída la declara el vencimiento de un candado de 20 s, no la señal de vida de TAC-02. Está en una nota del Bloque 4 en ADR-02, sin reescribirlo. Lo que ADR-02 promete es la medida de ESC-02, y se cumple: el servidor de aplicación vuelve a atender en ≤ 30 s y no se pierde ninguna operación confirmada, porque la base no promueve a un servidor sin la libreta completa. La alternativa, otra base con detección más rápida, dejaba sin fuente todo el sizing, que descansa en la prueba de referencia de esta base [F34][F35].
**Cuenta:** 20 + 5 + ~3 ≈ 28 s ≤ 30 s. Las ~90.000 operaciones se calcularon con 30 s, así que no cambian.
**Dónde:** pestaña "11 · Punto débil".

**DEB-02. ¿De qué decisión de estilo están menos seguros?**
De poner cuenta y cumplimiento en el mismo proceso que el saldo: un error que tumbe el proceso de peticiones en el módulo de cuenta deja sin atender también la operación de saldo. La única defensa es que no hay incidente ni cifra que pida separarlos: el requisito más bajo, 99,5 %, se cumple junto al más alto, 99,9 % [S13], y cuenta mueve ≈ 0,17/s. Si apareciera esa cifra, retiros y depósitos no abren una transacción entre módulos, así que la base de cuenta se puede separar sin rehacer el código. Está en el "Paga" de ADR-06.

**DEB-03. ¿Qué números son los más débiles?**
S52, los ~3 s de promoción y conexión, sin fuente: de ellos dependen los ~2 s de margen de la elección. S53, los 3 intentos, tomados de un caso de clase. S36, el límite de la base, que viene del Bloque 3. Y el desbalance de la carga en X1, que no tiene cifra.

**DEB-04. ¿Por qué dejaron sin marcar el primer punto del autochequeo?**
Porque dice "Cada restricción viene de un ADR o táctica de la entrega 3", y no es cierto para todas: R1 a R14 sí, pero R15 a R17 vienen del reglamento, R18 y R19 del framework, y R20 y R21 de la tecnología. Marcarlo habría sido disfrazarlas de táctica. Cada una declara su origen.

**DEB-05. Si la espera de la réplica se cancela por un fallo de la base y no de la aplicación, ¿no queda una operación visible sin copiar?**
Sí, y está escrito en el "No resuelve" de ADR-06. Es un límite documentado de la base [F47], no una decisión nuestra. R20 cubre lo que la aplicación controla, y una prueba lo verifica. No hay cifra de cuántas veces pasa.

**DEB-06. ¿Qué no puede detectar ninguna de sus pruebas?**
Los problemas de concurrencia y de caída: que la base confirme con una sola copia, que se cancele la espera y que la copia lea con huecos. Salen de leer la documentación de la base [F47][F52], no de un ensayo. Cada uno tiene su mecanismo (modo estricto, la prueba de R20, el filtro por `xmin`). Lo que falta es un ensayo con concurrencia y una caída del servidor, que es lo que habría que correr en la prueba de capacidad antes de operar.

**DEB-07. ¿La prueba de capacidad de ADR-05 mide bien el límite en X1?**
Solo si corre con la copia y el reporte leyendo a la tasa del tope. El límite descuenta un 15 % por las lecturas de fondo [S36], estimado con el pico normal: 2 × 3.000 = 6.000 filas/s. En X1 son 2 × 6.500 = 13.000 filas/s. Si la prueba mide con las lecturas del pico normal, el límite y el tope salen altos y el drenaje podría pasar de 300 s. No cambia ninguna Decision: precisa cómo se corre la prueba.

**DEB-08. ¿Qué inconsistencias encontró la IA en la plantilla y qué responden?**
Seis, en la sección 17:
- R15 a R21 no vienen de un ADR: es cierto y por eso el autochequeo queda sin marcar (DEB-04).
- "Monolito modular" no aparece en ninguna línea de la matriz: se deduce de leer R2, R5 y R13 juntas, y así lo dice la lectura por eje.
- ADR-06 no tiene escenario: como ADR-05, lo originan las restricciones, no un escenario crítico.
- ADR-02 dice 150 a 300 ms y el modelo ~25 s: es el punto débil (DEB-01).
- El Context de ADR-06 no lista R12, R18 ni R19: es cierto; sostienen la Decision (la reconsulta en su proceso, las pruebas de frontera y la transacción en el adaptador), y el Context lista solo las que deciden el estilo.
- Relaciones sin cita de ADR: no nacen de una decisión (C4-08).

**DEB-09. ¿Qué arriesga la medida de ESC-02 en la secuencia?**
Cuatro puntos. (a) Sin réplica disponible la base confirmaría con una sola copia: por eso el modo estricto. (b) Si la aplicación cancela la espera de la réplica, el reenvío vería confirmada una operación no copiada: por eso R20. (c) La elección toma ≈ 28 s, con ~2 s de holgura. (d) El drenaje de los reenvíos toma ~52 s, dentro de los 5 min.
**Dónde:** pestaña "6 · Dinámico", "Dónde se arriesga".

[↑ Volver al índice](#índice)
