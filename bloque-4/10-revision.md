# Fase 10 — Revisión integral

**Proyecto:** Casino Andino, casino online regulado en Colombia
**Secciones de la plantilla:** 15 (El punto débil) y 16 (Lo que el equipo reconoce y autochequeo)
**Criterio de la rúbrica:** los diez criterios de pregrado. Esta fase no tiene criterio propio: comprueba que los demás alcanzan el nivel "Logrado". "Profundización" es solo de posgrado y no se evalúa.
**Documentos revisados:** `00` a `09` del Bloque 4. Como insumos, `bloque-3/06-adrs.md` (§10, notas del Bloque 4), `bloque-3/04-cuello-de-botella.md`, `bloque-3/correcciones-feedback/` y `bloque-2/02-ficha-contexto.md`.
**Fecha:** 27 de noviembre de 2026

**Método:**
1. **Autoevaluación (10.1).** Cada criterio de la rúbrica (`entrega/widget_entrega.html`, constante `RUB`), con la evidencia que lo sostiene y el riesgo de que un evaluador lo lea distinto.
2. **Trazabilidad (10.2).** Cada caja y flecha de los niveles 1 a 3, cada paso del diagrama dinámico y cada frase del retrato se contrastaron con su tabla de origen. Los siete bloques Mermaid se extrajeron y se dibujaron con mermaid-cli.
3. **Coherencia (10.3).**
   - Se siguió la misma historia por retrato → matriz → estilo → nivel 2 → nivel 3 → carpetas → ADR-06.
   - Se recalcularon con un script 71 cifras derivadas de las fases 1 a 9.
   - Un script cruzó cada `S#` y `F#` citado en el Bloque 4 con su definición.
   - Se buscaron nombres de productos en los archivos que no deben tenerlos.
4. **Autochequeo (10.4).** Los diez puntos de la sección 16 de la plantilla.
5. **Pendientes de las fases.** Los que las fases 6 a 9 dejaron para esta revisión pasan a la lista de riesgos (§5).

**Cómo se aplican las correcciones.** Las fases 1 a 9 tienen el punto de control cerrado y, en este bloque, su texto aprobado no se edita: solo recibe notas fechadas al final. Las correcciones de esta revisión se escriben aquí, con su contenido corregido, y **prevalecen sobre la fase donde difieran**. La fase 11 transcribe la plantilla y arma la presentación desde esta sección cuando haya diferencia. Es la **decisión 2 del equipo** (§9).

---

## Resumen

- **9 hallazgos (H30 a H38), ninguno de severidad alta.** Dos son de severidad media: la numeración repetida de los hallazgos del bloque (H30) y la falta de una fuente única del nivel 3 y del diagrama dinámico (H31). Ninguno cambia un estilo, una restricción, una decisión ni un umbral.
- **Cifras:** las 71 cifras derivadas cuadran. Todas las `S#` y `F#` que cita el bloque están definidas. La excepción es S54, que se menciona como hipótesis y no existe (H35). Una cifra del caso, los 3 o 4 cambios del reglamento al año, se cita sin su marca (H34).
- **Trazabilidad:** los 4 contenedores, los 3 almacenes, las 13 relaciones del nivel 1, las 15 del nivel 2, los 11 componentes del nivel 3, los 14 pasos de la parte 1 del dinámico, los 8 de la parte 2 y las 3 frases del retrato tienen su ADR, `RES-NN`, táctica o cifra. Al nivel 2 le faltan dos relaciones del nivel 1 (H33).
- **Diagramas:** los 5 completos se dibujan sin error. Los 2 fragmentos de las notas fechadas no se dibujan solos (H31). Esta revisión arma el nivel 3 y la parte 1 del dinámico completos y los dibuja sin error (§10).
- **Marcas:** ningún producto aparece en las restricciones, la matriz, el retrato, el estilo deducido, ADR-06, la décima parte ni las notas de `bloque-3/06-adrs.md` §10.
- **Autoevaluación:** los 10 criterios se defienden en "Logrado". Tres tienen riesgo de lectura medio. Quedan 8 riesgos para la sustentación (R14 a R21), con su defensa.
- **Secciones 15 y 16:** las escribe el equipo (decisión 4). Aquí quedan los insumos (§7).

---

## 1. Autoevaluación contra la rúbrica (tarea 10.1)

