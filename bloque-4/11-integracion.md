# Fase 11 — Integración

**Proyecto:** Casino Andino, casino online regulado en Colombia
**Secciones de la plantilla:** todas, más el borrador de la 15 (El punto débil) y la 16 (Lo que el equipo reconoce)
**Criterio de la rúbrica:** ninguno propio. Esta fase lleva a la entrega lo que las fases 1 a 10 dejaron validado.
**Fecha:** 27 de noviembre de 2026

**Insumos:**
- `bloque-4/01` a `09`: el contenido de cada sección de la plantilla, desde su "Correspondencia con la plantilla" y sus notas fechadas.
- `bloque-4/10-revision.md`: las correcciones H30 a H38, los riesgos R14 a R21, el autochequeo (§6), los insumos de las secciones 15 y 16 (§7) y los diagramas completos (§10). **Donde difiera de una fase, prevalece** (decisión 2 de su §9).
- `docs/class-material/estilos/entrega/Plantilla_Entrega_Bloque4_Estilos_Modelado.md`: la plantilla del material.
- `bloque-3/Casino Andino.html`: el patrón de la presentación (un archivo, contenido en constantes, pestañas, tema claro y oscuro).

**Qué produce esta fase:**
1. El borrador de las secciones 15 y 16 (§2 y §3), a pedido del equipo.
2. `bloque-4/plantilla-entrega.md` (tarea 11.2).
3. `bloque-4/Casino Andino.html` (tarea 11.1).
4. `README.md` y `CLAUDE.md` actualizados (tarea 11.3).

Esta fase no agrega restricciones, estilos, cajas, flechas ni cifras. Todo lo que transcribe tiene su fase de origen.

---

## 1. Fuentes que prevalecen

Copiadas de `10-revision.md` §9:

| Qué | Fuente en la fase 11 | Corrección |
|-----|----------------------|------------|
| Hallazgos del bloque | H26 a H29 en lugar de H1 a H4 de las fases 6, 7 y 9 | H30 |
| Nivel 3 | `10-revision.md` §10.1, con `LecturaDeLibreta` y las etiquetas completas | H31, H32 |
| Dinámico, parte 1 | `10-revision.md` §10.2, con los pasos 9, 13 y 14 | H31 |
| Nivel 2 | `10-revision.md` §10.3, con 17 relaciones | H33, H38 |
| Cambios del reglamento | "3 o 4 cambios del reglamento al año [F13][F14][F15]" | H34 |
| Supuestos | La última cifra es S53; S54 no existe | H35 |
| Marcas de las listas | Las escribe el módulo de cuenta: en el proceso de peticiones, al registrar una cuenta, y en el de reconsulta, a 50 cuentas/s (RES-12) | H37 |

**Numeración en la plantilla.** Las restricciones van como R1 a R21 (RES-01 → R1 … RES-21 → R21, `02` §6 y sus notas), como en los borradores de las fases. En la presentación y en esta fase siguen siendo `RES-NN`, y los riesgos para la sustentación son R14 a R21 (`10` §5).

---

## 2. Sección 15: el punto débil (borrador)

> **Decisión del equipo, aprobada el 27 de noviembre de 2026 (§6).** El punto de control de la fase 10 (decisión 4) dejaba estas dos secciones al equipo. El 27 de noviembre de 2026 el equipo pidió que Claude propusiera el borrador. El cambio queda registrado en `10-revision.md` §11.

**Criterio para elegir la pregunta.** La que más daño haría si llega sin respuesta preparada: la que muestra una diferencia entre lo que dice un ADR aceptado y lo que modela el C4. Las otras candidatas de `10` §7.1 ya tienen la respuesta dentro de la entrega (el descarte de microservicios, en la sección 5; los cuatro procesos, en la 7).

**La pregunta que más tememos en la sustentación:**
"ADR-02 dice que la caída del servidor que atiende se detecta con una señal de vida de 150 a 300 ms. Con la base que eligieron, la caída se declara en ~25 s y la elección completa toma ≈ 28 s. ¿El modelo no contradice a su propio ADR?"

