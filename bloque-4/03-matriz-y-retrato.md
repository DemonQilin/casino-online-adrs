# Fase 3 — Matriz y retrato

**Proyecto:** Casino Andino, casino online regulado en Colombia
**Secciones de la plantilla:** 3 (Matriz táctica → restricción → estilo) y 4 (Retrato del sistema por ejes)
**Criterios de la rúbrica:**
- Matriz y deducción. Nivel "Logrado": "El estilo de cada eje se sigue de la matriz, y la combinación es coherente." Esta fase arma la matriz; la deducción del estilo de cada eje la cierra la fase 4.
- Retrato con presiones. Nivel "Logrado": "Tres frases, cada una con una presión concreta (ADR o cifra), y honestidad sobre las que no la tienen."

**Insumos:**
- `bloque-4/02-arqueologia.md` §2: las 17 restricciones (`RES-01` a `RES-17`), con su origen, eje y cifra.
- `bloque-4/01-punto-de-partida.md` §3 y §4: las cifras del sizing y el reparto en tres equipos [S51].
- `bloque-2/02-ficha-contexto.md` §1 y §6: volúmenes de depósitos y retiros [S7][S8], ritmo de cambio [S10][S11] y disponibilidad por función [S13].
- `bloque-3/02-linea-base.md` §3: las piezas que hoy intervienen en el saldo y en el retiro.
- Material de clase: matriz y mapa de estilos de la sesión 7 (`desarrollo/07-estilos-contraste.html`), hoja de módulos de la sesión 4 (`04-estilos-basada-en-servicios.html`), filtro de la sesión 5 (`05-estilos-microservicios.html`), ejemplo ReservaLab (`entrega/widget_entrega.html`) y plantilla §3 y §4.

**Qué fija esta fase:**
1. Qué estilo empuja cada restricción, o que no empuja ninguno.
2. El filtro de separación para cada pieza que alguien quiera desplegar aparte.
3. El retrato del sistema en tres frases, cada una con su presión.
4. Las frases que no tienen presión detrás.

Esta fase **no elige** el estilo de cada eje: lo hace la fase 4, que es el punto de control central del bloque. Aquí se dice qué empuja cada fila; allá se lee la matriz completa y se descarta el estilo tentador. Como en las fases anteriores, la matriz y el retrato no nombran tecnologías ni productos (plan, §8, decisión 2).

---

## 1. Cómo se lee la matriz

### 1.1 Columnas

Las de la matriz de la sesión 7: atributo de calidad → táctica → restricción que impone → estilo → eje. Se agrega al inicio el `RES-NN` de la fase 2, que es de donde sale cada fila.

| Columna | De dónde sale |
|---------|---------------|
| Atributo | El atributo dominante del escenario del ADR (`bloque-2/06-escenarios.md`): ESC-01 y ESC-05, Seguridad; ESC-02, Fiabilidad; ESC-03, Compatibilidad. ADR-05 no tiene escenario; su atributo es Eficiencia de desempeño (capacidad), que es lo que controla el tope. En las tres reglas del reglamento se anota el atributo que protegen |
| Táctica u origen | El `TAC-NN` o la Decision de la fase 2, §1.1; "reglamento" en RES-15 a RES-17 |
| Restricción | El texto de la fase 2, en corto |
| Estilo que empuja | El nombre del mapa de estilos de la sesión 7, o uno de los tres valores de §1.2 |
| Eje | El principal de la fase 2, §2.1 |

### 1.2 Vocabulario

**Estilos**, del mapa de la sesión 7: capas, hexagonal y limpia (código); monolito modular, basada en servicios y microservicios (despliegue); orientada a eventos (comunicación). **Patrones que acompañan:** capa anticorrupción, saga, outbox y estrangulamiento.

La regla del mapa: "Los estilos de ejes distintos se combinan; los del mismo eje compiten."

Además de un nombre del mapa, una fila puede decir:

| Valor | Cuándo | Precedente |
|-------|--------|------------|
| **No empuja estilo** | La restricción se cumple igual con cualquier organización | Tarea 3.1b del plan: "Una restricción que no empuje ningún estilo se dice así, no se fuerza" |
| **En contra de X** | La restricción no pide un estilo, pero hace caro uno | ReservaLab descarta microservicios con una restricción y una cifra |
| **Una forma concreta** | Ningún nombre del mapa describe lo que la regla obliga | ReservaLab: "Una base; un despliegue" (R3) y "Un proceso worker aparte" (R4) |

Para la comunicación se usa también el vocabulario de la sesión 6: **pregunta y espera** cuando se necesita la respuesta para continuar; **avisa** cuando algo ya pasó y a quien publica no le importa qué hacen los demás.

---

## 2. Matriz (tarea 3.1)

