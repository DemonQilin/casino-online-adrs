# Fase 7 — Código, datos y comunicación

**Proyecto:** Casino Andino, casino online regulado en Colombia
**Secciones de la plantilla:** 10 (Código y datos) y 11 (Mapa de comunicación)
**Criterios de la rúbrica:**
- C4 nivel 3 y código. Nivel "Logrado": "El nivel 3 muestra la organización deducida, coincide con las carpetas y la regla se verifica con una herramienta o prueba." La fase 5 dibujó el nivel 3 y eligió la herramienta; esta fase pone las carpetas y la prueba.
- Datos y comunicación. Nivel "Logrado": "Dueño de cada dato, mapa preguntar/avisar justificado y, si hay asincronía, garantías explícitas." El nivel "En desarrollo" dice qué falta casi siempre: "la asincronía no dice cómo no perder ni duplicar".

**Insumos:**
- `bloque-4/05-modelo-c4.md` §1.2, §4 y §5: tecnologías, contenedores, almacenes y los componentes del nivel 3 con su regla de dependencias.
- `bloque-4/06-diagrama-dinamico.md` §2.3 y §7: los pasos 9 a 13 (copia y reporte) y lo que dejó pendiente.
- `bloque-4/04-estilo-deducido.md` §2.3: el estilo de comunicación y lo que este eje no fija.
- `bloque-4/03-matriz-y-retrato.md` §7: la inspección como "aviso sin presión".
- `bloque-4/02-arqueologia.md` §2, §10 y §11: `RES-01` a `RES-20`.
- `bloque-4/01-punto-de-partida.md` §4: los tres equipos y la guardia [S51].
- `bloque-3/03-perfil-de-carga.md` (2 escrituras por operación; 6.000 escrituras/s en el pico) y `bloque-3/04-cuello-de-botella.md` (S36: el límite de la base ya descuenta "las lecturas de fondo").
- Material de clase: plantilla §10 y §11; ejemplo ReservaLab (`entrega/widget_entrega.html`, secciones 10 y 11); sesión 6 (`desarrollo/06-estilos-orientada-a-eventos.html`: modelos de mensajería, las cinco garantías y la regla de preguntar o avisar); sesión 7 (`desarrollo/07-estilos-contraste.html`: el intermediario frente al outbox con una cola en la base).

**Qué fija esta fase:**
1. La estructura de carpetas del proceso de peticiones, componente por componente con el nivel 3 (tarea 7.1).
2. La regla de dependencias y las pruebas que la verifican (tarea 7.2).
3. El dueño de cada dato y si hay una base o varias (tareas 7.3 y 7.4).
4. El mapa de comunicación, con la decisión pendiente sobre la inspección (tarea 7.5).
5. El modelo de la asincronía y sus tres garantías, con un hallazgo sobre cómo se lee la libreta (tarea 7.6).

**Dónde se nombran productos.** En las carpetas, en las pruebas que verifican la regla y en el mecanismo de la base que resuelve el hallazgo H3, siempre con lo que garantizan (plan, §8, decisión 2). La restricción nueva de §6.3 describe la regla sin nombrar el producto.

---

## 1. Estructura de carpetas (tarea 7.1)

### 1.1 El árbol

Es el código de los cuatro contenedores del nivel 2: una sola imagen, y el perfil de configuración elige qué proceso arranca (fase 5, §1.3).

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

### 1.2 Componente por componente con el nivel 3

Cada componente del nivel 3 (fase 5, §5.1, con el agregado de §14) tiene su lugar en el árbol, y no hay carpetas del módulo de saldo que no sean un componente.

| Componente del nivel 3 | Anillo | Carpeta o archivo |
|------------------------|--------|-------------------|
| Piezas de proveedor (5) | Adaptador de entrada | `saldo/entrada/proveedores/proveedor1/` … `proveedor5/` |
| API de saldo | API del módulo | `saldo/ApiDeSaldo.java` |
| AplicarOperacion | Puerto de entrada | `saldo/aplicacion/AplicarOperacion.java` |
| Admisión | Aplicación | `saldo/aplicacion/Admision.java` |
| Caso de uso: operación de saldo | Aplicación | `saldo/aplicacion/OperacionDeSaldo.java` |
| LibretaEnUnPaso | Puerto de salida | `saldo/aplicacion/LibretaEnUnPaso.java` |
| RegistroDeRechazos | Puerto de salida | `saldo/aplicacion/RegistroDeRechazos.java` |
| LecturaDeLibreta (entra con la decisión 1, §11) | Puerto de salida | `saldo/aplicacion/LecturaDeLibreta.java` |
| Libreta y regla de repetidos | Dominio | `saldo/dominio/Libreta.java` y `ReglaDeRepetidos.java` |
| Libreta en PostgreSQL | Adaptador de salida | `saldo/salida/postgres/LibretaEnPostgres.java` |
| Rechazos en archivo | Adaptador de salida | `saldo/salida/archivo/RechazosEnArchivo.java` |

**Dos piezas del árbol que el nivel 3 no dibuja, y por qué.**
- `EventoDeRechazo` es un tipo, no un componente: el formato de la línea que escribe el saldo y lee el proceso de alertas. Va en el paquete base porque es parte de la API del módulo.
- El puerto de salida `LecturaDeLibreta` entró con la decisión 1 (§11): con él el proceso de copia lee la libreta por la API de saldo (§3.2). Se agregó al nivel 3 con una nota fechada (`bloque-4/05-modelo-c4.md` §14) y ya está en la tabla.

### 1.3 Por qué los módulos son carpetas de primer nivel

