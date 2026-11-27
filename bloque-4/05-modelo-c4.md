# Fase 5 — Modelo C4

**Proyecto:** Casino Andino, casino online regulado en Colombia
**Secciones de la plantilla:** 6 (C4 nivel 1), 7 (C4 nivel 2) y 8 (C4 nivel 3)
**Criterios de la rúbrica:**
- C4 niveles 1 y 2. Nivel "Logrado": "Completos, bien formados y cada contenedor y flecha importante con su ADR o restricción."
- C4 nivel 3 y código. Nivel "Logrado": "El nivel 3 muestra la organización deducida, coincide con las carpetas y la regla se verifica con una herramienta o prueba." Esta fase dibuja el nivel 3 y elige la herramienta; las carpetas y la verificación las cierra la fase 7.

**Insumos:**
- `bloque-4/04-estilo-deducido.md` §2 y §3: el estilo de cada eje y la combinación.
- `bloque-4/03-matriz-y-retrato.md` §2, §5 y §6: la matriz, los módulos y el filtro de separación, y el retrato.
- `bloque-4/02-arqueologia.md` §2: las restricciones `RES-01` a `RES-17`.
- `bloque-4/01-punto-de-partida.md` §3 y §4: las cifras del sizing y los tres equipos [S51].
- `bloque-3/06-adrs.md`: las Decision de ADR-01 a ADR-04; `bloque-3/correcciones-feedback/02-limite-de-la-base.md` §5: la de ADR-05.
- `bloque-3/02-linea-base.md` §3 y `bloque-2/02-ficha-contexto.md` §2: actores, sistemas externos y lo que cruza cada relación.
- Material de clase: plantilla §6 a §8; ejemplo ReservaLab (`entrega/widget_entrega.html`, niveles 1 a 3); hoja del C4 de la sesión 4 (`desarrollo/04-estilos-basada-en-servicios.html`); pestaña de herramientas de la sesión 1 (`desarrollo/01-estilos.html`).

**Qué fija esta fase:**
1. La tecnología de cada contenedor y almacén, con el mecanismo que garantiza y su fuente (tarea 5.0).
2. Las restricciones que impone el framework, como `RES-18` y `RES-19` (tarea 5.0).
3. Los niveles 1, 2 y 3 del C4, cada uno en Mermaid con su tabla de trazabilidad (tareas 5.1 a 5.4).
4. El chequeo contra las señales del material (tarea 5.5).

**Dónde se nombran productos.** Solo en el campo tecnología de las cajas del nivel 2 y del nivel 3, y en la tabla de §1, siempre con el mecanismo que garantizan (plan, §8, decisión 2). Las restricciones nuevas de §2 describen la regla sin nombrar el producto, como las de la fase 2.

---

## 1. Tecnologías (tarea 5.0)

### 1.1 Criterio

Cada tecnología responde a una restricción o a un ADR y dice qué mecanismo aporta. Se prefieren las que el Bloque 3 ya midió: la base de la prueba de referencia [F34][F35] y el consenso por mayoría [F40]. Cambiar de base no es neutro: el límite de ~10.000 operaciones de saldo/s, el margen de 3,3 y el tope de 6.500/s de ADR-05 salen de F34. Si la base fuera otra, toda la cadena del sizing quedaría sin fuente.

### 1.2 Tabla

| Pieza | Tecnología | Mecanismo que garantiza | Restricción o ADR | Fuente |
|-------|-----------|--------------------------|-------------------|--------|
| Base del saldo | **PostgreSQL** en 3 servidores de 16 núcleos, 128 GB y disco local [S32] | Es la base que midió la prueba de referencia, con la misma carga tipo TPC-B (actualiza saldos y agrega una fila al historial) | ADR-02, ADR-03, RES-02, RES-05 | [F34][F35] |
| Confirmación en 2 de 3 | Replicación síncrona en quórum: `synchronous_standby_names = 'ANY 1 (las dos réplicas)'` con `synchronous_commit = on` | La confirmación espera a que al menos una de las dos réplicas tenga el registro "en durable storage": con el servidor que atiende, 2 de 3 en disco | RES-01 | [F46] |
| Elección del servidor que atiende | **Patroni** en modo síncrono por quórum, sobre **etcd** en los mismos 3 servidores | etcd guarda quién atiende con un consenso por mayoría con líder; Patroni "no promueve una réplica a menos que esté seguro de que contiene todas las transacciones" confirmadas | ADR-02 (TAC-02, TAC-03), RES-03 | [F40][F47][F48] |
| Reconexión al elegido | **Controlador JDBC de PostgreSQL** con los 3 servidores en la dirección y `targetServerType=primary` | Prueba los servidores en orden y solo se queda con el que acepta escrituras. El grupo de conexiones abre conexiones nuevas tras la caída; las transacciones sin confirmar se pierden y el proveedor las reenvía (ADR-03 las vuelve inofensivas) | RES-03 | [F49] |
| Aplicación y sus procesos | **Java 21** con **Spring Boot** y **Spring Modulith** | Criterio propio (§1.3). Spring Modulith toma cada paquete directo del paquete principal como un módulo y su `verify()` rechaza ciclos entre módulos y cualquier referencia a un paquete interno de otro módulo | RES-02, RES-18 (y la regla de dependencias, fase 7) | [F50] |
| Persistencia del saldo | JDBC en el adaptador de salida, con la transacción abierta de forma explícita | El núcleo no lleva anotaciones de persistencia; el adaptador abre y cierra el paso indivisible | RES-05, RES-19 | [F51] |
| Lista vigente | Archivo en el disco local del servidor de aplicación, cargado en la memoria de los procesos que la usan | La lista nueva se descarga y se carga aparte; reemplaza a la anterior solo al terminar, en ≤ 1 min para 500 MB [S42] | RES-11 | [S42] |
| Registro de rechazos | Archivo de solo agregar en el disco local del servidor de aplicación | El rechazo escribe una línea y responde; el proceso de alertas lo lee aparte. No consume la base, que es el siguiente cuello (§4.4) | RES-10 | — |
| Intermediario de mensajes | **Ninguno** | Ninguna restricción lo pide. La copia, el reporte y las alertas leen lo que ya está escrito (la libreta y el registro de rechazos). La fase 7 (tarea 7.6) lo confirma o lo cambia con el contraste de la sesión 7 | Principio 4 del plan | — |

### 1.3 El lenguaje y el framework

No tienen fuente en el Bloque 3; se eligen con tres criterios propios:

| Criterio | Java 21 + Spring Boot + Spring Modulith |
|----------|----------------------------------------|
| Verificar la regla de dependencias con una herramienta (rúbrica "C4 nivel 3 y código") | Spring Modulith verifica las fronteras de módulo [F50] y ArchUnit las de los anillos; los dos los cita la pestaña de herramientas de la sesión 1 ("Spring Modulith y ArchUnit permiten escribir esas reglas como pruebas") |
| Transacciones explícitas sobre PostgreSQL, que exigen RES-05 y RES-19 | El controlador JDBC [F49] y la transacción programática de Spring [F51] |
| Un solo lenguaje para los cuatro procesos de la misma imagen | El proceso se elige al arrancar, con un perfil de configuración; la imagen es la misma |

Las variantes están en el punto de control (§12, decisión 1).

### 1.4 Hallazgo: el tiempo de elección de Patroni

ADR-02 dice: "Detectaremos la caída del servidor que atiende con una señal de vida entre los tres, con un intervalo aleatorio de 150 a 300 ms (TAC-02)". Con Patroni, esa cifra no se cumple tal cual:

