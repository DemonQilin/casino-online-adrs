# Fase 4 — Estilo deducido y alternativa descartada

**Proyecto:** Casino Andino, casino online regulado en Colombia
**Sección de la plantilla:** 5 (Estilo deducido y alternativa descartada)
**Criterios de la rúbrica:**
- Matriz y deducción. Nivel "Logrado": "El estilo de cada eje se sigue de la matriz, y la combinación es coherente." La fase 3 armó la matriz; esta fase cierra la deducción.
- Alternativa descartada. Nivel "Logrado": "Se descarta con una cifra o restricción propia y se da el umbral medible para elegirla."

**Insumos:**
- `bloque-4/03-matriz-y-retrato.md`: la matriz (§2), la lectura por eje (§4), los módulos y el filtro de separación (§5), el retrato (§6), las frases sin presión (§7) y las decisiones del punto de control (§11).
- `bloque-4/01-punto-de-partida.md` §3 y §4: las cifras del sizing corregido y el reparto en tres equipos [S51].
- `bloque-4/02-arqueologia.md` §3: lo que se dejó fuera como costeo y no como regla.
- `bloque-3/plantilla-entrega.md` §5: la condición de revisión (a) de ADR-02, corregida.
- Material de clase: mapa de estilos y señales para retroceder de la sesión 7 (`desarrollo/07-estilos-contraste.html`); "Cuándo escogerlo" y limitaciones de los microservicios (`05-estilos-microservicios.html`) y de la orientada a eventos (`06-estilos-orientada-a-eventos.html`); ejemplo ReservaLab (`entrega/widget_entrega.html`, secciones 4 y 5).

**Qué fija esta fase:**
1. El estilo de cada eje, leído de la matriz.
2. La combinación en una frase.
3. El estilo tentador que no se elige, por qué tienta y qué cifra o restricción lo descarta.
4. El umbral medible que lo haría correcto.

Esta fase nombra estilos, como la fase 3, pero no tecnologías ni productos (plan, §8, decisión 2). Las tecnologías entran en la fase 5.

---

## 1. Cómo se deduce

La regla del mapa de la sesión 7: "Los estilos de ejes distintos se combinan; los del mismo eje compiten." Para cada eje se hacen tres preguntas:

1. ¿Qué filas de la matriz empujan en este eje y hacia dónde? (fase 3, §4)
2. ¿Qué estilo resulta de esas filas juntas?
3. ¿Por qué no el estilo que compite con él en el mismo eje?

Si un eje necesita un estilo que la matriz no produce, se vuelve a la matriz (principio 3 del plan). Si una parte del sistema no tiene presión, se dice y se le da la organización más simple; no se le pone un estilo para que la tabla se vea completa.

---

## 2. Estilo por eje (tarea 4.1)

### 2.1 Código

**Estilo:** **hexagonal en el módulo de saldo e integraciones, con una capa anticorrupción en cada pieza de proveedor.** Los demás módulos, sin estilo impuesto: la organización más simple.

| Filas | Qué piden | Qué aportan al estilo |
|-------|-----------|------------------------|
| RES-06 | La decisión sobre una repetición se toma dentro de la transacción del saldo, no en la pieza del proveedor | El núcleo decide; el adaptador no |
| RES-08 | Ninguna petición llega al saldo sin su firma verificada | La verificación vive en el adaptador de entrada, antes del núcleo |
| RES-14 | La admisión conoce el tipo de cada operación antes de llegar a la base | Un orden fijo: pieza del proveedor → admisión → núcleo |
| RES-07 | El saldo no conoce el protocolo de ningún proveedor | La pieza de cada proveedor es una capa anticorrupción y entra por un puerto común |

Las cuatro filas dicen lo mismo desde lados distintos: el núcleo del saldo no depende de nada que venga de afuera, y todo lo de afuera entra por adaptadores que traducen y verifican. Esa es la restricción que define la hexagonal en el mapa: el dominio no depende de la infraestructura. La capa anticorrupción no compite con ella: es un patrón que se combina, y aquí es la forma que toma cada adaptador de entrada (fase 3, §4).