| # | Criterio | Nivel que reclamamos | Evidencia | Riesgo de lectura |
|---|----------|:--------------------:|-----------|-------------------|
| 1 | Arqueología | Logrado | `02` §2: RES-01 a RES-17, cada una con su ADR y `TAC-NN` o su restricción fija del reglamento, la forma "ya no puede / siempre debe" y su eje. §10 a §12: RES-18 a RES-21, con origen "framework" o "tecnología". §3: lo que no produce regla, con su razón | **Bajo.** RES-15 a RES-17 vienen del reglamento, no de una táctica (`02` §4, decisión 1). RES-20 y RES-21 vienen de la tecnología, no de la entrega 3; la plantilla dice "Viene de: ADR-…, táctica T…" (R20) |
| 2 | Matriz y deducción | Logrado | `03` §2 (17 filas) y §12 a §14 (4 más): estilo que empuja cada restricción, o "no empuja". `03` §3: la restricción decide, no el nombre de la táctica. `04` §2 y §3: un estilo por eje, leído de la matriz; el monolito modular se deduce de dos grupos de filas (`04` §2.2) | **Medio.** Ninguna fila sola dice "monolito modular". La deducción está escrita, pero un evaluador puede leerlo como "un estilo en la sección 5 que no aparece en la matriz" |
| 3 | Retrato con presiones | Logrado | `03` §6: tres frases, cada una con sus `RES-NN` y cifras. §7: dos partes sin presión, dichas con honestidad | Bajo |
| 4 | Alternativa descartada | Logrado | `04` §4: microservicios, con seis motivos y sus cifras (saga en ~3.000/s, la base a ~10.000/s, el tope de 6.500/s, el laboratorio, la guardia de 4). §5: umbral del 75 % del límite medido (~7.500/s). También dice lo que no lo descarta: la latencia | Bajo |
| 5 | C4 niveles 1 y 2 | Logrado | `05` §3 y §4: diagrama y tablas; cada contenedor y flecha importante con su ADR o `RES-NN`; §4.5, lo que no se dibuja y por qué | **Medio**, antes de H33: el nivel 2 no tenía el lanzamiento de juego ni la confirmación de la pasarela, que sí están en el nivel 1. Después de H33, bajo |
| 6 | C4 nivel 3 y código | Logrado | `05` §5 (organización hexagonal visible, regla de dependencias) y §14 (`LecturaDeLibreta`); `07` §1 (carpetas, componente por componente) y §2 (dos pruebas, el compilador y los roles de la base) | Bajo, después de H31 y H32 |
| 7 | Diagrama dinámico | Logrado | `06` §2: ESC-02 en dos partes, con `->>` y `-)`; §3.1: dónde se cumple la medida (43,1 ms de 250 ms; la base es el 97 %); §3.2: A1 a A6, dónde se arriesga | Bajo, después de H31 |
| 8 | Datos y comunicación | Logrado | `07` §3 (dueño de cada dato), §4 (una base, con su presión), §5 (doce interacciones, pregunta o avisa) y §6.4 (cinco asincronías con sus tres garantías) | Bajo |
| 9 | ADR de estilo | Logrado | `08` §2: Context con cifras del sizing, del negocio y del equipo [S51]; Decision en voz activa; siete alternativas; Consequences; umbral para separar (75 %, ~7.500/s) y para volver a juntar (65 %, 6.500/s) | **Medio:** ADR-06 no tiene escenario y su Context no es un escenario copiado (R21). La plantilla le pide "Contexto con cifras", y lo tiene |
| 10 | Extensión y décima parte | Logrado | `09` §2 (X1 no cambia el estilo, eje por eje), §3 (lo primero que se agrega y lo primero que se separaría, con su cuenta), §6 (18 decisiones con presión y veredicto) y §7 (qué se quita y qué se conserva) | Bajo |

---

## 2. Trazabilidad (tarea 10.2)

| Elemento | Cuántos | Con origen | Dónde está el origen |
|----------|--------:|:----------:|----------------------|
| Contenedores del nivel 2 | 4 | 4 | `05` §4.1 |
| Almacenes del nivel 2 | 3 | 3 | `05` §4.2; la base cita ADR-02, ADR-03 y RES-01, RES-02, RES-05 |
| Relaciones del nivel 1 | 13 | 13 | `05` §3.3. Cuatro no tienen ADR (jugador, lanzamiento de juego, notificación de la pasarela y personal de operación): no son flechas importantes y el material solo pide origen en esas |
| Relaciones del nivel 2 | 15 | 15 | `05` §4.3. El diagrama y la tabla tienen las mismas 15 flechas |
| Componentes del nivel 3 | 11 | 11 | `05` §5.1 (diez) y §14 (`LecturaDeLibreta`) |
| Pasos del dinámico, parte 1 | 14 | 14 | `06` §2.3 (1 a 13) y §11 (paso 9 con RES-21, paso 13 que espera, paso 14 nuevo) |
| Pasos del dinámico, parte 2 | 8 | 8 | `06` §2.4 |
| Frases del retrato | 3 | 3 | `03` §6; las partes sin presión, en §7 |
| Carpetas del módulo de saldo | 11 componentes | 11 | `07` §1.2; `EventoDeRechazo` es un tipo, no un componente |

**Lo que no cuadra:**
- Al nivel 2 le faltan dos relaciones que el nivel 1 sí tiene: el lanzamiento de juego hacia los proveedores y la confirmación de la pasarela (H33).
- Dos etiquetas del nivel 3 tienen menos `RES-NN` que su tabla (H32).

---

## 3. Coherencia (tarea 10.3)

### 3.1 La misma historia en todos los artefactos