| Qué | Cifra | Fuente |
|-----|-------|--------|
| Intervalo de elección del consenso de [F40] | 150–300 ms | [F40] |
| Intervalo de elección de etcd por omisión | 1.000 ms, con latido de 100 ms | [F48] |
| Plazo del candado de Patroni ("el tiempo antes de iniciar la conmutación automática") | 30 s por omisión, 20 s como mínimo | [F47] |
| Regla de Patroni para sus tiempos | `loop_wait + 2 × retry_timeout ≤ ttl` | [F47] |

La caída del servidor de base no la declara la señal de vida de etcd, sino el vencimiento del candado de Patroni. Con la configuración que se propone como supuesto nuevo (**S52**: `ttl` 20 s, `loop_wait` 5 s, `retry_timeout` 7 s; 5 + 2 × 7 = 19 ≤ 20), el peor caso es:

20 s (vence el candado) + 5 s (las réplicas lo notan en su siguiente vuelta) + ~3 s (promoción y conexión nueva) ≈ **28 s ≤ 30 s [S40]**.

**Qué se cumple y qué no.** Se cumple la medida: el servidor de aplicación vuelve a atender en ≤ 30 s y no se pierde nada confirmado (Patroni no promueve a quien no tiene la libreta completa [F47]). Las ~90.000 operaciones que se revierten o reenvían en un cambio de servidor [F24] se calcularon con 30 s, así que no cambian. No se cumple el mecanismo literal de TAC-02: la detección pasa de 0,3 s a ~25 s, y el "amplio margen" que S40 daba para reconectar se reduce a ~2 s.

ADR-02 no se reescribe. La fase 8 (tarea 8.6) le agrega una nota fechada con este hallazgo; la alternativa está en §12, decisión 3.

### 1.5 Cifras y fuentes nuevas

| ID | Contenido | Razón o enlace |
|----|-----------|----------------|
| S52 | Patroni con `ttl` = 20 s, `loop_wait` = 5 s y `retry_timeout` = 7 s; promoción de la réplica y conexión nueva en ~3 s; peor caso ≈ 28 s | El `ttl` mínimo que permite Patroni [F47], para quedar dentro de los ≤ 30 s de S40; `loop_wait` y `retry_timeout` son los mayores que cumplen la regla de F47 sin bajar el `ttl` (con `loop_wait` de 5 s, `retry_timeout` puede ser 7 s). Los ~3 s son supuesto: promover una réplica que ya tiene la libreta y abrir conexiones nuevas toma segundos, no decenas. Agregado el 27 de noviembre de 2026 |
| F46 | PostgreSQL, documentación, "Replication" (`synchronous_standby_names`) y "Synchronous Replication". https://www.postgresql.org/docs/current/runtime-config-replication.html · https://www.postgresql.org/docs/current/warm-standby.html#SYNCHRONOUS-REPLICATION | `ANY num_sync` "specifies a quorum-based synchronous replication"; con `on`, la confirmación espera a que la réplica tenga el registro "to durable storage" |
| F47 | Patroni, documentación, "Dynamic Configuration Settings" y "Replication modes". https://patroni.readthedocs.io/en/latest/dynamic_configuration.html · https://patroni.readthedocs.io/en/latest/replication_modes.html | `ttl` 30 s por omisión y 20 s como mínimo; `loop_wait` 10 s (mínimo 1); `retry_timeout` 10 s (mínimo 3); regla `loop_wait + 2*retry_timeout <= ttl`; modo síncrono `on` o `quorum`; no promueve una réplica sin todas las transacciones confirmadas |
| F48 | etcd, documentación v3.5, "Tuning". https://etcd.io/docs/v3.5/tuning/ | Consenso distribuido con latido de 100 ms y elección de 1.000 ms por omisión |
| F49 | Controlador JDBC de PostgreSQL, documentación, "Connection Fail-over". https://jdbc.postgresql.org/documentation/use/ | Varios servidores separados por comas; `targetServerType=primary` distingue al primario "by observing if the server allows writes" |
| F50 | Spring Modulith, documentación, "Fundamentals" y "Verifying Application Module Structure". https://docs.spring.io/spring-modulith/reference/fundamentals.html · https://docs.spring.io/spring-modulith/reference/verification.html | Cada subpaquete directo del paquete principal es un módulo; `verify()` exige que no haya ciclos entre módulos y que solo se usen sus paquetes de API |
| F51 | Spring Framework, documentación, "Using @Transactional". https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html | "In proxy mode (which is the default), only external method calls coming in through the proxy are intercepted" |

**Sobre S52.** Las fases 3 (§11) y 4 (§6) mencionaban un posible `S52` para los cambios de reglas de alerta. Era una variante, no una cifra registrada. Si la fase 8 la necesita, recibe el siguiente número libre.

---

## 2. Restricciones del framework (tarea 5.0)

La hoja de la sesión 1 pide "al menos una que les haya impuesto el framework". Entran dos, con origen "framework" y la forma de la fase 2. Describen la regla sin nombrar el producto; el producto está en §1.2.

**RES-18**
- Viene de: framework (§1.2, aplicación). La pestaña de herramientas de la sesión 1 lo dice así: "el contenedor de inyección permite que cualquier componente dependa de cualquier otro" y "por defecto, nada verifica qué paquete puede usar a cuál".
- Restricción: Como construimos sobre un framework cuyo contenedor de inyección conecta cualquier componente con cualquier otro, nuestro sistema **ya no puede** confiar en las carpetas para separar módulos y anillos: **siempre debe** verificar con una prueba automática que ningún módulo entra a otro fuera de su API y que el núcleo del saldo no depende de los adaptadores.
- Eje que afecta: código.

**RES-19**
- Viene de: framework (§1.2, persistencia). La transacción declarada se abre solo "for external method calls coming in through the proxy" [F51].
- Restricción: Como construimos sobre un framework que abre una transacción declarada solo cuando la llamada entra desde otro componente, el paso indivisible de RES-05 **ya no puede** depender de una anotación en el núcleo ni de una llamada interna del mismo componente: **siempre debe** abrirse de forma explícita en el adaptador de persistencia, detrás de un puerto que el caso de uso invoca.
- Eje que afecta: código.

**¿Cambian la matriz?** No. Las dos filas nuevas son de código y refuerzan lo que la matriz ya dice:

| RES | Atributo | Táctica u origen | Restricción que impone | Estilo que empuja | Eje |
|-----|----------|------------------|------------------------|-------------------|-----|
| RES-18 | Mantenibilidad (modularidad) | Framework: inyección sin fronteras | Las fronteras de módulo y de anillo se verifican con una prueba, no con carpetas | **No cambia el estilo**: es lo que vuelve verificable al monolito modular y a la hexagonal (fase 7, tarea 7.2) | Código |
| RES-19 | Compatibilidad | Framework: transacción por intermediario | El paso indivisible se abre de forma explícita en el adaptador, detrás de un puerto | **Hexagonal**: la transacción es infraestructura y queda fuera del núcleo | Código |

El registro de las dos en las fases 2 y 3 está en §8.

---

## 3. Nivel 1: contexto (tarea 5.1)