**Por qué no capas.** En capas, el negocio usa la capa de datos que tiene debajo. Las reglas de este sistema no hablan de la base, sino del borde con los proveedores: cinco protocolos hoy y 1 o 2 nuevos al año [S11]. Con capas, cada protocolo nuevo tocaría la capa de presentación y, si se cuela un detalle del proveedor, también el negocio; RES-07 lo prohíbe.

**Por qué no limpia.** La limpia agrega anillos (entidades, casos de uso, adaptadores) con la misma regla de dependencias. Ninguna fila pide separar casos de uso de entidades: las cuatro reglas son de frontera. La hexagonal nombra lo que la matriz obliga y nada más.

**Cuenta y cumplimiento, copia y reporte, alertas: sin estilo impuesto.** Ninguna fila dice cómo se organizan por dentro (fase 3, §7). Se les da la organización más simple que cumpla su borde, como ReservaLab hizo con su catálogo de equipos ("Django plano en el catálogo de equipos, que es un CRUD"). Lo que sí tiene presión es el borde de cuenta y cumplimiento: pide los cambios de saldo a la API del saldo (RES-02), evalúa los retiros contra su copia de la lista (RES-11) y espera esa evaluación (RES-15). Hexagonal en un módulo y organización simple en otro no compiten, porque están en módulos distintos: compiten dos estilos del mismo eje dentro de la misma pieza.

### 2.2 Despliegue

**Estilo:** **monolito modular**: una sola aplicación, desplegada como una imagen en varios procesos, sobre una base que guarda el saldo y el registro de identificadores.

Ninguna fila de la matriz nombra "monolito modular" por sí sola. El estilo aparece al juntar dos grupos de filas, y la deducción se escribe para que la sección 17 de la plantilla no lo marque como "un estilo en la sección 5 que no aparece en la matriz":

| Grupo | Filas | Qué piden |
|-------|-------|-----------|
| Un despliegue | RES-05, RES-13 | Registro de identificadores y saldo en la misma base y el mismo paso indivisible; un solo punto que cuente la tasa total hacia la base |
| Módulos con datos propios | RES-02 y los módulos de la fase 3, §5.1 | Un solo dueño del saldo; cada módulo con su API y los datos que solo él escribe |

Un despliegue con módulos que solo se tocan por su API y tienen sus datos propios es la definición del mapa de la sesión 7 para el monolito modular: "solo se entra a un módulo por su API; datos propios". RES-02 pide lo mismo al monolito modular y a los microservicios (fase 3, §2.1); RES-05 y RES-13 son las que deciden entre los dos, y deciden un despliegue.

**Los procesos.** La imagen corre como varios procesos: uno atiende las peticiones (proveedores, jugadores y operador) y otros corren fuera del camino de la jugada: la copia al alterno y la extracción para la inspección (RES-04), la reconsulta de listas (RES-12) y la agrupación de alertas (RES-10, decisión 2 de la fase 3, §11). Es la forma de ReservaLab ("monolito modular en dos procesos, web y worker") y de FleetCore v6 ("una imagen desplegada como tres procesos"). Cuántos procesos son y cuáles comparten uno lo fija el nivel 2 del C4 (fase 5); este eje fija que todos salen de la misma imagen y del mismo despliegue.

**Por qué no basada en servicios.** Es la única separación que la matriz empuja (RES-16), y solo si una parte no crítica tiene su propio ritmo de entrega con cifra. La única parte no crítica es la agrupación de alertas (fase 3, §11, decisión 1), y el caso no dice cuántas veces cambian sus reglas. El equipo decidió que se queda como proceso aparte del mismo despliegue (decisión 2). Las demás partes son críticas y el laboratorio les impone la misma espera, de 2 a 4 semanas [S10], estén juntas o separadas.

**Por qué no microservicios.** Es el estilo tentador; se descarta en §4.