Spring Modulith toma así los módulos: "each direct sub-package of the main package is considered an application module package", y "an application module's base package is considered the API package and thus is the only package to allow incoming dependencies from other modules" [F50]. Por eso `ApiDeSaldo` y `EventoDeRechazo` van en `saldo/`, y todo lo demás del saldo en subpaquetes que los otros módulos no pueden usar. `copia` y `alertas` son módulos aparte, y no partes del saldo, porque son del equipo de plataforma, operación y seguridad; el saldo es del de saldo e integraciones [S51].

---

## 2. Regla de dependencias y cómo se verifica (tarea 7.2)

### 2.1 Las reglas

| # | Regla | Restricción | Cómo se verifica | Qué la hace fallar |
|---|-------|-------------|------------------|--------------------|
| 1 | Entre módulos, solo la API: ningún módulo usa un subpaquete de otro | RES-02, RES-18 | **Prueba:** `ApplicationModules.of(...).verify()` de Spring Modulith, que rechaza "all references to types that reside in application module internal packages" [F50] | Cuenta, copia o alertas importan algo de `saldo.aplicacion`, `saldo.dominio` o `saldo.salida` |
| 2 | Sin ciclos entre módulos; el saldo no depende de ningún módulo y los demás solo del saldo | RES-02, RES-18 | **Prueba:** la misma; "no cycles on the application module level" y "explicitly allowed application module dependencies only", declaradas en el `package-info.java` de cada módulo [F50] | El saldo importa algo de cuenta, o alertas importa algo de copia |
| 3 | El núcleo del saldo no importa el framework, JDBC, los adaptadores ni los protocolos | RES-07, RES-19 | **Prueba:** ArchUnit, `noClasses().that().resideInAnyPackage(...).should().dependOnClassesThat()` [F53] | Una anotación de transacción en el caso de uso, o un tipo del protocolo de un proveedor en el dominio |
| 4 | Orden fijo: pieza → AplicarOperacion → admisión → caso de uso | RES-14 | **Compilador:** en `saldo.aplicacion`, solo `AplicarOperacion` y los puertos de salida son públicos; `Admision` y `OperacionDeSaldo` son del paquete, y la implementación de `AplicarOperacion` llama primero a la admisión | Una pieza que intente llamar al caso de uso no compila |
| 5 | El adaptador no cancela la espera de la confirmación | RES-20 | **Prueba:** ArchUnit, con la condición `callMethod` [F53] sobre `Statement.cancel` y `Statement.setQueryTimeout`. **Revisión:** la configuración del rol del saldo deja sin límite el tiempo de la sentencia | Un vencimiento propio en el adaptador, o un límite de tiempo configurado para el rol del saldo |
| 6 | Cada módulo escribe solo en su esquema | RES-02, RES-05 | **La base:** un rol por módulo con permisos solo sobre su esquema (§4.2) | En ejecución, la base rechaza la escritura de un módulo en el esquema de otro |

### 2.2 Las pruebas

Es un fragmento de las dos pruebas, no código de producto. Muestra que la regla está escrita como algo que se ejecuta.

```java
// src/test/java/co/casinoandino/arquitectura/ModulosTest.java
class ModulosTest {
  @Test
  void losModulosSoloSeTocanPorSuApi() {               // reglas 1 y 2
    ApplicationModules.of(CasinoAndinoApplication.class).verify();
  }
}

// src/test/java/co/casinoandino/arquitectura/AnillosDelSaldoTest.java
@AnalyzeClasses(packages = "co.casinoandino.saldo")
class AnillosDelSaldoTest {
  @ArchTest                                            // regla 3
  static final ArchRule nucleoSinInfraestructura = noClasses()
      .that().resideInAnyPackage("..saldo.dominio..", "..saldo.aplicacion..")
      .should().dependOnClassesThat().resideInAnyPackage(
          "org.springframework..", "java.sql..", "javax.sql..",
          "..saldo.entrada..", "..saldo.salida..");

  @ArchTest                                            // regla 5
  static final ArchRule nadieCancelaLaEspera = noClasses()
      .that().resideInAPackage("..saldo.salida.postgres..")
      .should(callMethod(Statement.class, "cancel"));

  @ArchTest                                            // regla 5
  static final ArchRule nadiePoneVencimiento = noClasses()
      .that().resideInAPackage("..saldo.salida.postgres..")
      .should(callMethod(Statement.class, "setQueryTimeout", int.class));
}
```

### 2.3 Cuándo corre

En cada integración, con las demás pruebas. Si una regla falla, la construcción falla y el cambio no llega al laboratorio. Ningún cambio en un elemento crítico sale sin pasar por el laboratorio (RES-16), así que tampoco sale un cambio que rompa la regla. Con esto se responde la pregunta de la sustentación "¿Qué verifica que los módulos no se crucen?" (plan, §7): dos pruebas, el compilador y los permisos de la base, cada uno con una parte de la regla.

**Por qué ArchUnit además de Spring Modulith.** `verify()` mira las fronteras entre módulos, no los anillos de adentro: para Spring Modulith, `saldo.dominio` y `saldo.salida` son por igual internos del saldo. La regla hexagonal (el núcleo no conoce los adaptadores) la verifica ArchUnit. Spring Modulith puede correr reglas de ArchUnit de la biblioteca jMolecules dentro del mismo `verify()` [F50]; se prefiere la prueba explícita porque se lee en la sustentación sin conocer esa biblioteca.

---

## 3. Dueño de cada dato (tarea 7.3)

### 3.1 La tabla

