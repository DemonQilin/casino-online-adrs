# Fase 8 — ADR de estilo

**Proyecto:** Casino Andino, casino online regulado en Colombia
**Sección de la plantilla:** 12 (ADR de estilo)
**Criterio de la rúbrica:** ADR de estilo. Nivel "Logrado": "Contexto con cifras, Decision en voz activa, consecuencias y umbrales para separar y para volver." El nivel "En desarrollo" es "ADR sin cifras en el contexto o con un solo umbral".

**Insumos:**
- `bloque-4/04-estilo-deducido.md`: el estilo de cada eje (§2), la combinación (§3), el descarte de los microservicios (§4), el umbral para elegirlos (§5) y las variantes del punto de control (§9).
- `bloque-4/03-matriz-y-retrato.md` §5: los módulos y el filtro de separación.
- `bloque-4/05-modelo-c4.md` §1.4 y §4: el tiempo de elección [S52] y los contenedores.
- `bloque-4/06-diagrama-dinamico.md` §5: los hallazgos H1 y H2 (RES-20).
- `bloque-4/07-codigo-datos-comunicacion.md` §4, §6 y §9: una base con un esquema por módulo, el log sin intermediario, RES-21 y los candidatos a umbral.
- `bloque-3/06-adrs.md` y `bloque-3/correcciones-feedback/02-limite-de-la-base.md` §4 y §5: ADR-02 y ADR-03, la Decision corregida de ADR-05, el tope de 6.500/s y la condición (a) de ADR-02.
- Material de clase: el ADR 014 de FleetCore (sesión 7, `desarrollo/07-estilos-contraste.html`) y el ADR de estilo de ReservaLab (`entrega/widget_entrega.html`, "12, 13 y 15").

**Qué fija esta fase:**
1. ADR-06, con los campos de la sección 12 de la plantilla.
2. Los umbrales en las dos direcciones: cuándo separar más y cuándo volver a juntar.
3. El texto de las notas fechadas que se agregan a los ADR del Bloque 3 que el estilo condiciona (tarea 8.6).

El ADR no nombra tecnologías ni productos (plan, §8, decisión 2). Cuando necesita uno, enlaza la fase 5, donde está nombrado con su mecanismo.

---

## 1. Por qué ADR-06 no tiene escenario

Los ADR-01 a ADR-04 nacen de un escenario crítico y su Context es ese escenario copiado tal cual. ADR-06 no responde a una tensión entre atributos: responde a **todas las decisiones anteriores juntas**. Por eso la plantilla pide otra cosa para él: "Contexto (con cifras de la entrega 3 y del equipo)".

ADR-05 ya es una excepción a la misma regla: nació de la extensión X1 y no tiene ESC-06 (fase 1, tarea 1.2). ADR-06 es la segunda. Su Context tiene tres partes: las cifras del sizing corregido, las del equipo [S51] y las restricciones RES-NN que deciden cada eje. Cada cifra lleva su marca, como en un escenario.

---

## 2. ADR-06

### Título

**ADR-06: Estilo de Casino Andino: monolito modular con el saldo en hexagonal, que pregunta en el camino del saldo y avisa desde la libreta**

- **Estado:** **Aceptado** (27 de noviembre de 2026, punto de control de esta fase, §9).
- **Escenario que lo origina:** ninguno (§1). Lo originan las restricciones RES-01 a RES-21 (fase 2).
- **ADR que lo condicionan:** ADR-01 a ADR-05.

### Context

**Las cifras del sizing (Bloque 3, corregido).** El pico de diseño es de **~3.000 operaciones de saldo/s**, con **4.000** en la ráfaga [S6]. El límite con todas las tácticas es de **~10.000/s** [F34][S36], dentro de un rango de **7.000 a 14.000/s** [S47]. El margen sobre el pico es de **3,3** (de 2,3 a 4,7). El siguiente componente que se satura es **la base única**; el servidor de aplicación satura después y ya se multiplica sin tocar ningún ADR (fase 1, §3). La operación de saldo usa **~43 ms de 250 ms** [S14]. En la extensión X1 llegan **15.000/s**, y ADR-05 admite hasta el **65 % del límite medido, 6.500/s** [S48].