### 2.3 Comunicación

**Estilo:** **pregunta y espera en el camino del saldo y del retiro; orientada a eventos fuera de él.** Los interesados que llegan después leen lo que ya pasó, sin que la jugada los espere.

| Interacción | Filas | Cómo se comunica |
|-------------|-------|------------------|
| Proveedor → saldo | RES-01 | Pregunta y espera: la respuesta solo es verdad cuando 2 de 3 servidores tienen la operación en disco |
| Retiro → evaluación | RES-15 | Pregunta y espera: si la evaluación no está, el retiro no se paga |
| Saldo → alterno e inspección | RES-04, RES-17 | Avisa: leen la libreta desde la última operación que copiaron o reportaron |
| Rechazo → agrupación de alertas | RES-10 | Avisa: el rechazo deja un evento y responde; la agrupación lo lee aparte |
| Lista nueva → reconsulta | RES-12 | Cola con ritmo propio: 50 cuentas por segundo [S42] |
| Proveedor de listas → retiro | RES-11 | Ninguna en el camino: el retiro usa la copia propia |

Las dos respuestas no compiten porque aplican a interacciones distintas (fase 3, §4). Es la combinación de FleetCore v5: "avisa con eventos; pregunta donde necesita la respuesta ya". La regla de la sesión 6 decide cada fila: se pregunta cuando se necesita la respuesta para continuar (el proveedor y el retiro); se avisa cuando algo ya pasó y a quien publica no le importa qué hacen los demás (el alterno, la inspección, las alertas).

La orientada a eventos encaja por dos de las razones de "Cuándo escogerlo" de la sesión 6: "Un hecho con varios interesados que el productor no debería conocer" (el saldo no conoce al alterno, a la inspección ni a las alertas) y "Partes que deben seguir funcionando aunque otras estén caídas" (si la copia o la agrupación fallan, el saldo sigue; RES-04 y RES-10).

**Lo que este eje no fija.** El modelo de la asincronía (leer la libreta, una tabla de eventos en la misma base o un intermediario de mensajes) y sus tres garantías: cómo no pierde, cómo tolera duplicados y qué hace con lo que falla siempre. Lo decide la fase 7 (tarea 7.6) con el contraste de la sesión 7 entre el intermediario y el outbox con una cola en la base. Tampoco fija si el reporte a la inspección pregunta o avisa (RES-17, tarea 7.5); el retrato lo deja como aviso sin presión (fase 3, §7).

---

## 3. La combinación (tarea 4.2)

> **Un monolito modular, desplegado como una imagen en varios procesos sobre una base, con el saldo organizado en hexagonal y una capa anticorrupción por proveedor, que pregunta y espera en el camino del saldo y del retiro y avisa, desde la libreta, a quienes llegan después.**

**¿Es coherente?** Se revisa en tres puntos:

| Comprobación | Resultado |
|--------------|-----------|
| Hay un estilo por eje y ningún eje tiene dos estilos que compitan en la misma pieza | ✔ Código: hexagonal en saldo, simple en el resto (módulos distintos). Despliegue: monolito modular. Comunicación: pregunta en el camino, avisa fuera de él (interacciones distintas) |
| Cada estilo aparece en la matriz o se declara sin presión | ✔ Hexagonal: RES-06, RES-08, RES-14. Capa anticorrupción: RES-07. Monolito modular: RES-02, RES-05, RES-13 (§2.2). Orientada a eventos: RES-04, RES-10. Pregunta y espera: RES-01, RES-15. La organización de cuenta y cumplimiento, declarada sin presión (fase 3, §7) |
| Los ejes se refuerzan en vez de contradecirse | ✔ La libreta une los tres: es el dato de un solo dueño (RES-02, código), vive en la base única del despliegue (RES-05, despliegue) y es lo que leen los que avisan (RES-04, RES-17, comunicación) |