| Artefacto | Código | Despliegue | Comunicación |
|-----------|--------|-----------|--------------|
| Retrato (`03` §6) | Módulos por área; el saldo alrededor de un núcleo que no conoce proveedores | Una aplicación sobre una base, con procesos de fondo del mismo despliegue | Pregunta en el camino del saldo y del retiro; avisa a quienes llegan después |
| Matriz (`03` §4) | Hexagonal (RES-06, 08, 14, 19, 20) y capa anticorrupción (RES-07) | Una base y un despliegue (RES-05, 13); procesos aparte (RES-04, 10, 12) | Pregunta y espera (RES-01, 15); eventos fuera del camino (RES-04, 10, 21) |
| Estilo (`04` §3) | Hexagonal en saldo, simple en el resto | Monolito modular, una imagen en varios procesos | Pregunta en el camino; avisa desde la libreta |
| Nivel 2 (`05` §4) | — | 1 proceso de peticiones, 3 de fondo, 1 base | Síncronas: RES-01 y RES-15; asíncronas: RES-04, 10, 12 y 17 |
| Nivel 3 (`05` §5 y §14) | Adaptadores de entrada → núcleo (aplicación y dominio) → adaptadores de salida | — | — |
| Carpetas (`07` §1) | `entrada/`, `aplicacion/`, `dominio/`, `salida/` | Cuatro perfiles de una imagen | — |
| Mapa (`07` §5 y §6) | — | — | Log sin intermediario; cada asincronía con sus tres garantías |
| ADR-06 (`08` §2) | Hexagonal con capa anticorrupción y orden fijo | Una imagen en cuatro procesos sobre una base de tres servidores | Pregunta en el camino; avisa con un log |

**Resultado:** cuentan la misma historia. Ningún estilo aparece en un artefacto sin salir de la matriz. Las restricciones que nacieron después de la fase 4 (RES-18 a RES-21) no cambiaron ningún eje (`03` §12 a §14).

### 3.2 Cifras derivadas

Se recalcularon **71** cifras: márgenes y equipos (fase 1), reconsulta y conteos por eje (fase 2), carga de cuenta y cumplimiento (fase 3), umbral (fase 4), tiempos de Patroni y reparto del tope (fase 5), tiempo de la operación, drenaje y holguras (fase 6), escrituras con el outbox (fase 7), umbrales con el límite de diseño y el pesimista (fase 8), y X1, los grupos de base, el enlace, la décima parte y la guardia (fase 9). **Las 71 cuadran.**

### 3.3 Cifras con origen

| Comprobación | Resultado |
|--------------|-----------|
| Cada `S#` y `F#` citado en el Bloque 4 está definido en los bloques 2 a 4 o en las correcciones | ✔, salvo **S54**: aparece en `09` §12, decisión 4, como "un supuesto nuevo (S54) sin fuente" de una variante que no se adoptó (H35) |
| Cifras nuevas del bloque, cada una definida una sola vez y en la fase donde nace | ✔ S51 (`01` §4.2), S52 (`05` §1.5), S53 (`07` §7), F46 a F51 (`05` §1.5), F52 y F53 (`07` §7) |
| Cifras del sizing iguales a las del Bloque 3 corregido | ✔ 3.000 y 4.000/s; ~10.000/s (7.000 a 14.000); 3,3 (2,3 a 4,7); 6.500/s; 229 s; 57 % y 30,6 M; ~7.100/s; ~90.000; 6.900/s; 13,0 s y ~52 s; ~43 ms de 250 ms |
| Cifras del caso con su marca | ✔, salvo "3 o 4 cambios del reglamento al año", que se cita como "(ficha, 'Cambio')" sin marca. La ficha la marca [F13][F14][F15] (`bloque-2/02-ficha-contexto.md` §5) (H34) |
| La "lectura de fondo" que cita ADR-06 en la condición (c) | ✔ S36 descontó la copia y la extracción, 3.000 + 3.000 lecturas/s (`bloque-3/04-cuello-de-botella.md` §2.3) |

### 3.4 Marcas y ADR

- **Sin productos** en `02`, `03`, `04`, `08` y `09`, ni en `bloque-3/06-adrs.md` §10. Se buscó Java, Spring, Modulith, PostgreSQL, Patroni, etcd, ArchUnit, JDBC, `xmin` y `xid8`, además de los intermediarios más comunes. Los productos solo aparecen en `05` (tecnología del C4 y tablas de fuentes) y en `07` (carpetas, pruebas y el mecanismo de H3), que es donde los permite la decisión 2 del plan.
- **Los ADR del Bloque 3 no se reescribieron.** `git show --numstat 90b0313` da 19 líneas agregadas y 0 borradas en `bloque-3/06-adrs.md`: es la sección §10, "Notas del Bloque 4".
- **ADR-06 no tiene escenario**, como ADR-05 (`08` §1). La regla "el Context es el escenario copiado" no se le aplica. El Context tiene cifras con su marca.

### 3.5 Los diagramas

| Diagrama | Dónde | ¿Se dibuja? |
|----------|-------|:-----------:|
| Nivel 1 | `05` §3 | ✔ |
| Nivel 2 | `05` §4 | ✔ |
| Nivel 3 | `05` §5 | ✔ |
| Agregado al nivel 3 (`LecturaDeLibreta`) | `05` §14 | ✗ Solo: es un fragmento sin tipo de diagrama (H31) |
| Dinámico, parte 1 | `06` §2.1 | ✔ |
| Dinámico, parte 2 | `06` §2.2 | ✔ |
| Cambio de los pasos 9, 13 y 14 | `06` §11 | ✗ Solo: es un fragmento sin tipo de diagrama (H31) |
| **Nivel 3 completo** | §10.1 de esta fase | ✔ |
| **Dinámico, parte 1 completa** | §10.2 de esta fase | ✔ |
| **Nivel 2 con las dos relaciones de H33** | §10.3 de esta fase | ✔ |