**Las cifras del negocio.** Hay **5 proveedores** de juego con protocolo propio y llegan **1 o 2 nuevos al año** [S11]. Todo lo que toca saldo, retiros, regulador o proveedores pasa por el laboratorio, que tarda **2 a 4 semanas** [S10]. Cuenta y cumplimiento mueve **≈ 0,17 operaciones/s**: 12.000 depósitos [S7] y ~3.000 retiros [S8] al día. En cada cambio de servidor quedan **~90.000 operaciones** que el proveedor revierte o reenvía [F24].

**Las cifras del equipo.** Son **14 personas en tres equipos**: saldo e integraciones; cuenta y cumplimiento; y plataforma, operación y seguridad. La guardia es de **4**, una semana de cada cuatro por persona [S51].

**Las restricciones que deciden:**

| Eje | Restricciones | Qué obligan |
|-----|---------------|-------------|
| Despliegue | RES-05, RES-13, RES-02 | Identificador y saldo en la misma base y en el mismo paso indivisible; un solo punto que cuente la tasa total hacia la base; un solo dueño del saldo |
| Código | RES-06, RES-07, RES-08, RES-14, RES-20 | El núcleo del saldo decide sobre las repeticiones y no conoce ningún protocolo; la firma se verifica antes del núcleo; un orden fijo hasta la admisión; la aplicación no cancela la espera de la confirmación |
| Comunicación | RES-01, RES-15, RES-04, RES-10, RES-17, RES-21 | Responder solo con 2 de 3 en disco; sin evaluación no se paga; ninguna jugada espera la copia, la alerta ni el reporte; no dejar huecos en el reporte; leer solo transacciones terminadas |
| Ritmo | RES-16 | Todo lo crítico pasa por el laboratorio, junto o separado |

### Decision

**Usaremos un monolito modular.** Desplegaremos una sola aplicación como **una imagen en cuatro procesos**: el de peticiones (proveedores, jugadores y operador), el de copia y reporte, el de reconsulta y el de alertas. Correrá sobre **una base del saldo de tres servidores**, con un esquema por módulo y un rol de la base por módulo. Cada módulo tendrá su API y sus datos propios, y ningún módulo entrará a otro sino por su API; lo verificaremos con pruebas en cada integración, antes del laboratorio.

**Organizaremos el módulo de saldo e integraciones en hexagonal.** El núcleo no dependerá del framework, de la base ni de los adaptadores. Cada proveedor entrará por **su propia capa anticorrupción**, que traduce su protocolo y verifica su firma, y llegará al núcleo por un puerto común, en un orden fijo: pieza del proveedor → admisión → núcleo. Cuenta y cumplimiento, copia y reporte, y alertas tendrán la organización más simple que cumpla su borde.

**Preguntaremos y esperaremos en el camino del saldo y del retiro**, y **avisaremos fuera de él con un log**. El proveedor esperará a que la operación esté en 2 de 3 servidores y el retiro esperará su evaluación. El alterno, la inspección y las alertas leerán lo que ya pasó desde su propia posición, en la libreta o en el registro de rechazos, **sin intermediario de mensajes**.

### Alternativas consideradas

| Alternativa | Por qué no |
|-------------|------------|
| **Microservicios** (la tentadora, fase 4 §4) | Separar saldo y registro exige una saga en cada una de las ~3.000 operaciones/s (RES-05); la base, a ~10.000/s, no se mueve al partir la aplicación; el tope de 6.500/s necesita un solo conteo (RES-13) |
| **Basada en servicios** (piezas de proveedor o alertas aparte) | Ninguna pieza tiene ritmo ni carga distinta con cifra; lo crítico espera 2 a 4 semanas [S10] junto o separado (RES-16); un despliegue más para una guardia de 4 [S51] |
| **Capas en el saldo** | Cada protocolo nuevo, 1 o 2 al año [S11], tocaría la presentación y, si se cuela, el negocio; RES-07 lo prohíbe |
| **Limpia en el saldo** | Agrega anillos que ninguna fila pide: las reglas son de frontera, no de casos de uso |
| **Eventos con intermediario, o outbox** | El saldo no publica en ningún lado; el outbox lleva de 6.000 a 12.000 escrituras/s en el componente que se satura primero, y el intermediario es una pieza crítica más para la guardia de 4 (fase 7, §6.2) |
| **Una segunda base para cuenta y cumplimiento** | ≈ 0,17 operaciones/s no le quitan carga a la base del saldo y suman 3 servidores con su elección (fase 7, §4.1) |
| **Hexagonal en todos los módulos** | Sería un estilo sin restricción detrás: "¿de qué restricción sale?" no tendría respuesta (fase 4, §9, decisión 1) |