| Dato | Dónde | Quién escribe | Quién lee y cómo |
|------|-------|---------------|------------------|
| Libreta de operaciones (solo agregar) | Base, esquema `saldo` | El módulo de saldo, en el paso indivisible (RES-02, RES-05) | El módulo de cuenta, el saldo y los movimientos del jugador por la API de saldo; el proceso de copia y reporte, por posición (§3.2 y §6) |
| Registro de identificadores procesados, con el resumen y la respuesta guardada | Base, esquema `saldo` | El módulo de saldo, en el mismo paso que la libreta (ADR-03, RES-05) | Solo el módulo de saldo, en la regla de repetidos (RES-06) |
| Saldo de cada jugador | Base, esquema `saldo` | El módulo de saldo: el paso indivisible lo cambia junto con la operación que lo explica (ADR-03); nunca sin ella (RES-02) | El módulo de cuenta, por la API de saldo |
| Cuentas y perfiles de riesgo | Base, esquema `cuenta` | El módulo de cuenta (registro y panel) | El módulo de cuenta, en la evaluación de retiros |
| Marcas de listas restrictivas | Base, esquema `cuenta` | La reconsulta, que es código del módulo de cuenta en otro proceso, a 50 cuentas/s (RES-12) | La evaluación de retiros y el panel del oficial de cumplimiento |
| Depósitos y retiros, con su estado | Base, esquema `cuenta` | El módulo de cuenta; la notificación de la pasarela cambia el estado | El panel del operador y el jugador, en sus páginas |
| Posiciones de la copia y del reporte | Base, esquema `copia` | El proceso de copia y reporte, después de cada acuse (§6.4) | Solo el proceso de copia y reporte, al arrancar o al seguir |
| Pendientes (lo que falla siempre) | Base, esquema `copia` | El proceso de copia y reporte | La guardia de operación [S51] |
| Lista vigente, ~500 MB [S42] | Archivo en el disco local | El módulo de cuenta, al descargar una lista nueva (RES-11) | El módulo de cuenta, en memoria; la reconsulta |
| Registro de rechazos | Archivo de solo agregar en el disco local | El módulo de saldo: las piezas (firma) y el caso de uso (repetición con datos distintos) | El proceso de alertas, por posición en el archivo (§6.4) |
| Posición de las alertas | Archivo en el disco local | El proceso de alertas | Solo el proceso de alertas |

**Un dueño por dato.** Ningún dato tiene dos módulos que lo escriban. Las dos filas que parecen tenerlo no lo tienen:
- **Las marcas.** Las escriben el proceso de peticiones y el de reconsulta, pero siempre con código del módulo de cuenta.
- **El registro de rechazos.** Lo escribe el saldo y lo lee alertas, con el formato que publica el saldo (`EventoDeRechazo`).

### 3.2 Cómo lee la libreta el proceso de copia

El nivel 2 dice "Libreta desde su posición [JDBC]" (fase 5, §4.3), pero no dice por qué código. La regla 4 de la fase 5, §5.3, dice "ningún módulo toca la libreta". Hay dos formas de cumplir las dos cosas:

| | A. Por la API de saldo (propuesta) | B. JDBC de solo lectura en el módulo de copia |
|---|---|---|
| Cómo | `ApiDeSaldo` ofrece "operaciones confirmadas desde una posición", detrás de un puerto de salida nuevo, `LecturaDeLibreta`, que implementa el adaptador de PostgreSQL | El módulo de copia consulta la tabla de la libreta con su propio código |
| Regla de la fase 5 | Se cumple: la copia solo usa la API | Se rompe: otro módulo conoce la tabla de la libreta |
| Si cambia la libreta | Cambia el equipo de saldo, en su módulo | Rompe la copia de otro equipo [S51] |
| Lo que cuesta | Un componente más en el nivel 3, con nota fechada en la fase 5 | Una excepción a la regla, que `verify()` no ve porque es SQL, no código Java |

Es la **decisión 1 del equipo** (§11). En los dos casos el contenedor y la flecha del nivel 2 no cambian: el código corre en el proceso de copia y lee la misma base.

---

## 4. Una base o varias (tarea 7.4)

### 4.1 Una base

**Una sola base, la base del saldo, con un esquema por módulo: `saldo`, `cuenta` y `copia`.**

| Presión | Qué obliga |
|---------|-----------|
| RES-05 | El registro de identificadores y el saldo "en la misma base y en el mismo paso indivisible". Esto ya fija una base para el saldo |
| RES-12 | La reconsulta comparte la base con el saldo; por eso va a 50 cuentas/s y no más rápido |
| RES-01, para el dinero que no es de juego | Los depósitos y los retiros son dinero del jugador. En la misma base heredan la confirmación en 2 de 3 sin costo nuevo; en otra habría que montarles otra vez Patroni, etcd y el quórum |

**Por qué no una segunda base para cuenta y cumplimiento.** No hay una cifra que la pida:
- **Su carga es mínima.** ≈ 0,14 depósitos/s (12.000 al día [S7] ÷ 86.400) y ≈ 0,035 retiros/s [S8], frente a 3.000 operaciones de saldo/s [S6].
- **No alivia a la base.** Separarla no le quita al saldo una carga que se note.
- **Cuesta en operación.** Agrega 3 servidores con su elección a la guardia de 4 personas [S51].

### 4.2 Los esquemas no son decoración