La fase 7 (§10) dibujó los fragmentos "aplicados" sobre su diagrama base, pero el resultado no quedó escrito en ningún archivo. §10 lo deja escrito.

---

## 4. Hallazgos y correcciones

La numeración continúa la del Bloque 3, que llegó a H25. H26 a H29 son los nombres nuevos de H1 a H4 de las fases 6, 7 y 9 (H30, decisión 1 de §9).

| # | Severidad | Hallazgo | Corrección | Archivos |
|---|-----------|----------|-----------|----------|
| **H30** | Media | **Hallazgos con números repetidos.** Las fases 6, 7 y 9 numeraron sus hallazgos H1 a H4. El Bloque 2 ya usó H1 a H9 y el Bloque 3 continuó desde H10 hasta H25. En la sustentación, "H2" señala dos cosas distintas. Rompe la regla de identificadores estables de `CLAUDE.md` | **Aplicada (decisión 1):** equivalencia fija, sin tocar las fases cerradas: H1 → **H26**, H2 → **H27**, H3 → **H28**, H4 → **H29**. La plantilla y la presentación usan H26 a H29; esta revisión, también | Esta fase; en la fase 11, `plantilla-entrega.md` y la presentación |
| **H31** | Media | **El nivel 3 y la parte 1 del dinámico no tienen una fuente única.** Las notas fechadas de `05` §14 y `06` §11 traen solo las líneas que cambian, y esos fragmentos no se dibujan solos ("No diagram type detected"). Por el plan (§5), el Mermaid de los markdown es la fuente de la presentación. Sin un bloque completo, la fase 11 tendría que armarlo al vuelo | **Aplicada:** §10.1 y §10.2 traen el nivel 3 y la parte 1 completos, con los fragmentos ya aplicados. Se dibujaron sin error. Son la fuente de esos dos diagramas en la fase 11 | Esta fase |
| **H32** | Baja | **Etiquetas del nivel 3 con menos restricciones que su tabla.** La caja de "Libreta en PostgreSQL" dice RES-01, RES-03, RES-19; la tabla (`05` §5.1) agrega RES-05, y la nota de `05` §13 le agrega RES-20. La caja de `LecturaDeLibreta` dice RES-04, RES-21; su tabla (`05` §14) dice RES-04, RES-17, RES-21 | **Aplicada** en el nivel 3 completo (§10.1): "RES-01, RES-03, RES-05, RES-19, RES-20" y "RES-04, RES-17, RES-21" | Esta fase |
| **H33** | Baja | **Al nivel 2 le faltan dos relaciones del nivel 1:** Casino Andino → proveedores ("Lanzamiento de juego") y pasarela → Casino Andino ("Confirmación del pago"). En el nivel 2, la confirmación solo aparece como texto en la fila de la pasarela (`05` §4.3). Las dos las atiende el proceso de peticiones. Además, la caja de la base no menciona los pendientes del esquema `copia` (`07` §3.1) | **Aplicada (decisión 3):** el nivel 2 de §10.3, con las dos flechas (sin ADR, como en el nivel 1) y "posiciones y pendientes" en la caja de la base. Se dibuja sin error y sin enredarse | Esta fase; en la fase 11, la presentación y la sección 7 de la plantilla (17 relaciones en lugar de 15) |
| **H34** | Baja | **"3 o 4 cambios del reglamento al año" sin marca.** Aparece en `03` §5.1 y §10, en `04` §9 (decisión 4), en la condición (b) de ADR-06 (`08` §2) y en sus borradores de plantilla, citado como "(ficha, 'Cambio')". La ficha lo marca [F13][F14][F15] | **Aplicada:** la cifra es **3 o 4 cambios del reglamento al año [F13][F14][F15]**. La fase 11 la transcribe con su marca. No cambia ninguna cuenta: los 4 a 6 cambios al año siguen debajo de ~13 | Esta fase; en la fase 11, secciones 5 y 12 de la plantilla |
| **H35** | Baja | **S54 mencionado y no definido.** `09` §12, decisión 4, dice "un supuesto nuevo (S54) sin fuente" para una variante que no se adoptó. Es el mismo caso de S52 en las fases 3 y 4, que la fase 5 aclaró (`05` §1.5), y el de H12 en el Bloque 3 | **Aplicada:** S54 no existe. La mención era hipotética, y **el siguiente supuesto libre es S54**. La última cifra del proyecto sigue siendo S53, y la última fuente, F53 | Esta fase |
| **H36** | Baja | **El Context de ADR-06 no lista todas las restricciones que sostienen su Decision.** Faltan RES-12 (la reconsulta en su propio proceso), RES-18 (las pruebas de frontera que la Decision promete) y RES-19 (la transacción en el adaptador, que también empuja hexagonal) | **Sin cambio en ADR-06** (los ADR no se reescriben). La lista del Context dice "las restricciones que deciden", y estas tres no deciden un eje: lo refuerzan. Se registra aquí para responder si se pregunta: la lista completa está en la matriz (`03` §2 y §12 a §14) | Esta fase |
| **H37** | Baja | **La fila de las marcas de listas dice que las escribe "la reconsulta"** (`07` §3.1), pero el párrafo siguiente dice que las escriben el proceso de peticiones y el de reconsulta, siempre con código del módulo de cuenta | **Aplicada:** quién escribe es **el módulo de cuenta: en el proceso de peticiones, al registrar una cuenta, y en el proceso de reconsulta, a 50 cuentas/s (RES-12)**. La fase 11 transcribe esta fila | Esta fase; en la fase 11, sección 10 de la plantilla |
| **H38** | Baja | **El conteo de relaciones del nivel 2 en el borrador de la plantilla** (`05` §10) dice "las quince de §4.3". Con H33 serían diecisiete | **Aplicada (decisión 3):** el borrador se transcribe con "las diecisiete relaciones": las quince de `05` §4.3 y las dos de H33 | Fase 11 |