```mermaid
---
title: Nivel 1 · Contexto · Casino Andino
---
flowchart TB
  jugador["<b>Jugador</b><br/>[Persona]<br/>Se registra, deposita, juega y retira"]:::persona
  oficial["<b>Oficial de cumplimiento</b><br/>[Persona]<br/>Retiros retenidos, alertas de listas"]:::persona
  operacion["<b>Personal de operación</b><br/>[Persona]<br/>Opera la plataforma y atiende cuentas"]:::persona
  seguridad["<b>Equipo de seguridad</b><br/>[Persona]<br/>Recibe alertas de rechazos"]:::persona

  casino["<b>Casino Andino</b><br/>[Sistema de software]<br/>Cuentas, saldo, pagos y cumplimiento<br/>de un casino online con juegos de terceros"]:::sistema

  proveedores["<b>Proveedores de juego (5)</b><br/>[Sistema externo]<br/>Ejecutan los juegos; piden descontar,<br/>abonar o revertir saldo"]:::externo
  pasarela["<b>Pasarela de pagos</b><br/>[Sistema externo]<br/>Cobra depósitos y transfiere retiros"]:::externo
  listas["<b>Proveedor de listas</b><br/>[Sistema externo]<br/>Consulta en el registro y listas nuevas"]:::externo
  alterno["<b>Sistema alterno</b><br/>[Sistema externo]<br/>Sitio separado; recibe la copia"]:::externo
  inspeccion["<b>Sistema de inspección</b><br/>[Sistema externo · Coljuegos]<br/>Recibe toda transacción"]:::externo
  uiaf["<b>UIAF</b><br/>[Sistema externo]<br/>Reportes de operaciones sospechosas"]:::externo

  jugador -->|"Registro, depósitos, retiros y saldo<br/>[HTTPS]"| casino
  oficial -->|"Revisa retiros y alertas<br/>[HTTPS]"| casino
  operacion -->|"Opera y atiende cuentas<br/>[HTTPS]"| casino
  casino -.->|"Alertas de rechazos<br/>[correo]"| seguridad
  jugador -->|"Juega en el cliente del proveedor<br/>[HTTPS]"| proveedores
  proveedores -->|"Descuento, abono y reversión firmados<br/>[HTTPS, protocolo de cada uno]"| casino
  casino -->|"Lanzamiento de juego<br/>[HTTPS]"| proveedores
  casino -->|"Cobro y orden de transferencia<br/>[HTTPS]"| pasarela
  pasarela -.->|"Confirmación del pago<br/>[HTTPS, notificación]"| casino
  casino -->|"Consulta y descarga de listas<br/>[HTTPS]"| listas
  casino -.->|"Copia de las operaciones<br/>[canal cifrado]"| alterno
  casino -.->|"Transacciones confirmadas<br/>[XML de Coljuegos]"| inspeccion
  oficial -.->|"Reportes<br/>[canal de la UIAF]"| uiaf

  classDef persona fill:#08427b,color:#fff,stroke:#052e56
  classDef sistema fill:#1168bd,color:#fff,stroke:#0b4884
  classDef externo fill:#8a8a8a,color:#fff,stroke:#6b6b6b
```

### 3.1 Personas

| Persona | Qué hace | Origen |
|---------|----------|--------|
| Jugador | Se registra, deposita, juega y retira desde el navegador del computador o del celular | Ficha, §2 ("plataforma web y móvil") |
| Oficial de cumplimiento | Recibe la alerta de una persona en lista (≤ 15 min), revisa los retiros retenidos y prepara el reporte a la UIAF | ADR-01 (ESC-01) |
| Equipo de seguridad | Recibe las alertas de rechazos agrupadas por origen, en ≤ 1 min [S43] | ADR-03, ADR-04 (TAC-08) |
| Personal de operación | Opera la plataforma y atiende las cuentas; la guardia de 4 personas sale de este equipo [S51] | Fase 1, §4.2 |

### 3.2 Sistemas externos

| Sistema | Qué aporta | Origen |
|---------|-----------|--------|
| Proveedores de juego (5) | Los juegos y su resultado; cada uno con su protocolo y su esquema de firma; 1 o 2 nuevos al año [S11] | Ficha, §2; ADR-03, ADR-04 |
| Pasarela de pagos | Cobra los depósitos (12.000 al día [S7]) y transfiere los retiros (~3.000 al día [S8]) | Ficha, §2 |
| Proveedor de listas restrictivas | Consulta en el registro (p95 ≤ 5 s [S18]) y listas nuevas de ~500 MB [S42] | ADR-01 |
| Sistema alterno | Sitio separado, con la misma certificación, que recibe la copia de las operaciones (E1 [F1]) | ADR-02, RES-04 |
| Sistema de inspección de Coljuegos | Recibe toda transacción, sin huecos, en XML con el esquema de Coljuegos [F1] | RES-17 |
| UIAF | Recibe los reportes de operaciones sospechosas, según el SARLAFT del operador [F9] | Ficha, §2; ADR-01 |

### 3.3 Relaciones

| Origen → destino | Qué cruza | Cómo | ADR o restricción |
|------------------|-----------|------|-------------------|
| Jugador → Casino Andino | Registro, depósitos, solicitudes de retiro, consulta del saldo | HTTPS, páginas web | — |
| Jugador → Proveedores de juego | El juego: corre en el cliente del proveedor, dentro del navegador | HTTPS | Ficha, restricción fija 2 (resultados fuera del dispositivo) |
| Proveedores de juego → Casino Andino | Descuento, abono y reversión de saldo, con su identificador y su firma | HTTPS, protocolo propio de cada proveedor; espera la respuesta | ADR-02, ADR-03, ADR-04; RES-01, RES-07, RES-08, RES-09 |
| Casino Andino → Proveedores de juego | Lanzamiento de un juego con la sesión del jugador | HTTPS | — |
| Casino Andino → Pasarela de pagos | Cobro de un depósito; orden de transferencia de un retiro ya evaluado | HTTPS | RES-15 |
| Pasarela de pagos → Casino Andino | Confirmación del cobro o de la transferencia | HTTPS, notificación | — |
| Casino Andino → Proveedor de listas | Consulta del documento al registrarse; descarga de la lista nueva | HTTPS | ADR-01, RES-11 |
| Casino Andino → Sistema alterno | Copia de las operaciones confirmadas | Canal cifrado y autenticado en ambos sentidos (E7 [F1]), después de confirmar | ADR-02, RES-04 |
| Casino Andino → Sistema de inspección | Cada transacción confirmada | XML con el esquema de Coljuegos, con la periodicidad del modelo de datos [F1] | RES-17 |
| Oficial de cumplimiento → Casino Andino | Revisión de retiros retenidos y de alertas de listas | HTTPS, panel del operador | ADR-01 |
| Personal de operación → Casino Andino | Operación y atención de cuentas | HTTPS, panel del operador | — |
| Casino Andino → Equipo de seguridad | Alertas de rechazos agrupadas por origen | Correo electrónico | ADR-04, RES-10 |
| Oficial de cumplimiento → UIAF | Reportes de operaciones sospechosas | Canal que fija la UIAF [F9] | ADR-01 |

El nivel 1 no tiene tecnologías internas ni componentes. La flecha que más pesa es la de los proveedores: es la operación crítica y cruza tres ADR.

---

## 4. Nivel 2: contenedores (tarea 5.2)

