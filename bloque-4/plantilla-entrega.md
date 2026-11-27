---
equipo: Equipo 8
integrantes: Fabio Guillermo Rodriguez Díaz, Sara Isabel Torres Isaza, Yeison Andres Sanchez Rodas, Juan Esteban Velez Loaiza
nivel: pregrado
caso: proyecto final (pregrado)
nombre_del_sistema: Casino Andino
formato_de_entrega: widget
herramienta_de_diagramas: Mermaid
enlace_o_archivo_de_la_entrega: bloque-4/Casino Andino.html (presentación HTML autocontenida)
---

# Entrega Bloque 4: estilos y modelado (texto plano)

---

## 1. Punto de partida (lo que viene de la entrega 3)

**Tensión dominante, en una línea:**
En este sistema, garantizar que ninguna operación de saldo confirmada se pierda choca con responder cada operación en p99 ≤ 250 ms con ~3.000 operaciones por segundo en el pico, porque asegurar cada operación, también en el sistema alterno, antes de confirmarla alarga cada respuesta y reduce cuántas caben por segundo.
Cifras: pérdida cero [S13][F1], p99 ≤ 250 ms [S14], ~3.000 operaciones por segundo [S6], sistema alterno al día de inmediato [F1]. Es la tensión T2 del Bloque 2, Fiabilidad × Eficiencia de desempeño.

**ADR de la entrega 3, una línea cada uno (Decision en voz activa):**
- ADR-1 (ADR-01), escenario E1 (ESC-01): Evaluaremos cada retiro contra una lista vigente propia, cargada en memoria desde el minuto en que llega la actualización, y limitaremos la reconsulta de las 350.000 cuentas a 50 por segundo contra esa lista; mientras la lista nueva carga, los retiros esperan (fallo cerrado). Tácticas: TAC-09, TAC-10.
- ADR-2 (ADR-02), escenario E2 (ESC-02): Mantendremos una libreta de operaciones de solo agregar en tres servidores de base de datos y responderemos cuando dos de los tres la tengan en disco; detectaremos la caída con una señal de vida de 150 a 300 ms y los dos que quedan elegirán al que tiene la libreta completa. Tácticas: TAC-01, TAC-02, TAC-03.
- ADR-3 (ADR-03), escenario E3 (ESC-03): Registraremos cada identificador procesado dentro de la misma transacción que cambia el saldo; ante una repetición devolveremos la respuesta guardada y, si llega con datos distintos, la rechazaremos y alertaremos; una pieza por proveedor traducirá su protocolo a una petición común. Tácticas: TAC-04, TAC-05, TAC-06.
- ADR-4 (ADR-04), escenario E5 (ESC-05): Verificaremos la firma de cada petición en la pieza de su proveedor, con el esquema y la clave de ese proveedor, antes de que llegue al saldo, y agruparemos los rechazos por origen en ventanas de 1 minuto para alertar al equipo de seguridad. Tácticas: TAC-06, TAC-07, TAC-08.
- ADR-5 (ADR-05), extensión X1, sin escenario propio; Aceptado y vigente: Admitiremos operaciones de saldo hasta el 65 % del límite medido de la base (6.500/s con el de diseño) [S48] y, al llegar al tope, rechazaremos descuentos nuevos y seguiremos aceptando abonos y reversiones; mediremos el límite con una prueba de capacidad antes de operar. Tácticas: Limitar la tasa de eventos y Priorizar eventos, registradas en este bloque como TAC-11 y TAC-12.
- TAC-06 es una sola táctica que comparten ADR-03 y ADR-04. En los documentos del proyecto los identificadores son ESC-NN, ADR-NN, TAC-NN y RES-NN; en esta plantilla las restricciones se numeran R1 a R21 (RES-01 → R1 … RES-21 → R21).

**Cifras que vienen del sizing:**
- Carga del pico de la operación crítica: 3.000 operaciones de saldo por segundo (4.000 en la ráfaga), con 12.000 jugadores conectados [S4][S6].
- Límite con todas las tácticas: ~10.000 operaciones de saldo/s, ~40.000 jugadores conectados, el mismo de la línea base; entre 7.000 y 14.000/s según cuánto rinda la base frente a la prueba de referencia [F34][F35][S36][S47].
- Margen sobre el pico: 10.000 ÷ 3.000 = 3,3 (2,5 en la ráfaga); entre 2,3 y 4,7 con el límite entre 7.000 y 14.000.
- Siguiente componente que se satura: la base de datos única, el servidor que atiende todas las escrituras del saldo. Si la base rindiera lo que midió la prueba sin descuento (14.000/s), el primero sería el servidor de aplicación (~44.400 jugadores), que se multiplica sin tocar ningún ADR [F34][S36].
- Pista para el Bloque 4 (sección 7 de la entrega 3, copiada): "que las escrituras del saldo no pasen todas por un solo servidor de base de datos, por ejemplo repartiendo las cuentas de los jugadores entre varios grupos de servidores; pista para el Bloque 4, no una decisión."
- Otras cifras que se citan en este bloque: tiempo de la operación de saldo con tácticas, ~43 ms de 250 ms [S14]; extensión X1, 15.000 operaciones de saldo/s durante 2 h (ráfagas de 20.000/s); tope de ADR-05, 65 % del límite medido, 6.500/s, con drenaje de un cambio de servidor en 229 s ≤ 300 s, margen 1,3 [S48][F24][S46]; costo del tope en X1, 57 % de las jugadas rechazadas, 30,6 M en 2 h [S48]; TAC-03 deja de alcanzar desde ~7.100 operaciones/s [F24][S46]; décima parte del pico, ~300 operaciones de saldo/s; proveedores de juego, 5 hoy, 1 o 2 nuevos al año [S11].

**Equipos u organizaciones que construyen y operan el sistema (cuántas personas, cuántos equipos):**
14 personas de ingeniería [S9] en tres equipos, uno por fuente de cambio [S51]: saldo e integraciones (5), cuenta y cumplimiento (5), y plataforma, operación y seguridad (4). La guardia queda en 4 personas, una semana de cada cuatro por persona, sin margen para vacaciones. Los dos equipos de producto tienen que acordar la frontera entre saldo y cuenta (el retiro descuenta saldo y lo decide cumplimiento).

**Qué cambió desde la entrega 3 y por qué:**
El 26 de noviembre de 2026 el equipo aplicó la retroalimentación del profesor en `bloque-3/correcciones-feedback/`. Los archivos de fase del Bloque 3 no se editaron; la plantilla y la presentación sí.
- Corrección 1 (`01-linea-base-mas-simple.md`): la línea base es la más simple que funcionaría; cada opción incumple por su mecanismo y tiene una condición en la que cumpliría.
- Corrección 2 (`02-limite-de-la-base.md`): el límite de la base como rango (7.000 a 14.000/s); el tope de X1 como regla, 65 % del límite medido, con margen 1,3 que no depende del descuento sobre la prueba.
- Corrección 3 (`03-supuestos-sin-fuente.md`): fuentes para la copia entre regiones (F43), las copias por operación (F24 → 4 copias, S46) y la mezcla y el ritmo de los juegos (F44, F45).
- Corrección 4 (`04-inconsistencias.md`): 6.900/s en todo el drenaje; los dos volúmenes con nombre; tipos de estimación válidos (S49, S50).
- Corrección 5 (`05-para-sustentar.md`): la pestaña "Para sustentar" sale de la presentación y queda como material de estudio.

Cifras que cambian:
- Límite de la base: antes ~10.000/s (rango declarado pero no usado); ahora 10.000/s de diseño, con resultados con 7.000, 10.000 y 14.000 (corrección 2).
- Margen sobre el pico: antes 3,3; ahora 3,3 (de 2,3 a 4,7) (corrección 2).
- Copias por operación en un cambio de servidor: antes 3, sin fuente; ahora 4 [F24][S46] (corrección 3).
- Drenaje tras un cambio de servidor: antes 12,9 s / 13 s, ~39 s con 3 copias; ahora 13,0 s, ~52 s con 4 copias (correcciones 3 y 4).
- TAC-03 deja de alcanzar desde: antes ~7.600/s; ahora ~7.100/s (corrección 2).
- Tope de ADR-05: antes 7.500/s, margen 1,07; ahora 65 % del límite medido, 6.500/s, margen 1,3 (corrección 2).
- Jugadas rechazadas en X1: antes 50 %, 27 M en 2 h; ahora 57 %, 30,6 M en 2 h (corrección 2).
- Pérdida del sitio completo (ADR-02, "No resuelve"): antes ~3.000 operaciones; ahora 3.000 a 15.000 [F43][S37] (corrección 3).
- Condición de revisión (a) de ADR-02: antes pico > ~7.500/s; ahora pico > 75 % del límite medido (~7.500/s) (corrección 2).

Cifras nuevas del Bloque 3 corregido: F43, F44, F45 y S46 a S50. Lo que no cambia: las opciones elegidas de ADR-01 a ADR-04 y sus tácticas; la conclusión "las tácticas compran garantías, no capacidad"; la respuesta a X1 (admitir hasta un tope y priorizar abonos, no más servidores).

---

## 2. Arqueología: de las decisiones a las restricciones

**R1**
- Viene de: ADR-02, TAC-01.
- Restricción: Como decidimos confirmar cada operación de saldo solo cuando 2 de los 3 servidores de base de datos la tienen grabada en disco, nuestro sistema **ya no puede** responder al proveedor antes de esa grabación: la respuesta **siempre debe** esperarla.
- Eje que afecta: comunicación.
- Cifra que la sostiene: +~1 ms por operación dentro del mismo centro de datos [S40]; pérdida de lo confirmado de ~3.000 a 0 operaciones [S37][S6].

**R2**
- Viene de: ADR-02, TAC-01. Origen adicional: el reglamento pide que ningún saldo quede negativo y que cada jugada se pueda reconstruir (C6 y C11 [F1]).
- Restricción: Como decidimos que el saldo de cada jugador se calcula desde una libreta de operaciones de solo agregar, nuestro sistema **ya no puede** cambiar un saldo sin anotar la operación en esa libreta, ni guardar en otra parte un saldo propio que no salga de ella.
- Eje que afecta: datos.

**R3**
- Viene de: ADR-02, TAC-02 y TAC-03.
- Restricción: Como decidimos que, cuando cae el servidor que atiende, los dos que quedan eligen al que tiene la libreta completa, nuestro sistema **ya no puede** depender de un servidor de base de datos fijo: el servidor de aplicación **siempre debe** reconectarse al que fue elegido y tratar como sin efecto las operaciones que estaban en curso sin confirmar.
- Eje que afecta: despliegue.
- Cifra que la sostiene: detección en ≤ 0,3 s [F40]; vuelta a atender en ≤ 30 s [S40]; hasta ~90.000 operaciones que los proveedores revierten o reenvían en cada cambio [F24].

**R4**
- Viene de: ADR-02, Decision ("el sistema alterno seguirá recibiendo la copia leyendo la libreta, fuera del camino de cada jugada"). El alterno existe por el reglamento (E1 [F1]); la regla sobre cuándo se copia es de ADR-02.
- Restricción: Como decidimos que el sistema alterno recibe la copia leyendo la libreta después de confirmar, nuestro sistema **ya no puede** hacer esperar una operación de saldo por el sistema alterno.
- Eje que afecta: comunicación.
- Lo que se cede: con la pérdida del sitio completo quedan de 3.000 a 15.000 operaciones en riesgo [F43][S37] (ADR-02, "No resuelve").