**Fases cerradas que se tocan:** ninguna. Las correcciones viven en esta fase y la fase 11 las lleva a la plantilla y a la presentación (decisión 2).

---

## 5. Riesgos para la sustentación

No son errores, pero un evaluador podría leerlos distinto o preguntar por ellos. Continúan la numeración del Bloque 3 (R1 a R13). Aquí `R#` es un riesgo; las restricciones se escriben siempre `RES-NN`, porque en los borradores de la plantilla `R#` es una restricción (`02` §6).

| # | Riesgo | De dónde | Defensa |
|---|--------|----------|---------|
| R14 | **La espera cancelada por un fallo del proceso de la base** (H27, antes H2). RES-20 impide que la aplicación cancele la espera, pero si el proceso que atiende la transacción falla y el servidor sigue vivo, la operación puede quedar visible sin copia [F47] | `06` §5.2; `08` §2, "No resuelve" | Es un límite documentado de la base, no una decisión nuestra, y está escrito en el "No resuelve" de ADR-06. Lo que la aplicación controla, lo cubre RES-20, y la prueba de la regla 5 lo verifica (`07` §2). No hay cifra de cuántas veces pasa |
| R15 | **Un fallo de cuenta y cumplimiento puede tumbar el proceso que atiende el saldo**, porque los dos módulos corren en el mismo proceso | `03` §5.1; `08` §2, "Paga" | Se acepta a conciencia: el requisito más bajo, 99,5 %, se cumple junto al más alto, 99,9 % [S13]. No hay incidente ni cifra que pida separarlos. Si apareciera, la regla 3 de `07` §4.2 deja separar la base de cuenta sin rehacer el código |
| R16 | **H26, H27 y H28 (antes H1 a H3) no los detecta ninguna prueba con una sola transacción.** Salen de leer la documentación de la base [F47][F52], no de un ensayo | `07` §9 | Cada uno tiene su mecanismo: el modo estricto (H26), la regla 5 con ArchUnit (H27) y el filtro por `xmin` (H28). Lo que falta es un ensayo con concurrencia y una caída del servidor. Es lo que habría que correr en la prueba de capacidad antes de operar; este bloque no escribe código |
| R17 | **La prueba de capacidad debe leer a la tasa del tope** (H29, antes H4). Si mide con las lecturas del pico normal, el límite y el tope salen altos, y el drenaje podría pasar de 300 s | `09` §4.3 | Queda en `09` y aquí, sin tocar ADR-05 (`09` §12, decisión 5). No cambia ninguna Decision: precisa cómo se corre la prueba que ADR-05 ya exige |
| R18 | **El tope repartido fijo rechaza de más** cuando la carga llega despareja entre los dos procesos de peticiones de X1 | `09` §4.1 | Nunca deja pasar de más: la suma no supera 6.500/s y RES-13 se cumple. El conteo común lo evitaría a cambio de una pieza en el camino de cada operación. Falta la cifra de cuánto se desbalancea la carga |
| R19 | **TAC-02 no se cumple literal.** ADR-02 dice que la caída se detecta con una señal de vida de 150 a 300 ms; con la tecnología elegida se declara en ~25 s y la elección completa toma ≈ 28 s [S52], con ~2 s de margen frente a los 30 s de S40 | `05` §1.4; nota en `bloque-3/06-adrs.md` §10 | La medida de ESC-02 se cumple: 0 confirmadas perdidas y restablecimiento en ≤ 15 min. Aunque la elección tardara el doble, 60 s, quedarían 180.000 operaciones sin respuesta; con 4 envíos [S46] drenan en 720.000 ÷ 6.900 ≈ 104 s, por debajo de los 300 s de ESC-02. La alternativa, otra base, dejaba sin fuente todo el sizing (`05` §12, decisión 3) |
| R20 | **RES-20 y RES-21 no vienen de la entrega 3.** La plantilla pide "Viene de: ADR-…, táctica T…" y la primera casilla del autochequeo dice "Cada restricción viene de un ADR o táctica de la entrega 3" | `02` §11 y §12 | La hoja de la sesión 1 pide al menos una restricción del framework, y RES-18 y RES-19 la cumplen. RES-20 y RES-21 son del mismo tipo: las impone la tecnología elegida para cumplir ADR-02 y ADR-03. Cada una dice su origen; no se disfrazan de táctica |
| R21 | **¿Cuatro procesos de una imagen son cuatro contenedores?** El material dice "si se despliega junto, es un solo contenedor" | `05` §4.1 y §7 | Un contenedor del C4 es lo que se ejecuta aparte. Los procesos de fondo se ejecutan aparte y tienen su propio fallo, como el worker de ReservaLab ("mismo código · otro proceso"). Los módulos de saldo y cuenta sí van juntos, dentro del proceso de peticiones |