### Consequences

**Gana:**
- **0 abonos duplicados sin saga.** El identificador y el saldo se guardan en una sola transacción, también con los ~90.000 reenvíos de un cambio de servidor [F24].
- **Un tope que es un tope.** Un solo conteo de la tasa hacia la base (RES-13).
- **Un proveedor nuevo es 1 pieza nueva y 0 cambios en la interfaz del saldo** [S11].
- **Un interesado nuevo en lo que pasó es un consumidor más de la libreta**, con su posición. El saldo no se entera.
- **Ninguna pieza nueva para la guardia de 4** [S51]: ni intermediario, ni segunda base, ni otro despliegue.

**Paga:**
- **Todo sale junto.** Un cambio de cualquier módulo sale con la aplicación y espera el laboratorio, de 2 a 4 semanas [S10].
- **Un interesado nuevo exige desplegar el monolito**, como en el ADR 014 de FleetCore, y ese despliegue pasa por el laboratorio.
- **La frontera entre módulos no la pone la red.** La sostienen dos pruebas que corren en cada integración y los roles de la base (fase 7, §2). Si las pruebas se apagan, nada impide que un módulo entre en otro.
- **Los módulos del proceso de peticiones comparten su fallo.** Un fallo de cuenta y cumplimiento puede tumbar el proceso que atiende el saldo. El caso no tiene una cifra ni un incidente que lo muestre (fase 3, §5.1); se acepta porque el requisito más bajo, 99,5 %, se cumple junto al más alto, 99,9 % [S13].

**Lo que se cede a conciencia:**
- Las reglas de alerta, que no son críticas, esperan el laboratorio por salir con la aplicación (fase 3, §11, decisión 2).
- Si cae el servidor de aplicación, se pierden las líneas de rechazos que aún no estaban en el disco. RES-10 ya acepta "los rechazos y el saldo siguen, sin alerta" (fase 7, §6.4).
- La copia y el reporte van detrás de la transacción abierta más vieja (RES-21): milisegundos con operaciones de ~43 ms.

**No resuelve:**
- **El límite de escritura sigue siendo el de un servidor:** ~10.000/s, de 7.000 a 14.000 [S47]. El estilo no compra capacidad; la compraría repartir la base (umbral para separar más).
- **X1 no la responde el estilo**, sino ADR-05: admisión hasta 6.500/s [S48] y prioridad de los abonos. Se revisa en la fase 9.
- **La pérdida del sitio completo**, que ADR-02 ya dejaba sin resolver.
- **El riesgo de H2 cuando falla el proceso de la base y no la aplicación** (fase 6, §5.2). RES-20 cubre lo que la aplicación controla.

### Umbral para separar más

**Si el pico sostenido que el negocio decide atender supera el 75 % del límite medido de la base (~7.500 operaciones de saldo/s con el límite de diseño), separamos el saldo, con sus integraciones y su registro de identificadores, de cuenta y cumplimiento, y repartimos la base del saldo por cuenta.**

Es la condición de revisión (a) de ADR-02, corregida (corrección 2, §5), y el umbral de la fase 4 (§5). Desde ahí, la separación se paga:
- **El saldo necesita varios grupos de servidores de base;** cuenta y cumplimiento, con ≈ 0,17/s, no.
- **La saga deja de ser cara.** Solo la necesitan los depósitos y los retiros, ≈ 0,17/s, no las ~3.000 jugadas por segundo.
- **No hay que rehacer el código de cuenta.** El retiro y el depósito ya usan su identificador como clave de la operación de saldo, así que ningún paso cruza los dos esquemas en una transacción (fase 7, §4.2, regla 3).

**Otras dos condiciones de revisión, hacia el mismo lado:**