**R5**
- Viene de: ADR-03, TAC-04. Origen adicional: C6 y C11 [F1], igual que R2.
- Restricción: Como decidimos registrar cada identificador procesado dentro de la misma transacción que cambia el saldo, nuestro sistema **siempre debe** guardar el registro de identificadores y el saldo en la misma base y cambiarlos en el mismo paso indivisible; **ya no puede** separarlos en almacenes distintos.
- Eje que afecta: datos (y despliegue).
- Cifra que la sostiene: 0 abonos duplicados, incluidos los ~90.000 reenvíos de un cambio de servidor; ~300 GB y +3.000 inserciones/s [S41].

**R6**
- Viene de: ADR-03, TAC-05.
- Restricción: Como decidimos comparar cada petición repetida con el resumen guardado de la original, nuestro sistema **siempre debe** decidir si acepta o rechaza una repetición dentro de la transacción del saldo; la pieza del proveedor **ya no puede** tomar esa decisión, porque no guarda memoria de repetidos.
- Eje que afecta: código.

**R7**
- Viene de: ADR-03 y ADR-04, TAC-06.
- Restricción: Como decidimos que una pieza por proveedor traduce su protocolo a una petición común, la parte del sistema que cambia el saldo **ya no puede** conocer el protocolo de ningún proveedor: **siempre debe** recibir la petición común (proveedor, jugador, identificador, tipo, monto y resultado de la verificación de origen).
- Eje que afecta: código.
- Cifra que la sostiene: un proveedor nuevo es 1 pieza nueva y 0 cambios en la interfaz de saldo, con 1 o 2 proveedores nuevos al año [S11].

**R8**
- Viene de: ADR-04, TAC-07.
- Restricción: Como decidimos verificar la firma de cada petición en la pieza de su proveedor, nuestro sistema **ya no puede** dejar que una petición llegue al saldo sin que su firma se haya verificado con el esquema y la clave de ese proveedor.
- Eje que afecta: código.
- Cifra que la sostiene: la batería de falsificación pasa de ~67 % a 100 % con +0,05 ms [F36].

**R9**
- Viene de: ADR-04, Decision ("No integraremos a un proveedor que no firme el contenido de sus peticiones").
- Restricción: Como decidimos no integrar proveedores que no firmen el contenido, nuestro sistema **ya no puede** aceptar a un proveedor que se identifique solo con una clave fija: todo proveedor **siempre debe** firmar el contenido de cada petición con su propio esquema [S42].
- Eje que afecta: comunicación (es el contrato con el sistema externo).

**R10**
- Viene de: ADR-04 y ADR-03, TAC-08 (los rechazos de TAC-07 y de TAC-05 entran al mismo canal).
- Restricción: Como decidimos que un proceso aparte agrupa los rechazos por origen y alerta al equipo de seguridad, la respuesta a una petición rechazada **ya no puede** esperar a que salga la alerta: el rechazo **siempre debe** dejar un evento y responder; si la agrupación falla, los rechazos y el saldo siguen, sin alerta.
- Eje que afecta: comunicación (y despliegue).
- Cifra que la sostiene: alerta en ≤ 1 min [S43]; hasta 240 alertas falsas al día [S27].

**R11**
- Viene de: ADR-01, TAC-09.
- Restricción: Como decidimos evaluar cada retiro contra una lista vigente propia, cargada en la memoria del servidor de aplicación, nuestro sistema **ya no puede** consultar al proveedor de listas en el camino de un retiro: el retiro **siempre debe** evaluarse contra la copia propia, y una lista nueva solo reemplaza a la anterior cuando termina de cargarse.
- Eje que afecta: comunicación (y datos).
- Cifra que la sostiene: evaluación de hasta ~19,4 h a ≤ 10 ms; carga de 500 MB en ≤ 1 min [S42].

**R12**
- Viene de: ADR-01, TAC-10.
- Restricción: Como decidimos limitar la reconsulta a 50 cuentas por segundo [S42], nuestro sistema **ya no puede** dejar que la reconsulta tome la capacidad libre de la base que comparte con el saldo: **siempre debe** recorrer las cuentas con ese ritmo máximo.
- Eje que afecta: datos.
- Cifra que la sostiene: uso de la base de 0,30 a 0,31 con el tope, frente a ~1,0 sin él; reconsulta de ~1,9 h frente a ≤ 6 h [F34][S36].

**R13**
- Viene de: ADR-05, TAC-11 (Limitar la tasa de eventos).
- Restricción: Como decidimos admitir operaciones de saldo hacia la base solo hasta el 65 % de su límite medido [S48], nuestro sistema **ya no puede** dejar pasar a la base operaciones por encima de ese tope: la admisión **siempre debe** contar la tasa total que llega a la base, no la de cada servidor de aplicación por separado.
- Eje que afecta: despliegue.
- Cifra que la sostiene: 6.500/s con el límite de diseño de 10.000/s; drenaje de un cambio de servidor en 229 s ≤ 300 s, margen 1,3 [F24][S46].
- Lectura del equipo: "hacia la base" implica un conteo total. Con un solo servidor de aplicación es lo mismo; con varios, el tope de cada uno tiene que salir de un conteo común o de un reparto fijo del total.

**R14**
- Viene de: ADR-05, TAC-12 (Priorizar eventos).
- Restricción: Como decidimos que, al llegar al tope, se rechazan los descuentos nuevos y siguen entrando los abonos y las reversiones, nuestro sistema **siempre debe** conocer el tipo de cada operación en el punto donde la admite, antes de que llegue a la base.
- Eje que afecta: código.
- Cifra que la sostiene: en X1, 57 % de las jugadas rechazadas, 30,6 M en 2 h [S48].

**R15**
- Viene de: reglamento, restricción fija 9 de la ficha (fallo cerrado en los retiros, decisión de la fase 3 del Bloque 2).
- Restricción: Como el reglamento exige fallo cerrado, nuestro sistema **ya no puede** pagar un retiro sin evaluarlo: si la evaluación no está disponible, el retiro **siempre debe** esperar.
- Eje que afecta: comunicación.

**R16**
- Viene de: reglamento, restricción fija 4 de la ficha (validación previa por el laboratorio de todo cambio en elementos críticos [F1]).
- Restricción: Como todo cambio en un elemento crítico pasa por el laboratorio antes de producción, lo que se despliega junto con un elemento crítico **siempre debe** validarse con él; un cambio en una parte no crítica **ya no puede** salir sin esa validación si se despliega en la misma pieza que una crítica.
- Eje que afecta: despliegue.
- Cifra que la sostiene: de 2 a 4 semanas por validación [S10], frente a entregas cada 2 semanas que quiere el equipo (ficha, "Cambio").

**R17**
- Viene de: reglamento, restricción fija 3 de la ficha (sistema de inspección en Colombia con el formato de Coljuegos [F1]; captura completa de toda transacción, sin huecos [F1][S13]).
- Restricción: Como el reglamento exige que el sistema de inspección capture toda transacción, nuestro sistema **ya no puede** dejar una operación confirmada sin reportar al sistema de inspección.
- Eje que afecta: comunicación.
- Lo que no dice: si el reporte espera o no a la operación. Eso lo decide el mapa de comunicación (sección 11).

**R18**
- Viene de: framework (`bloque-4/05-modelo-c4.md` §1.2). El contenedor de inyección permite que cualquier componente dependa de cualquier otro.
- Restricción: Como construimos sobre un framework cuyo contenedor de inyección conecta cualquier componente con cualquier otro, nuestro sistema **ya no puede** confiar en las carpetas para separar módulos y anillos: **siempre debe** verificar con una prueba automática que ningún módulo entra a otro fuera de su API y que el núcleo del saldo no depende de los adaptadores.
- Eje que afecta: código.

**R19**
- Viene de: framework (`bloque-4/05-modelo-c4.md` §1.2). La transacción declarada se abre solo cuando la llamada entra por el intermediario del framework [F51].
- Restricción: Como construimos sobre un framework que abre una transacción declarada solo cuando la llamada entra desde otro componente, el paso indivisible de R5 **ya no puede** depender de una anotación en el núcleo ni de una llamada interna del mismo componente: **siempre debe** abrirse de forma explícita en el adaptador de persistencia, detrás de un puerto que el caso de uso invoca.
- Eje que afecta: código.

**R20**
- Viene de: tecnología (`bloque-4/05-modelo-c4.md` §1.2, base del saldo). La base hace visible una transacción cuya espera de la réplica se cancela, sin que esté copiada [F47].
- Restricción: Como construimos sobre una base que hace visible una confirmación cuya espera de la réplica se cancela, nuestro sistema **ya no puede** cancelar desde la aplicación la espera de la confirmación, ni por un vencimiento propio ni porque el proveedor dejó de esperar: **siempre debe** dejar que la confirmación termine o que el servidor caiga.
- Eje que afecta: código.

**R21**
- Viene de: tecnología (`bloque-4/05-modelo-c4.md` §1.2, base del saldo). La base numera cada operación de la libreta dentro de su transacción, y las transacciones concurrentes no se confirman en el orden de esos números [F52].
- Restricción: Como construimos sobre una base que numera cada operación de la libreta antes de confirmarla, y las transacciones concurrentes no se confirman en el orden de esos números, nuestro sistema **ya no puede** avanzar la posición de la copia o del reporte por ese número: **siempre debe** leer solo las operaciones de transacciones que ya terminaron y avanzar en el orden de la transacción que las escribió.
- Eje que afecta: comunicación. También toca datos: cada operación de la libreta guarda la transacción que la escribió.

Resumen por eje principal: código, R6, R7, R8, R14, R18, R19 y R20 (7); despliegue, R3, R13 y R16 (3); comunicación, R1, R4, R9, R10, R11, R15, R17 y R21 (8); datos, R2, R5 y R12 (3). Total: 21. Lo que no produce restricción, con su razón, está en `bloque-4/02-arqueologia.md` §3: TAC-02 sola, la ejecución de las piezas en el mismo proceso, la prueba de capacidad de ADR-05 y la clave fija con la lista de direcciones.

---

## 3. Matriz táctica → restricción → estilo