Tres reglas mantienen separados los datos dentro de la misma base:
1. **Sin llaves foráneas ni consultas entre esquemas.** Un retiro guarda el identificador del jugador, pero no una referencia a la tabla del saldo.
2. **Un rol por módulo, con permisos solo sobre su esquema.** Cada módulo tiene su propio grupo de conexiones con su rol; el proceso de copia lee la libreta con un rol de solo lectura. Es la regla 6 de §2.1: la base rechaza en ejecución lo que la prueba rechaza al construir.
3. **El retiro y el depósito no necesitan una transacción entre módulos.** El módulo de cuenta usa el identificador del retiro, o el del pago de la pasarela, como identificador de la operación de saldo. Si el proceso cae entre el descuento y la marca del retiro, al seguir pide el descuento otra vez con el mismo identificador, y el saldo devuelve la respuesta guardada sin descontar dos veces (ADR-03, TAC-04). Es la clave de idempotencia de la saga de la sesión 5, con el saldo como participante.

**Lo que se gana.** La regla 3 es la que permitiría separar la base de cuenta más adelante sin rehacer el código: ningún paso necesita una transacción que cruce los dos esquemas. Es el candidato a umbral "para separar más" del ADR-06 (fase 8).

---

## 5. Mapa de comunicación (tarea 7.5)

**La regla de la sesión 6:** "Preguntar cuando se necesita la respuesta para continuar. Avisar cuando algo ya pasó y a quien publica no le importa qué hacen los demás con eso."

| # | Interacción | Pregunta o avisa | Por qué | ADR o restricción |
|---|-------------|------------------|---------|-------------------|
| 1 | Proveedor → proceso de peticiones (descuento, abono, reversión) | **Pregunta y espera** | El proveedor necesita saber si la operación quedó para cerrar la jugada, y la respuesta solo es verdad con 2 de 3 en disco | ADR-02, ADR-03; RES-01 |
| 2 | Jugador → páginas; personal → panel | **Pregunta y espera** | Necesitan la respuesta en pantalla | — |
| 3 | Módulo de cuenta → API de saldo (depósito, retiro, consulta del saldo) | **Pregunta y espera**, en el mismo proceso | La cuenta no puede marcar un retiro como descontado sin saber que el saldo lo descontó | RES-02 |
| 4 | Retiro → evaluación contra la copia propia | **Pregunta y espera** | Fallo cerrado: sin evaluación no se paga | RES-11, RES-15 |
| 5 | Registro → proveedor de listas | **Pregunta y espera** (p95 ≤ 5 s [S18]) | La cuenta no se abre sin el resultado | ADR-01 |
| 6 | Módulo de cuenta → pasarela (cobro u orden de transferencia) | **Pregunta y espera** | Necesita saber si la pasarela aceptó la orden | RES-15 |
| 7 | Pasarela → notificación del pago | **Avisa**; el casino responde en cuanto la registra | El pago ya pasó y la pasarela no necesita saber qué hace el casino con él, solo que lo recibió | — |
| 8 | Saldo → copia al alterno | **Avisa** respecto a la jugada. El proceso de copia **espera el acuse** del alterno para avanzar su posición | La jugada no necesita la copia para continuar (RES-04). La copia sí necesita el acuse para no perder (§6.4) | ADR-02; RES-04 |
| 9 | Saldo → reporte a la inspección | **Avisa** respecto a la jugada. El proceso de reporte **espera el acuse** del capturador para avanzar su posición (decisión 4, aprobada) | La jugada no necesita el reporte para continuar. Sin acuse, el proceso de reporte no puede saber que no dejó un hueco, y RES-17 no admite huecos | RES-17 |
| 10 | Rechazo → agrupación de alertas | **Avisa** | El rechazo deja un evento y responde; a la pieza no le importa qué hace alertas con él | ADR-04; RES-10 |
| 11 | Alertas → equipo de seguridad | **Avisa** (correo) | El rechazo ya pasó | ADR-04; RES-10 |
| 12 | Lista nueva → reconsulta | **Avisa**: la reconsulta ve la versión nueva del archivo y recorre las cuentas a su ritmo | La descarga no necesita esperar a que se recorran las 350.000 cuentas | ADR-01; RES-11, RES-12 |

### 5.1 La inspección: avisa, y el reporte espera el acuse

La fase 3 (§7) dejó la inspección como aviso "sin presión" y pidió confirmarla aquí. La regla de la sesión 6 la confirma para la jugada: nadie en el camino del saldo necesita la respuesta de la inspección para continuar, y meterla ahí gastaría tiempo de los 250 ms [S14] sin que ninguna regla lo pida.

Pero hay dos esperas distintas, y el diagrama dinámico solo distinguía una:

| Quién | ¿Espera a la inspección? | Por qué |
|-------|--------------------------|---------|
| La jugada | **No** | RES-17 obliga a no dejar huecos, no a reportar antes de responder |
| El proceso de reporte | **Sí, el acuse** | Si avanza su posición sin saber que el capturador guardó el archivo, una caída del envío deja un hueco que nadie ve. Es lo mismo que hace NavSat en FleetCore: "Pregunta hasta el ack del broker; de ahí en adelante, aviso" (sesión 6) |

El sistema de inspección lo opera el propio operador (A2 [F1]), así que el casino puede exigir ese acuse a su capturador.

**Qué cambia.** El paso 13 de la fase 6 (§2.3) dice "No" en la columna "¿Espera?" y se dibujó con `-)`. Pasa a ser como el paso 11: "espera el proceso de reporte, para avanzar su posición; no la jugada", con un paso 14 de acuse. El equipo lo aprobó (§11, decisión 4), y el cambio quedó en una nota fechada al final de la fase 6 (`bloque-4/06-diagrama-dinamico.md` §11), sin tocar su texto aprobado.

### 5.2 Lo que no hay