| # | Condición | Cifra | Qué se revisa |
|---|-----------|-------|---------------|
| (b) | Ritmo | Más de **~13 cambios al año** que deban pasar por el laboratorio (52 semanas ÷ 4 [S10]). Hoy son de 4 a 6: 1 o 2 proveedores [S11] y 3 o 4 cambios del reglamento (fase 4, §9) | Un despliegue ya no puede validarlos uno tras otro. Lleva a **basada en servicios**, no a microservicios. Si son reglas de alerta, que no son críticas, alertas se despliega aparte y sale sin laboratorio |
| (c) | Modelo de la asincronía | **Más de 2 consumidores de la libreta** (S36 solo descontó las dos lecturas de fondo de hoy, la copia y el reporte), o **1 consumidor fuera del despliegue** | Cada consumidor nuevo lee ~3.000 filas/s de la base que se satura primero, y uno de afuera no puede leer una base que tiene un solo dueño (RES-02). Se evalúa un intermediario con el contraste de la fase 7, §6.2 |

### Umbral para volver a juntar

**Si ya se separó, volvemos a juntar el saldo con cuenta y cumplimiento en una base cuando el pico sostenido baje del 65 % del límite medido de una base (6.500 operaciones de saldo/s con el límite de diseño) [S48].**

En ese punto, una sola base vuelve a atender el pico con su ráfaga: 6.500 × 4/3 ≈ 8.667/s, por debajo de 10.000. Es la misma cuenta que fija el tope de ADR-05. Los 10 puntos entre 65 % y 75 % evitan ir y venir con cada temporada.

---

## 3. Cómo se leen los umbrales

**Son proporciones, no números fijos.** El límite es un rango, de 7.000 a 14.000/s [S47]. Por eso los dos umbrales se dicen como un porcentaje del **límite medido**, igual que la corrección 2 hizo con el tope de ADR-05. Con el límite de diseño son 7.500 y 6.500/s; con el pesimista, 5.250 y 4.550/s. Las cuentas valen con cualquier límite L:

| Umbral | Pico | Ráfaga (× 4/3) | Uso de la base en la ráfaga |
|--------|------|----------------|-----------------------------|
| Separar más | 0,75 × L | 1,00 × L | 100 %: la ráfaga deja de caber |
| Volver a juntar | 0,65 × L | 0,867 × L | 86,7 %: cabe con 13 % de holgura |

**Se miden con la prueba de capacidad de ADR-05.** La fase 2 (§3) la dejó fuera de las restricciones porque es una práctica de operación, y anunció que aquí sería "la fuente de la cifra de sus umbrales". El límite medido se vuelve a medir antes de operar y después de cada cambio en la base o en el tamaño de los datos.

**Cruzar el umbral no obliga a separar.** El umbral dice que desde ahí la separación se paga, no que haya que hacerla (fase 4, §5). Mientras el negocio responda a X1 con la admisión de ADR-05, el pico atendido se queda en 6.500/s y no cruza los 7.500.

**Lo que hoy está separado no tiene un umbral de carga.** Los cuatro procesos se separaron por fallo, no por carga:
- **La copia y el reporte**, porque ninguna jugada puede esperarlos (RES-04).
- **La reconsulta**, por su ritmo propio en la base (RES-12).
- **Las alertas**, porque si fallan el saldo sigue (RES-10).

Esas razones no cambian con el tamaño, así que no hay una cifra de carga que los vuelva a juntar. Por eso el umbral de vuelta se dice sobre lo que el umbral de separar separaría. La fase 9 revisa los procesos con la décima parte de la carga.

---

## 4. Las preguntas de la sustentación que responde

| Pregunta (plan, §7) | Respuesta en el ADR |
|---------------------|---------------------|
| "¿Por qué no microservicios? ¿Qué cifra de su sizing lo descarta?" | Alternativas: una saga en cada una de las ~3.000 operaciones/s (RES-05); el siguiente cuello, la base a ~10.000/s, no se mueve; el tope de 6.500/s necesita un solo conteo |
| "¿Qué cifra cambiaría el estilo, en las dos direcciones?" | 75 % del límite medido (~7.500/s) para separar; 65 % (6.500/s) para volver a juntar. Además, ~13 cambios al año por el laboratorio y más de 2 consumidores de la libreta |

---

## 5. Notas para los ADR del Bloque 3 (tarea 8.6)