- R1 | atributo de calidad: Fiabilidad | táctica: Redundancia activa (TAC-01, ADR-02) | estilo que empuja: pregunta y espera en el camino del saldo; en contra de orientada a eventos ahí | eje: comunicación
- R2 | atributo de calidad: Fiabilidad | táctica: Redundancia activa (TAC-01, ADR-02); C6 y C11 [F1] | estilo que empuja: un solo dueño del saldo, con sus datos propios; no distingue entre estilos de despliegue: monolito modular y microservicios piden lo mismo | eje: datos
- R3 | atributo de calidad: Fiabilidad | táctica: Latido (TAC-02) y Reconfiguración (TAC-03), ADR-02 | estilo que empuja: no empuja estilo | eje: despliegue
- R4 | atributo de calidad: Fiabilidad | táctica: Decision de ADR-02 (copia al alterno) | estilo que empuja: orientada a eventos: el saldo no conoce al alterno; el alterno lee lo que ya pasó | eje: comunicación
- R5 | atributo de calidad: Compatibilidad | táctica: Transacciones (TAC-04, ADR-03); C6 y C11 [F1] | estilo que empuja: una base y un despliegue para el saldo; en contra de microservicios: separarlos exigiría una saga en cada operación | eje: datos (y despliegue)
- R6 | atributo de calidad: Compatibilidad | táctica: Validar entradas (TAC-05, ADR-03) | estilo que empuja: hexagonal en el saldo: la regla vive en el núcleo; el adaptador no decide | eje: código
- R7 | atributo de calidad: Compatibilidad y Seguridad | táctica: Usar un intermediario (TAC-06, ADR-03 y ADR-04) | estilo que empuja: capa anticorrupción en cada pieza de proveedor, con un puerto de entrada común al saldo (hexagonal) | eje: código
- R8 | atributo de calidad: Seguridad | táctica: Verificar integridad del mensaje (TAC-07, ADR-04) | estilo que empuja: hexagonal: la verificación ocurre en el adaptador de entrada, antes del núcleo | eje: código
- R9 | atributo de calidad: Seguridad | táctica: Decision de ADR-04 (proveedores sin firma) | estilo que empuja: no empuja estilo | eje: comunicación
- R10 | atributo de calidad: Seguridad | táctica: Informar a los actores (TAC-08, ADR-04 y ADR-03) | estilo que empuja: orientada a eventos, con el consumidor en un proceso aparte | eje: comunicación (y despliegue)
- R11 | atributo de calidad: Seguridad | táctica: Múltiples copias de datos (TAC-09, ADR-01) | estilo que empuja: copia local de un dato ajeno, cargada fuera del camino del retiro, como la copia de entregas de FleetCore v5 | eje: comunicación (y datos)
- R12 | atributo de calidad: Seguridad | táctica: Limitar la tasa de eventos (TAC-10, ADR-01) | estilo que empuja: cola para controlar la demanda (fila de la sesión 7: orientada a eventos, con broker o con tabla), atendida por un proceso de fondo | eje: datos
- R13 | atributo de calidad: Eficiencia de desempeño | táctica: Limitar la tasa de eventos (TAC-11, ADR-05) | estilo que empuja: un punto de admisión común para todo el saldo; en contra de piezas que admiten por separado sin un conteo común | eje: despliegue
- R14 | atributo de calidad: Eficiencia de desempeño | táctica: Priorizar eventos (TAC-12, ADR-05) | estilo que empuja: hexagonal: la admisión va después de la traducción a la petición común y antes del núcleo | eje: código
- R15 | atributo de calidad: Seguridad | táctica: reglamento, fallo cerrado (restricción fija 9) | estilo que empuja: pregunta y espera en el retiro | eje: comunicación
- R16 | atributo de calidad: Mantenibilidad (es lo que paga) | táctica: reglamento, validación previa por el laboratorio (restricción fija 4) [F1] | estilo que empuja: basada en servicios, solo si una parte no crítica necesita su propio ritmo de entrega; con los filtros de separación, ninguna lo muestra con cifra | eje: despliegue
- R17 | atributo de calidad: Seguridad (responsabilidad ante el regulador) | táctica: reglamento, sistema de inspección con captura completa (restricción fija 3) [F1] | estilo que empuja: outbox, o lectura de la libreta, si el reporte es asíncrono; no decide si el reporte pregunta o avisa. La fase 7 cerró la dirección: lectura de la libreta | eje: comunicación
- R18 | atributo de calidad: Mantenibilidad (modularidad) | táctica: framework, inyección sin fronteras | estilo que empuja: no cambia el estilo: es lo que vuelve verificable al monolito modular y a la hexagonal | eje: código
- R19 | atributo de calidad: Compatibilidad | táctica: framework, transacción por intermediario | estilo que empuja: hexagonal: la transacción es infraestructura y queda fuera del núcleo | eje: código
- R20 | atributo de calidad: Fiabilidad | táctica: tecnología, confirmación visible tras cancelar la espera | estilo que empuja: hexagonal: la regla vive en el adaptador de salida, y el núcleo no sabe que existe | eje: código
- R21 | atributo de calidad: Fiabilidad | táctica: tecnología, números de la libreta que se confirman fuera de orden | estilo que empuja: orientada a eventos, modelo log: cada consumidor con su posición sobre un registro de solo agregar | eje: comunicación

---

## 4. Retrato del sistema por ejes

**Código:** Nuestro sistema organiza el código en módulos por área del negocio, y el saldo alrededor de un núcleo que no conoce a ningún proveedor: cada proveedor entra por una pieza propia que traduce su protocolo a una petición común y verifica su firma, y del lado del núcleo quedan la admisión y la decisión sobre las peticiones repetidas.
- Presión que lo justifica (R…, ADR… o cifra): R7 (un proveedor nuevo es 1 pieza nueva y 0 cambios en la interfaz de saldo, con 1 o 2 al año [S11]); R8 (batería de falsificación de ~67 % a 100 % [F36]); R6 y R14 (la regla de repetidos y la del tope necesitan el núcleo y la petición común); los módulos siguen las tres fuentes de cambio del reparto en equipos [S51] y el dueño único del saldo (R2).

**Despliegue:** Nuestro sistema se despliega como una sola aplicación sobre una base para el saldo y el registro de identificadores, con procesos de fondo del mismo despliegue para la copia al alterno y el reporte a la inspección, la reconsulta de listas y la agrupación de alertas.
- Presión que lo justifica: R5 (identificadores y saldo en el mismo paso, 0 abonos duplicados con ~3.000 operaciones/s [S6]); R13 (un conteo total para el tope de 6.500/s [S48]); R4, R10 y R12 (lo que corre fuera del camino no hace esperar al saldo); y el filtro de separación, donde ninguna pieza muestra con cifra una carga, un ritmo o un equipo que pida un despliegue aparte. La confirman las decisiones 1 y 2 del punto de control de la fase 3.

**Comunicación:** Nuestro sistema se comunica preguntando y esperando en el camino del saldo y del retiro, y avisando a quienes llegan después: el alterno, la inspección y la agrupación de alertas leen lo que ya pasó y nunca hacen esperar una jugada.
- Presión que lo justifica: R1 (la respuesta espera a 2 de 3 en disco, +~1 ms [S40], pérdida de ~3.000 a 0 [S37][S6]); R15 (fallo cerrado en los retiros); R4 (el alterno lee la libreta, fuera del camino); R10 (alerta en ≤ 1 min [S43] sin detener el rechazo).

**¿Alguna frase no tiene una presión detrás?** Sí, dos partes.
- La organización interna de cuenta y cumplimiento. Ninguna restricción dice cómo se organiza por dentro; la frase del código solo habla del saldo. Se conserva porque es lo honesto, como el catálogo de equipos de ReservaLab, que queda sin organización propia porque es un registro simple. Lo que sí tiene presión es su borde: pide los cambios de saldo a la API del saldo (R2) y evalúa retiros contra la copia propia (R11, R15).
- Que la inspección "avisa". R17 obliga a no dejar huecos, no a no esperar. Se conserva porque la línea base ya extrae para la inspección después de responder, y meterla en el camino del saldo gastaría tiempo de los 250 ms [S14] sin que ninguna regla lo pida. La fase 7 la confirmó: la inspección avisa respecto a la jugada, y el proceso de reporte espera el acuse del capturador para avanzar (sección 11).

---

## 5. Estilo deducido y alternativa descartada

**Estilo resultante por eje:**
- Código: hexagonal en el módulo de saldo e integraciones (R6, R8, R14), con una capa anticorrupción por proveedor (R7); cuenta y cumplimiento, sin estilo impuesto: no hay restricción que fije su organización interna.
- Despliegue: monolito modular (R2, R5, R13): una imagen en varios procesos, el de peticiones y los de fondo para copia y reporte, reconsulta y alertas (R4, R10, R12), sobre una base.
- Comunicación: pregunta y espera en el camino del saldo y del retiro (R1, R15); avisa fuera de él: el alterno, la inspección y las alertas leen lo que ya pasó (R4, R10, R17).

**La combinación, en una frase:**
Un monolito modular, desplegado como una imagen en varios procesos sobre una base, con el saldo organizado en hexagonal y una capa anticorrupción por proveedor, que pregunta y espera en el camino del saldo y del retiro y avisa, desde la libreta, a quienes llegan después.

**Estilo tentador que no elegimos:**
- Estilo: microservicios.
- Por qué es tentador en este sistema: cinco proveedores con protocolo propio (1 o 2 nuevos al año [S11]), tres equipos [S51], X1 a 15.000/s sobre un límite de ~10.000/s [F34][S36] y una pista del Bloque 3 que habla de repartir.
- Cifra o restricción que lo descarta (de la entrega 3 o de este bloque): separar saldo y registro exige una saga en cada una de las ~3.000 operaciones/s [S6] (R5); el siguiente cuello es la base única (~10.000/s [F34][S36]), que no se mueve al partir la aplicación; el tope de 6.500/s [S48] necesita un solo conteo (R13).
- Qué tendría que pasar para elegirlo (umbral medible): que el pico sostenido que se decida atender supere el 75 % del límite medido de la base (~7.500 operaciones/s), lo que obliga a repartir las cuentas; entonces se separa primero el saldo, con su registro, de cuenta y cumplimiento, y la saga solo cuesta en depósitos y retiros (≈ 0,17/s [S7][S8]).

---

## 6. C4 nivel 1: contexto

**Dónde está en la entrega:** presentación HTML, pestaña "5 · C4", nivel 1. Fuente Mermaid: `bloque-4/05-modelo-c4.md` §3. Límite: la caja "Casino Andino" [Sistema de software] es el sistema ("Cuentas, saldo, pagos y cumplimiento de un casino online con juegos de terceros"); todo lo demás es persona o sistema externo. Leyenda: línea continua, interacción que espera la respuesta; línea punteada, interacción que no espera.

**Personas (nombre y qué hacen):**
- Jugador [Persona]: se registra, deposita, juega y retira desde el navegador del computador o del celular.
- Oficial de cumplimiento [Persona]: recibe la alerta de una persona en lista (≤ 15 min), revisa los retiros retenidos y prepara el reporte a la UIAF.
- Equipo de seguridad [Persona]: recibe las alertas de rechazos agrupadas por origen, en ≤ 1 min [S43].
- Personal de operación [Persona]: opera la plataforma y atiende las cuentas; la guardia de 4 personas sale de este equipo [S51].

**Sistemas externos (nombre y qué aportan):**
- Proveedores de juego (5) [Sistema externo]: los juegos y su resultado; cada uno con su protocolo y su esquema de firma; 1 o 2 nuevos al año [S11].
- Pasarela de pagos [Sistema externo]: cobra los depósitos (12.000 al día [S7]) y transfiere los retiros (~3.000 al día [S8]).
- Proveedor de listas restrictivas [Sistema externo]: consulta en el registro (p95 ≤ 5 s [S18]) y listas nuevas de ~500 MB [S42].
- Sistema alterno [Sistema externo]: sitio separado, con la misma certificación, que recibe la copia de las operaciones (E1 [F1]).
- Sistema de inspección de Coljuegos [Sistema externo · Coljuegos]: recibe toda transacción, sin huecos, en XML con el esquema de Coljuegos [F1].
- UIAF [Sistema externo]: recibe los reportes de operaciones sospechosas, según el SARLAFT del operador [F9].