```mermaid
---
title: Nivel 2 · Contenedores · Casino Andino
---
flowchart TB
  jugador["<b>Jugador</b><br/>[Persona]"]:::persona
  personal["<b>Personal del operador</b><br/>[Persona]<br/>Cumplimiento, operación y seguridad"]:::persona
  proveedores["<b>Proveedores de juego (5)</b><br/>[Sistema externo]"]:::externo

  subgraph casino["Casino Andino · [Sistema de software]"]
    app["<b>Proceso de peticiones</b><br/>[Contenedor: Java 21 · Spring Boot · Spring Modulith]<br/>Módulos saldo e integraciones y cuenta y cumplimiento;<br/>admisión; lista vigente en memoria<br/>ADR-01 a ADR-05 · RES-02, RES-05, RES-11, RES-13"]:::cont
    copia["<b>Proceso de copia y reporte</b><br/>[Contenedor: misma imagen, otro proceso]<br/>Lee la libreta desde su posición<br/>ADR-02 · RES-04, RES-17"]:::cont
    reconsulta["<b>Proceso de reconsulta</b><br/>[Contenedor: misma imagen, otro proceso]<br/>50 cuentas/s contra la lista nueva<br/>ADR-01 · RES-12"]:::cont
    alertas["<b>Proceso de alertas</b><br/>[Contenedor: misma imagen, otro proceso]<br/>Agrupa rechazos en ventanas de 1 min<br/>ADR-03, ADR-04 · RES-10"]:::cont
    base[("<b>Base del saldo</b><br/>[PostgreSQL x3 · quórum ANY 1 · Patroni y etcd]<br/>Libreta, identificadores, cuentas y posiciones<br/>ADR-02, ADR-03 · RES-01, RES-02, RES-05")]:::db
    lista[("<b>Lista vigente</b><br/>[Archivo en disco local]<br/>~500 MB · RES-11")]:::db
    rechazos[("<b>Registro de rechazos</b><br/>[Archivo de solo agregar]<br/>Un evento por rechazo · RES-10")]:::db
  end

  pasarela["<b>Pasarela de pagos</b><br/>[Sistema externo]"]:::externo
  listas["<b>Proveedor de listas</b><br/>[Sistema externo]"]:::externo
  alterno["<b>Sistema alterno</b><br/>[Sistema externo]"]:::externo
  inspeccion["<b>Sistema de inspección</b><br/>[Sistema externo · Coljuegos]"]:::externo

  proveedores -->|"Operación de saldo firmada<br/>[HTTPS] · RES-01, RES-07, RES-08"| app
  jugador -->|"Páginas del jugador<br/>[HTTPS]"| app
  personal -->|"Panel del operador<br/>[HTTPS]"| app
  app -->|"Operación e identificador en un paso<br/>[JDBC, 2 de 3 en disco] · RES-01, RES-05"| base
  app -.->|"Evento de rechazo<br/>[archivo] · RES-10"| rechazos
  app -.->|"Lista nueva<br/>[archivo] · RES-11"| lista
  app -->|"Cobro y transferencia<br/>[HTTPS] · RES-15"| pasarela
  app -->|"Consulta y descarga<br/>[HTTPS] · RES-11"| listas
  copia -.->|"Libreta desde su posición<br/>[JDBC] · RES-04, RES-17"| base
  copia -.->|"Operaciones confirmadas<br/>[HTTPS mutuo] · RES-04"| alterno
  copia -.->|"Transacciones<br/>[XML de Coljuegos] · RES-17"| inspeccion
  reconsulta -.->|"Carga la lista<br/>[archivo]"| lista
  reconsulta -.->|"Marcas, 50 cuentas/s<br/>[JDBC] · RES-12"| base
  alertas -.->|"Rechazos nuevos<br/>[archivo] · RES-10"| rechazos
  alertas -.->|"Alerta por origen, ≤ 1 min<br/>[correo] · RES-10"| personal

  classDef persona fill:#08427b,color:#fff,stroke:#052e56
  classDef externo fill:#8a8a8a,color:#fff,stroke:#6b6b6b
  classDef cont fill:#438dd5,color:#fff,stroke:#3c7fc0
  classDef db fill:#438dd5,color:#fff,stroke:#3c7fc0
  style casino fill:none,stroke:#444,stroke-dasharray:6 4
```

### 4.1 Contenedores

| Nombre | Tipo | Tecnología | Qué hace | ADR o restricción |
|--------|------|-----------|----------|-------------------|
| Proceso de peticiones | Aplicación (proceso del servidor) | Java 21 · Spring Boot · Spring Modulith | Atiende las operaciones de saldo de los proveedores, las páginas del jugador y el panel del operador. Contiene los módulos saldo e integraciones y cuenta y cumplimiento, la admisión y la lista vigente en memoria | ADR-01 a ADR-05; RES-02, RES-05, RES-11, RES-13 (un solo despliegue, un conteo) |
| Proceso de copia y reporte | Proceso de fondo | Misma imagen, perfil de copia y reporte | Lee la libreta desde la última operación copiada al alterno y la última reportada a la inspección, y las envía | ADR-02; RES-04, RES-17 |
| Proceso de reconsulta | Proceso de fondo | Misma imagen, perfil de reconsulta | Carga la lista nueva desde el archivo y recorre las 350.000 cuentas a 50 por segundo [S42], guardando la marca de cada una | ADR-01; RES-12 |
| Proceso de alertas | Proceso de fondo | Misma imagen, perfil de alertas | Lee los rechazos nuevos, los agrupa por origen en ventanas de 1 min [S43] y alerta al equipo de seguridad | ADR-03, ADR-04; RES-10 |

**Por qué cuatro procesos y no uno solo de fondo.** Cada proceso de fondo tiene un fallo que no debe arrastrar a los otros: si la agrupación de alertas falla, "los rechazos y el saldo siguen, sin alerta" (RES-10), pero la copia al alterno no puede detenerse con ella, porque el alterno es exigencia del reglamento (E1 [F1]). La reconsulta es del equipo de cuenta y cumplimiento; la copia y las alertas, del de plataforma, operación y seguridad [S51]. Los cuatro salen de la misma imagen y del mismo despliegue (fase 4, §2.2): pasan juntos por el laboratorio (RES-16). La variante de dos procesos está en §12, decisión 2.

**Instancias.** Con el pico normal, los cuatro procesos corren en 1 servidor de aplicación [S30] de 16 núcleos y 128 GB [S32]. Las dos copias de la lista en memoria ocupan ~1 GB (2 × 500 MB [S42]). En X1, ADR-05 pide un segundo servidor de aplicación (`bloque-3/correcciones-feedback/02-limite-de-la-base.md` §4.4); entonces el tope de 6.500/s se reparte fijo entre los dos procesos de peticiones (3.250/s cada uno), que es la lectura de RES-13 de la fase 2. La fase 9 lo retoma.

### 4.2 Almacenes de datos

| Nombre | Tecnología | Qué guarda | Quién escribe |
|--------|-----------|-----------|---------------|
| Base del saldo | PostgreSQL en 3 servidores; quórum `ANY 1`; Patroni y etcd en los mismos servidores [F46][F47][F48] | La libreta de operaciones y el registro de identificadores (RES-02, RES-05); cuentas, perfiles de riesgo, marcas de listas, depósitos y retiros; hasta dónde se copió y se reportó | El módulo de saldo escribe la libreta y los identificadores; el de cuenta y cumplimiento, cuentas y retiros; la reconsulta, las marcas; el proceso de copia y reporte, sus posiciones |
| Lista vigente | Archivo en el disco local del servidor de aplicación | La última lista restrictiva completa, ~500 MB [S42] | El proceso de peticiones, al descargar una lista nueva. La leen él y la reconsulta |
| Registro de rechazos | Archivo de solo agregar en el disco local del servidor de aplicación | Un evento por cada petición rechazada por firma (TAC-07) o por repetición con datos distintos (TAC-05) | El proceso de peticiones. Lo lee el proceso de alertas |

Una sola base, como pide RES-05. Las dos piezas en archivo no son una segunda base: no guardan saldo ni nada que deba cambiar en el mismo paso que el saldo.

### 4.3 Relaciones