Los ADR no se reescriben (principio 9 del plan). Al cerrar el punto de control se agrega al final de `bloque-3/06-adrs.md` una sección fechada con las notas de los ADR que el estilo condiciona, sin tocar el texto aprobado. ADR-05 no tiene sección en ese archivo; su nota va en el mismo lugar y enlaza la corrección 2. Las notas no nombran productos: los enlazan en la fase 5.

**ADR-01 y ADR-04 no reciben nota.** El estilo los ubica en procesos (la reconsulta y las alertas), pero sus Decision se cumplen tal cual. Es la **decisión 3 del equipo** (§9).

**Texto propuesto:**

> ## 10. Notas del Bloque 4 (27 de noviembre de 2026)
>
> Estas notas no cambian ninguna Decision. Enlazan lo que el Bloque 4 encontró al deducir el estilo y modelarlo (`bloque-4/08-adr-estilo.md`, ADR-06).
>
> **ADR-02.**
> - *La detección no es de 150 a 300 ms.* Con la tecnología elegida para la base (`bloque-4/05-modelo-c4.md` §1.4), la caída del servidor que atiende se declara cuando vence un candado de 20 s, no con la señal de vida de TAC-02. La detección pasa de ≤ 0,3 s a ~25 s, y la elección completa toma ≈ 28 s [S52]. La medida se sigue cumpliendo: ≤ 30 s [S40], 0 operaciones confirmadas perdidas y las mismas ~90.000 reenviadas [F24]. Lo que no se cumple es el mecanismo literal de TAC-02, y el margen para reconectar se reduce a ~2 s.
> - *Con dos de tres servidores caídos, la base deja de confirmar* (H1, `bloque-4/06-diagrama-dinamico.md` §5.1). No confirma con una sola copia.
> - *La aplicación no cancela la espera de la confirmación* (H2 y RES-20, mismo archivo, §5.2). Una espera cancelada haría visible una operación que no se copió.
> - *La condición de revisión (a)*, ya corregida al 75 % del límite medido, es también el umbral para separar más del ADR-06.
>
> **ADR-03.** Su Decision, con el identificador y el saldo en el mismo paso indivisible (RES-05), es la que fija un solo despliegue y una sola base en ADR-06. Si se cruza el umbral para separar más, el registro de identificadores se reparte junto con el saldo, por la misma cuenta, para que esa Decision siga en pie dentro de cada grupo de servidores.
>
> **ADR-05** (Decision en `correcciones-feedback/02-limite-de-la-base.md` §5).
> - *El tope necesita un solo conteo* (RES-13), y es una de las razones por las que ADR-06 descarta los microservicios.
> - *En X1, con dos servidores de aplicación,* el tope de 6.500/s se reparte fijo entre los dos procesos de peticiones, 3.250/s cada uno (`bloque-4/05-modelo-c4.md` §4.1).
> - *Su 65 % del límite medido* es el umbral para volver a juntar del ADR-06.

No se tocan `bloque-3/plantilla-entrega.md` ni `bloque-3/Casino Andino.html`, porque son la entrega del Bloque 3. La nota es un enlace hacia el Bloque 4 y no corrige nada de lo entregado.

---

## 6. Lo que queda para otras fases

| Qué | Dónde | Por qué allá |
|-----|-------|--------------|
| Si X1 cambia el estilo en algún eje; el atraso de la lectura de la libreta con 6.500 operaciones/s admitidas; el reparto del tope entre dos procesos | Fase 9 | La tarea 9.1 recorre X1 |
| Qué procesos se juntan o se quitan con la décima parte | Fase 9 | §3: su separación no depende de la carga, y la tabla de revisión de la sesión 7 lo dice por decisión |
| "Un fallo de cuenta puede tumbar el saldo" y H2 con "backend failure", como riesgos para la sustentación | Fase 10 | Ninguno tiene una cifra que lo mida |
| ADR-06 en la presentación y en la sección 12 de la plantilla | Fase 11 | Se transcribe desde §2 y §7 |

---

## 7. Correspondencia con la plantilla

Borrador de los campos de la sección 12, para transcribir en la fase 11. La numeración R# es la de la fase 2, §6 (RES-01 → R1 … RES-21 → R21).