**Ningún bus en proceso.** Entre módulos nadie avisa: la cuenta le pregunta al saldo (interacción 3) y el saldo no le avisa nada a nadie, porque los que necesitan saber qué pasó leen la libreta o el registro de rechazos. Un bus en proceso perdería el evento "si el proceso cae" (sesión 6). El registro de publicaciones de Spring Modulith lo evita guardando cada evento en una tabla, pero eso es un outbox: una escritura más por operación (§6.2).

---

## 6. Garantías de la asincronía (tarea 7.6)

### 6.1 Qué asincronías hay

Cuatro propias y una que llega de afuera:

| Asincronía | Productor | Consumidor | Interacción del mapa |
|------------|-----------|------------|----------------------|
| Copia al alterno | Módulo de saldo (la libreta) | Proceso de copia y reporte → sistema alterno | 8 |
| Reporte a la inspección | Módulo de saldo (la libreta) | Proceso de copia y reporte → capturador de la inspección | 9 |
| Alertas de rechazos | Módulo de saldo (el registro de rechazos) | Proceso de alertas → equipo de seguridad | 10 y 11 |
| Reconsulta | Módulo de cuenta (la lista nueva) | Proceso de reconsulta → marcas de las cuentas | 12 |
| Notificación de la pasarela | La pasarela | Módulo de cuenta → API de saldo | 7 |

### 6.2 El modelo: un log, sin intermediario

**La libreta ya es el log.** Es de solo agregar (RES-02), cada operación queda en ella en la misma transacción que cambia el saldo (RES-05), y sus filas no se borran. Cada consumidor guarda hasta dónde leyó, como el offset de un grupo de consumidores (sesión 6, "Offset: el consumidor recuerda hasta dónde leyó"). En la tabla de modelos de la sesión 6 es un **log**: "Cada grupo de consumidores, todo · El consumidor (su offset) · … · Sí, desde cualquier offset". El registro de rechazos es un segundo log, en archivo, con un solo consumidor.

**El contraste de la sesión 7, con las cifras de Casino Andino:**

| Aspecto | Intermediario de mensajes | Outbox y cola en la base | Leer la libreta (propuesta) |
|---------|--------------------------|--------------------------|-----------------------------|
| Doble escritura | Existe: hay que resolverla con outbox o CDC | No existe | No existe: el evento es la operación misma |
| Costo en la base | El outbox o el CDC que exige | Una fila por operación y su marca al enviarla: las 2 escrituras por operación del pico pasan a 4, de 6.000 a 12.000 escrituras/s [`bloque-3/03-perfil-de-carga.md`], en el siguiente cuello (~10.000 operaciones/s [F34][S36]) | Ninguno nuevo: S36 ya descontó "las lecturas de fondo" del límite de la base |
| Relectura | Durante la retención | Lo que guarde la tabla | Toda la libreta, sin vencimiento |
| Volumen | Muy alto | "Cientos o pocos miles por segundo" (sesión 7) | 3.000/s en el pico, leídos por lotes |
| Orden | Estricto por partición | Aproximado con varios workers | El de la transacción que escribió (§6.3) |
| Un interesado nuevo | Sin tocar al productor | Un despliegue del monolito | Un consumidor nuevo con su posición; el saldo no se entera |
| Operación | "Un broker crítico": una pieza más para la guardia de 4 [S51], que además pasa por el laboratorio (RES-16) | Nada nuevo | Nada nuevo |

**Lectura.** El outbox resuelve la doble escritura que este sistema no tiene, porque el saldo no publica en ningún lado: solo anota en la libreta. Y la resuelve con una escritura más por operación en el componente que se satura primero. El intermediario agrega una pieza crítica sin una restricción que la pida. Se confirma "Intermediario de mensajes: ninguno" de la fase 5 (§1.2).

### 6.3 Hallazgo H3 · Leer la libreta por número deja huecos

**Qué pasa.** Cada operación de la libreta recibe un número al anotarse, dentro de su transacción. Con miles de transacciones a la vez, una puede tomar el número 100, tardar un poco más y confirmarse después de la que tomó el 101. Si el proceso de copia lee "todo lo mayor que mi posición" justo entre las dos, ve el 101, avanza su posición a 101 y nunca vuelve por el 100. La operación 100 está confirmada en 2 de 3, pero el alterno y la inspección no la reciben nunca. Rompe RES-04 (la copia completa en el alterno, E1 [F1]) y RES-17 ("ya no puede dejar una operación confirmada sin reportar"), y no lo detecta ninguna prueba que corra con una sola transacción a la vez.

**Por qué no se vio antes.** La fase 6 recorre la copia con una sola operación (pasos 9 a 12), y con una sola operación no hay quién se adelante.

**Cómo se resuelve.** Con un mecanismo de la propia base [F52]:
1. Cada fila de la libreta guarda, además de su número, el identificador de la transacción que la escribió (`pg_current_xact_id()`, de tipo `xid8`, que "does not wrap around during the life of an installation").
2. El proceso de copia lee solo las filas cuya transacción es menor que el `xmin` de la instantánea actual (`pg_snapshot_xmin(pg_current_snapshot())`). La documentación lo garantiza: "All transaction IDs less than xmin are either committed and visible, or rolled back and dead". Lo que pasa ese filtro ya no puede cambiar.
3. La posición es el par (transacción, número), y la lectura va en ese orden.