**Relaciones (origen → destino: qué cruza, cómo):**
- Jugador → Casino Andino: registro, depósitos, solicitudes de retiro, consulta del saldo | HTTPS, páginas web | ADR o restricción: —
- Jugador → Proveedores de juego: el juego, que corre en el cliente del proveedor, dentro del navegador | HTTPS | ficha, restricción fija 2 (resultados fuera del dispositivo)
- Proveedores de juego → Casino Andino: descuento, abono y reversión de saldo, con su identificador y su firma | HTTPS, protocolo propio de cada proveedor; espera la respuesta | ADR-02, ADR-03, ADR-04; R1, R7, R8, R9
- Casino Andino → Proveedores de juego: lanzamiento de un juego con la sesión del jugador | HTTPS | ADR o restricción: —
- Casino Andino → Pasarela de pagos: cobro de un depósito; orden de transferencia de un retiro ya evaluado | HTTPS | R15
- Pasarela de pagos → Casino Andino: confirmación del cobro o de la transferencia | HTTPS, notificación | ADR o restricción: —
- Casino Andino → Proveedor de listas: consulta del documento al registrarse; descarga de la lista nueva | HTTPS | ADR-01, R11
- Casino Andino → Sistema alterno: copia de las operaciones confirmadas | canal cifrado y autenticado en ambos sentidos (E7 [F1]), después de confirmar | ADR-02, R4
- Casino Andino → Sistema de inspección: cada transacción confirmada | XML con el esquema de Coljuegos, con la periodicidad del modelo de datos [F1] | R17
- Oficial de cumplimiento → Casino Andino: revisión de retiros retenidos y de alertas de listas | HTTPS, panel del operador | ADR-01
- Personal de operación → Casino Andino: operación y atención de cuentas | HTTPS, panel del operador | ADR o restricción: —
- Casino Andino → Equipo de seguridad: alertas de rechazos agrupadas por origen | correo electrónico | ADR-04, R10
- Oficial de cumplimiento → UIAF: reportes de operaciones sospechosas | canal que fija la UIAF [F9] | ADR-01

---

## 7. C4 nivel 2: contenedores

**Dónde está en la entrega:** presentación HTML, pestaña "5 · C4", nivel 2. Fuente Mermaid: `bloque-4/10-revision.md` §10.3 (el nivel 2 de `bloque-4/05-modelo-c4.md` §4 con las dos relaciones de H33). Límite: recuadro punteado "Casino Andino · [Sistema de software]"; adentro, los cuatro procesos y los tres almacenes; afuera, personas y sistemas externos. Leyenda: rectángulo, contenedor; cilindro, almacén; entre corchetes, la tecnología; línea continua, espera la respuesta; línea punteada, no espera.

**Contenedores (nombre | tipo | tecnología | qué hace | ADR o restricción que lo justifica):**
- Proceso de peticiones | aplicación (proceso del servidor) | Java 21 · Spring Boot · Spring Modulith (Spring Modulith toma cada paquete directo del paquete principal como un módulo y su `verify()` rechaza ciclos entre módulos y cualquier referencia a un paquete interno de otro módulo [F50]; el lenguaje y el framework, por criterio propio) | atiende las operaciones de saldo de los proveedores, las páginas del jugador y el panel del operador; contiene los módulos saldo e integraciones y cuenta y cumplimiento, la admisión y la lista vigente en memoria | ADR-01 a ADR-05; R2, R5, R11, R13 (un solo despliegue, un conteo)
- Proceso de copia y reporte | proceso de fondo | misma imagen, perfil de copia y reporte | lee la libreta desde la última operación copiada al alterno y la última reportada a la inspección, y las envía | ADR-02; R4, R17
- Proceso de reconsulta | proceso de fondo | misma imagen, perfil de reconsulta | carga la lista nueva desde el archivo y recorre las 350.000 cuentas a 50 por segundo [S42], guardando la marca de cada una | ADR-01; R12
- Proceso de alertas | proceso de fondo | misma imagen, perfil de alertas | lee los rechazos nuevos, los agrupa por origen en ventanas de 1 min [S43] y alerta al equipo de seguridad | ADR-03, ADR-04; R10
- Por qué cuatro procesos y no uno solo de fondo: cada proceso de fondo tiene un fallo que no debe arrastrar a los otros; si la agrupación de alertas falla, "los rechazos y el saldo siguen, sin alerta" (R10), pero la copia al alterno no puede detenerse con ella, porque el alterno es exigencia del reglamento (E1 [F1]). Los cuatro salen de la misma imagen y del mismo despliegue y pasan juntos por el laboratorio (R16). Con el pico normal corren en 1 servidor de aplicación [S30] de 16 núcleos y 128 GB [S32].

**Almacenes de datos (nombre | tecnología | qué guarda | quién escribe):**
- Base del saldo | PostgreSQL en 3 servidores (es la base que midió la prueba de referencia, con la misma carga tipo TPC-B [F34][F35]); quórum `ANY 1` con `synchronous_commit = on` (la confirmación espera a que al menos una de las dos réplicas tenga el registro en disco: con el servidor que atiende, 2 de 3 [F46]); Patroni y etcd en los mismos servidores (etcd guarda quién atiende con un consenso por mayoría con líder; Patroni no promueve una réplica sin todas las transacciones confirmadas [F40][F47][F48]), con `synchronous_mode_strict` activado (sin réplica disponible, la base deja de confirmar en lugar de confirmar con una sola copia [F47]) | la libreta de operaciones y el registro de identificadores (R2, R5); cuentas, perfiles de riesgo, marcas de listas, depósitos y retiros; posiciones y pendientes de la copia y del reporte | el módulo de saldo escribe la libreta y los identificadores; el de cuenta y cumplimiento, cuentas y retiros; la reconsulta, las marcas; el proceso de copia y reporte, sus posiciones y pendientes. Justifican la caja: ADR-02, ADR-03; R1, R2, R5
- Lista vigente | archivo en el disco local del servidor de aplicación, cargado en la memoria de los procesos que la usan | la última lista restrictiva completa, ~500 MB [S42] | el proceso de peticiones, al descargar una lista nueva; la leen él y la reconsulta. Justifica la caja: R11
- Registro de rechazos | archivo de solo agregar en el disco local del servidor de aplicación | un evento por cada petición rechazada por firma (TAC-07) o por repetición con datos distintos (TAC-05) | el proceso de peticiones; lo lee el proceso de alertas. Justifica la caja: R10
- Una sola base, como pide R5. Las dos piezas en archivo no son una segunda base: no guardan saldo ni nada que deba cambiar en el mismo paso que el saldo.

**Relaciones (origen → destino: qué cruza, cómo, síncrona o asíncrona | ADR o restricción):**
- Proveedores de juego → Proceso de peticiones: descuento, abono o reversión, firmados | HTTPS, protocolo de cada proveedor | síncrona: el proveedor espera la respuesta, hasta ~3 s [S14] | R1, R7, R8, R9
- Proceso de peticiones → Base del saldo: operación, identificador y saldo en un paso; el evento de la libreta | JDBC, con los 3 servidores y destino primario (el controlador prueba los servidores en orden y solo se queda con el que acepta escrituras [F49]) | síncrona: responde cuando 2 de 3 tienen la operación en disco | R1, R2, R3, R5
- Proceso de peticiones → Registro de rechazos: evento de rechazo (origen, motivo, momento) | escritura en archivo local | la respuesta al proveedor no espera a la alerta | R10
- Jugador → Proceso de peticiones: páginas de registro, depósito, retiro y saldo | HTTPS | síncrona | —
- Personal del operador → Proceso de peticiones: panel: retiros retenidos, alertas de listas, cuentas | HTTPS | síncrona | ADR-01
- Proceso de peticiones → Pasarela de pagos: cobro de depósitos; orden de transferencia de un retiro ya evaluado | HTTPS | síncrona; la confirmación vuelve como notificación | R15
- Pasarela de pagos → Proceso de peticiones: confirmación del pago | HTTPS, notificación | asíncrona (línea punteada del diagrama) | sin ADR, como en el nivel 1 (H33)
- Proceso de peticiones → Proveedores de juego: lanzamiento de juego | HTTPS | síncrona (línea continua del diagrama) | sin ADR, como en el nivel 1 (H33)
- Proceso de peticiones → Proveedor de listas: consulta en el registro (p95 ≤ 5 s [S18]); descarga de la lista nueva | HTTPS | la consulta, síncrona; la descarga, fuera del camino del retiro | R11
- Proceso de peticiones → Lista vigente: la lista nueva, completa | archivo local | fuera del camino del retiro; reemplaza a la anterior al terminar | R11
- Proceso de copia y reporte → Base del saldo: operaciones de la libreta desde la última copiada o reportada | JDBC | asíncrona respecto a la jugada | R4, R17
- Proceso de copia y reporte → Sistema alterno: operaciones confirmadas, en el orden de la libreta | HTTPS con autenticación mutua (E7 [F1]) | asíncrona | R4
- Proceso de copia y reporte → Sistema de inspección: transacciones confirmadas | XML con el esquema de Coljuegos [F1] | asíncrona | R17
- Proceso de reconsulta → Lista vigente: la lista nueva | archivo local | — | R11, R12
- Proceso de reconsulta → Base del saldo: lectura de cuentas y marca de cada una, 50 por segundo [S42] | JDBC | asíncrona respecto a la llegada de la lista | R12
- Proceso de alertas → Registro de rechazos: rechazos nuevos desde el último leído | lectura del archivo | asíncrona | R10
- Proceso de alertas → Personal del operador: alerta por origen, en ≤ 1 min [S43] | correo electrónico | asíncrona | R10

Ninguna flecha síncrona donde una restricción dice que nadie espera: las cuatro reglas de aviso (R4, R10, R12, R17) quedan en flechas asíncronas, y las dos de pregunta y espera (R1, R15) en síncronas.

---

## 8. C4 nivel 3: componentes de un contenedor

**Contenedor elegido y por qué (el que más reglas tiene):** el proceso de peticiones, y dentro de él el módulo de saldo e integraciones: es el que más reglas tiene (R5, R6, R7, R8, R13, R14 y R19) y el único con un estilo deducido en el eje de código, la hexagonal con una capa anticorrupción por proveedor. El módulo de cuenta y cumplimiento queda sin dibujar: no tiene estilo impuesto.

**Dónde está en la entrega:** presentación HTML, pestaña "5 · C4", nivel 3. Fuente Mermaid: `bloque-4/10-revision.md` §10.1 (el nivel 3 de `bloque-4/05-modelo-c4.md` §5 con `LecturaDeLibreta` de §14 y las etiquetas de H32). Límite: recuadro punteado del módulo de saldo e integraciones; afuera, los proveedores, los otros dos módulos y los dos almacenes. Los recuadros internos son los anillos: adaptadores de entrada, núcleo (aplicación y dominio) y adaptadores de salida; el recuadro sombreado del núcleo es lo que no importa el framework, JDBC ni protocolos. Línea continua: llamada; línea punteada "implementa": del adaptador al puerto, en el sentido de la dependencia del código.