- **Título:** ADR-06: Estilo de Casino Andino: monolito modular con el saldo en hexagonal, que pregunta en el camino del saldo y avisa desde la libreta.
- **Estado:** Aceptado
- **Contexto (con cifras de la entrega 3 y del equipo):**
  - El pico es de ~3.000 operaciones de saldo/s (4.000 en la ráfaga) sobre un límite de ~10.000/s (7.000 a 14.000), con margen de 3,3. El siguiente cuello es la base única.
  - La operación usa ~43 ms de 250 ms. En X1 llegan 15.000/s y se admiten hasta 6.500/s.
  - Hay 5 proveedores con protocolo propio (1 o 2 nuevos al año). Todo lo crítico pasa por un laboratorio de 2 a 4 semanas. Cuenta y cumplimiento mueve ≈ 0,17 operaciones/s.
  - Son 14 personas en tres equipos, con una guardia de 4.
  - Las restricciones que deciden: R5 y R13 (una base y un conteo), R2 (un dueño del saldo), R6, R7, R8, R14 y R20 (el núcleo del saldo no depende de afuera), R1 y R15 (esperas obligatorias), R4, R10, R17 y R21 (avisos sin pérdida) y R16 (laboratorio).
- **Decision, en voz activa:** usaremos un monolito modular: una imagen en cuatro procesos (peticiones; copia y reporte; reconsulta; alertas) sobre una base del saldo de tres servidores, con un esquema por módulo y acceso entre módulos solo por su API, verificado en cada integración. Organizaremos el saldo en hexagonal, con una capa anticorrupción por proveedor y el orden fijo pieza → admisión → núcleo; los demás módulos, con la organización más simple. Preguntaremos y esperaremos en el camino del saldo y del retiro, y avisaremos fuera de él con un log: la libreta leída por posición, sin intermediario de mensajes.
- **Alternativas consideradas (una línea cada una):** las siete filas de §2, "Alternativas consideradas".
- **Consecuencias: gana | paga | no resuelve:**
  - *Gana:* 0 duplicados sin saga; un tope con un solo conteo; un proveedor nuevo es 1 pieza y 0 cambios en el saldo; un interesado nuevo es un consumidor de la libreta; ninguna pieza nueva para la guardia.
  - *Paga:* todo sale junto y espera el laboratorio; un interesado nuevo exige desplegar el monolito; la frontera entre módulos la sostienen pruebas y roles, no la red; los módulos del proceso de peticiones comparten su fallo.
  - *Se cede a conciencia:* las reglas de alerta esperan el laboratorio; se pierden las líneas de rechazos que no estaban en disco si cae el servidor; la copia va detrás de la transacción abierta más vieja.
  - *No resuelve:* el límite de escritura de un servidor; X1, que la responde ADR-05; la pérdida del sitio; el riesgo de H2 cuando falla el proceso de la base.
- **Umbral para separar más (cifra medible):** el pico sostenido que se decide atender supera el 75 % del límite medido de la base (~7.500 operaciones/s). Entonces se separa el saldo, con su registro, de cuenta y cumplimiento, y se reparte la base del saldo por cuenta. También se revisa con más de ~13 cambios al año por el laboratorio (hacia basada en servicios) y con más de 2 consumidores de la libreta (hacia un intermediario).
- **Umbral para volver a juntar (cifra medible):** el pico sostenido baja del 65 % del límite medido (6.500 operaciones/s), donde una base vuelve a atender la ráfaga (≈ 8.667/s < 10.000).

---

## 8. Verificación de la fase