**Lo que cuesta.**
- **Espacio:** 8 bytes más por fila, en la misma escritura. No es una escritura nueva.
- **Atraso:** la copia va atrás de la transacción abierta más vieja. Una operación de saldo dura ~43 ms (fase 6, §3.1), así que el atraso es de milisegundos.
- **Transacciones largas:** una transacción larga detiene la copia mientras dure, pero no le hace perder nada. Por eso la reconsulta marca cada cuenta en su propia transacción corta y ningún proceso deja una transacción abierta en la base.

**Tras la elección del servidor que atiende.** La réplica promovida tiene la misma libreta, con los mismos números de transacción, porque la replicación es física (fase 5, §1.2). Las posiciones también están en la base, confirmadas en 2 de 3. La copia sigue donde iba.

**La variante.** La decodificación lógica del registro de transacciones (CDC) entrega las operaciones en el orden de confirmación, sin el filtro. Pero obliga a operar ranuras de replicación que deben sobrevivir a la elección de Patroni, una pieza que hoy el sistema no tiene. Es la **decisión 2 del equipo** (§11).

**La restricción que deja.** Como RES-20, viene de cómo funciona la tecnología elegida y no de una táctica.

**RES-21**
- Viene de: tecnología (hallazgo H3; la numeración de la libreta y la visibilidad de las transacciones concurrentes [F52]).
- Restricción: Como construimos sobre una base que numera cada operación de la libreta antes de confirmarla, y las transacciones concurrentes no se confirman en el orden de esos números, nuestro sistema **ya no puede** avanzar la posición de la copia o del reporte por ese número: **siempre debe** leer solo las operaciones de transacciones que ya terminaron y avanzar en el orden de la transacción que las escribió.
- Eje que afecta: comunicación.
- Estilo que empuja: el modelo **log** de la orientada a eventos (cada consumidor con su posición). No cambia el estilo del eje; dice cómo se lee el log sin perder.

Aprobada en el punto de control (§11, decisión 2). Quedó registrada con notas fechadas en las fases 2 (§12) y 3 (§14), como se hizo con RES-20.

### 6.4 Las tres garantías de cada asincronía

| Asincronía | Modelo | Cómo no pierde | Cómo tolera duplicados | Qué hace con lo que falla siempre |
|------------|--------|----------------|------------------------|-----------------------------------|
| **Copia al alterno** | Log: la libreta, leída por posición | Lee con la regla de RES-21 y guarda su posición **después** del acuse del alterno, en la base (2 de 3). Si cae antes de guardarla, vuelve a enviar desde la anterior: **al menos una vez** | El alterno guarda cada operación con su número de libreta como clave única y descarta la que ya tiene. Es el mismo mecanismo de ADR-03, del lado de quien recibe ("Llaves únicas en la base: el segundo INSERT falla y se ignora", sesión 6) | Una operación que el alterno rechaza después de **3 intentos con espera creciente [S53]** se aparta a `copia.pendientes`, se alerta a la guardia y la copia sigue con las demás. El dueño de los pendientes es el equipo de plataforma, operación y seguridad [S51]; la guardia la reenvía a mano cuando la corrige. **Un canal caído no es un mensaje que falla siempre**: si el alterno no responde, no se aparta nada, la copia reintenta sin fin y alerta a la guardia después de los mismos 3 intentos |
| **Reporte a la inspección** | Log: la libreta, leída por posición propia | Igual que la copia: RES-21, y posición guardada después del acuse del capturador (§5.1) | El capturador descarta una transacción con un número de libreta que ya capturó; el operador opera el sistema de inspección (A2 [F1]) | Igual que la copia, con su propia fila en pendientes. RES-17 se cumple cuando no queda ninguna transacción pendiente: un pendiente es un hueco abierto y su alerta no se apaga hasta que se reporta |
| **Alertas de rechazos** | Log: el registro de rechazos, leído por posición en el archivo | El rechazo escribe su línea antes de responder (RES-10), y alertas guarda su posición después de enviar la alerta de la ventana. **Lo que se cede, a conciencia:** si cae el servidor de aplicación, se pierden las líneas que aún no estaban en el disco. Se cede porque RES-10 ya acepta "los rechazos y el saldo siguen, sin alerta", y el saldo no depende de ellas | La alerta se identifica por origen y ventana de 1 minuto [S43]. Si alertas cae después de enviar y antes de guardar su posición, el equipo de seguridad recibe dos correos iguales: es un duplicado que no cambia nada | Una línea que no se puede leer se copia a un archivo de ilegibles y alertas sigue. No bloquea a las demás: la escribe el propio saldo, así que una línea ilegible es un error del código, no un ataque |
| **Reconsulta** | Cola con ritmo propio: las cuentas, recorridas en orden | La posición (versión de la lista y última cuenta revisada) se guarda junto con la marca de la cuenta, en la misma transacción ("guardar el último offset procesado junto con el efecto", sesión 6) | La marca es un estado ("la cuenta 881 está o no en la lista N"), no un incremento: repetirla no cambia nada. Es una operación "naturalmente idempotente" (sesión 6) | Una cuenta que no se puede evaluar queda "sin evaluar": sus retiros se retienen, porque el reglamento exige fallo cerrado (RES-15), y aparece en el panel del oficial de cumplimiento |
| **Notificación de la pasarela** | Aviso entrante, con la respuesta del casino como acuse | El casino responde solo después de registrar el pago en la base; si no responde, la pasarela vuelve a notificar | El identificador del pago es el identificador de la operación de saldo (§4.2): una notificación repetida devuelve la respuesta guardada y no abona dos veces (ADR-03) | Una notificación de un pago que el casino no conoce no se aplica: queda en el panel del operador para revisión. Un depósito sin notificación queda "pendiente" y el jugador no ve el abono hasta que llega |