**Las preguntas que anuncia el material** (`00` §7) tienen respuesta escrita: contenedor y ADR (`05` §4.1 y §7), qué verifica los módulos (`07` §2.3), mensaje duplicado (`07` §6.4), por qué no microservicios (`04` §4 y `08` §4), la mitad del equipo (`09` §8) y la cifra que cambia el estilo (`08` §4).

---

## 6. Autochequeo de la plantilla (tarea 10.4)

| Punto del autochequeo | ¿Se cumple? | Evidencia |
|-----------------------|:-----------:|-----------|
| Cada restricción viene de un ADR o táctica de la entrega 3 | ✔ con matiz | RES-01 a RES-14 vienen de ADR-01 a ADR-05 y sus tácticas (`02` §2). RES-15 a RES-17 vienen del reglamento, RES-18 y RES-19 del framework, y RES-20 y RES-21 de la tecnología. Cada una dice su origen (R20) |
| Cada frase del retrato tiene una presión detrás, o decimos que no la tiene | ✔ | `03` §6 y §7 |
| El estilo se deduce de la matriz; no lo escogimos antes | ✔ | Ningún estilo aparece en las fases 1 y 2; `04` §2 lee cada eje de la matriz |
| Descartamos el estilo tentador con una cifra o restricción, y dimos el umbral para elegirlo | ✔ | `04` §4 y §5: ~7.500/s, 75 % del límite medido |
| En C4, cada caja tiene nombre, tipo y tecnología, y cada flecha dice qué cruza y cómo | ✔ | `05` §4.1 a §4.3 y §5.1; con H33, también las dos relaciones que faltaban |
| Cada contenedor y cada flecha importante cita su ADR o restricción | ✔ | §2 de esta fase |
| El nivel 3 y la estructura de carpetas cuentan la misma historia | ✔ | `07` §1.2, con el nivel 3 completo de §10.1 |
| El diagrama dinámico recorre la operación crítica y muestra dónde se cumple la medida | ✔ | `06` §1 y §3, con la parte 1 completa de §10.2 |
| Si hay asincronía, explicamos cómo no perder ni duplicar | ✔ | `07` §6.4: cinco asincronías con sus tres garantías |
| El ADR de estilo tiene umbrales en las dos direcciones | ✔ | `08` §2: 75 % para separar y 65 % para volver a juntar |

---

## 7. Secciones 15 y 16: insumos para el equipo (tarea 10.5)

*Estas dos secciones las aporta el equipo (plan, tarea 10.5). No se redactan aquí: se dejan los insumos para que el equipo elija y escriba. Si el equipo lo pide, se propone un borrador.*

### 7.1 Sección 15: candidatas a la pregunta que más tememos

| Pregunta posible | Respuesta corta que ya existe | Evidencia |
|------------------|-------------------------------|-----------|
| "¿Por qué no microservicios? ¿Qué cifra lo descarta?" | La saga en cada una de las ~3.000 operaciones/s y la base a ~10.000/s, que no se mueve al partir la aplicación | `04` §4.2; ADR-06 |
| "Si cuenta y cumplimiento falla, ¿se cae el saldo?" | Sí, y se acepta: 99,5 % se cumple junto a 99,9 % [S13]; el umbral para separar existe | R15; `08` §2 |
| "ADR-02 dice 150 a 300 ms. ¿Por qué tarda 28 s?" | La medida se cumple; el mecanismo literal no. Con el doble del tiempo, el drenaje sigue en ~104 s < 300 s | R19; `05` §1.4 |
| "¿Qué pasa si el proceso de la base falla mientras espera la réplica?" | Es un límite de la base que la aplicación no controla; está en el "No resuelve" | R14; `06` §5.2 |
| "Cuatro procesos de una imagen, ¿son cuatro contenedores o uno?" | Cuatro: se ejecutan aparte y tienen su propio fallo | R21; `05` §4.1 |

### 7.2 Sección 16: candidatas a la decisión de estilo menos segura

| Decisión | Por qué podría ser la menos segura | Dónde |
|----------|------------------------------------|-------|
| Cuenta y cumplimiento en el mismo proceso que el saldo | Comparten el fallo, y la única defensa es que no hay incidente que lo muestre | `03` §5.1; `08` §2 |
| Leer la libreta en lugar de un intermediario | Depende de que haya 2 consumidores; el tercero dispara la condición (c) de ADR-06 | `07` §6.2; `08` §2 |
| Los rechazos en un archivo local | Se pierden las líneas que no estaban en disco si cae el servidor | `05` §4.4; `07` §6.4 |
| Cuatro procesos en lugar de dos | Una pieza más que operar para una guardia de 4 [S51] | `05` §12, decisión 2 |
| El tope repartido fijo en X1 | Rechaza de más con carga despareja, sin una cifra de cuánto | R18; `09` §4.1 |

**Números débiles que las fases señalaron:** S52 (los ~3 s de promoción y conexión, sin fuente; de ellos dependen los ~2 s de margen), S53 (los 3 intentos, tomados de un caso de clase), S36 (el límite de la base, que viene del Bloque 3) y el desbalance de la carga en X1, sin cifra.

---

## 8. Verificación de la fase