**Componentes (nombre | responsabilidad | capa, anillo o módulo al que pertenece):**
- Piezas de proveedor (5) [Capa anticorrupción] | traducen el protocolo de su proveedor a la petición común (proveedor, jugador, identificador, tipo, monto y resultado de la verificación) y verifican la firma con el esquema y la clave de ese proveedor; un proveedor nuevo es 1 pieza nueva [S11] | adaptador de entrada (capa anticorrupción) | R7, R8, R9
- API de saldo [API del módulo] | la única entrada al saldo para los demás módulos; recibe depósitos y retiros como petición común | API del módulo | R2, R18
- AplicarOperacion [Puerto de entrada] | recibe la petición común, venga de una pieza o de la API | puerto de entrada (aplicación) | R7
- Admisión | cuenta la tasa hacia la base; al llegar a 6.500/s [S48] rechaza los descuentos nuevos y deja pasar abonos y reversiones | aplicación | R13, R14
- Caso de uso: operación de saldo | pide el paso indivisible al puerto de salida y arma la respuesta al proveedor | aplicación | R5, R19
- LibretaEnUnPaso [Puerto de salida] | contrato del paso indivisible: buscar el identificador, aplicar la regla del dominio, anotar la operación y el identificador, confirmar | puerto de salida (aplicación) | R5, R6
- RegistroDeRechazos [Puerto de salida] | contrato para dejar el evento de rechazo | puerto de salida (aplicación) | R10
- LecturaDeLibreta [Puerto de salida] | contrato para leer las operaciones confirmadas desde una posición, solo de transacciones ya terminadas y en el orden de la transacción que las escribió; lo implementa "Libreta en PostgreSQL" | puerto de salida (aplicación) | R4, R17, R21
- Libreta y regla de repetidos | calcula el saldo desde la libreta, impide un saldo negativo y decide si una repetición devuelve la respuesta guardada o se rechaza | dominio (núcleo) | R2, R6
- Libreta en PostgreSQL [JDBC, transacción explícita] | implementa el paso indivisible con una transacción abierta de forma explícita; reconecta al servidor elegido por medio del controlador [F49]; no cancela la espera de la confirmación, ni por un vencimiento propio ni porque el proveedor dejó de esperar | adaptador de salida | R1, R3, R5, R19, R20
- Rechazos en archivo [Archivo de solo agregar] | agrega una línea por rechazo al registro local | adaptador de salida | R10
- Fuera del módulo, en el mismo diagrama: Proveedores de juego (5) [Sistema externo]; Módulo de cuenta y cumplimiento [Otro módulo del mismo proceso], depósitos y retiros; Módulo de copia y reporte [Otro módulo · proceso de copia y reporte], copia al alterno y reporte a la inspección; Base del saldo [PostgreSQL x3]; Registro de rechazos [Archivo local].

**Relaciones entre componentes (origen → destino: qué cruza):**
- Proveedores de juego → Piezas de proveedor: petición firmada [HTTPS].
- Piezas de proveedor → AplicarOperacion: la petición común, ya verificada.
- Piezas de proveedor → RegistroDeRechazos: el rechazo por firma inválida, antes del núcleo.
- Módulo de cuenta y cumplimiento → API de saldo: un depósito o un retiro.
- API de saldo → AplicarOperacion: el depósito o el retiro como petición común.
- Módulo de copia y reporte → API de saldo: las operaciones desde su posición.
- API de saldo → LecturaDeLibreta: la lectura por posición de las operaciones terminadas, para la copia o el reporte.
- AplicarOperacion → Admisión: la operación, en el orden fijo (R14).
- Admisión → Caso de uso: la operación admitida.
- Caso de uso → Libreta y regla de repetidos: aplica la regla; la decisión sobre el saldo y sobre la repetición.
- Caso de uso → LibretaEnUnPaso: el paso indivisible, con la regla del dominio dentro.
- Caso de uso → RegistroDeRechazos: el rechazo por repetición con datos distintos.
- Libreta en PostgreSQL → LibretaEnUnPaso: lo implementa.
- Rechazos en archivo → RegistroDeRechazos: lo implementa.
- Libreta en PostgreSQL → LecturaDeLibreta: lo implementa.
- Libreta en PostgreSQL → Base del saldo: transacción [JDBC].
- Rechazos en archivo → Registro de rechazos: línea nueva.

**Regla de dependencias que muestra este diagrama:**
1. Hacia adentro. Los adaptadores dependen de los puertos; los puertos y el caso de uso, del dominio. El dominio no depende de nada del módulo.
2. El núcleo no conoce lo de afuera. El dominio y la capa de aplicación no importan el framework web, JDBC, la transacción del framework ni el protocolo de ningún proveedor (R7, R19).
3. Orden fijo. Pieza del proveedor → AplicarOperacion → admisión → caso de uso (R14). Ninguna pieza llama al caso de uso sin pasar por la admisión.
4. Entre módulos, solo la API. Cuenta y cumplimiento usa la API de saldo y nada más; ningún módulo toca la libreta (R2). La copia lee la libreta por la API de saldo, con el puerto `LecturaDeLibreta`; esa lectura no pasa por la admisión, porque no es una operación de saldo y su costo ya está en el límite (S36 descontó "las lecturas de fondo").
5. Se verifica con una prueba (R18): las fronteras de módulo con `verify()` de Spring Modulith [F50] y las de los anillos con ArchUnit (sección 10).

---

## 9. Diagrama dinámico de la operación crítica

**Escenario que recorre (E… y su medida de la respuesta):** E2 (ESC-02), caída del servidor de saldo en pleno pico. Medida: 0 operaciones confirmadas perdidas, verificado por la conciliación operador–proveedores posterior al evento; 0 saldos negativos; juego y saldo restablecidos en ≤ 15 min; 100 % de las jugadas incompletas con su resultado visible al reconectarse; aviso a Coljuegos en ≤ 30 min; a los 5 min del restablecimiento, las operaciones de saldo vuelven a p99 ≤ 250 ms. Entorno: sábado de quincena a las 21:30, en el pico de diseño; 12.000 jugadores simultáneos, ~3.000 operaciones de saldo por segundo [S6], confirmadas a los proveedores con p99 ≤ 250 ms [S14]; una ronda de *crash* en curso con 2.400 apuestas registradas. Se recorre en dos partes: el abono de la ronda de *crash* en el pico (parte 1) y la misma operación con el estímulo de ESC-02, el servidor que atiende deja de responder con la operación en curso (parte 2).

**Dónde está en la entrega:** presentación HTML, pestaña "6 · Dinámico", en dos partes. Fuente Mermaid de la parte 1: `bloque-4/10-revision.md` §10.2 (con los pasos 9, 13 y 14 de `bloque-4/06-diagrama-dinamico.md` §11); de la parte 2: `bloque-4/06-diagrama-dinamico.md` §2.2. Notación: `->>` es un mensaje que espera la respuesta; `-->>`, esa respuesta; `-)`, un mensaje que no espera; `-x`, un mensaje que no llega a su destino. Los participantes son cajas del nivel 2; la base del saldo se abre en el servidor que atiende y las dos réplicas.

**Pasos, en orden (origen → destino: mensaje | síncrono o asíncrono):**

Parte 1, el abono en el pico (numeración de `autonumber`; las líneas "—" son trabajo dentro del proceso de peticiones, no mensajes):
1. Proveedor de juego (*crash*) → Proceso de peticiones: abono firmado, con su identificador [HTTPS, protocolo del proveedor] | síncrono: el proveedor espera hasta ~3 s [S14] | ADR-04; R7, R8, R9.
- — Dentro del proceso de peticiones: la pieza del proveedor traduce a la petición común y verifica la firma, 0,045 ms [F36] | en el mismo proceso, sin salto de red | ADR-03, ADR-04 (TAC-06, TAC-07); R7, R8.
2. Proceso de peticiones → Registro de rechazos: evento de rechazo, solo si la firma no es válida (bloque opcional "Firma inválida (ADR-04)") [archivo de solo agregar] | asíncrono: la respuesta no espera a la alerta | ADR-04 (TAC-08); R10.
3. Proceso de peticiones → Proveedor: rechazo, sin tocar el saldo | respuesta de 1 | ADR-04; R8.
- — Dentro del proceso de peticiones: la admisión cuenta la tasa hacia la base, 3.000/s de un tope de 6.500/s [S48]; un abono pasa aun en el tope | conteo en memoria | ADR-05; R13, R14.
4. Proceso de peticiones → Base, servidor que atiende: paso indivisible: busca el identificador, aplica la regla del dominio, anota la operación y el identificador [JDBC, transacción explícita en el adaptador] | síncrono | ADR-02, ADR-03; R2, R5, R6, R19.
5. Servidor que atiende → Réplicas (2): registro de la libreta [replicación síncrona, quórum `ANY 1` [F46]] | síncrono: la confirmación no sale hasta que una réplica lo tiene en disco | ADR-02 (TAC-01); R1.
6. Réplicas → Servidor que atiende: en disco en la más rápida de las dos | respuesta de 5 | R1.
7. Servidor que atiende → Proceso de peticiones: confirmado, 2 de 3 en disco [JDBC] | respuesta de 4 | R1.
8. Proceso de peticiones → Proveedor: resultado y saldo nuevo, ~43 ms de 250 ms [HTTPS] | respuesta de 1 | ADR-02, ADR-03.
9. Proceso de copia y reporte → Base: libreta desde la última posición, solo de transacciones terminadas y en el orden de la transacción que escribió (R21) [JDBC] | espera el proceso de copia; no espera nadie del camino de la respuesta | ADR-02; R4, R17, R21.
10. Base → Proceso de copia y reporte: operaciones confirmadas, en orden [JDBC] | respuesta de 9 | R4, R17.
11. Proceso de copia y reporte → Sistema alterno: operaciones confirmadas [HTTPS con autenticación mutua (E7 [F1])] | espera el proceso de copia, para avanzar su posición; no la jugada | ADR-02; R4.
12. Sistema alterno → Proceso de copia y reporte: acuse de recibo [HTTPS] | respuesta de 11 | R4.
13. Proceso de copia y reporte → Sistema de inspección: transacciones confirmadas [XML con el esquema de Coljuegos [F1]] | espera el proceso de reporte, para avanzar su posición; no la jugada | R17.
14. Sistema de inspección → Proceso de copia y reporte: acuse de recibo | respuesta de 13, igual que el paso 12 del alterno.

Ningún mensaje va del proceso de peticiones al proceso de copia: la copia lee la libreta por su cuenta, y por eso R4 se cumple por construcción.