**La pregunta de la sustentación, respondida.** "Esta flecha es asíncrona. ¿Qué pasa si el mensaje llega dos veces?" (plan, §7). En cada flecha, el segundo mensaje encuentra lo que dejó el primero, sea una clave única, una marca que ya es un estado o una respuesta guardada, y no cambia nada. Es la misma idea de ADR-03, aplicada del lado de cada receptor.

---

## 7. Cifras y fuentes nuevas

| ID | Contenido | Razón o enlace |
|----|-----------|----------------|
| S53 | **3 intentos con espera creciente** antes de apartar una operación que el receptor rechaza, en la copia y en el reporte; tras los mismos 3 intentos de un canal que no responde, alerta a la guardia | Es la regla de FleetCore en la sesión 6 ("tres intentos con espera creciente y después al tópico .dlq del consumidor"). La espera no toca la medida de nadie: la copia y el reporte están fuera del camino de la respuesta (RES-04). Agregado el 27 de noviembre de 2026 |
| F52 | PostgreSQL, documentación, "Transaction ID and Snapshot Information Functions" (§9.28.8). https://www.postgresql.org/docs/current/functions-info.html#FUNCTIONS-INFO-SNAPSHOT | `pg_current_xact_id()` "Returns the current transaction's ID"; `xid8` "does not wrap around during the life of an installation"; `xmin`: "All transaction IDs less than xmin are either committed and visible, or rolled back and dead" |
| F53 | ArchUnit, "User Guide" (versión 1.5.1). https://www.archunit.org/userguide/html/000_Index.html | `noClasses().that().resideInAPackage(..).should().dependOnClassesThat()` (§4.1); la condición `ArchConditions.callMethod` (§7.4); `@AnalyzeClasses` y `@ArchTest` para JUnit (§9.1) |

**F50, releída.** Se volvió a leer para esta fase (Spring Modulith 2.2.0). Sostiene tres cosas de §1.3 y §2.1:
- El paquete base es la API.
- Los subpaquetes son internos.
- `verify()` aplica tres reglas: sin ciclos, acceso solo por la API y dependencias permitidas de forma explícita.

**Cuentas.**
- 12.000 ÷ 86.400 = 0,139 ≈ 0,14 depósitos/s.
- 3.000 ÷ 86.400 = 0,035 retiros/s.
- 2 escrituras × 3.000 = 6.000 escrituras/s; con el outbox, 4 × 3.000 = 12.000.

---

## 8. Correspondencia con la plantilla

Borrador de los campos de las secciones 10 y 11, para transcribir en la fase 11. La numeración R# es la de la fase 2, §6 (RES-21 → R21).

**Sección 10. Código y datos**
- Estructura de carpetas: el árbol de §1.1.
- Regla de dependencias y cómo se verifica:
  - Entre módulos, solo la API y sin ciclos: `verify()` de Spring Modulith.
  - El núcleo del saldo no importa el framework, JDBC ni los adaptadores, y el adaptador no cancela la espera de la confirmación: ArchUnit.
  - Orden fijo hasta la admisión: el compilador, con la visibilidad de paquete.
  - Cada módulo escribe solo en su esquema: los roles de la base.
  - Las pruebas corren en cada integración, antes del laboratorio.
- Dueño de cada dato: las once filas de §3.1.
- ¿Una base o varias? Una, con un esquema por módulo. RES-05 obliga a guardar el saldo y los identificadores juntos. La carga de cuenta (≈ 0,14 depósitos/s y 0,035 retiros/s) no paga una segunda base. El retiro y el depósito usan su identificador como clave de la operación de saldo, así que no hay transacción entre módulos y la base de cuenta se puede separar si una cifra lo pide.

**Sección 11. Mapa de comunicación**
- Las doce interacciones de §5, con pregunta o avisa y por qué.
- Modelo: log. La libreta de solo agregar, leída por posición, por la copia al alterno y el reporte a la inspección; el registro de rechazos en archivo, por las alertas; las cuentas en orden, por la reconsulta. Sin intermediario de mensajes.
- Cómo evitan perder mensajes: la posición se guarda después del acuse; se leen solo las transacciones terminadas (R21); la reconsulta guarda su posición con la marca.
- Cómo toleran duplicados: al menos una vez, y cada receptor descarta lo que ya tiene (número de libreta como clave única, marca como estado, identificador del pago como identificador de la operación).
- Qué hacen con los mensajes que fallan siempre: tras 3 intentos con espera creciente, a la tabla de pendientes, con alerta a la guardia, que es su dueña. El reporte a la inspección no se da por cumplido mientras quede un pendiente.

---

## 9. Lo que queda para otras fases

| Qué | Dónde | Por qué allá |
|-----|-------|--------------|
| Umbral "para separar más": separar la base de cuenta y cumplimiento (§4.2) | Fase 8, tarea 8.5 | Es la cifra que pediría una segunda base |
| Umbral del modelo: cuántos consumidores, o qué volumen de relectura, pedirían un intermediario en lugar de leer la libreta | Fase 8, tarea 8.5 | El contraste de §6.2 es el de hoy; el ADR dice cuándo cambia |
| La lectura de la libreta con X1: 6.500 operaciones/s admitidas | Fase 9 | El atraso de la copia con el doble de operaciones |
| H3, junto a H1 y H2, como riesgo para la sustentación | Fase 10 | Ninguna prueba con una sola transacción lo detecta |
| Nota en ADR-02 sobre el tiempo de elección, H1 y H2 | Fase 8, tarea 8.6 | Ya estaba pendiente (fase 6, §7); H3 no toca ADR-02 porque su Decision ("leyendo la libreta, fuera del camino de cada jugada") se cumple igual |