**Nuestra respuesta:**
Contradice el mecanismo, no la medida. La señal de vida de TAC-02 no se cumple tal cual: con la tecnología elegida, la caída la declara el vencimiento de un candado de 20 s, no la señal de vida. Lo dejamos escrito en una nota fechada en ADR-02, sin reescribirlo. Lo que ADR-02 promete es la medida de ESC-02, y esa se cumple: el servidor de aplicación vuelve a atender en ≤ 30 s [S40] y no se pierde ninguna operación confirmada, porque la base no promueve a un servidor que no tenga la libreta completa [F47]. La alternativa, otra base con detección más rápida, dejaba sin fuente todo el sizing, que descansa en la prueba de referencia de esta base [F34][F35].

**Qué cifra o evidencia la respalda:**
- 20 s del candado + 5 s de la siguiente vuelta + ~3 s de promoción y conexión ≈ 28 s ≤ 30 s [S52][S40]: quedan ~2 s de margen.
- Las ~90.000 operaciones que se revierten o reenvían en un cambio de servidor [F24] se calcularon con 30 s, así que no cambian.
- Aunque la elección tardara el doble, 60 s, quedarían 180.000 operaciones sin respuesta (3.000/s × 60 s); con 4 envíos cada una [S46] son 720.000, que drenan en 720.000 ÷ 6.900 ≈ 104 s, por debajo de los 300 s que ESC-02 da para volver a p99 ≤ 250 ms.
- Dónde está: `05` §1.4, la nota de ADR-02 en `bloque-3/06-adrs.md` §10 y el riesgo R19 (`10` §5).

**Variantes para el punto de control:**

| Variante | Pregunta | Por qué no es la propuesta |
|----------|----------|----------------------------|
| A | "¿Por qué no microservicios? ¿Qué cifra lo descarta?" | La anuncia el material y ya tiene respuesta en la sección 5 y en ADR-06: no es la que más tememos |
| B | "Si cuenta y cumplimiento falla, ¿se cae el saldo?" | Es más débil la respuesta que la pregunta: queda mejor como la decisión menos segura (§3) |

---

## 3. Sección 16: lo que el equipo reconoce (borrador)

> **Decisión del equipo, aprobada el 27 de noviembre de 2026 (§6)**, con el mismo origen que §2.

**La decisión de estilo de la que menos estamos seguros, y por qué:**
Poner cuenta y cumplimiento en el mismo proceso que el saldo. Los dos módulos comparten el fallo: un error que tumbe el proceso de peticiones en el módulo de cuenta deja sin atender también la operación de saldo (R15). La única defensa es que no hay un incidente ni una cifra que pida separarlos: el requisito más bajo, 99,5 %, se cumple junto al más alto, 99,9 % [S13], y cuenta y cumplimiento mueve ≈ 0,17 operaciones/s. Si apareciera esa cifra, la regla 3 de `07` §4.2 (retiros y depósitos sin transacción entre módulos) permite separar la base de cuenta sin rehacer el código. Lo cedemos a conciencia y está en el "Paga" de ADR-06.

**Variantes para el punto de control:**

| Variante | Decisión | Por qué no es la propuesta |
|----------|----------|----------------------------|
| A | Leer la libreta en lugar de un intermediario | Tiene umbral escrito: el tercer consumidor dispara la condición (c) de ADR-06 |
| B | Los rechazos en un archivo local | Lo que se pierde son alertas, no operaciones; el saldo no depende de ellas (RES-10) |

**Números débiles que se reconocen** (`10` §7.2): S52 (los ~3 s de promoción y conexión, sin fuente; de ellos dependen los ~2 s de margen), S53 (los 3 intentos, tomados de un caso de clase), S36 (el límite de la base, que viene del Bloque 3) y el desbalance de la carga en X1, sin cifra.

**Autochequeo:** los diez puntos se marcan, con la evidencia de `10` §6. El primero lleva matiz: RES-15 a RES-17 vienen del reglamento, RES-18 y RES-19 del framework y RES-20 y RES-21 de la tecnología; cada una dice su origen (R20).

---

## 4. Lo que se integra