Parte 2, cae el servidor que atiende con la operación en curso:
1. Proveedor → Proceso de peticiones: abono firmado, en curso [HTTPS] | síncrono, hasta ~3 s [S14] | ADR-04.
2. Proceso de peticiones → Base, servidor que atiende: paso indivisible, no llega a confirmarse: el servidor deja de responder [JDBC] | síncrono, pero el servidor deja de responder | ESC-02 (estímulo).
- — Entre los tres servidores: elección del servidor que atiende: vence el candado (20 s), las réplicas lo notan (≤ 5 s) y Patroni promueve a la que tiene la libreta completa (~3 s), ≈ 28 s ≤ 30 s [S52][S40] | Patroni sobre etcd [F47][F48] | ADR-02 (TAC-02, TAC-03); R3. Sin respuesta en ~3 s [S14], el proveedor reenvía con el mismo identificador, hasta 4 envíos [F24][S46].
3. Proveedor → Proceso de peticiones: reenvío con el mismo identificador, durante la elección [HTTPS] | síncrono | ADR-03.
4. Proceso de peticiones → Proveedor: error: no hay servidor que atienda | respuesta de 3 | R3.
- — Dentro del proceso de peticiones: el controlador prueba los 3 servidores y se queda con el que acepta escrituras | controlador JDBC, `targetServerType=primary` [F49] | R3.
5. Proveedor → Proceso de peticiones: reenvío con el mismo identificador, después de la elección [HTTPS] | síncrono | ADR-03.
6. Proceso de peticiones → Réplica promovida: paso indivisible con el reenvío [JDBC] | síncrono | ADR-03; R3, R5, R6.
- — Dentro de la réplica promovida: si la operación original no se había confirmado, no está en la libreta y se aplica una vez (R3); si se había confirmado y se perdió la respuesta, está en la libreta y devuelve la respuesta guardada, sin aplicarla otra vez (ADR-03) | registro de identificadores en la misma transacción | ADR-03 (TAC-04); R5, R6.
7. Réplica promovida → Proceso de peticiones: confirmado, 2 de 3 en disco: la promovida y la otra réplica [JDBC] | respuesta de 6 | R1.
8. Proceso de peticiones → Proveedor: resultado y saldo [HTTPS] | respuesta de 5 | ADR-02, ADR-03.
- Nota final del diagrama: drenaje de ~90.000 operaciones [F24] a 6.900/s: 13,0 s, ~52 s con 4 envíos; p99 ≤ 250 ms antes de 5 min [S24].

Lo que ESC-02 mide y esta secuencia no recorre: el aviso a los jugadores, el registro del incidente y el aviso a Coljuegos en ≤ 30 min [S22] no son mensajes de la operación de saldo; los hace el personal de operación sobre el incidente.

**Dónde se cumple o se arriesga la medida de la respuesta en esta secuencia:** se cumple en los pasos 4 a 7 de la parte 1, que ponen el 97 % de los ~43 ms de 250 ms; la espera de la réplica cuesta ~1 ms. El tiempo, paso por paso: verificar la firma, 0,045 ms [F36]; llamada dentro del proceso, < 0,1 ms; interpretar, admitir y armar la respuesta, ~1 ms [S33]; el paso indivisible en la base, saturada (cota), < 40 ms [F34]; la inserción del identificador, ≤ 1 ms [S41]; la espera de la grabación en la segunda copia, ~1 ms [S40]; total, 43,1 ms de 250 ms (40 + 1 + 1 + 1 + 0,045 + 0,1 = 43,1). Se arriesga en cuatro puntos: (a) sin réplica disponible la base confirmaría con una sola copia, y por eso se activa el modo estricto (H26); (b) si la aplicación cancela la espera de la réplica, el reenvío vería como confirmada una operación no copiada (H27, R20); (c) la elección toma ≈ 28 s, con ~2 s de holgura frente a los 30 s supuestos [S52][S40]; (d) el drenaje de los reenvíos toma ~52 s, dentro de los 5 min.

---

## 10. Código y datos

**Estructura de carpetas del contenedor principal (copiada como la dibujó el equipo):**
Es el código de los cuatro contenedores del nivel 2: una sola imagen, y el perfil de configuración elige qué proceso arranca. Los comentarios usan los identificadores del proyecto (RES-01 → R1 … RES-21 → R21).
```
casino-andino/
├── src/main/java/co/casinoandino/
│   ├── CasinoAndinoApplication.java      # una imagen; el perfil elige el proceso
│   ├── saldo/                            # módulo saldo e integraciones · hexagonal (RES-06, RES-08, RES-14, RES-19)
│   │   ├── ApiDeSaldo.java               # API del módulo: la única entrada para los otros (RES-02, RES-18)
│   │   ├── EventoDeRechazo.java          # formato de la línea del registro de rechazos (RES-10)
│   │   ├── package-info.java             # @ApplicationModule: no depende de ningún otro módulo
│   │   ├── entrada/proveedores/          # adaptadores de entrada · capa anticorrupción (RES-07, RES-08, RES-09)
│   │   │   ├── proveedor1/               # traductor del protocolo y verificador de la firma
│   │   │   ├── …
│   │   │   └── proveedor5/
│   │   ├── aplicacion/                   # núcleo: no importa el framework, JDBC ni protocolos
│   │   │   ├── AplicarOperacion.java     # puerto de entrada, el único tipo público para las piezas (RES-07, RES-14)
│   │   │   ├── Admision.java             # tope de 6.500/s; prioridad por tipo (RES-13, RES-14)
│   │   │   ├── OperacionDeSaldo.java     # caso de uso: pide el paso indivisible (RES-05, RES-19)
│   │   │   ├── LibretaEnUnPaso.java      # puerto de salida (RES-05, RES-06)
│   │   │   ├── LecturaDeLibreta.java     # puerto de salida: operaciones terminadas desde una posición (RES-04, RES-21)
│   │   │   └── RegistroDeRechazos.java   # puerto de salida (RES-10)
│   │   ├── dominio/                      # núcleo: no depende de nada del módulo
│   │   │   ├── Libreta.java              # saldo nunca negativo (RES-02)
│   │   │   └── ReglaDeRepetidos.java     # misma clave con datos distintos se rechaza (RES-06)
│   │   └── salida/                       # adaptadores de salida
│   │       ├── postgres/
│   │       │   └── LibretaEnPostgres.java    # transacción explícita (RES-19); nunca cancela la espera (RES-20)
│   │       └── archivo/
│   │           └── RechazosEnArchivo.java    # una línea por rechazo (RES-10)
│   ├── cuenta/                           # módulo cuenta y cumplimiento · sin estilo impuesto (fase 3, §7)
│   │   ├── ApiDeCuenta.java
│   │   ├── package-info.java             # @ApplicationModule: solo puede depender de saldo
│   │   ├── registro/                     # consulta al proveedor de listas al registrarse (ADR-01)
│   │   ├── depositos/                    # cobro y notificación de la pasarela
│   │   ├── retiros/                      # evaluación contra la copia propia, fallo cerrado (RES-11, RES-15)
│   │   ├── listas/                       # descarga y lista vigente en memoria (RES-11)
│   │   │   └── reconsulta/               # proceso de reconsulta, 50 cuentas/s (RES-12)
│   │   └── web/                          # páginas del jugador y panel del operador
│   ├── copia/                            # proceso de copia y reporte (RES-04, RES-17)
│   │   ├── package-info.java             # @ApplicationModule: solo puede depender de saldo
│   │   ├── alterno/                      # envío al sistema alterno y su acuse
│   │   ├── inspeccion/                   # XML de Coljuegos y su acuse
│   │   └── pendientes/                   # lo que falla siempre (§6.4)
│   └── alertas/                          # proceso de alertas (RES-10)
│       └── package-info.java             # @ApplicationModule: solo puede depender de saldo
├── src/main/resources/
│   ├── application-peticiones.yml
│   ├── application-copia.yml
│   ├── application-reconsulta.yml
│   └── application-alertas.yml
└── src/test/java/co/casinoandino/arquitectura/
    ├── ModulosTest.java                  # fronteras de módulo (RES-02, RES-18)
    └── AnillosDelSaldoTest.java          # anillos del saldo (RES-07, RES-19, RES-20)
```
Cada uno de los 11 componentes del nivel 3 tiene su carpeta o archivo, y no hay carpetas del módulo de saldo que no sean un componente. `EventoDeRechazo` es un tipo, no un componente: el formato de la línea que escribe el saldo y lee el proceso de alertas; va en el paquete base porque es parte de la API del módulo. Los módulos son carpetas de primer nivel porque Spring Modulith toma cada subpaquete directo del paquete principal como un módulo, y su paquete base como la única API que admite dependencias de otros módulos [F50].

**Regla de dependencias y cómo se verifica (herramienta, prueba o revisión):**
- Regla 1, entre módulos solo la API: ningún módulo usa un subpaquete de otro (R2, R18). Prueba: `ApplicationModules.of(...).verify()` de Spring Modulith, que rechaza las referencias a tipos de los paquetes internos de otro módulo [F50]. Falla si cuenta, copia o alertas importan algo de `saldo.aplicacion`, `saldo.dominio` o `saldo.salida`.
- Regla 2, sin ciclos entre módulos; el saldo no depende de ningún módulo y los demás solo del saldo (R2, R18). Prueba: la misma, con las dependencias permitidas declaradas en el `package-info.java` de cada módulo [F50].
- Regla 3, el núcleo del saldo no importa el framework, JDBC, los adaptadores ni los protocolos (R7, R19). Prueba: ArchUnit, `noClasses().that().resideInAnyPackage(...).should().dependOnClassesThat()` [F53]. Falla con una anotación de transacción en el caso de uso o un tipo del protocolo de un proveedor en el dominio.
- Regla 4, orden fijo: pieza → AplicarOperacion → admisión → caso de uso (R14). Compilador: en `saldo.aplicacion`, solo `AplicarOperacion` y los puertos de salida son públicos; `Admision` y `OperacionDeSaldo` son del paquete. Una pieza que intente llamar al caso de uso no compila.
- Regla 5, el adaptador no cancela la espera de la confirmación (R20). Prueba: ArchUnit, con la condición `callMethod` [F53] sobre `Statement.cancel` y `Statement.setQueryTimeout`. Revisión: la configuración del rol del saldo deja sin límite el tiempo de la sentencia.
- Regla 6, cada módulo escribe solo en su esquema (R2, R5). La base: un rol por módulo con permisos solo sobre su esquema; en ejecución, la base rechaza la escritura de un módulo en el esquema de otro.
- Las pruebas corren en cada integración, con las demás pruebas. Si una regla falla, la construcción falla y el cambio no llega al laboratorio (R16). Se agrega ArchUnit a Spring Modulith porque `verify()` mira las fronteras entre módulos, no los anillos de adentro.

**Dueño de cada dato (dato | quién escribe | quién lee y cómo):**
- Libreta de operaciones (solo agregar), base, esquema `saldo` | el módulo de saldo, en el paso indivisible (R2, R5) | el módulo de cuenta, el saldo y los movimientos del jugador por la API de saldo; el proceso de copia y reporte, por posición.
- Registro de identificadores procesados, con el resumen y la respuesta guardada, base, esquema `saldo` | el módulo de saldo, en el mismo paso que la libreta (ADR-03, R5) | solo el módulo de saldo, en la regla de repetidos (R6).
- Saldo de cada jugador, base, esquema `saldo` | el módulo de saldo: el paso indivisible lo cambia junto con la operación que lo explica (ADR-03); nunca sin ella (R2) | el módulo de cuenta, por la API de saldo.
- Cuentas y perfiles de riesgo, base, esquema `cuenta` | el módulo de cuenta (registro y panel) | el módulo de cuenta, en la evaluación de retiros.
- Marcas de listas restrictivas, base, esquema `cuenta` | el módulo de cuenta: en el proceso de peticiones, al registrar una cuenta, y en el proceso de reconsulta, a 50 cuentas/s (R12) | la evaluación de retiros y el panel del oficial de cumplimiento.
- Depósitos y retiros, con su estado, base, esquema `cuenta` | el módulo de cuenta; la notificación de la pasarela cambia el estado | el panel del operador y el jugador, en sus páginas.
- Posiciones de la copia y del reporte, base, esquema `copia` | el proceso de copia y reporte, después de cada acuse | solo el proceso de copia y reporte, al arrancar o al seguir.
- Pendientes (lo que falla siempre), base, esquema `copia` | el proceso de copia y reporte | la guardia de operación [S51].
- Lista vigente, ~500 MB [S42], archivo en el disco local | el módulo de cuenta, al descargar una lista nueva (R11) | el módulo de cuenta, en memoria; la reconsulta.
- Registro de rechazos, archivo de solo agregar en el disco local | el módulo de saldo: las piezas (firma) y el caso de uso (repetición con datos distintos) | el proceso de alertas, por posición en el archivo.
- Posición de las alertas, archivo en el disco local | el proceso de alertas | solo el proceso de alertas.