---

## 10. Verificación de la fase

| Comprobación | Estado |
|--------------|--------|
| Las carpetas coinciden con el nivel 3, componente por componente | ✔ §1.2: los diez componentes de la fase 5, §5.1, y `LecturaDeLibreta` (fase 5, §14), cada uno con su archivo |
| La regla de dependencias se verifica con una herramienta o prueba | ✔ §2: dos pruebas, el compilador y los roles de la base, cada regla con su restricción |
| Cada dato tiene un dueño | ✔ §3.1: un solo módulo escribe cada dato |
| Una base o varias, con su presión | ✔ §4: RES-05, RES-12 y RES-01; la carga de cuenta descarta la segunda base |
| El mapa dice pregunta o avisa, con la regla de la sesión 6 | ✔ §5: doce interacciones |
| Cada asincronía tiene sus tres garantías | ✔ §6.4: cinco asincronías, tres columnas cada una |
| Las fuentes se leyeron antes de citarlas | ✔ F52, F53 y F50 leídas el 27 de noviembre de 2026 |
| Cada cifra lleva marca y las cuentas cuadran | ✔ 3.000/s [S6]; 12.000 depósitos [S7]; ~3.000 retiros y 0,035/s [S8]; ~10.000/s [F34][S36]; 6.000 escrituras/s (`bloque-3/03-perfil-de-carga.md`); 6.500/s [S48]; p95 ≤ 5 s [S18]; 250 ms [S14]; ~43 ms (fase 6, §3.1); 1 minuto [S43]; 500 MB, 50 cuentas/s y 350.000 cuentas [S42]; guardia de 4 [S51]; 3 intentos [S53]; cuentas de §7 |
| Las cifras nuevas están registradas | ✔ S53, F52 y F53 en §7 |
| Sin marcas en las restricciones | ✔ RES-21 describe el mecanismo sin nombrar la base; los productos aparecen en las carpetas, las pruebas y la explicación de H3 |
| Los fragmentos Mermaid de las notas en las fases 5 (§14) y 6 (§11) se dibujan sin errores | ✔ Dibujados con mermaid-cli el 27 de noviembre de 2026, sin errores, aplicados sobre el nivel 3 de la fase 5 y la parte 1 de la fase 6: el nivel 3 muestra el módulo de copia, el puerto `LecturaDeLibreta` y su "implementa"; el dinámico numera el acuse como paso 14 |
| El texto aprobado de otras fases no se tocó | ✔ Las notas en las fases 2, 3, 5 y 6 se agregaron al cerrar el punto de control (§11), como secciones fechadas al final de cada una |

---

## 11. Punto de control (cerrado el 27 de noviembre de 2026)

**Decisiones del equipo:** se aprueban las propuestas. Las variantes quedan registradas.

| # | Decisión | Aprobado | Variante | Qué cuesta la variante |
|---|----------|-----------|----------|------------------------|
| 1 | Cómo lee la libreta el proceso de copia (§3.2) | **Por la API de saldo**, con un puerto de salida nuevo, `LecturaDeLibreta`. Nota fechada en la fase 5 para el nivel 3 | JDBC de solo lectura dentro del módulo de copia | Rompe la regla 4 de la fase 5, §5.3, y la excepción no la ve `verify()` porque es SQL; un cambio en la libreta rompe el código de otro equipo |
| 2 | Cómo se arregla H3 (§6.3) | **Leer solo transacciones terminadas, con el `xmin` de la instantánea** [F52], y registrar RES-21 | Decodificación lógica del registro de transacciones (CDC) | Entrega en orden de confirmación, pero agrega ranuras de replicación que deben sobrevivir a la elección de Patroni: una pieza más que operar y que certificar (RES-16) |
| 3 | Qué hacer con lo que falla siempre en la copia y el reporte (§6.4) | **Apartar a pendientes tras 3 intentos [S53], alertar y seguir** | Detener el canal hasta que alguien lo resuelva | Una operación mala deja al alterno atrás entero, y con él la continuidad que exige E1 [F1] |
| 4 | La inspección (§5.1) | **Avisa respecto a la jugada; el proceso de reporte espera el acuse del capturador**. Nota fechada en la fase 6 (paso 13) | Envío sin acuse, como quedó en la fase 6 | No hay forma de saber que no quedó un hueco, y RES-17 no admite huecos |
| 5 | Validación | **Validados** las carpetas (§1), la regla y sus pruebas (§2), los dueños y la base (§3 y §4), el mapa (§5) y las garantías (§6) | — | — |

**Registro en las fases cerradas.** Al cerrar el punto de control se agregaron estas secciones fechadas, sin cambiar el texto aprobado:

| Archivo | Qué se agregó |
|---------|---------------|
| `bloque-4/02-arqueologia.md` §12 | RES-21, con su origen, y el resumen por eje actualizado (21 restricciones) |
| `bloque-4/03-matriz-y-retrato.md` §14 | La fila de RES-21: no cambia el estilo ni el retrato, y cierra la dirección que RES-17 dejaba abierta |
| `bloque-4/05-modelo-c4.md` §14 | El puerto `LecturaDeLibreta` en el nivel 3, con el módulo de copia como quien lo usa |
| `bloque-4/06-diagrama-dinamico.md` §11 | El paso 9 lee con RES-21; el paso 13 espera el acuse del capturador, con un paso 14 de acuse |

La correspondencia con la plantilla sigue la misma regla: RES-21 → R21.

La fase 8 (ADR de estilo) puede arrancar.