| Tarea | Archivo | Qué contiene | Fuente |
|-------|---------|--------------|--------|
| 11.2 | `bloque-4/plantilla-entrega.md` | La plantilla del material, transcrita: secciones 1 a 13 y 15 a 17; sin la 0, la 14 ni los comentarios. R1 a R21 (RES-01 → R1 … RES-21 → R21). La sección 17 registra ocho inconsistencias, sin corregirlas | La "Correspondencia con la plantilla" de cada fase y sus notas fechadas; §2 y §3 de esta fase; `10-revision.md` donde prevalece |
| 11.1 | `bloque-4/Casino Andino.html` | Doce pestañas (0 · Resumen a 11 · Revisión) y un anexo con S51 a S53 y F46 a F53. Los cinco diagramas van como SVG ya dibujado con mermaid-cli, sobre una lámina blanca, con la fuente de cada uno al pie | Las mismas, con el nivel 2, el nivel 3 y la parte 1 del dinámico de `10-revision.md` §10 |
| 11.3 | `README.md`, `CLAUDE.md` | Estado del Bloque 4, su índice de fases y la fila de su presentación | — |

**Cómo se resolvió lo que las fuentes no decían:**

| Caso | Resolución | Por qué |
|------|-----------|---------|
| Las dos relaciones de H33 no tienen columna "síncrona o asíncrona" en ninguna tabla | "Lanzamiento de juego", síncrona; "Confirmación del pago", asíncrona | Es lo que dibuja el nivel 2 de `10` §10.3, con la leyenda de `05` §6 (línea continua espera, punteada no) |
| H34 pide la marca en las secciones 5 y 12 | Solo la 12 la lleva | El borrador de la sección 5 (`04` §7) no cita los cambios del reglamento. No se agregó una cifra que la fase no transcribía |
| Paso 14 del dinámico sin restricción propia | RES-17 | `06` §11 lo define como "igual que el paso 12 del alterno", que cita RES-04; el 14 es la respuesta del paso 13, que cita RES-17 |
| Los riesgos R14 a R21 en la plantilla | Se escriben "riesgo R…" | En la plantilla, `R#` es una restricción |
| Las marcas de las listas en la sección 7 | La fila del almacén conserva el texto de `05` §4.2; la sección 10 lleva H37 | La sección 17 registra la diferencia |

---

## 5. Verificación de la fase

| Comprobación | Estado |
|--------------|--------|
| La plantilla conserva los títulos del material, sin las secciones 0 y 14 ni comentarios | ✔ Los mismos títulos, en el mismo orden; 0 comentarios |
| La plantilla no deja campos en `[FALTA]` ni `[NO DICE]` | ✔ Ninguno |
| R1 a R21 en las secciones 2 y 3; 17 relaciones en el nivel 2 | ✔ 21 y 21; 17 |
| H26 a H29 en lugar de H1 a H4; S54 no aparece | ✔ En la plantilla y en la presentación |
| [F13][F14][F15] donde aparecen los cambios del reglamento | ✔ Plantilla, sección 12; presentación, las cinco veces que aparece la cifra |
| Cifras cotejadas con su línea de origen | ✔ 10 en la plantilla y 11 en la presentación, todas iguales |
| La presentación no tiene errores y solo pide las fuentes de Google | ✔ 0 mensajes en consola al recorrer todas las pestañas; 6 peticiones, todas de fuentes. Los demás enlaces son las referencias del anexo |
| Los cinco diagramas se ven en claro y en oscuro | ✔ En escritorio (1440 × 900 y 1280 × 900). Por decisión del equipo, la presentación se revisa solo en escritorio |
| La presentación dice lo mismo que la plantilla | ✔ Las dos salen de las mismas fases y de `10-revision.md` |
| Ningún texto aprobado de una fase cerrada se tocó | ✔ `10-revision.md` solo recibe su §11, fechada |

---

## 6. Punto de control (cerrado el 27 de noviembre de 2026)

**Decisiones del equipo:** se aprueban las tres propuestas. Las variantes quedan registradas.

| # | Decisión | Aprobado | Variantes |
|---|----------|-----------|-----------|
| 1 | La pregunta que más tememos (sección 15) | TAC-02: 150 a 300 ms frente a ≈ 28 s (§2) | A. ¿Por qué no microservicios? B. Si cuenta y cumplimiento falla, ¿se cae el saldo? |
| 2 | La decisión de estilo menos segura (sección 16) | Cuenta y cumplimiento en el mismo proceso que el saldo (§3) | A. Leer la libreta en lugar de un intermediario. B. Los rechazos en un archivo local |
| 3 | Identidad de la presentación | Plano de obra: papel cuadriculado, grafito, terracota y oliva | Otra identidad, con el mismo contenido |

La plantilla y la presentación transcriben las propuestas aprobadas de §2 y §3. El Bloque 4 queda listo para la entrega.