| Comprobación | Estado |
|--------------|--------|
| Los 10 criterios de pregrado tienen nivel y evidencia | ✔ §1 |
| Las cifras derivadas se recalcularon y cuadran con la ficha y el Bloque 3 | ✔ 71 cifras, 0 diferencias (§3.2) |
| Cada cifra de un ADR o de una fase se rastrea hasta una `F#` o un `S#` | ✔ §3.3, después de H34 y H35 |
| El Context de cada ADR coincide con su escenario | ✔ ADR-01 a ADR-04 no cambiaron: solo se les agregó la nota de §10 (19 líneas agregadas, 0 borradas). ADR-05 y ADR-06 no tienen escenario (§3.4) |
| La priorización suma 18 y respeta los límites | ✔ No cambió en el Bloque 4: 4 + 3 + 3 + 3 + 2 + 1 + 1 + 1 = 18, un solo atributo en 4 |
| Ningún escenario, restricción, retrato, matriz ni ADR nombra productos | ✔ §3.4 |
| Cada caja, flecha y frase del retrato tiene su origen | ✔ §2, después de H33 |
| Los diagramas se dibujan sin errores | ✔ Los 5 completos de las fases y los 3 de §10; los 2 fragmentos se resuelven en §10 (H31) |
| Los 10 puntos del autochequeo están marcados con evidencia | ✔ §6 |
| Los pendientes que las fases 6 a 9 dejaron para esta fase están resueltos | ✔ `06` §7 → R14; `07` §9 → R16; `08` §6 → R14 y R15; `09` §11 → R17 y R18 |
| Cada `H#` y `R#` nuevo es único | ✔ H30 a H38 siguen a H25 del Bloque 3; H26 a H29 son H1 a H4 de las fases 6, 7 y 9 (decisión 1); R14 a R21 siguen a R13 |
| Ningún texto aprobado de una fase cerrada se tocó | ✔ Esta fase solo agrega `bloque-4/10-revision.md` |
| La presentación HTML dice lo mismo que los markdown | Pendiente: la presentación del Bloque 4 se arma en la fase 11 |

---

## 9. Punto de control (cerrado el 27 de noviembre de 2026)

**Decisiones del equipo:** se aprueban las cuatro recomendaciones. Las variantes quedan registradas.

| # | Decisión | Aprobado | Variante | Qué costaba la variante |
|---|----------|----------|----------|-------------------------|
| 1 | Numeración de los hallazgos del bloque (H30) | **Equivalencia fija H1 → H26, H2 → H27, H3 → H28 y H4 → H29**, escrita solo aquí; la plantilla y la presentación usan H26 a H29 | A. Nota fechada en cada fase que los nombra (`02`, `03`, `05`, `06`, `07`, `08`, `09`). B. Conservarlos con el calificativo "del Bloque 4" | A: siete notas para un cambio de nombre. B: "H2" seguía nombrando dos cosas en el proyecto, y la regla de identificadores estables quedaba rota |
| 2 | Dónde viven las correcciones | **En esta fase, que prevalece** sobre las fases donde difieran, como la carpeta de correcciones del Bloque 3 | A. Editar las fases directamente, como hizo la revisión del Bloque 3. B. Nota fechada en cada fase afectada | A: rompía la regla que el Bloque 4 siguió en las fases 5 a 9 (texto aprobado intacto). B: más archivos tocados por correcciones de severidad baja |
| 3 | Las dos relaciones que faltan en el nivel 2 (H33) | **Se agregan**: el nivel 2 de §10.3, con 17 relaciones, es la fuente de ese diagrama en la fase 11 | Declararlas en "Lo que no se dibuja" (`05` §4.5): ninguna tiene ADR | El nivel 2 seguía sin decir qué contenedor atiende dos relaciones del nivel 1, y el criterio pide diagramas "completos" |
| 4 | Secciones 15 y 16 | **El equipo las escribe** con los insumos de §7 | Que Claude proponga un borrador de las dos | Ninguno de forma, pero la plantilla las pone en voz del equipo y el plan las deja al equipo |

**Fuentes de la fase 11.** Donde esta fase y una fase anterior difieran, la plantilla y la presentación se toman de aquí: H26 a H29 en lugar de H1 a H4 (H30), los tres diagramas de §10 (H31 a H33), [F13][F14][F15] en los cambios del reglamento (H34), la fila de las marcas de listas (H37) y las diecisiete relaciones del nivel 2 (H38).

La fase 11 (integración) puede arrancar. La presentación no depende de las secciones 15 y 16; la transcripción de la plantilla las espera del equipo.

---

## 10. Diagramas completos (corrección H31)

Fuente de estos diagramas para la fase 11. Los tres se dibujaron con mermaid-cli el 27 de noviembre de 2026, sin errores.

### 10.1 Nivel 3, con `LecturaDeLibreta` (fase 5, §5 y §14; H32)