La combinación coincide con el retrato de la fase 3 (§6) eje por eje: la frase de código describe la hexagonal sin nombrarla, la de despliegue el monolito modular con sus procesos de fondo, y la de comunicación la división entre preguntar y avisar.

---

## 4. Estilo tentador: microservicios (tarea 4.3)

El material anticipa que el tentador "casi siempre" es microservicios o eventos con intermediario de mensajes. Aquí es **microservicios**: es la pregunta que anuncia la sustentación ("¿Por qué no microservicios? ¿Qué cifra de su sizing lo descarta?") y es el que más argumentos aparentes tiene en este caso. El intermediario de mensajes es una decisión de modelo, no de estilo, y queda para la fase 7 (§2.3).

### 4.1 Por qué tienta en este sistema

| Argumento | Cifra | Por qué parece pedir microservicios |
|-----------|-------|-------------------------------------|
| Cada proveedor trae su protocolo | 5 proveedores hoy, 1 o 2 nuevos al año [S11] | Un servicio por proveedor parece la frontera natural |
| Hay tres equipos | Saldo e integraciones, cuenta y cumplimiento, y plataforma, operación y seguridad [S51] | Un servicio por equipo, cada uno desplegando a su ritmo |
| La extensión X1 supera el límite | 15.000 operaciones de saldo/s frente a un límite de ~10.000/s [F34][S36] | "Escalar cada parte por separado" |
| La pista del Bloque 3 habla de repartir | "repartiendo las cuentas de los jugadores entre varios grupos de servidores" (`bloque-3/plantilla-entrega.md` §7) | Suena a partir el sistema |
| Las funciones piden disponibilidades distintas | 99,9 % para juego y saldo; 99,5 % para registro y depósitos [S13] | Requisitos distintos, despliegues distintos |

### 4.2 Qué lo descarta

| # | Motivo | Cifra o restricción | Fuente |
|---|--------|---------------------|--------|
| 1 | Partir el saldo exige una saga en cada jugada | RES-05: registro de identificadores y saldo en el mismo paso indivisible. Separarlos exigiría coordinar dos escrituras en cada una de las ~3.000 operaciones/s [S6], con 0 abonos duplicados como medida, incluidos los ~90.000 reenvíos de un cambio de servidor [F24]. La sesión 5: "si muchas operaciones comunes exigen saga, las fronteras entre servicios probablemente están mal" | ADR-03, fase 3 §2.1 |
| 2 | Separar la aplicación no mueve el límite | El siguiente componente que se satura es la base única, a ~10.000/s [F34][S36]. El servidor de aplicación satura después (~44.400 jugadores, frente a ~40.000 del límite de la base) y ya se multiplica sin tocar ningún ADR. Partir la aplicación en servicios agrega piezas por delante de la misma base | Fase 1 §3 |
| 3 | El tope necesita un solo conteo | RES-13: la admisión cuenta la tasa total hacia la base, con tope en 6.500/s [S48]. Con varios servicios que admiten por su lado, el tope deja de ser un tope | ADR-05 |
| 4 | Separar no da ritmos distintos | RES-16: todo lo que toca saldo, retiros, regulador o proveedores es crítico y pasa por el laboratorio, de 2 a 4 semanas [S10], separado o no. La única parte no crítica, la agrupación de alertas, no tiene cifra de ritmo (fase 3, §11) | Reglamento [F1] |
| 5 | No hay equipo para operar la plataforma | 14 personas y una guardia de 4, una semana de cada cuatro por persona [S51]. La sesión 5 pone como condición: "Hay capacidad para operar la plataforma: sin ella, el costo se come el beneficio" | Fase 1 §4.2 |
| 6 | Ninguna pieza pasa el filtro | Las siete piezas del filtro de las sesiones 4 y 5 quedan como módulo o como proceso del mismo despliegue | Fase 3 §5.2 |

**Lo que cada argumento de §4.1 deja en pie:**