| Origen → destino | Qué cruza | Cómo | Síncrona o asíncrona | ADR o restricción |
|------------------|-----------|------|----------------------|-------------------|
| Proveedores → Proceso de peticiones | Descuento, abono o reversión, firmados | HTTPS, protocolo de cada proveedor | **Síncrona**: el proveedor espera la respuesta, hasta ~3 s [S14] | RES-01, RES-07, RES-08, RES-09 |
| Proceso de peticiones → Base del saldo | Operación, identificador y saldo en un paso; el evento de la libreta | JDBC, con los 3 servidores y destino primario [F49] | **Síncrona**: responde cuando 2 de 3 tienen la operación en disco | RES-01, RES-02, RES-03, RES-05 |
| Proceso de peticiones → Registro de rechazos | Evento de rechazo (origen, motivo, momento) | Escritura en archivo local | La respuesta al proveedor **no espera** a la alerta | RES-10 |
| Jugador → Proceso de peticiones | Páginas de registro, depósito, retiro y saldo | HTTPS | Síncrona | — |
| Personal del operador → Proceso de peticiones | Panel: retiros retenidos, alertas de listas, cuentas | HTTPS | Síncrona | ADR-01 |
| Proceso de peticiones → Pasarela de pagos | Cobro de depósitos; orden de transferencia de un retiro ya evaluado | HTTPS | Síncrona; la confirmación vuelve como notificación | RES-15 |
| Proceso de peticiones → Proveedor de listas | Consulta en el registro (p95 ≤ 5 s [S18]); descarga de la lista nueva | HTTPS | La consulta, síncrona; la descarga, **fuera del camino del retiro** | RES-11 |
| Proceso de peticiones → Lista vigente | La lista nueva, completa | Archivo local | Fuera del camino del retiro; reemplaza a la anterior al terminar | RES-11 |
| Proceso de copia y reporte → Base del saldo | Operaciones de la libreta desde la última copiada o reportada | JDBC | **Asíncrona** respecto a la jugada | RES-04, RES-17 |
| Proceso de copia y reporte → Sistema alterno | Operaciones confirmadas, en el orden de la libreta | HTTPS con autenticación mutua (E7 [F1]) | **Asíncrona** | RES-04 |
| Proceso de copia y reporte → Sistema de inspección | Transacciones confirmadas | XML con el esquema de Coljuegos [F1] | **Asíncrona** (sin presión: fase 3, §7; la fase 7 lo confirma) | RES-17 |
| Proceso de reconsulta → Lista vigente | La lista nueva | Archivo local | — | RES-11, RES-12 |
| Proceso de reconsulta → Base del saldo | Lectura de cuentas y marca de cada una, 50 por segundo [S42] | JDBC | **Asíncrona** respecto a la llegada de la lista | RES-12 |
| Proceso de alertas → Registro de rechazos | Rechazos nuevos desde el último leído | Lectura del archivo | **Asíncrona** | RES-10 |
| Proceso de alertas → Personal del operador | Alerta por origen, en ≤ 1 min [S43] | Correo electrónico | **Asíncrona** | RES-10 |

**Ninguna flecha síncrona donde una restricción dice que nadie espera.** Las cuatro reglas de aviso (RES-04, RES-10, RES-12, RES-17) quedan en flechas asíncronas, y las dos de pregunta y espera (RES-01, RES-15) en síncronas.

### 4.4 Por qué los rechazos van a un archivo y no a la base

El rechazo tiene que "dejar un evento y responder" (RES-10). Si el evento fuera una fila en la base, cada petición falsa costaría una escritura en el componente que se satura primero, a ~10.000 operaciones/s [F34][S36]. Un ataque con peticiones falsas consumiría la capacidad del saldo justo cuando las piezas las están rechazando bien. En el archivo local, el rechazo cuesta la verificación de la firma (+0,05 ms [F36]) y una línea en disco, y la base no se entera. La variante, con el costo de cada una, está en §12, decisión 4. La fase 7 (tarea 7.6) le pone las tres garantías: cómo no pierde, cómo tolera duplicados y qué hace con lo que falla siempre.

### 4.5 Lo que no se dibuja y por qué

| Pieza | Por qué no es una caja |
|-------|------------------------|
| Distribuidor de entrada, cortafuegos y filtro de direcciones (E11 [F1]) | No vienen de ningún ADR ni restricción: la fase 2 (§4.1) dejó fuera la primera barrera porque se cumple igual con cualquier organización. Con un solo servidor de aplicación [S30] no hay a quién repartir |
| Intermediario de mensajes | Ninguna restricción lo pide (§1.2). Si la fase 7 lo elige, entra con su restricción |
| Servidor de correo | Es el canal de la alerta, no una decisión; la flecha dice "correo" |
| Nodos de etcd | Corren en los mismos 3 servidores de base; son parte del mecanismo de elección (§1.2), no un despliegue aparte |
| El interior del sistema alterno | Es otro sitio con la misma composición [S30]; en este diagrama solo recibe la copia |
| Páginas del jugador como contenedor aparte | Las sirve el proceso de peticiones, como en la línea base, donde el mismo servidor atiende a los proveedores y el sitio de los jugadores (`bloque-3/02-linea-base.md` §5). Una aplicación de navegador aparte sería un contenedor sin restricción que lo pida |

---

## 5. Nivel 3: componentes del módulo de saldo e integraciones (tarea 5.3)

**Contenedor elegido y por qué.** El proceso de peticiones, y dentro de él el módulo de saldo e integraciones: es el que más reglas tiene (RES-05, RES-06, RES-07, RES-08, RES-13, RES-14 y RES-19) y el único con un estilo deducido en el eje de código, la hexagonal con una capa anticorrupción por proveedor (fase 4, §2.1). El módulo de cuenta y cumplimiento queda sin dibujar: no tiene estilo impuesto (fase 4, §9, decisión 1).

```mermaid
---
title: Nivel 3 · Módulo de saldo e integraciones · Proceso de peticiones
---
flowchart TB
  proveedores["<b>Proveedores de juego (5)</b><br/>[Sistema externo]"]:::externo
  cuenta["<b>Módulo de cuenta y cumplimiento</b><br/>[Otro módulo del mismo proceso]<br/>Depósitos y retiros"]:::otro

  subgraph saldo["Módulo de saldo e integraciones · [Proceso de peticiones]"]
    subgraph entrada["Adaptadores de entrada"]
      piezas["<b>Piezas de proveedor (5)</b><br/>[Capa anticorrupción]<br/>Traducen el protocolo y verifican la firma<br/>RES-07, RES-08, RES-09"]:::comp
    end
    api["<b>API de saldo</b><br/>[API del módulo]<br/>Única entrada para otros módulos<br/>RES-02, RES-18"]:::comp
    subgraph nucleo["Núcleo · no importa el framework, JDBC ni protocolos"]
      subgraph aplicacion["Aplicación"]
        puerto["<b>AplicarOperacion</b><br/>[Puerto de entrada]<br/>Petición común · RES-07"]:::comp
        admision["<b>Admisión</b><br/>Tope de 6.500/s; prioridad por tipo<br/>RES-13, RES-14"]:::comp
        caso["<b>Caso de uso: operación de saldo</b><br/>Pide el paso indivisible<br/>RES-05, RES-19"]:::comp
        puertoLibreta["<b>LibretaEnUnPaso</b><br/>[Puerto de salida]<br/>RES-05, RES-06"]:::comp
        puertoRechazos["<b>RegistroDeRechazos</b><br/>[Puerto de salida]<br/>RES-10"]:::comp
      end
      subgraph dominioAnillo["Dominio"]
        dominio["<b>Libreta y regla de repetidos</b><br/>Saldo nunca negativo; misma clave<br/>con datos distintos se rechaza<br/>RES-02, RES-06"]:::comp
      end
    end
    subgraph salida["Adaptadores de salida"]
      jdbc["<b>Libreta en PostgreSQL</b><br/>[JDBC, transacción explícita]<br/>RES-01, RES-03, RES-19"]:::comp
      archivo["<b>Rechazos en archivo</b><br/>[Archivo de solo agregar]<br/>RES-10"]:::comp
    end
  end

  base[("<b>Base del saldo</b><br/>[PostgreSQL x3]")]:::db
  rechazos[("<b>Registro de rechazos</b><br/>[Archivo local]")]:::db

  proveedores -->|"Petición firmada [HTTPS]"| piezas
  piezas -->|"Petición común verificada"| puerto
  piezas -->|"Firma inválida"| puertoRechazos
  cuenta -->|"Depósito o retiro"| api
  api -->|"Petición común"| puerto
  puerto --> admision
  admision -->|"Operación admitida"| caso
  caso -->|"Aplica la regla"| dominio
  caso -->|"Paso indivisible"| puertoLibreta
  caso -->|"Repetición con datos distintos"| puertoRechazos
  jdbc -. implementa .-> puertoLibreta
  archivo -. implementa .-> puertoRechazos
  jdbc -->|"Transacción [JDBC]"| base
  archivo -->|"Línea nueva"| rechazos

  classDef externo fill:#8a8a8a,color:#fff,stroke:#6b6b6b
  classDef otro fill:#9dc3e6,color:#0b2a4a,stroke:#3c7fc0
  classDef comp fill:#85bbf0,color:#0b2a4a,stroke:#5d82a8
  classDef db fill:#438dd5,color:#fff,stroke:#3c7fc0
  style saldo fill:none,stroke:#444,stroke-dasharray:6 4
  style nucleo fill:#eef4fb,stroke:#5d82a8
```