| RES | Atributo | Táctica u origen | Restricción que impone | Estilo que empuja | Eje |
|-----|----------|------------------|------------------------|-------------------|-----|
| RES-01 | Fiabilidad | TAC-01 Redundancia activa (ADR-02) | La respuesta al proveedor espera a que 2 de 3 servidores tengan la operación en disco | **Pregunta y espera** en el camino del saldo; **en contra de orientada a eventos** en ese camino | Comunicación |
| RES-02 | Fiabilidad | TAC-01 (ADR-02); C6 y C11 [F1] | El saldo sale de una libreta de solo agregar; nada cambia un saldo sin anotarlo ahí | **Un solo dueño del saldo, con sus datos propios.** No distingue entre estilos de despliegue: monolito modular y microservicios piden lo mismo | Datos |
| RES-03 | Fiabilidad | TAC-02 Latido y TAC-03 Reconfiguración (ADR-02) | El servidor de aplicación se reconecta al servidor de base elegido y da por sin efecto lo que estaba en curso | **No empuja estilo** | Despliegue |
| RES-04 | Fiabilidad | Decision de ADR-02 (copia al alterno) | El alterno recibe la copia leyendo la libreta; ninguna operación lo espera | **Orientada a eventos**: el saldo no conoce al alterno; el alterno lee lo que ya pasó | Comunicación |
| RES-05 | Compatibilidad | TAC-04 Transacciones (ADR-03); C6 y C11 [F1] | Registro de identificadores y saldo en la misma base y en el mismo paso indivisible | **Una base y un despliegue para el saldo.** **En contra de microservicios**: separarlos exigiría una saga en cada operación | Datos (y despliegue) |
| RES-06 | Compatibilidad | TAC-05 Validar entradas (ADR-03) | La decisión sobre una repetición se toma dentro de la transacción del saldo, no en la pieza del proveedor | **Hexagonal** en el saldo: la regla vive en el núcleo; el adaptador no decide | Código |
| RES-07 | Compatibilidad y Seguridad | TAC-06 Usar un intermediario (ADR-03 y ADR-04) | El saldo no conoce el protocolo de ningún proveedor; recibe siempre la petición común | **Capa anticorrupción** en cada pieza de proveedor, con un **puerto de entrada común** al saldo (hexagonal) | Código |
| RES-08 | Seguridad | TAC-07 Verificar integridad del mensaje (ADR-04) | Ninguna petición llega al saldo sin su firma verificada con el esquema y la clave de su proveedor | **Hexagonal**: la verificación ocurre en el adaptador de entrada, antes del núcleo | Código |
| RES-09 | Seguridad | Decision de ADR-04 (proveedores sin firma) | No se integra a un proveedor que no firme el contenido de cada petición | **No empuja estilo** | Comunicación |
| RES-10 | Seguridad | TAC-08 Informar a los actores (ADR-04 y ADR-03) | El rechazo deja un evento y responde; la agrupación y la alerta van aparte y su fallo no detiene el saldo | **Orientada a eventos**, con el consumidor en un **proceso aparte** | Comunicación (y despliegue) |
| RES-11 | Seguridad | TAC-09 Múltiples copias de datos (ADR-01) | El retiro se evalúa contra una copia propia de la lista; el proveedor de listas no está en su camino | **Copia local de un dato ajeno**, cargada fuera del camino del retiro, como la copia de entregas de FleetCore v5 | Comunicación (y datos) |
| RES-12 | Seguridad | TAC-10 Limitar la tasa de eventos (ADR-01) | La reconsulta recorre las cuentas a 50 por segundo como máximo [S42] | **Cola para controlar la demanda** (fila de la sesión 7: orientada a eventos, con broker o con tabla), atendida por un **proceso de fondo** | Datos |
| RES-13 | Eficiencia de desempeño | TAC-11 Limitar la tasa de eventos (ADR-05) | La admisión cuenta la tasa total que llega a la base, con tope en el 65 % del límite medido [S48] | **Un punto de admisión común** para todo el saldo. **En contra de** piezas que admiten por separado sin un conteo común | Despliegue |
| RES-14 | Eficiencia de desempeño | TAC-12 Priorizar eventos (ADR-05) | El punto que admite conoce el tipo de cada operación antes de que llegue a la base | **Hexagonal**: la admisión va después de la traducción a la petición común y antes del núcleo | Código |
| RES-15 | Seguridad | Reglamento: fallo cerrado (restricción fija 9) | Si la evaluación no está disponible, el retiro espera | **Pregunta y espera** en el retiro | Comunicación |
| RES-16 | Mantenibilidad (es lo que paga) | Reglamento: validación previa por el laboratorio (restricción fija 4) [F1] | Lo que se despliega junto con un elemento crítico se valida con él, de 2 a 4 semanas [S10] | **Basada en servicios, solo si** una parte no crítica necesita su propio ritmo de entrega. Con los filtros de §5, ninguna lo muestra con cifra | Despliegue |
| RES-17 | Seguridad (responsabilidad ante el regulador) | Reglamento: sistema de inspección con captura completa (restricción fija 3) [F1] | Ninguna operación confirmada queda sin reportar | **Outbox**, o lectura de la libreta, si el reporte es asíncrono. **No decide** si el reporte pregunta o avisa: eso queda para la fase 7 | Comunicación |

### 2.1 Por qué cada fila empuja lo que empuja

**RES-01.** La sesión 6 dice que se pregunta cuando se necesita la respuesta para continuar. El proveedor necesita saber si el descuento quedó firme antes de seguir con la jugada, y la respuesta solo es verdad cuando 2 de 3 la tienen en disco. Cuesta +~1 ms por operación [S40] y lleva la pérdida de lo confirmado de ~3.000 a 0 [S37][S6]. Un aviso en ese camino respondería antes de saber, que es justo lo que ADR-02 prohíbe.