**¿Una base o varias? Por qué:** Una, con un esquema por módulo (`saldo`, `cuenta` y `copia`). R5 obliga a guardar el saldo y los identificadores juntos. R12: la reconsulta comparte la base con el saldo y por eso va a 50 cuentas/s. R1, para el dinero que no es de juego: en la misma base, depósitos y retiros heredan la confirmación en 2 de 3 sin costo nuevo. La carga de cuenta (≈ 0,14 depósitos/s, 12.000 al día [S7] ÷ 86.400, y 0,035 retiros/s [S8]) no paga una segunda base, que además agregaría 3 servidores con su elección a la guardia de 4 personas [S51]. Los esquemas se mantienen separados con tres reglas: sin llaves foráneas ni consultas entre esquemas; un rol por módulo con permisos solo sobre su esquema; y el retiro y el depósito usan su identificador como clave de la operación de saldo, así que no hay transacción entre módulos y la base de cuenta se puede separar si una cifra lo pide.

---

## 11. Mapa de comunicación

- Interacción: Proveedor → proceso de peticiones (descuento, abono, reversión) | pregunta o avisa: pregunta y espera | por qué: el proveedor necesita saber si la operación quedó para cerrar la jugada, y la respuesta solo es verdad con 2 de 3 en disco (ADR-02, ADR-03; R1).
- Interacción: Jugador → páginas; personal → panel | pregunta o avisa: pregunta y espera | por qué: necesitan la respuesta en pantalla.
- Interacción: Módulo de cuenta → API de saldo (depósito, retiro, consulta del saldo) | pregunta o avisa: pregunta y espera, en el mismo proceso | por qué: la cuenta no puede marcar un retiro como descontado sin saber que el saldo lo descontó (R2).
- Interacción: Retiro → evaluación contra la copia propia | pregunta o avisa: pregunta y espera | por qué: fallo cerrado: sin evaluación no se paga (R11, R15).
- Interacción: Registro → proveedor de listas | pregunta o avisa: pregunta y espera (p95 ≤ 5 s [S18]) | por qué: la cuenta no se abre sin el resultado (ADR-01).
- Interacción: Módulo de cuenta → pasarela (cobro u orden de transferencia) | pregunta o avisa: pregunta y espera | por qué: necesita saber si la pasarela aceptó la orden (R15).
- Interacción: Pasarela → notificación del pago | pregunta o avisa: avisa; el casino responde en cuanto la registra | por qué: el pago ya pasó y la pasarela no necesita saber qué hace el casino con él, solo que lo recibió.
- Interacción: Saldo → copia al alterno | pregunta o avisa: avisa respecto a la jugada; el proceso de copia espera el acuse del alterno para avanzar su posición | por qué: la jugada no necesita la copia para continuar (R4); la copia sí necesita el acuse para no perder (ADR-02).
- Interacción: Saldo → reporte a la inspección | pregunta o avisa: avisa respecto a la jugada; el proceso de reporte espera el acuse del capturador para avanzar su posición | por qué: la jugada no necesita el reporte para continuar; sin acuse, el proceso de reporte no puede saber que no dejó un hueco, y R17 no admite huecos.
- Interacción: Rechazo → agrupación de alertas | pregunta o avisa: avisa | por qué: el rechazo deja un evento y responde; a la pieza no le importa qué hace alertas con él (ADR-04; R10).
- Interacción: Alertas → equipo de seguridad | pregunta o avisa: avisa (correo) | por qué: el rechazo ya pasó (ADR-04; R10).
- Interacción: Lista nueva → reconsulta | pregunta o avisa: avisa: la reconsulta ve la versión nueva del archivo y recorre las cuentas a su ritmo | por qué: la descarga no necesita esperar a que se recorran las 350.000 cuentas (ADR-01; R11, R12).

**Si hay comunicación asíncrona:**
- Modelo: log. La libreta de solo agregar, leída por posición, por la copia al alterno y el reporte a la inspección; el registro de rechazos en archivo, por las alertas; las cuentas en orden, por la reconsulta (cola con ritmo propio). Sin intermediario de mensajes y sin bus en proceso. Se descartó el outbox porque llevaría las 2 escrituras por operación a 4, de 6.000 a 12.000 escrituras/s, en el siguiente cuello (~10.000 operaciones/s [F34][S36]), y el intermediario porque es una pieza crítica más para la guardia de 4 [S51] sin una restricción que la pida.
- Cómo evitan perder mensajes (outbox, ack, otra): la posición se guarda después del acuse, en la base (2 de 3); se leen solo las transacciones terminadas (R21), con el `xmin` de la instantánea de la base [F52]; la reconsulta guarda su posición con la marca, en la misma transacción. Lo que se cede a conciencia: si cae el servidor de aplicación, se pierden las líneas de rechazos que aún no estaban en el disco, porque R10 ya acepta "los rechazos y el saldo siguen, sin alerta".
- Cómo toleran duplicados (idempotencia): al menos una vez, y cada receptor descarta lo que ya tiene: el número de libreta como clave única en el alterno y en el capturador, la marca como estado en la reconsulta, el identificador del pago como identificador de la operación de saldo en la notificación de la pasarela; en las alertas, un duplicado son dos correos iguales que no cambian nada.
- Qué hacen con los mensajes que fallan siempre: tras 3 intentos con espera creciente [S53], a la tabla de pendientes, con alerta a la guardia, que es su dueña; la copia sigue con las demás. El reporte a la inspección no se da por cumplido mientras quede un pendiente. Un canal caído no es un mensaje que falla siempre: la copia reintenta sin fin y alerta a la guardia después de los mismos 3 intentos. En las alertas, una línea ilegible va a un archivo de ilegibles; en la reconsulta, una cuenta que no se puede evaluar queda "sin evaluar" y sus retiros se retienen (R15).

---

## 12. ADR de estilo

- Título: ADR-06: Estilo de Casino Andino: monolito modular con el saldo en hexagonal, que pregunta en el camino del saldo y avisa desde la libreta.
- Estado: Aceptado
- Contexto (con cifras de la entrega 3 y del equipo):
  - Sin escenario propio, como ADR-05: lo originan las restricciones R1 a R21 y lo condicionan ADR-01 a ADR-05.
  - El pico es de ~3.000 operaciones de saldo/s (4.000 en la ráfaga) [S6] sobre un límite de ~10.000/s [F34][S36] (7.000 a 14.000 [S47]), con margen de 3,3 (de 2,3 a 4,7). El siguiente cuello es la base única.
  - La operación usa ~43 ms de 250 ms [S14]. En X1 llegan 15.000/s y se admiten hasta 6.500/s, el 65 % del límite medido [S48].
  - Hay 5 proveedores con protocolo propio (1 o 2 nuevos al año [S11]). Todo lo crítico pasa por un laboratorio de 2 a 4 semanas [S10]. Cuenta y cumplimiento mueve ≈ 0,17 operaciones/s: 12.000 depósitos [S7] y ~3.000 retiros [S8] al día. En cada cambio de servidor quedan ~90.000 operaciones que el proveedor revierte o reenvía [F24].
  - Son 14 personas en tres equipos, con una guardia de 4, una semana de cada cuatro por persona [S51].
  - Las restricciones que deciden: R5 y R13 (una base y un conteo), R2 (un dueño del saldo), R6, R7, R8, R14 y R20 (el núcleo del saldo no depende de afuera), R1 y R15 (esperas obligatorias), R4, R10, R17 y R21 (avisos sin pérdida) y R16 (laboratorio).
- Decision, en voz activa: Usaremos un monolito modular: una imagen en cuatro procesos (peticiones; copia y reporte; reconsulta; alertas) sobre una base del saldo de tres servidores, con un esquema por módulo y acceso entre módulos solo por su API, verificado en cada integración. Organizaremos el saldo en hexagonal, con una capa anticorrupción por proveedor y el orden fijo pieza → admisión → núcleo; los demás módulos, con la organización más simple. Preguntaremos y esperaremos en el camino del saldo y del retiro, y avisaremos fuera de él con un log: la libreta leída por posición, sin intermediario de mensajes.
- Alternativas consideradas (una línea cada una):
  - Microservicios (la tentadora): separar saldo y registro exige una saga en cada una de las ~3.000 operaciones/s (R5); la base, a ~10.000/s, no se mueve al partir la aplicación; el tope de 6.500/s necesita un solo conteo (R13).
  - Basada en servicios (piezas de proveedor o alertas aparte): ninguna pieza tiene ritmo ni carga distinta con cifra; lo crítico espera 2 a 4 semanas [S10] junto o separado (R16); un despliegue más para una guardia de 4 [S51].
  - Capas en el saldo: cada protocolo nuevo, 1 o 2 al año [S11], tocaría la presentación y, si se cuela, el negocio; R7 lo prohíbe.
  - Limpia en el saldo: agrega anillos que ninguna fila pide: las reglas son de frontera, no de casos de uso.
  - Eventos con intermediario, o outbox: el saldo no publica en ningún lado; el outbox lleva de 6.000 a 12.000 escrituras/s en el componente que se satura primero, y el intermediario es una pieza crítica más para la guardia de 4.
  - Una segunda base para cuenta y cumplimiento: ≈ 0,17 operaciones/s no le quitan carga a la base del saldo y suman 3 servidores con su elección.
  - Hexagonal en todos los módulos: sería un estilo sin restricción detrás: "¿de qué restricción sale?" no tendría respuesta.
- Consecuencias: gana | paga | no resuelve:
  - Gana: 0 abonos duplicados sin saga, también con los ~90.000 reenvíos de un cambio de servidor [F24]; un tope que es un tope, con un solo conteo de la tasa hacia la base (R13); un proveedor nuevo es 1 pieza nueva y 0 cambios en la interfaz del saldo [S11]; un interesado nuevo en lo que pasó es un consumidor más de la libreta, con su posición, y el saldo no se entera; ninguna pieza nueva para la guardia de 4 [S51]: ni intermediario, ni segunda base, ni otro despliegue.
  - Paga: todo sale junto y espera el laboratorio, de 2 a 4 semanas [S10]; un interesado nuevo exige desplegar el monolito, y ese despliegue pasa por el laboratorio; la frontera entre módulos la sostienen dos pruebas en cada integración y los roles de la base, no la red; los módulos del proceso de peticiones comparten su fallo: un fallo de cuenta y cumplimiento puede tumbar el proceso que atiende el saldo, y se acepta porque el requisito más bajo, 99,5 %, se cumple junto al más alto, 99,9 % [S13].
  - Se cede a conciencia: las reglas de alerta, que no son críticas, esperan el laboratorio; se pierden las líneas de rechazos que no estaban en disco si cae el servidor; la copia y el reporte van detrás de la transacción abierta más vieja (R21): milisegundos con operaciones de ~43 ms.
  - No resuelve: el límite de escritura sigue siendo el de un servidor, ~10.000/s, de 7.000 a 14.000 [S47]; X1, que la responde ADR-05 con admisión hasta 6.500/s [S48] y prioridad de los abonos; la pérdida del sitio completo, que ADR-02 ya dejaba sin resolver; el riesgo de H27 cuando falla el proceso de la base y no la aplicación (R20 cubre lo que la aplicación controla).