### 5.1 Componentes

| Componente | Responsabilidad | Anillo o módulo | Restricción |
|------------|-----------------|-----------------|-------------|
| Piezas de proveedor (5) | Traducen el protocolo de su proveedor a la petición común (proveedor, jugador, identificador, tipo, monto y resultado de la verificación) y verifican la firma con el esquema y la clave de ese proveedor. Un proveedor nuevo es 1 pieza nueva [S11] | Adaptador de entrada (capa anticorrupción) | RES-07, RES-08, RES-09 |
| API de saldo | La única entrada al saldo para los demás módulos; recibe depósitos y retiros como petición común | API del módulo | RES-02, RES-18 |
| AplicarOperacion | Recibe la petición común, venga de una pieza o de la API | Puerto de entrada | RES-07 |
| Admisión | Cuenta la tasa hacia la base; al llegar a 6.500/s [S48] rechaza los descuentos nuevos y deja pasar abonos y reversiones | Aplicación | RES-13, RES-14 |
| Caso de uso: operación de saldo | Pide el paso indivisible al puerto de salida y arma la respuesta al proveedor | Aplicación | RES-05, RES-19 |
| Libreta y regla de repetidos | Calcula el saldo desde la libreta, impide un saldo negativo y decide si una repetición devuelve la respuesta guardada o se rechaza | Dominio (núcleo) | RES-02, RES-06 |
| LibretaEnUnPaso | Contrato del paso indivisible: buscar el identificador, aplicar la regla del dominio, anotar la operación y el identificador, confirmar | Puerto de salida | RES-05, RES-06 |
| RegistroDeRechazos | Contrato para dejar el evento de rechazo | Puerto de salida | RES-10 |
| Libreta en PostgreSQL | Implementa el paso indivisible con una transacción abierta de forma explícita; reconecta al servidor elegido por medio del controlador [F49] | Adaptador de salida | RES-01, RES-03, RES-05, RES-19 |
| Rechazos en archivo | Agrega una línea por rechazo al registro local | Adaptador de salida | RES-10 |

**La admisión también ve depósitos y retiros.** RES-13 cuenta "la tasa total que llega a la base", así que la API de saldo entra por el mismo puerto y la misma admisión que las piezas. Al tope, un retiro es un descuento y se rechaza como cualquier otro; con ≈ 0,035 retiros/s [S8] no mueve el conteo. Si un retiro debe tener prioridad, lo decide la fase 9 con X1.

### 5.2 Relaciones entre componentes

| Origen → destino | Qué cruza |
|------------------|-----------|
| Piezas de proveedor → AplicarOperacion | La petición común, ya verificada |
| Piezas de proveedor → RegistroDeRechazos | El rechazo por firma inválida, antes del núcleo |
| Módulo de cuenta y cumplimiento → API de saldo → AplicarOperacion | Un depósito o un retiro como petición común |
| AplicarOperacion → Admisión → Caso de uso | La operación, en ese orden fijo (RES-14) |
| Caso de uso → LibretaEnUnPaso | El paso indivisible, con la regla del dominio dentro |
| Caso de uso → Libreta y regla de repetidos | La decisión sobre el saldo y sobre la repetición |
| Caso de uso → RegistroDeRechazos | El rechazo por repetición con datos distintos |
| Libreta en PostgreSQL → LibretaEnUnPaso; Rechazos en archivo → RegistroDeRechazos | Los implementan (la flecha va del adaptador al puerto) |

### 5.3 Regla de dependencias

1. **Hacia adentro.** Los adaptadores dependen de los puertos; los puertos y el caso de uso, del dominio. El dominio no depende de nada del módulo.
2. **El núcleo no conoce lo de afuera.** El dominio y la capa de aplicación no importan el framework web, JDBC, la transacción del framework ni el protocolo de ningún proveedor (RES-07, RES-19).
3. **Orden fijo.** Pieza del proveedor → AplicarOperacion → admisión → caso de uso (RES-14). Ninguna pieza llama al caso de uso sin pasar por la admisión.
4. **Entre módulos, solo la API.** Cuenta y cumplimiento usa la API de saldo y nada más; ningún módulo toca la libreta (RES-02).
5. **Se verifica con una prueba** (RES-18): las fronteras de módulo con `verify()` de Spring Modulith [F50] y las de los anillos con ArchUnit. Las carpetas y la prueba las cierra la fase 7 (tareas 7.1 y 7.2).

Es la organización de la matriz: hexagonal en el saldo (RES-06, RES-08, RES-14, RES-19) con una capa anticorrupción por proveedor (RES-07).

---

## 6. Límite y leyenda (tarea 5.4)

**Por qué `flowchart` y no la sintaxis C4 de Mermaid.** Los tres niveles se escribieron primero con `C4Context`, `C4Container` y `C4Component`. Al dibujarlos, el nivel 2 quedó con las etiquetas de las flechas montadas unas sobre otras: Mermaid ubica las cajas según el orden en que se escriben y no permite moverlas. Es el caso que prevé la convención del plan (§5): los tres niveles pasan a `flowchart` con estilo C4, con las mismas cajas, los mismos campos (nombre, tipo, tecnología, qué hace) y las mismas flechas. Se pasan los tres para que la presentación tenga una sola notación.

| Nivel | Límite | Título | Leyenda |
|-------|--------|--------|---------|
| 1 | La caja "Casino Andino" es el sistema; todo lo demás es persona o sistema externo | "Nivel 1 · Contexto · Casino Andino" | Azul oscuro: persona. Azul: el sistema. Gris: sistema externo |
| 2 | Recuadro punteado "Casino Andino · [Sistema de software]": adentro, los cuatro procesos y los tres almacenes; afuera, personas y sistemas externos | "Nivel 2 · Contenedores · Casino Andino" | Rectángulo: contenedor; cilindro: almacén. Entre corchetes, la tecnología. Cada caja cita su ADR o RES |
| 3 | Recuadro punteado del módulo de saldo e integraciones; afuera, los proveedores, el otro módulo y los dos almacenes | "Nivel 3 · Módulo de saldo e integraciones · Proceso de peticiones" | Los recuadros internos son los anillos: adaptadores de entrada, núcleo (aplicación y dominio) y adaptadores de salida. El recuadro sombreado del núcleo es lo que no importa el framework, JDBC ni protocolos |

**Flechas.** En los niveles 1 y 2, la línea continua es una interacción que **espera** la respuesta y la punteada una que **no espera** (aviso, copia, lectura posterior o archivo local); cada flecha lleva entre corchetes cómo cruza. En el nivel 3, la línea continua es una llamada y la punteada "implementa" va del adaptador al puerto, en el sentido de la dependencia del código (§5.3).