**RES-02.** Un saldo que solo sale de la libreta tiene un dueño. Esa es la restricción "datos propios" que el mapa pone en el monolito modular ("solo se entra a un módulo por su API; datos propios") y en los microservicios ("datos propios; nada se comparte salvo por API"). Como los dos la piden, la fila no elige entre ellos; elige que haya un solo módulo que escriba en la libreta.

**RES-03.** Reconectarse al servidor elegido y descartar lo que no se confirmó es trabajo de la pieza que habla con la base. Lo tiene que hacer cualquier organización del código y cualquier forma de desplegar. No empuja nada.

**RES-04.** El alterno no tiene que responder nada para que la jugada siga. Es la regla de la orientada a eventos: "el productor no conoce a los interesados; nadie espera a nadie". El evento ya existe: cada operación confirmada queda escrita en la libreta en la misma transacción que cambia el saldo (RES-02). Lo que se cede está en ADR-02: de 3.000 a 15.000 operaciones en riesgo si se pierde el sitio completo [F43][S37].

**RES-05.** Si el registro de identificadores y el saldo vivieran en dos bases, cada operación tendría que coordinar dos escrituras. El mapa dice que la saga se usa "cuando una operación cruza datos de varios servicios", y la sesión 5 advierte que "si muchas operaciones comunes exigen saga, las fronteras entre servicios probablemente están mal". Aquí serían todas las operaciones: ~3.000/s [S6], con 0 abonos duplicados como medida, incluidos los ~90.000 reenvíos de un cambio de servidor [F24]. Es el R3 de ReservaLab con otra cifra.

**RES-06.** La pieza del proveedor no guarda memoria de repetidos; el núcleo sí. La regla de negocio ("misma clave con datos distintos se rechaza") queda del lado del núcleo, y el adaptador solo entrega la petición. Es la separación de la hexagonal: el dominio decide, la infraestructura traduce.

**RES-07.** Es la fila "Interoperabilidad → Capa anticorrupción → el modelo externo se traduce en la frontera y no entra" de la sesión 7. Cada proveedor trae su protocolo (L3 del Bloque 2) y la petición común es el puerto por el que entra al saldo. La cifra: un proveedor nuevo es 1 pieza nueva y 0 cambios en la interfaz de saldo, con 1 o 2 proveedores nuevos al año [S11].

**RES-08.** La firma se verifica con el esquema y la clave de cada proveedor, que son detalles del borde. El núcleo recibe una petición ya verificada (el campo "resultado de la verificación de origen" de la petición común, RES-07). La batería de falsificación pasa de ~67 % a 100 % con +0,05 ms [F36].

**RES-09.** Es una condición del contrato con el sistema externo. Se cumple igual con cualquier estilo; no empuja nada.

**RES-10.** El rechazo responde sin esperar a la alerta: avisa. La agrupación en ventanas de 1 minuto [S43] es un consumidor que no le responde nada al saldo, y si falla "los rechazos y el saldo siguen, sin alerta". Ese fallo aislado es la razón para que corra en un proceso aparte (fila de la sesión 7: "Microservicios, o un proceso aparte"). Si hace falta separarlo más, lo dice el filtro de §5.

**RES-11.** El retiro le pregunta a una copia propia, no al proveedor de listas. Es el mismo movimiento de la copia de entregas de FleetCore v5 ("no depender de Despacho"): la dependencia externa sale del camino. La carga de la lista nueva corre aparte y reemplaza a la anterior solo al terminar, en ≤ 1 min para 500 MB [S42]. No empuja un estilo de despliegue: la copia vive en la memoria del servidor de aplicación.

**RES-12.** La lista nueva crea 350.000 cuentas por revisar, y se atienden a 50 por segundo: 350.000 ÷ 50 = 7.000 s ≈ 1,9 h [S42]. Es la fila "Rendimiento → Cola para controlar la demanda → los picos esperan y se procesan al ritmo del consumidor" de la sesión 7. El ritmo existe porque la base es la misma del saldo: con el tope su uso pasa de 0,30 a 0,31, sin él llega a ~1,0 [F34][S36].

**RES-13.** "Hacia la base" es un conteo total (lectura del equipo en la fase 2). Si el saldo se repartiera entre piezas que admiten cada una por su lado, el tope de 6.500/s [S48] dejaría de ser un tope. La fila no pide un estilo; pide un solo punto donde se cuente.

**RES-14.** Para rechazar descuentos y dejar pasar abonos y reversiones, la admisión tiene que ver el tipo de operación, y el tipo solo es común después de la traducción (RES-07). Eso fija un orden dentro del código: pieza del proveedor → admisión → núcleo. En X1 decide sobre el 57 % de las jugadas rechazadas, 30,6 M en 2 h [S48].

**RES-15.** El retiro necesita la evaluación para continuar: pregunta y espera. Si no hay respuesta, el retiro no se paga.