```mermaid
---
title: Nivel 3 · Módulo de saldo e integraciones · Proceso de peticiones
---
flowchart TB
  proveedores["<b>Proveedores de juego (5)</b><br/>[Sistema externo]"]:::externo
  cuenta["<b>Módulo de cuenta y cumplimiento</b><br/>[Otro módulo del mismo proceso]<br/>Depósitos y retiros"]:::otro
  copia["<b>Módulo de copia y reporte</b><br/>[Otro módulo · proceso de copia y reporte]<br/>Copia al alterno y reporte a la inspección"]:::otro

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
        puertoLectura["<b>LecturaDeLibreta</b><br/>[Puerto de salida]<br/>Operaciones terminadas desde una posición<br/>RES-04, RES-17, RES-21"]:::comp
      end
      subgraph dominioAnillo["Dominio"]
        dominio["<b>Libreta y regla de repetidos</b><br/>Saldo nunca negativo; misma clave<br/>con datos distintos se rechaza<br/>RES-02, RES-06"]:::comp
      end
    end
    subgraph salida["Adaptadores de salida"]
      jdbc["<b>Libreta en PostgreSQL</b><br/>[JDBC, transacción explícita]<br/>RES-01, RES-03, RES-05, RES-19, RES-20"]:::comp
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
  copia -->|"Operaciones desde su posición"| api
  api -->|"Lectura por posición"| puertoLectura
  puerto --> admision
  admision -->|"Operación admitida"| caso
  caso -->|"Aplica la regla"| dominio
  caso -->|"Paso indivisible"| puertoLibreta
  caso -->|"Repetición con datos distintos"| puertoRechazos
  jdbc -. implementa .-> puertoLibreta
  archivo -. implementa .-> puertoRechazos
  jdbc -. implementa .-> puertoLectura
  jdbc -->|"Transacción [JDBC]"| base
  archivo -->|"Línea nueva"| rechazos

  classDef externo fill:#8a8a8a,color:#fff,stroke:#6b6b6b
  classDef otro fill:#9dc3e6,color:#0b2a4a,stroke:#3c7fc0
  classDef comp fill:#85bbf0,color:#0b2a4a,stroke:#5d82a8
  classDef db fill:#438dd5,color:#fff,stroke:#3c7fc0
  style saldo fill:none,stroke:#444,stroke-dasharray:6 4
  style nucleo fill:#eef4fb,stroke:#5d82a8
```

### 10.2 Dinámico, parte 1, con los pasos 9, 13 y 14 (fase 6, §2.1 y §11)

```mermaid
---
title: Dinámico · Abono de una ronda de crash en el pico · Casino Andino
---
sequenceDiagram
  autonumber
  participant P as Proveedor de juego<br/>(crash)
  participant A as Proceso de peticiones
  participant R as Registro de rechazos
  participant B as Base del saldo<br/>servidor que atiende
  participant Q as Base del saldo<br/>réplicas (2)
  participant C as Proceso de copia<br/>y reporte
  participant S as Sistema alterno
  participant I as Sistema de inspección

  rect rgb(230, 240, 252)
    Note over P,Q: Camino de la respuesta. p99 ≤ 250 ms medido en el operador [S14]
    P->>A: Abono firmado, con su identificador [HTTPS, protocolo del proveedor]
    Note over A: Pieza del proveedor: traduce y verifica la firma, 0,045 ms [F36]
    opt Firma inválida (ADR-04)
      A-)R: Evento de rechazo [archivo de solo agregar]
      A-->>P: Rechazo, sin tocar el saldo
    end
    Note over A: Admisión: 3.000/s de un tope de 6.500/s [S48]. Un abono pasa aun en el tope
    A->>B: Paso indivisible: busca el identificador, aplica la regla, anota operación e identificador [JDBC]
    B->>Q: Registro de la libreta [replicación síncrona, quórum ANY 1]
    Q-->>B: En disco en la más rápida de las dos
    B-->>A: Confirmado, 2 de 3 en disco
    A-->>P: Resultado y saldo nuevo. ~43 ms de 250 ms
  end

  rect rgb(240, 240, 240)
    Note over C,I: Después de responder. Nadie en el camino de la respuesta espera esto (RES-04, RES-17)
    C->>B: Libreta desde la última posición, solo transacciones terminadas (RES-21) [JDBC]
    B-->>C: Operaciones confirmadas, en orden
    C->>S: Operaciones confirmadas [HTTPS con autenticación mutua]
    S-->>C: Acuse de recibo
    C->>I: Transacciones confirmadas [XML de Coljuegos]
    I-->>C: Acuse de recibo
  end
```

### 10.3 Nivel 2, con las dos relaciones de H33 (decisión 3)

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
    base[("<b>Base del saldo</b><br/>[PostgreSQL x3 · quórum ANY 1 · Patroni y etcd]<br/>Libreta, identificadores, cuentas, posiciones y pendientes<br/>ADR-02, ADR-03 · RES-01, RES-02, RES-05")]:::db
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
  pasarela -.->|"Confirmación del pago<br/>[HTTPS, notificación]"| app
  app -->|"Lanzamiento de juego<br/>[HTTPS]"| proveedores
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

---

## 11. Cambio posterior al punto de control (27 de noviembre de 2026)

**Qué cambia.** La decisión 4 de §9 dejaba las secciones 15 y 16 de la plantilla al equipo. Al arrancar la fase 11, el equipo pidió que Claude propusiera un borrador de las dos, con los insumos de §7. El borrador está en `bloque-4/11-integracion.md` §2 y §3, marcado como decisión del equipo para su punto de control. El texto aprobado de esta fase no se toca.

**Archivos tocados:** `bloque-4/10-revision.md` (esta sección) y `bloque-4/11-integracion.md`.