- *Un servicio por proveedor:* la frontera ya existe como capa anticorrupción dentro del módulo (RES-07). Un proveedor nuevo es 1 pieza nueva y 0 cambios en la interfaz de saldo [S11]; desplegarla aparte no mejora esa cifra.
- *Un servicio por equipo:* los tres equipos [S51] tienen módulos propios en el monolito modular; lo que no tienen es un ritmo distinto con cifra (motivo 4).
- *X1:* ADR-05 la responde con admisión y prioridad, no con más servidores; partir la aplicación tampoco ayuda (motivo 2). Se revisa en la fase 9.
- *La pista:* repartir las cuentas es repartir la **base** del saldo, no la aplicación. Es la condición del umbral (§5), no un argumento para separar hoy.
- *Disponibilidades distintas:* el requisito más bajo se cumple estando junto al más alto: desplegado con el saldo, el registro recibe 99,9 % ≥ 99,5 % (fase 3, §5.1).

**Lo que no lo descarta, dicho con honestidad.** La latencia. Un salto de red entre servicios cabría en el presupuesto: la operación de saldo usa ~43 ms de 250 ms [S14] (fase 2, §3). Si el descarte dependiera solo del tiempo, no se sostendría; se sostiene por la transacción, el límite de la base, el conteo común, el laboratorio y el equipo.

---

## 5. Umbral para elegirlo (tarea 4.4)

**Umbral:** **el pico sostenido que el negocio decide atender supera el 75 % del límite medido de la base (~7.500 operaciones de saldo/s con el de diseño).**

Es la condición de revisión (a) de ADR-02, ya corregida (`bloque-3/plantilla-entrega.md` §5): "el punto donde la ráfaga deja de caber". La cuenta: con la ráfaga de 4.000 sobre un pico de 3.000, la ráfaga es 4/3 del pico, y 10.000 ÷ (4/3) = 7.500/s.

**Por qué ese número cambia la respuesta.** Por encima de él, una base ya no alcanza y hay que hacer lo que dice la pista: repartir las cuentas entre varios grupos de servidores. En ese momento aparecen juntas dos razones de "Cuándo escogerlo" de la sesión 5 que hoy no se cumplen:

| Razón de la sesión 5 | Hoy | Por encima del umbral |
|----------------------|-----|-----------------------|
| "Una parte con carga muy distinta del resto, medida con cifras" | La carga distinta existe (saldo ~17.000 veces más que cuenta, fase 3 §5.2), pero no ayuda: el cuello es la base, no la aplicación | El saldo necesita varios grupos de servidores de base; cuenta y cumplimiento, con ≈ 0,17 operaciones/s [S7][S8], no |
| "Datos con necesidades propias: volumen, retención, tecnología" | Una base guarda todo | Los datos del saldo se reparten por cuenta; los de cumplimiento (lista vigente, perfiles, reglas) no son de una sola cuenta y no tiene sentido repartirlos |

Y la saga deja de ser cara: entre saldo y cuenta y cumplimiento solo la necesitarían los depósitos y los retiros, ≈ 0,14 + 0,035 = 0,17/s [S7][S8], no las ~3.000 jugadas por segundo [S6].

**Qué se separa primero.** El saldo, con sus integraciones, aparte de cuenta y cumplimiento. El registro de identificadores se reparte con el saldo, por la misma cuenta, para que RES-05 siga en pie: cada operación sigue escribiendo identificador y saldo en el mismo paso, dentro de su grupo. Las piezas de proveedor siguen dentro del saldo (no tienen datos propios ni carga distinta).

**Lo que el umbral no dice.** Que haya que separar al cruzarlo: dice que desde ahí la separación se paga. Repartir la base del saldo podría hacerse también dentro del monolito, con cuenta y cumplimiento en cada grupo; la fase 8 decide cuál de los dos umbrales del ADR-06 es este y cuál es el de volver a juntar. Mientras el negocio responda a X1 con la admisión de ADR-05 (tope de 6.500/s [S48]), el pico atendido no cruza el umbral.