**RES-16.** El laboratorio valida "todo cambio en elementos críticos" [F1], de 2 a 4 semanas [S10], y el equipo quiere entregar cada 2 semanas [S10]. Lo que se despliega junto con algo crítico hereda esa espera. La sesión 4 dice que la basada en servicios responde a "ritmos o requisitos de despliegue distintos". Empuja solo si existe una parte que no sea crítica y que tenga su propio ritmo con cifra; esa pregunta la responde §5, y el punto de control decidió qué cuenta como crítico (§11, decisión 1).

**RES-17.** La regla dice "sin huecos", no "sin esperar". Lo que obliga es que el reporte salga de un registro que no pierde operaciones confirmadas: el patrón outbox ("cuando un cambio y un evento deben ir juntos") o, lo que ya existe, la libreta escrita en la misma transacción que el saldo. Si el reporte pregunta o avisa lo decide el mapa de comunicación (fase 7, tarea 7.5).

---

## 3. La restricción decide, no el nombre (tarea 3.1b)

La matriz de la sesión 7 tiene sobre todo tácticas de modificabilidad; las del Bloque 3 son casi todas de fiabilidad y seguridad. En tres casos el nombre de la táctica llevaría al estilo equivocado.

| Caso | Lo que sugiere el nombre | Lo que impone la restricción | Por qué |
|------|--------------------------|------------------------------|---------|
| TAC-06 "Usar un intermediario" (RES-07) | La fila "Intermediario entre productor y consumidores → orientada a eventos" | Capa anticorrupción y puerto de entrada | El intermediario de la sesión 7 desacopla a quien publica de quien escucha, y nadie espera. TAC-06 traduce el protocolo de un proveedor que **sí espera** su respuesta (RES-01). Es una traducción en la frontera, no un aviso |
| TAC-10 y TAC-11 "Limitar la tasa de eventos" (RES-12 y RES-13) | Las dos, "Cola para controlar la demanda" | Solo RES-12 es una cola | En la reconsulta, lo que sobra espera y se atiende a 50/s. En la admisión, lo que sobra **se rechaza** (TAC-12): un descuento que esperara en una cola superaría los ~3 s tras los cuales el proveedor lo da por fallido [S14]. Misma táctica de catálogo, dos restricciones, dos empujes |
| La libreta de solo agregar (RES-02) | Que todo el sistema se comunique por eventos | Un solo dueño del saldo | La libreta es una regla de datos. Que otros la lean después (RES-04, RES-17) es lo que trae eventos, y solo en esas interacciones |

**Las que no empujan:** RES-03 (la reconexión la hace cualquier organización) y RES-09 (es el contrato con el proveedor). Se dejan en la matriz porque son reglas reales que el C4 y el código deben cumplir, no porque empujen algo.

---

## 4. Lectura por eje

Insumo para la fase 4. Aquí se juntan los empujes; no se elige.

| Eje | Qué empuja | Filas | ¿Compiten? |
|-----|------------|-------|------------|
| Código | Hexagonal en el saldo | RES-06, RES-08, RES-14 | No. La capa anticorrupción es un patrón y se combina con la hexagonal: la pieza de cada proveedor es el adaptador de entrada |
| | Capa anticorrupción en cada proveedor | RES-07 | |
| | Nada para cuenta y cumplimiento | — | Ninguna fila habla de cómo se organiza por dentro (§7) |
| Despliegue | Una base y un despliegue para el saldo | RES-05, RES-13 | Solo si una parte no crítica tuviera ritmo propio con cifra: entonces RES-16 empujaría a separarla, y competiría con un solo despliegue. La única no crítica, la agrupación de alertas, no tiene esa cifra (§11) |
| | Procesos aparte para lo que corre fuera del camino | RES-04, RES-10, RES-12 | |
| | Basada en servicios, condicionada | RES-16 | |
| | En contra de microservicios | RES-05, RES-13 | |
| | No empuja | RES-03 | |
| Comunicación | Pregunta y espera en el camino del saldo y del retiro | RES-01, RES-15 | No: aplican a interacciones distintas. Es la misma combinación de FleetCore v5: "avisa con eventos; pregunta donde necesita la respuesta ya" |
| | Orientada a eventos fuera del camino | RES-04, RES-10 | |
| | Cola con ritmo propio | RES-12 | |
| | Copia local de un dato ajeno | RES-11 | |
| | Outbox o lectura de la libreta, dirección abierta | RES-17 | |
| | No empuja | RES-09 | |
| Datos | Un solo dueño del saldo; una base con el registro de identificadores | RES-02, RES-05 | No. RES-12 existe porque la base es compartida, y la acepta |

**Lo que se ve:** ninguna fila empuja microservicios y dos empujan en contra. El único empuje a separar despliegues es RES-16, y depende de una cifra de ritmo que la fase 2 no trae. La comunicación tiene dos respuestas, una para el camino crítico y otra para lo que llega después, y la libreta es la que une las dos: es lo que el saldo escribe al confirmar y lo que el alterno, la inspección y la reconsulta leen después.

---

## 5. Filtros por pieza (tarea 3.2)

### 5.1 Módulos (hoja de la sesión 4)

La sesión 4 define un módulo como "un área del negocio, no una capa técnica", con una API pública, un interior oculto y datos que solo él escribe. Los módulos siguen las tres fuentes de cambio del reparto en equipos [S51].