La presentación recibe estos diagramas como SVG ya dibujado (plan, §5).

---

## 7. Chequeo contra las señales del material (tarea 5.5)

| Señal | Resultado |
|-------|-----------|
| Ningún contenedor que ningún ADR o restricción mencione | ✔ Los cuatro procesos y los tres almacenes citan su ADR o RES (§4.1, §4.2). Lo que no tiene origen no se dibujó (§4.5) |
| Si se despliega junto, es un solo contenedor | ✔ Los módulos de saldo y de cuenta van dentro del proceso de peticiones. Los procesos de fondo son contenedores aparte porque se ejecutan aparte, como el worker de ReservaLab ("mismo código · otro proceso") |
| Ninguna flecha síncrona donde una restricción dice que nadie espera | ✔ §4.3: RES-04, RES-10, RES-12 y RES-17 en flechas asíncronas |
| El nivel 2 cuenta la misma historia que el retrato | ✔ "Una sola aplicación sobre una base para el saldo y el registro de identificadores, con procesos de fondo del mismo despliegue para la copia al alterno y el reporte a la inspección, la reconsulta de listas y la agrupación de alertas" (fase 3, §6): un contenedor de aplicación, tres procesos de fondo, una base |
| El nivel 3 usa la organización que dice la matriz | ✔ Hexagonal con capa anticorrupción (§5.3) |
| Cada caja con nombre, tipo y tecnología; cada flecha con qué cruza y cómo | ✔ §4.1 a §4.3 y §5.1 |
| Cada tecnología con su mecanismo | ✔ §1.2 |

---

## 8. Registro en las fases 2 y 3

La tarea 5.0 agrega las restricciones del framework a la fase 2 y revisa la matriz. Las dos fases tienen el punto de control cerrado, así que no se cambia su texto aprobado: se agrega al final de cada una una nota fechada, el 27 de noviembre de 2026, al cerrar el punto de control de esta fase (§12).

| Archivo | Qué se agrega |
|---------|---------------|
| `bloque-4/02-arqueologia.md` §10 | RES-18 y RES-19, con su origen, y el resumen por eje actualizado |
| `bloque-4/03-matriz-y-retrato.md` §12 | Las dos filas de la matriz y la lectura: no cambian el estilo ni el retrato |

La correspondencia con la plantilla sigue la misma regla: RES-18 → R18 y RES-19 → R19.

---

## 9. Lo que queda para otras fases

| Qué | Dónde | Por qué allá |
|-----|-------|--------------|
| El recorrido de la operación de saldo por estas cajas, paso a paso | Fase 6 | Los nombres de los pasos coinciden con el nivel 2 |
| Las carpetas del proceso de peticiones y la prueba de la regla de dependencias | Fase 7, tareas 7.1 y 7.2 | Deben coincidir con el nivel 3 componente por componente |
| El modelo de la asincronía (lectura de la libreta, archivo de rechazos o intermediario) y sus tres garantías; si la inspección pregunta o avisa | Fase 7, tareas 7.5 y 7.6 | Contraste de la sesión 7 y regla de la sesión 6 |
| Nota en ADR-02 sobre el tiempo de elección (§1.4) | Fase 8, tarea 8.6 | Los ADR no se reescriben; se enlazan |
| El reparto del tope entre dos servidores en X1 y la prioridad de los retiros al tope | Fase 9 | §4.1 y §5.1 |

---

## 10. Correspondencia con la plantilla

Borrador de los campos de las secciones 6 a 8, para transcribir en la fase 11. La numeración R# es la de la fase 2, §6 (RES-01 → R1 … RES-19 → R19).

**Sección 6. C4 nivel 1**
- Personas: jugador (se registra, deposita, juega y retira); oficial de cumplimiento (retiros retenidos, alertas de listas, reportes a la UIAF); equipo de seguridad (alertas de rechazos); personal de operación (opera la plataforma y atiende cuentas).
- Sistemas externos: proveedores de juego (5), pasarela de pagos, proveedor de listas restrictivas, sistema alterno, sistema de inspección de Coljuegos, UIAF; con lo que aporta cada uno (§3.2).
- Relaciones: las trece de §3.3, con qué cruza y cómo.

**Sección 7. C4 nivel 2**
- Contenedores: proceso de peticiones | aplicación | Java 21, Spring Boot, Spring Modulith | atiende proveedores, jugador y panel; módulos saldo y cuenta | ADR-01 a ADR-05, R2, R5, R11, R13. Proceso de copia y reporte | proceso de fondo | misma imagen | lee la libreta y copia y reporta | ADR-02, R4, R17. Proceso de reconsulta | proceso de fondo | misma imagen | 50 cuentas/s | ADR-01, R12. Proceso de alertas | proceso de fondo | misma imagen | agrupa rechazos en ventanas de 1 min | ADR-03, ADR-04, R10.
- Almacenes: base del saldo | PostgreSQL x3, quórum ANY 1, Patroni y etcd | libreta, identificadores, cuentas y posiciones | módulos de saldo y cuenta, reconsulta, copia y reporte. Lista vigente | archivo local | ~500 MB | proceso de peticiones. Registro de rechazos | archivo de solo agregar | un evento por rechazo | proceso de peticiones.
- Relaciones: las quince de §4.3, con qué cruza, cómo, síncrona o asíncrona y su ADR o R#.

**Sección 8. C4 nivel 3**
- Contenedor elegido y por qué: el proceso de peticiones, módulo de saldo e integraciones; tiene más reglas (R5, R6, R7, R8, R13, R14, R19) y el único estilo deducido de código.
- Componentes: los diez de §5.1, con su anillo.
- Relaciones: las de §5.2.
- Regla de dependencias: la de §5.3.

---

## 11. Verificación de la fase

| Comprobación | Estado |
|--------------|--------|
| Los tres diagramas se dibujan sin errores | ✔ Dibujados con mermaid-cli el 27 de noviembre de 2026; el nivel 2 en sintaxis C4 quedó enredado y los tres pasaron a `flowchart` con estilo C4 (§6) |
| Cada caja tiene nombre, tipo y tecnología | ✔ §4.1, §4.2, §5.1 |
| Cada flecha dice qué cruza, cómo y de qué decisión sale | ✔ §3.3, §4.3, §5.2 |
| Cada tecnología dice su mecanismo y su fuente cuando existe | ✔ §1.2; las fuentes nuevas F46 a F51 se leyeron antes de citarlas |
| Las restricciones del framework entran con la forma de la fase 2 y sin nombrar productos | ✔ §2: RES-18 y RES-19 |
| La matriz no cambia de estilo | ✔ §2: las dos filas refuerzan la hexagonal y el monolito modular |
| El nivel 2 coincide con el retrato y el nivel 3 con la matriz | ✔ §7 |
| Cada cifra coincide con los bloques anteriores y lleva marca | ✔ ~10.000/s [F34][S36]; 6.500/s [S48]; 3.250/s = 6.500 ÷ 2; 16 núcleos y 128 GB [S32]; 1 servidor [S30]; ≤ 30 s [S40]; 150–300 ms [F40]; ~90.000 [F24]; 500 MB y ≤ 1 min, 50 cuentas/s [S42]; ≤ 1 min [S43]; ~3 s [S14]; p95 ≤ 5 s [S18]; 12.000 depósitos [S7]; ~3.000 retiros y ≈ 0,035/s [S8]; 1 o 2 al año [S11]; +0,05 ms [F36]; 350.000 cuentas [S42]; equipos y guardia de 4 [S51] |
| Las cuentas cuadran | ✔ 5 + 2 × 7 = 19 ≤ 20; 20 + 5 + 3 = 28 ≤ 30; 2 × 500 MB = 1 GB; 6.500 ÷ 2 = 3.250; 3.000 ÷ 86.400 ≈ 0,035/s |
| Las cifras nuevas están registradas | ✔ S52 y F46 a F51 en §1.5 |
| Sin marcas en restricciones, retrato, matriz ni ADR | ✔ RES-18 y RES-19 describen el mecanismo; los productos solo aparecen en las tablas de tecnología y en los diagramas |
| Ningún archivo del Bloque 2 ni del Bloque 3 se tocó | ✔ Las notas de las fases 2 y 3 son agregados fechados (§8) |