- Umbral para separar más (cifra medible): si el pico sostenido que el negocio decide atender supera el 75 % del límite medido de la base (~7.500 operaciones de saldo/s con el límite de diseño), separamos el saldo, con sus integraciones y su registro de identificadores, de cuenta y cumplimiento, y repartimos la base del saldo por cuenta. Es la condición de revisión (a) de ADR-02, corregida. Otras dos condiciones de revisión, hacia el mismo lado: (b) ritmo: más de ~13 cambios al año que deban pasar por el laboratorio (52 semanas ÷ 4 [S10]); hoy son de 4 a 6: 1 o 2 proveedores [S11] y 3 o 4 cambios del reglamento al año [F13][F14][F15]; lleva a basada en servicios, no a microservicios. (c) Modelo de la asincronía: más de 2 consumidores de la libreta (S36 solo descontó las dos lecturas de fondo de hoy, la copia y el reporte), o 1 consumidor fuera del despliegue; se evalúa un intermediario.
- Umbral para volver a juntar (cifra medible): si ya se separó, volvemos a juntar el saldo con cuenta y cumplimiento en una base cuando el pico sostenido baje del 65 % del límite medido de una base (6.500 operaciones de saldo/s con el límite de diseño) [S48], donde una base vuelve a atender la ráfaga (6.500 × 4/3 ≈ 8.667/s < 10.000). Los 10 puntos entre 65 % y 75 % evitan ir y venir con cada temporada. Los dos umbrales son proporciones del límite medido: con el pesimista (7.000/s) son 5.250 y 4.550/s; se miden con la prueba de capacidad de ADR-05.

---

## 13. Con la extensión y con la décima parte

**Con la carga de la extensión X1 de la entrega 3:**
- Nueva carga del pico (copiada de la entrega 3): 5 × 3.000 = 15.000 operaciones de saldo/s durante 2 h, con ráfagas de 20.000/s: 108 M de operaciones. La base quedaría en 1,5 de uso; ADR-05 admite hasta el 65 % del límite medido (6.500/s) y rechaza el 57 % de las jugadas (30,6 M en 2 h).
- ¿Cambia el estilo en algún eje? (sí | no) ¿Cuál y por qué?: No. El código ya tiene la admisión en su orden fijo (R14); el despliegue agrega una instancia de la misma imagen, no otro despliegue, y la base queda en 0,65, por debajo del umbral de 75 % del ADR-06; la comunicación sigue preguntando en el camino del saldo, con los mismos 2 consumidores de la libreta. X1 la responde ADR-05, no el estilo.
- Qué separarían o agregarían primero, y por qué esa parte: Agregaríamos primero un segundo servidor de aplicación con el mismo proceso de peticiones, que paga el costo de rechazar a tiempo y reparte el tope en 3.250/s por proceso (R13). Si el negocio decidiera atender los 15.000/s, lo primero que separaríamos es la base del saldo, repartida por cuenta en 3 grupos (15.000 ÷ 6.500 = 2,3), con su registro de identificadores, apartada de cuenta y cumplimiento. Esa parte, porque es el siguiente cuello y la única con una cifra que la desborda; cuenta y cumplimiento mueve ≈ 0,17/s. Repartir cuentas, no servicios.

**Con la décima parte de la carga o de los usuarios:**
- Qué quitarían o simplificarían: Quitaríamos el segundo servidor de aplicación de X1 (un servidor queda en 0,105) y la pausa de la reconsulta. Simplificaríamos el tamaño de los servidores (la ráfaga baja a 400/s, con margen de 33), midiendo el límite con la prueba de capacidad, y la admisión, que queda en el código pero ya no se alcanza (X1 a la décima parte son 1.500/s, el 15 % del límite).
- Qué conservarían aunque la carga baje, y por qué: Los 2 de 3 en disco y el identificador en la misma transacción (R1, R5), porque un abono perdido o duplicado es dinero a cualquier tasa; el alterno, la inspección sin huecos y el fallo cerrado (R4, R15, R17), porque son reglamento; la capa anticorrupción por proveedor y la firma (R7, R8), porque los 5 proveedores y los ataques no bajan con los jugadores; los cuatro procesos, porque se separaron por fallo y no por carga; y los módulos con su API y sus pruebas, que no cuestan operación. El estilo no compró plataforma, así que casi no hay nada que devolver.

---

## 15. El punto débil

**La pregunta que más tememos en la sustentación:**
"ADR-02 dice que la caída del servidor que atiende se detecta con una señal de vida de 150 a 300 ms. Con la base que eligieron, la caída se declara en ~25 s y la elección completa toma ≈ 28 s. ¿El modelo no contradice a su propio ADR?"

**Nuestra respuesta:**
Contradice el mecanismo, no la medida. La señal de vida de TAC-02 no se cumple tal cual: con la tecnología elegida, la caída la declara el vencimiento de un candado de 20 s, no la señal de vida. Lo dejamos escrito en una nota fechada en ADR-02, sin reescribirlo. Lo que ADR-02 promete es la medida de ESC-02, y esa se cumple: el servidor de aplicación vuelve a atender en ≤ 30 s [S40] y no se pierde ninguna operación confirmada, porque la base no promueve a un servidor que no tenga la libreta completa [F47]. La alternativa, otra base con detección más rápida, dejaba sin fuente todo el sizing, que descansa en la prueba de referencia de esta base [F34][F35].

**Qué cifra o evidencia la respalda:**
- 20 s del candado + 5 s de la siguiente vuelta + ~3 s de promoción y conexión ≈ 28 s ≤ 30 s [S52][S40]: quedan ~2 s de margen.
- Las ~90.000 operaciones que se revierten o reenvían en un cambio de servidor [F24] se calcularon con 30 s, así que no cambian.
- Aunque la elección tardara el doble, 60 s, quedarían 180.000 operaciones sin respuesta (3.000/s × 60 s); con 4 envíos cada una [S46] son 720.000, que drenan en 720.000 ÷ 6.900 ≈ 104 s, por debajo de los 300 s que ESC-02 da para volver a p99 ≤ 250 ms.
- Dónde está: `bloque-4/05-modelo-c4.md` §1.4, la nota de ADR-02 en `bloque-3/06-adrs.md` §10 y el riesgo R19 de `bloque-4/10-revision.md` §5.

---

## 16. Lo que el equipo reconoce

**La decisión de estilo de la que menos estamos seguros, y por qué:**
Poner cuenta y cumplimiento en el mismo proceso que el saldo. Los dos módulos comparten el fallo: un error que tumbe el proceso de peticiones en el módulo de cuenta deja sin atender también la operación de saldo (riesgo R15 de `bloque-4/10-revision.md` §5). La única defensa es que no hay un incidente ni una cifra que pida separarlos: el requisito más bajo, 99,5 %, se cumple junto al más alto, 99,9 % [S13], y cuenta y cumplimiento mueve ≈ 0,17 operaciones/s. Si apareciera esa cifra, la regla 3 de `bloque-4/07-codigo-datos-comunicacion.md` §4.2 (retiros y depósitos sin transacción entre módulos) permite separar la base de cuenta sin rehacer el código. Lo cedemos a conciencia y está en el "Paga" de ADR-06.

Números débiles que se reconocen: S52 (los ~3 s de promoción y conexión, sin fuente; de ellos dependen los ~2 s de margen), S53 (los 3 intentos, tomados de un caso de clase), S36 (el límite de la base, que viene del Bloque 3) y el desbalance de la carga en X1, sin cifra.

**Autochequeo del equipo (marque lo que se cumple):**
- [x] Cada restricción viene de un ADR o táctica de la entrega 3.
- [x] Cada frase del retrato tiene una presión detrás, o decimos que no la tiene.
- [x] El estilo se deduce de la matriz; no lo escogimos antes.
- [x] Descartamos el estilo tentador con una cifra o restricción, y dimos el umbral para elegirlo.
- [x] En C4, cada caja tiene nombre, tipo y tecnología, y cada flecha dice qué cruza y cómo.
- [x] Cada contenedor y cada flecha importante cita su ADR o restricción.
- [x] El nivel 3 y la estructura de carpetas cuentan la misma historia.
- [x] El diagrama dinámico recorre la operación crítica y muestra dónde se cumple la medida.
- [x] Si hay asincronía, explicamos cómo no perder ni duplicar.
- [x] El ADR de estilo tiene umbrales en las dos direcciones.

Matiz del primer punto: R1 a R14 vienen de ADR-01 a ADR-05 y sus tácticas; R15 a R17 vienen del reglamento, R18 y R19 del framework y R20 y R21 de la tecnología; cada una dice su origen (riesgo R20 de `bloque-4/10-revision.md` §5).

---

## 17. Inconsistencias detectadas por la IA (solo la IA diligencia; no corrija lo anterior)

- R15 a R21 no vienen de un ADR o táctica de la entrega 3 (R15 a R17, del reglamento; R18 y R19, del framework; R20 y R21, de la tecnología), aunque la sección 2 pide "Viene de: ADR-…, táctica T…" y el primer punto del autochequeo está marcado.
- El monolito modular de la sección 5 no aparece con ese nombre en ninguna línea de la matriz de la sección 3; se deduce de R2, R5 y R13 juntas.
- ADR-06 no tiene escenario: su Contexto reúne cifras y restricciones, no es un escenario copiado.
- ADR-02 (sección 1) dice que la caída se detecta con una señal de vida de 150 a 300 ms (TAC-02); con la base elegida (secciones 9 y 15) la caída se declara en ~25 s y la elección completa toma ≈ 28 s.
- El Contexto de ADR-06 no lista R12, R18 ni R19, que también sostienen su Decision (la reconsulta en su propio proceso, las pruebas de frontera y la transacción en el adaptador).
- La sección 7 dibuja como cuatro contenedores cuatro procesos de una misma imagen y un mismo despliegue; el material dice "si se despliega junto, es un solo contenedor".
- Cuatro relaciones del nivel 1 no citan ADR ni restricción (jugador → Casino Andino, lanzamiento de juego, confirmación de la pasarela y personal de operación → Casino Andino); en el nivel 2 tampoco las citan jugador → proceso de peticiones ni las dos relaciones de H33.
- La sección 7 dice que las marcas de listas las escribe la reconsulta; la sección 10 dice que las escribe el módulo de cuenta en el proceso de peticiones y en el de reconsulta, y el nivel 2 no dibuja esa escritura desde el proceso de peticiones.