**Sin cifras nuevas.** El umbral, la ráfaga y la carga de cuenta y cumplimiento vienen del Bloque 3 y de la fase 3. La última cifra sigue siendo S51.

---

## 6. Lo que queda para otras fases

| Qué | Dónde | Por qué allá |
|-----|-------|--------------|
| Cuántos procesos tiene la imagen y cuáles comparten uno; la tecnología de cada contenedor | Fase 5, tareas 5.0 y 5.2 | El nivel 2 del C4 dice qué se ejecuta aparte |
| El modelo de la asincronía y sus tres garantías; si la inspección pregunta o avisa | Fase 7, tareas 7.5 y 7.6 | Regla de la sesión 6 y contraste de la sesión 7 |
| Los umbrales del ADR-06 en las dos direcciones | Fase 8, tarea 8.5 | Candidatos: el de §5 para separar más; la agrupación de alertas con una cifra de cambios de sus reglas (`S52`, variante de la fase 3, §11) |
| Si X1 cambia el estilo y qué se separa primero; qué se quita con la décima parte | Fase 9 | §5 ya adelanta qué parte se separaría primero |

---

## 7. Correspondencia con la plantilla

Borrador de los campos de la sección 5, para transcribir en la fase 11:

- **Código:** hexagonal en el módulo de saldo e integraciones (R6, R8, R14), con una capa anticorrupción por proveedor (R7); cuenta y cumplimiento, sin estilo impuesto: no hay restricción que fije su organización interna.
- **Despliegue:** monolito modular (R2, R5, R13): una imagen en varios procesos, el de peticiones y los de fondo para copia y reporte, reconsulta y alertas (R4, R10, R12), sobre una base.
- **Comunicación:** pregunta y espera en el camino del saldo y del retiro (R1, R15); avisa fuera de él: el alterno, la inspección y las alertas leen lo que ya pasó (R4, R10, R17).
- **La combinación, en una frase:** la de §3.
- **Estilo:** microservicios.
- **Por qué es tentador en este sistema:** cinco proveedores con protocolo propio, tres equipos, X1 a 15.000/s sobre un límite de ~10.000/s y una pista del Bloque 3 que habla de repartir.
- **Cifra o restricción que lo descarta:** separar saldo y registro exige una saga en cada una de las ~3.000 operaciones/s (R5); el siguiente cuello es la base única (~10.000/s), que no se mueve al partir la aplicación; el tope de 6.500/s necesita un solo conteo (R13).
- **Qué tendría que pasar para elegirlo (umbral medible):** que el pico sostenido que se decida atender supere el 75 % del límite medido de la base (~7.500 operaciones/s), lo que obliga a repartir las cuentas; entonces se separa primero el saldo, con su registro, de cuenta y cumplimiento, y la saga solo cuesta en depósitos y retiros (≈ 0,17/s).

La numeración R# es la de la fase 2, §6 (RES-01 → R1 … RES-17 → R17).

---

## 8. Verificación de la fase