| Comprobación | Estado |
|--------------|--------|
| El Context tiene cifras del Bloque 3 y del equipo | ✔ §2: sizing, negocio, equipo [S51] y las restricciones por eje |
| La Decision está en voz activa, con un estilo por eje | ✔ "Usaremos… Desplegaremos… Organizaremos… Preguntaremos… avisaremos"; despliegue, código y comunicación |
| La Decision coincide con la fase 4 (§3), el nivel 2 (fase 5, §4) y la fase 7 (§4 y §6.2) | ✔ Cuatro procesos de una imagen, una base de tres servidores con un esquema por módulo, hexagonal con capa anticorrupción, log sin intermediario |
| Hay alternativas, una línea cada una, incluida la tentadora | ✔ Siete, con microservicios primero |
| Las Consequences dicen qué se gana, qué se paga, qué se cede y qué no se resuelve | ✔ §2 |
| Hay umbrales en las dos direcciones, cada uno con un número | ✔ Separar: 75 % del límite medido (~7.500/s); volver: 65 % (6.500/s). Con dos condiciones más: ~13 cambios al año y 2 consumidores |
| Las cuentas cuadran | ✔ 10.000 ÷ (4/3) = 7.500; 0,65 × 10.000 = 6.500; 6.500 × 4/3 ≈ 8.667; 0,65 × 4/3 ≈ 0,867; 0,75 × 7.000 = 5.250; 0,65 × 7.000 = 4.550; 52 ÷ 4 = 13; 0,14 + 0,035 ≈ 0,17; 10.000 ÷ 3.000 ≈ 3,3 |
| Cada cifra coincide con los bloques anteriores y lleva marca | ✔ ~3.000 y 4.000/s [S6]; ~10.000/s [F34][S36]; 7.000 a 14.000/s [S47]; 3,3 (2,3 a 4,7); ~43 ms de 250 ms [S14]; 15.000/s (enunciado X1); 6.500/s [S48]; 5 proveedores y 1 o 2 al año [S11]; 2 a 4 semanas [S10]; 12.000 depósitos [S7]; ~3.000 retiros [S8]; ~90.000 [F24]; 14 personas y guardia de 4 [S51]; 99,9 % y 99,5 % [S13]; ≈ 28 s [S52]; ≤ 30 s [S40]; 6.000 y 12.000 escrituras/s (`bloque-3/03-perfil-de-carga.md`) |
| Sin cifras nuevas | ✔ La última sigue siendo S53 y F53 |
| El ADR y las notas no nombran tecnologías ni productos | ✔ Se buscó Java, Spring, PostgreSQL, Patroni, etcd, ArchUnit y JDBC: no aparecen. Los productos se enlazan en la fase 5. FleetCore y ReservaLab son los casos de clase |
| El texto aprobado de otros archivos no se tocó | ✔ Las notas de §5 se agregaron al cerrar el punto de control, como `bloque-3/06-adrs.md` §10; `git diff` muestra 19 líneas agregadas y ninguna borrada. Las fases 1 a 7 del Bloque 4, la plantilla y la presentación del Bloque 3 no cambiaron |

---

## 9. Punto de control (cerrado el 27 de noviembre de 2026)

**Decisiones del equipo:** se aprueban las propuestas. Las variantes quedan registradas.

| # | Decisión | Aprobado | Variante | Qué cuesta la variante |
|---|----------|-----------|----------|------------------------|
| 1 | Umbral para separar más | **75 % del límite medido (~7.500/s)** como umbral de la plantilla, con el ritmo y los consumidores como condiciones (b) y (c) | El ritmo (~13 cambios al año) como umbral de la plantilla | Hoy hay de 4 a 6 cambios al año: el umbral queda lejos y no viene del sizing. Además lleva a basada en servicios, no al estilo tentador que descartó la fase 4, y la pregunta de la sustentación pide "qué cifra de su sizing" |
| 2 | Umbral para volver a juntar | **65 % del límite medido (6.500/s [S48])**, si ya se separó | Un umbral sobre lo que hoy está separado: los cuatro procesos | No hay una cifra de carga detrás: se separaron por fallo (§3). Habría que inventar un supuesto nuevo, y el criterio "Logrado" pide una cifra medible |
| 3 | Qué ADR del Bloque 3 reciben nota | **ADR-02, ADR-03 y ADR-05** (§5) | Los cinco | ADR-01 y ADR-04 se cumplen tal cual. Sus notas solo dirían en qué proceso corren, que ya está en el nivel 2 |
| 4 | Validación | **Validadas** la Decision y las Consequences (§2) | — | — |

**Registro en los ADR del Bloque 3.** Al cerrar el punto de control se agregó el texto de §5 como `bloque-3/06-adrs.md` §10, "Notas del Bloque 4 (27 de noviembre de 2026)", con las notas de ADR-02, ADR-03 y ADR-05. El texto aprobado de ese archivo no cambió: la diferencia son solo líneas agregadas al final.

La fase 9 (extensión y décima parte) puede arrancar.