| Módulo | Organización interna | Qué ofrece en su API | Datos que solo él escribe | Equipo [S51] |
|--------|----------------------|----------------------|---------------------------|--------------|
| Saldo e integraciones | Núcleo con la regla de repetidos (RES-06) y la admisión (RES-13, RES-14); una pieza por proveedor que traduce y verifica (RES-07, RES-08) | Aplicar una operación de saldo (petición común); consultar el saldo | La libreta de operaciones (RES-02) y el registro de identificadores (RES-05) | Saldo e integraciones |
| Cuenta y cumplimiento | Sin presión que la fije (§7) | Registrar una cuenta, depositar, solicitar y evaluar un retiro | Cuentas, perfiles de riesgo, marcas de listas, depósitos y retiros; la lista vigente en memoria (RES-11). Lo que cambia el saldo lo pide a la API de saldo (RES-02) | Cuenta y cumplimiento |
| Copia y reporte | Lee la libreta desde la última operación copiada | Nada: consume | Hasta dónde copió al alterno y hasta dónde reportó a la inspección | Plataforma, operación y seguridad |
| Alertas de seguridad | Agrupa rechazos por origen en ventanas de 1 min [S43] | Nada: consume | Las ventanas de agrupación y las alertas emitidas | Plataforma, operación y seguridad |

**¿Hay partes con ritmos o requisitos de despliegue distintos?**

| Fuente de cambio | Cifra | ¿Toca un elemento crítico? |
|------------------|-------|----------------------------|
| Proveedores nuevos | 1 o 2 al año [S11] | Sí: la integración se recertifica (L3 del Bloque 2) |
| Cambios del reglamento | 3 o 4 al año (ficha, "Cambio") | Sí: retiros, listas y reporte al regulador |
| Juegos nuevos | ~20 al mes [S11] | Llegan por las piezas de proveedores ya integrados; el caso no dice que cada juego cambie código del operador |
| Reglas de alerta | Sin cifra | No (§11, decisión 1) |
| Disponibilidad | 99,9 % para juego y saldo; 99,5 % para registro y depósitos [S13] | — |

**Respuesta:** ritmos distintos con cifra, no. Los dos cambios que tienen cifra (proveedores y reglamento) tocan elementos críticos y pasan por el laboratorio, así que esperan lo mismo. Hay **requisitos** distintos de disponibilidad [S13], pero el más bajo se cumple estando junto con el más alto: desplegado con el saldo, el registro recibe 99,9 % ≥ 99,5 %. El riesgo es el contrario, que un fallo de cuenta tumbe el saldo, y el caso no tiene una cifra ni un incidente que lo muestre.

### 5.2 Filtro de separación (hoja de la sesión 5)

Una fila por cada pieza que alguien podría querer desplegar aparte. "Ninguna es una respuesta válida y es la más común" (sesión 5). Advertencia de la fase 1, §4.4: si el filtro pide una cifra que el caso no da, la respuesta es "no separa".

| Pieza | Carga distinta, con cifra | ¿Su fallo debe aislarse? | ¿Transacciones con otras partes? | Equipo dueño [S51] | ¿Elemento crítico? (RES-16) | Veredicto |
|-------|---------------------------|--------------------------|----------------------------------|--------------------|-----------------------------|-----------|
| Piezas de proveedor | No: por ellas pasan las mismas ~3.000 operaciones/s del saldo [S6] | En parte: un proveedor que falla no debería frenar a los otros; sin cifra de incidente | No: traducen y verifican antes de la transacción | Saldo e integraciones, el mismo del saldo | Sí | **Módulo**, dentro del saldo. La fase 2 (§3) ya mostró que ejecutarlas en el mismo proceso es costeo, no regla: un salto de red cabría en ~43 ms de 250 ms [S14], pero nada lo pide |
| Admisión | No: es la puerta de las mismas operaciones | No | Lee el conteo común (RES-13) | Saldo e integraciones | Sí | **Módulo**, dentro del saldo. Separarla por piezas rompería el conteo total |
| Cuenta y cumplimiento frente a saldo | Sí: 12.000 depósitos y ~3.000 retiros al día [S7][S8] son ≈ 0,14 + 0,035 = 0,17/s, unas 17.000 veces menos que el saldo en el pico | Sin cifra (§5.1) | **Sí**: cada depósito y cada retiro cambian el saldo, y el saldo solo cambia en la libreta (RES-02) | Cuenta y cumplimiento, distinto del saldo | Sí | **Módulo.** La carga distinta no ayuda: el siguiente cuello es la base única, no el servidor de aplicación (fase 1, §3). Separar obligaría a coordinar cuenta y saldo en cada retiro |
| Carga de la lista nueva (TAC-09) | No aplica | No: si falla, sigue la lista anterior | No | Cuenta y cumplimiento | Sí | **No se puede separar**: la lista vive en la memoria del servidor de aplicación que evalúa el retiro (RES-11) |
| Reconsulta (TAC-10) | Sí: 50 cuentas/s [S42] frente a 3.000 operaciones/s | No: si se atrasa, los retiros se siguen evaluando contra la lista nueva (RES-11) | No con el saldo; escribe marcas en la misma base (RES-12) | Cuenta y cumplimiento | Sí | **Proceso de fondo del mismo despliegue.** Ya corre fuera de la solicitud (cola de RES-12); no tiene ritmo de entrega propio |
| Copia al alterno y extracción para la inspección | No: leen las mismas ~3.000 operaciones/s de la libreta | **Sí**: ninguna operación de saldo puede esperarlas (RES-04) | No: solo leen | Plataforma, operación y seguridad | Sí: el alterno tiene la misma certificación (E1, E5 [F1]) y la inspección es un reporte al regulador | **Proceso de fondo del mismo despliegue**, como en la línea base (`bloque-3/02-linea-base.md` §3.1, pasos 7 y 8). Su fallo queda fuera del camino porque no pregunta nada al saldo |
| Agrupación de alertas (TAC-08) | Sí, menor: los rechazos, del orden de 240 indebidos al día [S27] sobre ~24 M de operaciones, más los ataques | **Sí**: si falla, el saldo sigue (RES-10) | No | Plataforma, operación y seguridad, distinto del saldo | No (§11, decisión 1) | **Proceso aparte del mismo despliegue** (§11, decisión 2) |