---

## 12. Punto de control (cerrado el 27 de noviembre de 2026)

**Decisiones del equipo:** se aprueban las propuestas. Las variantes quedan registradas.

| # | Decisión | Aprobado | Variante | Qué costaba la variante |
|---|----------|----------|----------|-------------------------|
| 1 | Lenguaje y framework del proceso de peticiones | **Java 21 + Spring Boot + Spring Modulith** (§1.3) | B. C# con ASP.NET Core y NetArchTest. C. Python con Django e import-linter, como el ejemplo de clase | B: cumple igual los tres criterios; NetArchTest verifica dependencias, pero no trae la noción de módulo de aplicación que trae Spring Modulith y habría que escribir las reglas una por una. C: el ejemplo de clase usa este par; el costo por petición de ~1 ms [S33] es el supuesto más débil del sizing y no tiene fuente para Python, así que el límite del servidor de aplicación (~44.400 jugadores) quedaría más incierto |
| 2 | Cuántos procesos | **Cuatro**: peticiones, copia y reporte, reconsulta y alertas (§4.1) | Dos: peticiones y un solo proceso de fondo, como ReservaLab | Un fallo de la agrupación de alertas detendría la copia al alterno, que exige el reglamento (E1 [F1]); y un proceso de fondo con dueños de dos equipos [S51] |
| 3 | Cómo se elige el servidor que atiende | **PostgreSQL con Patroni y etcd**, con S52 (§1.4): cumple ≤ 30 s y 0 pérdida, no los 150–300 ms literales de ADR-02. La fase 8 agrega la nota fechada en ADR-02 | Una base con consenso sobre los propios datos, que detecta la caída en el orden de lo que dice TAC-02 | La prueba de referencia F34 midió PostgreSQL: el límite de ~10.000/s, el margen de 3,3 y el tope de 6.500/s de ADR-05 quedarían sin fuente, y habría que rehacer el sizing del Bloque 3 |
| 4 | Dónde se guarda el evento de rechazo | **Archivo de solo agregar en el disco local** (§4.4); la fase 7 le pone sus tres garantías | Una tabla en la base del saldo | Más simple de leer y de respaldar, pero cada petición falsa cuesta una escritura en la base, que es el siguiente cuello (~10.000/s [F34][S36]); un ataque consumiría la capacidad del saldo |
| 5 | Validación | **Validados** los tres niveles (§3 a §5), las restricciones RES-18 y RES-19 (§2), el hallazgo de §1.4 y las notas en las fases 2 y 3 (§8), ya agregadas | — | — |

La fase 6 (diagrama dinámico) puede arrancar.

---

## 13. Cambio posterior al punto de control (27 de noviembre de 2026)

**Qué cambia.** Al recorrer la operación de saldo en el diagrama dinámico (`bloque-4/06-diagrama-dinamico.md` §5), se leyó la sección "Synchronous mode" de F47 y salieron dos reglas sobre la confirmación en 2 de 3. El equipo las aprobó en el punto de control de esa fase. El texto aprobado de esta fase no se toca; estas son las adiciones.

| Dónde | Qué se agrega | Por qué |
|-------|---------------|---------|
| §1.2, fila "Elección del servidor que atiende" | `synchronous_mode_strict` activado: sin réplica disponible, la base deja de confirmar en lugar de confirmar con una sola copia | Sin el modo estricto, "primary server will still accept writes, but does not guarantee their replication" [F47]; eso rompe RES-01 (hallazgo H1) |
| §5.1, componente "Libreta en PostgreSQL" | Restricción RES-20: el adaptador no cancela la espera de la confirmación, ni por un vencimiento propio ni porque el proveedor dejó de esperar | Una espera cancelada deja la transacción visible sin copiar y "may be lost in case of standby promotion" [F47] (hallazgo H2) |

**Lectura.** Ninguna de las dos cambia contenedores, componentes ni flechas de los niveles 1 a 3. Son configuración de la base y una regla del adaptador de salida, que ya existían en el modelo.

**Archivos tocados:** `bloque-4/05-modelo-c4.md` (esta sección), `bloque-4/02-arqueologia.md` §11, `bloque-4/03-matriz-y-retrato.md` §13 y `bloque-4/06-diagrama-dinamico.md` §5 y §9.

---

## 14. Cambio posterior al punto de control (27 de noviembre de 2026)

**Qué cambia.** Al poner las carpetas y las garantías de la copia (`bloque-4/07-codigo-datos-comunicacion.md` §3.2), quedó claro que el nivel 2 dice que el proceso de copia lee la libreta ("Libreta desde su posición [JDBC]"), pero el nivel 3 no dice por qué código. La regla 4 de §5.3 dice "ningún módulo toca la libreta". El equipo aprobó que la copia lea **por la API de saldo**, con un puerto de salida nuevo. El texto aprobado de esta fase no se toca; estas son las adiciones.

**Componente nuevo del nivel 3** (se suma a §5.1):

| Componente | Responsabilidad | Anillo o módulo | Restricción |
|------------|-----------------|-----------------|-------------|
| LecturaDeLibreta | Contrato para leer las operaciones confirmadas desde una posición, solo de transacciones ya terminadas y en el orden de la transacción que las escribió. Lo implementa "Libreta en PostgreSQL" | Puerto de salida | RES-04, RES-17, RES-21 |

**Relaciones nuevas** (se suman a §5.2):

| Origen → destino | Qué cruza |
|------------------|-----------|
| Módulo de copia y reporte → API de saldo → LecturaDeLibreta | Las operaciones terminadas desde la posición de la copia o del reporte |
| Libreta en PostgreSQL → LecturaDeLibreta | Lo implementa (la flecha va del adaptador al puerto) |

**Por qué la lectura no pasa por la admisión.** RES-13 cuenta las operaciones de saldo que llegan a la base; una lectura no es una operación de saldo. Su costo ya está en el límite: S36 descontó "las lecturas de fondo".

**Líneas que se agregan al Mermaid del nivel 3** (§5). La presentación dibuja el nivel 3 con ellas:

```mermaid
  copia["<b>Módulo de copia y reporte</b><br/>[Otro módulo · proceso de copia y reporte]<br/>Copia al alterno y reporte a la inspección"]:::otro
  %% dentro del subgrafo "aplicacion":
        puertoLectura["<b>LecturaDeLibreta</b><br/>[Puerto de salida]<br/>Operaciones terminadas desde una posición<br/>RES-04, RES-21"]:::comp
  copia -->|"Operaciones desde su posición"| api
  api -->|"Lectura por posición"| puertoLectura
  jdbc -. implementa .-> puertoLectura
```

**Lectura.** No cambian contenedores ni flechas del nivel 2: el código corre en el proceso de copia y lee la misma base. La regla de dependencias de §5.3 se cumple sin excepción: la copia solo usa la API de saldo, y la regla la verifica `verify()` de Spring Modulith (fase 7, §2.1).

**Archivos tocados:** `bloque-4/05-modelo-c4.md` (esta sección), `bloque-4/02-arqueologia.md` §12, `bloque-4/03-matriz-y-retrato.md` §14, `bloque-4/06-diagrama-dinamico.md` §11 y `bloque-4/07-codigo-datos-comunicacion.md` §1.2 y §11.