| Comprobación | Estado |
|--------------|--------|
| Cada eje se sigue de la matriz | ✔ Código: RES-06, RES-07, RES-08, RES-14. Despliegue: RES-02, RES-05, RES-13, con los procesos de RES-04, RES-10 y RES-12. Comunicación: RES-01, RES-04, RES-10, RES-12, RES-15, RES-17 |
| Cada estilo nombrado aparece en la matriz o se declara sin presión | ✔ §3. El monolito modular se deduce de dos grupos de filas (§2.2); la organización de cuenta y cumplimiento, sin presión (fase 3, §7) |
| Cada eje dice por qué no su competidor | ✔ Código: capas y limpia (§2.1). Despliegue: basada en servicios y microservicios (§2.2, §4). Comunicación: las dos respuestas no compiten (§2.3) |
| El descarte cita una cifra o restricción propia | ✔ §4.2: RES-05 con ~3.000/s [S6] y ~90.000 [F24]; la base a ~10.000/s [F34][S36]; RES-13 con 6.500/s [S48]; RES-16 con 2 a 4 semanas [S10]; guardia de 4 [S51] |
| El umbral es medible y está atado a una cifra del Bloque 3 | ✔ §5: 75 % del límite medido, ~7.500/s, condición (a) de ADR-02 |
| Lo que no descarta se dice | ✔ La latencia, ~43 ms de 250 ms [S14] (§4.2) |
| Las cuentas cuadran | ✔ 4.000 ÷ 3.000 = 4/3; 10.000 ÷ (4/3) = 7.500; 12.000 ÷ 86.400 ≈ 0,14/s; 3.000 ÷ 86.400 ≈ 0,035/s; 0,14 + 0,035 ≈ 0,17/s; 99,9 % ≥ 99,5 % |
| Cada cifra coincide con los bloques anteriores y lleva marca | ✔ 5 proveedores y 1 o 2 al año [S11]; 15.000/s (enunciado X1); ~10.000/s [F34][S36]; ~44.400 y ~40.000 jugadores (fase 1, §3); 6.500/s [S48]; 2 a 4 semanas [S10]; 14 personas y guardia de 4 [S51]; 99,9 % y 99,5 % [S13]; ~43 ms de 250 ms [S14]; 50 cuentas/s [S42]; ~3.000/s [S6]; ~90.000 [F24]; 12.000 depósitos [S7]; ~3.000 retiros [S8] |
| Sin cifras nuevas | ✔ La última sigue siendo S51 |
| Ninguna tecnología ni marca | ✔ Se nombran estilos y patrones del mapa de la sesión 7. Django aparece solo en la cita de ReservaLab; FleetCore y ReservaLab son los casos de clase |
| Ningún archivo del Bloque 2, del Bloque 3 ni de las fases 1 a 3 se tocó | ✔ |

---

## 9. Punto de control (cerrado el 27 de noviembre de 2026)

**Decisiones del equipo:** se aprueban las propuestas. Las variantes quedan registradas.

| # | Decisión | Aprobado | Variante | Qué costaba la variante |
|---|----------|----------|----------|-------------------------|
| 1 | Organización del código de cuenta y cumplimiento | **Sin estilo impuesto**, la más simple que cumpla su borde (§2.1) | Hexagonal también, para que todo el código se vea igual | Un estilo sin restricción detrás. En la sustentación, "¿de qué restricción sale?" no tiene respuesta, y la rúbrica del retrato premia la honestidad sobre lo que no tiene presión |
| 2 | Estilo de despliegue | **Monolito modular**, una imagen en varios procesos (§2.2) | Piezas de proveedor en un despliegue aparte (basada en servicios) | Cabe en el tiempo (~43 ms de 250 ms [S14]), pero ninguna fila lo pide: no tienen carga ni ritmo distintos y son del mismo equipo de 5 personas [S51], que operaría un despliegue más |
| 3 | Alcance del eje de comunicación | **El estilo aquí y el modelo en la fase 7** (§2.3) | Fijar ya "sin intermediario de mensajes" y descartar también los eventos con intermediario en esta fase | Adelantaba una decisión que el plan pone en la tarea 7.6, sin el contraste de volumen, orden, relectura y operación de la sesión 7 |
| 4 | Estilo tentador y umbral | **Microservicios, con el umbral de la base: ~7.500/s** (§4 y §5) | El mismo estilo con un umbral de ritmo: si los cambios que pasan por el laboratorio superan ~13 al año (52 semanas ÷ 4 [S10]), un despliegue ya no puede validarlos uno tras otro. Hoy recibe de 4 a 6 (1 o 2 proveedores [S11] y 3 o 4 cambios del reglamento) | Separar por ritmo lleva a basada en servicios, no a microservicios: no pide datos propios. Queda como candidato al umbral "para separar más" del ADR-06 (fase 8) |
| 5 | Validación | **Validados** el estilo de cada eje (§2), la combinación (§3), el descarte (§4) y el umbral (§5) | — | — |

La fase 5 (modelo C4) puede arrancar.