**Lectura del filtro:** ninguna pieza pasa el filtro de microservicios. La que más se acerca es la agrupación de alertas: es la única con otro equipo dueño, un fallo que debe aislarse y, si no es crítica, una razón regulatoria para no esperar al laboratorio. Le falta la cifra que la sesión 4 pide para separar despliegues: cuántas veces cambian las reglas de alerta.

---

## 6. Retrato del sistema (tarea 3.3)

Tres frases, una por eje, como pide la plantilla. No repiten el nombre del estilo (plan, §5): describen lo que hace el sistema.

**Código.** Nuestro sistema organiza el código **en módulos por área del negocio, y el saldo alrededor de un núcleo que no conoce a ningún proveedor: cada proveedor entra por una pieza propia que traduce su protocolo a una petición común y verifica su firma, y del lado del núcleo quedan la admisión y la decisión sobre las peticiones repetidas.**
- Presión que lo justifica: RES-07 (un proveedor nuevo es 1 pieza nueva y 0 cambios en la interfaz de saldo, con 1 o 2 al año [S11]); RES-08 (batería de falsificación de ~67 % a 100 % [F36]); RES-06 y RES-14 (la regla de repetidos y la del tope necesitan el núcleo y la petición común); los módulos siguen las tres fuentes de cambio del reparto en equipos [S51] y el dueño único del saldo (RES-02).

**Despliegue.** Nuestro sistema se despliega como **una sola aplicación sobre una base para el saldo y el registro de identificadores, con procesos de fondo del mismo despliegue para la copia al alterno y el reporte a la inspección, la reconsulta de listas y la agrupación de alertas.**
- Presión que lo justifica: RES-05 (identificadores y saldo en el mismo paso, 0 abonos duplicados con ~3.000 operaciones/s [S6]); RES-13 (un conteo total para el tope de 6.500/s [S48]); RES-04, RES-10 y RES-12 (lo que corre fuera del camino no hace esperar al saldo); y el filtro de §5.2, donde ninguna pieza muestra con cifra una carga, un ritmo o un equipo que pida un despliegue aparte. La confirman las decisiones 1 y 2 del punto de control (§11).

**Comunicación.** Nuestro sistema se comunica **preguntando y esperando en el camino del saldo y del retiro, y avisando a quienes llegan después: el alterno, la inspección y la agrupación de alertas leen lo que ya pasó y nunca hacen esperar una jugada.**
- Presión que lo justifica: RES-01 (la respuesta espera a 2 de 3 en disco, +~1 ms [S40], pérdida de ~3.000 a 0 [S37][S6]); RES-15 (fallo cerrado en los retiros); RES-04 (el alterno lee la libreta, fuera del camino); RES-10 (alerta en ≤ 1 min [S43] sin detener el rechazo).

---

## 7. Frases sin presión (tarea 3.4)

**¿Alguna frase no tiene una presión detrás?** Sí, dos partes.

| Parte | Por qué no tiene presión | Por qué se conserva |
|-------|--------------------------|---------------------|
| La organización interna de cuenta y cumplimiento | Ninguna restricción dice cómo se organiza por dentro. La frase del código solo habla del saldo | Es lo honesto, como el catálogo de equipos de ReservaLab, que queda sin organización propia porque es un registro simple. Lo que sí tiene presión es su borde: pide los cambios de saldo a la API del saldo (RES-02) y evalúa retiros contra la copia propia (RES-11, RES-15) |
| Que la inspección "avisa" | RES-17 obliga a no dejar huecos, no a no esperar | Se conserva porque la línea base ya extrae para la inspección después de responder (`bloque-3/02-linea-base.md` §3.1, paso 8), y meterla en el camino del saldo gastaría tiempo de los 250 ms [S14] sin que ninguna regla lo pida. La fase 7 (tarea 7.5) la confirma o la cambia con la regla de la sesión 6 |

---

## 8. Correspondencia con la plantilla

La plantilla pide la matriz en la forma `R# | atributo de calidad: | táctica: | estilo que empuja: | eje:`, con la numeración de la fase 2, §6 (RES-01 → R1 … RES-17 → R17). Ejemplo de la primera línea:

`R1 | atributo de calidad: Fiabilidad | táctica: Redundancia activa (TAC-01, ADR-02) | estilo que empuja: pregunta y espera en el camino del saldo; en contra de orientada a eventos ahí | eje: comunicación`

La transcripción completa se hace en la fase 11, desde la tabla de §2. El retrato (§6) y la respuesta de §7 se transcriben tal cual a la sección 4 de la plantilla.

---

## 9. Lo que queda para otras fases

| Qué | Dónde | Por qué allá |
|-----|-------|--------------|
| Estilo de cada eje y su combinación; estilo tentador y su umbral | Fase 4 | Es la decisión central del bloque; aquí solo se juntan los empujes (§4) |
| Separar cuenta y cumplimiento del saldo, o la agrupación de alertas, si aparece una cifra | Fases 4 y 8 | Es la candidata al umbral "para separar más" del ADR de estilo |
| Restricciones del framework | Fase 5, tarea 5.0 | Se revisa si cambian alguna fila de §2 |
| Si el reporte a la inspección pregunta o avisa (RES-17) | Fase 7, tarea 7.5 | Regla de la sesión 6 |
| Cómo no pierden, cómo toleran duplicados y qué hacen con lo que falla siempre la copia, el reporte, la reconsulta y las alertas | Fase 7, tarea 7.6 | Toda asincronía lleva sus tres garantías (principio 8 del plan) |

---

## 10. Verificación de la fase

| Comprobación | Estado |
|--------------|--------|
| Cada fila de la matriz sale de una `RES-NN` | ✔ 17 filas, RES-01 a RES-17, con el origen y el eje de la fase 2 |
| Cada estilo es del mapa de la sesión 7 o uno de los tres valores de §1.2 | ✔ Hexagonal, capa anticorrupción, orientada a eventos, basada en servicios, outbox; "no empuja" en RES-03 y RES-09; formas concretas en RES-02, RES-05, RES-11 y RES-13 |
| Ninguna fila se forzó (tarea 3.1b) | ✔ §3: TAC-06, TAC-10 y TAC-11, y la libreta |
| Cada pieza que se podría separar pasó el filtro | ✔ §5.2: siete piezas, todas con las cinco preguntas de las sesiones 4 y 5 |
| Cada frase del retrato cita RES, ADR o cifra | ✔ §6 |
| Las frases sin presión están dichas | ✔ §7: dos |
| La fase no elige el estilo de cada eje | ✔ §4 junta los empujes y deja la elección a la fase 4 |
| Cada cifra coincide con los bloques anteriores y lleva marca | ✔ +~1 ms [S40]; ~3.000 a 0 [S37][S6]; ~90.000 [F24]; 3.000 a 15.000 [F43][S37]; 1 o 2 al año y ~20 al mes [S11]; 67 % a 100 % [F36]; ≤ 1 min [S43]; 240 al día [S27]; ≤ 1 min y 500 MB, 50 cuentas/s [S42]; 0,30 a 0,31 y ~1,0 [F34][S36]; 6.500/s y 57 %, 30,6 M [S48]; 2 a 4 semanas y cada 2 semanas [S10]; 99,9 % y 99,5 % [S13]; 12.000 depósitos [S7]; ~3.000 retiros [S8]; ~43 ms de 250 ms [S14]; ~3 s del proveedor [S14]. Los 3 o 4 cambios del reglamento al año vienen de la ficha ("Cambio"), igual que en la fase 2 |
| Las cuentas cuadran | ✔ 350.000 ÷ 50 = 7.000 s ≈ 1,9 h; 12.000 ÷ 86.400 ≈ 0,14/s; 3.000 ÷ 86.400 ≈ 0,035/s; 3.000 ÷ 0,17 ≈ 17.000; 99,9 % ≥ 99,5 % |
| Sin cifras nuevas | ✔ La última sigue siendo S51 |
| Ninguna tecnología ni marca | ✔ Se habla de servidores, base, libreta, piezas y procesos. FleetCore y ReservaLab son los casos de clase |
| Ningún archivo del Bloque 2, del Bloque 3 ni de las fases 1 y 2 se tocó | ✔ |

---

## 11. Punto de control (cerrado el 27 de noviembre de 2026)

**Decisiones del equipo:** se aprueban las propuestas. Las variantes quedan registradas.

| # | Decisión | Aprobado | Variante |
|---|----------|----------|----------|
| 1 | Qué cuenta como elemento crítico para RES-16 | **Es crítico** todo lo que toca el saldo, los retiros, el reporte al regulador y la integración con los proveedores. **No es crítica la agrupación de alertas**: no cambia dinero ni reporta al regulador; solo avisa al equipo de seguridad | Todo es crítico: RES-16 no empujaría ninguna separación y la agrupación de alertas heredaría la validación del laboratorio en cada cambio |
| 2 | Veredicto de la agrupación de alertas | **Proceso aparte del mismo despliegue.** Aísla el fallo (RES-10) sin un despliegue más que operar; sin una cifra de cuántas veces cambian sus reglas, no se separa (fase 1, §4.4). Lo que se cede a conciencia: cada cambio de sus reglas espera de 2 a 4 semanas [S10] por salir con la aplicación | Despliegue aparte, con su propio ritmo y sin laboratorio. Exigiría una cifra nueva (`S52`: cambios de reglas de alerta al mes) y un despliegue más para un equipo de 4 personas [S51]. Queda como candidata al umbral "para separar más" del ADR de estilo (fase 8) |
| 3 | Validación | **Validados** la matriz (§2), los filtros (§5) y el retrato (§6), con las dos frases sin presión de §7 | — |

La fase 4 (estilo deducido y alternativa descartada) puede arrancar.

---

## 12. Cambio posterior al punto de control (27 de noviembre de 2026)

**Qué cambia.** La matriz recibe las dos filas de las restricciones del framework (`bloque-4/02-arqueologia.md` §10), nacidas en `bloque-4/05-modelo-c4.md` §2. El texto aprobado de esta fase no se toca.

| RES | Atributo | Táctica u origen | Restricción que impone | Estilo que empuja | Eje |
|-----|----------|------------------|------------------------|-------------------|-----|
| RES-18 | Mantenibilidad (modularidad) | Framework: inyección sin fronteras | Las fronteras de módulo y de anillo se verifican con una prueba, no con carpetas | **No cambia el estilo**: es lo que vuelve verificable al monolito modular y a la hexagonal (fase 7, tarea 7.2) | Código |
| RES-19 | Compatibilidad | Framework: transacción por intermediario | El paso indivisible se abre de forma explícita en el adaptador, detrás de un puerto | **Hexagonal**: la transacción es infraestructura y queda fuera del núcleo | Código |

**Lectura.** Ninguna de las dos cambia el estilo de un eje, la combinación de la fase 4 ni el retrato (§6). En la lectura por eje (§4), RES-19 se suma a las filas que empujan hexagonal en el saldo, y RES-18 no empuja estilo: obliga a verificar el que ya existe.

**Archivos tocados:** `bloque-4/03-matriz-y-retrato.md` (esta sección), `bloque-4/02-arqueologia.md` §10 y `bloque-4/05-modelo-c4.md` §2 y §8.

---

## 13. Cambio posterior al punto de control (27 de noviembre de 2026)

**Qué cambia.** La matriz recibe la fila de RES-20 (`bloque-4/02-arqueologia.md` §11), nacida en `bloque-4/06-diagrama-dinamico.md` §5.2. El texto aprobado de esta fase no se toca.

| RES | Atributo | Táctica u origen | Restricción que impone | Estilo que empuja | Eje |
|-----|----------|------------------|------------------------|-------------------|-----|
| RES-20 | Fiabilidad | Tecnología: confirmación visible tras cancelar la espera | La aplicación no cancela la espera de la confirmación en 2 de 3 | **Hexagonal**: la regla vive en el adaptador de salida, y el núcleo no sabe que existe | Código |

**Lectura.** No cambia el estilo de ningún eje, la combinación de la fase 4 ni el retrato (§6). En la lectura por eje (§4), RES-20 se suma a las filas que empujan hexagonal en el saldo.

**Archivos tocados:** `bloque-4/03-matriz-y-retrato.md` (esta sección), `bloque-4/02-arqueologia.md` §11, `bloque-4/05-modelo-c4.md` §13 y `bloque-4/06-diagrama-dinamico.md` §5 y §9.

---

## 14. Cambio posterior al punto de control (27 de noviembre de 2026)

**Qué cambia.** La matriz recibe la fila de RES-21 (`bloque-4/02-arqueologia.md` §12), nacida en `bloque-4/07-codigo-datos-comunicacion.md` §6.3. El texto aprobado de esta fase no se toca.

| RES | Atributo | Táctica u origen | Restricción que impone | Estilo que empuja | Eje |
|-----|----------|------------------|------------------------|-------------------|-----|
| RES-21 | Fiabilidad | Tecnología: números de la libreta que se confirman fuera de orden | La copia y el reporte leen solo transacciones terminadas y avanzan en el orden de la transacción que escribió | **Orientada a eventos, modelo log**: cada consumidor con su posición sobre un registro de solo agregar | Comunicación |

**Lectura.** No cambia el estilo de ningún eje, la combinación de la fase 4 ni el retrato (§6). En la lectura por eje (§4), RES-21 se suma a "Orientada a eventos fuera del camino" (RES-04, RES-10).

**La dirección que RES-17 dejaba abierta.** La lectura por eje (§4) dejó RES-17 en "Outbox o lectura de la libreta, dirección abierta". La fase 7 (§6.2) la cerró: **lectura de la libreta**. El outbox agregaría una escritura y una marca por operación en el siguiente cuello, mientras que leer la libreta ya está pagado en el límite de la base (S36). La inspección queda como aviso respecto a la jugada, y el proceso de reporte espera el acuse del capturador para avanzar (fase 7, §5.1), que es lo que §7 pedía confirmar.

**Archivos tocados:** `bloque-4/03-matriz-y-retrato.md` (esta sección), `bloque-4/02-arqueologia.md` §12, `bloque-4/05-modelo-c4.md` §14, `bloque-4/06-diagrama-dinamico.md` §11 y `bloque-4/07-codigo-datos-comunicacion.md` §6.3 y §11.
