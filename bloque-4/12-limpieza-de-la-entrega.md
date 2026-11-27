# 12 — Limpieza de la entrega

**Proyecto:** Casino Andino, casino online regulado en Colombia
**Fecha:** 27 de noviembre de 2026
**Archivos tocados:** `bloque-4/Casino Andino.html`, `bloque-4/plantilla-entrega.md`, `README.md`, `CLAUDE.md` y este archivo

**Insumos:**
- `bloque-4/Casino Andino.html` y `bloque-4/plantilla-entrega.md` de la fase 11.
- `docs/class-material/estilos/entrega/Plantilla_Entrega_Bloque4_Estilos_Modelado.md`: la plantilla del profesor.

Esta fase no cambia ninguna cifra, restricción, estilo, caja, flecha, decisión ni umbral. Cambia cómo la entrega se refiere a su propio origen.

---

## 1. Por qué

El equipo pidió tres correcciones a la entrega antes de enviarla:

1. **Ninguna referencia a los markdowns.** Son herramientas internas; el profesor no sabe que existen y debe poder leer todo desde la presentación.
2. **Ningún estado interno del desarrollo.** Fases, puntos de control, decisiones numeradas, borradores, hallazgos `H#`, riesgos para la sustentación y el sello "ADR-06 · Aceptado" del encabezado.
3. **La tarjeta de métricas de la pestaña 6** quedaba a media altura frente a la tabla "Dónde se cumple la medida".

Lo que se quita y tiene valor, si no está ya en una fase, se conserva aquí (§4).

## 2. Reglas aplicadas

| Antes | Después |
|-------|---------|
| Ruta a un markdown de fase (`bloque-4/05-modelo-c4.md` §4.1) | La pestaña de la presentación o la sección de la plantilla del profesor (`Plantilla §6 a §8`) |
| "fase N", "decisión N del punto de control" | Lo que decidió esa fase, dicho por su contenido ("lo decide el mapa de comunicación") o la pestaña donde vive |
| Hallazgo `H#` | De qué nace la regla o el dato, sin el identificador |
| Riesgo `R14` a `R21` de la revisión | Se quita. En la plantilla, `R1` a `R21` siguen siendo las restricciones, como pide la plantilla del profesor |
| "borrador de la sección 15/16" | "Sección 15 · El punto débil", "Sección 16 · Lo que el equipo reconoce" |
| Correcciones del Bloque 3 con nombre de archivo | Número y título de la corrección, que el profesor conoce por su retroalimentación |

**El estado de ADR-06 se conserva.** La plantilla del profesor, §12, pide `Estado: Aceptado` en el ADR de estilo. Sale del sello del encabezado y del pie, y se queda en la pestaña 9 y en la sección 12 de la plantilla. El estado de ADR-05 (vigente, sin escenario propio) también se queda: es contenido del Bloque 3.

## 3. Cambios en la presentación

- **Encabezado:** el sello queda en "Estilos y modelado · 27 nov 2026".
- **Láminas:** la franja derecha nombra la sección de la plantilla que cubre cada una (§1 a §16). Los pies de figura dicen solo cómo leer el diagrama.
- **Pestaña 11:** pasa de "Revisión" a "Punto débil". Queda con las secciones 15 y 16 de la plantilla y el autochequeo, con la evidencia apuntando a pestañas. Salen la autoevaluación contra la rúbrica, los riesgos para la sustentación y la tabla de hallazgos.
- **Pestaña 6:** el título "Dónde se cumple la medida" sale de la columna izquierda y cubre las dos; la tabla y la tarjeta de métricas arrancan a la misma altura. El cálculo se reescribió en líneas más cortas y ya no tiene barra de desplazamiento.
- **Pestaña 10:** la lectura de la libreta y la condición de la prueba de capacidad pasan de dos columnas a una debajo de la otra, por la misma razón (el cálculo se desbordaba y el recuadro quedaba a la altura del título).
- **Pie:** dice cómo leer el origen de cada cifra, sin rutas.
- **Comentarios del código fuente:** sin referencias a fases ni a markdowns.

## 4. Lo que se quitó y dónde vive

### 4.1 Ya está en una fase, no se copia

| Lo que salió | Dónde está |
|--------------|-----------|
| Autoevaluación contra la rúbrica | `10-revision.md` §1 |
| Hallazgos H30 a H38 | `10-revision.md` §4 |
| Hallazgos H26 a H29 | `06`, `07` y `09` como H1 a H4; la equivalencia está en `10-revision.md` §9, decisión 1 |
| Riesgos para la sustentación R14 a R21 | `10-revision.md` §5 |
| Insumos de las secciones 15 y 16 | `10-revision.md` §7 y `11-integracion.md` §2 y §3 |

### 4.2 Solo vivía en la entrega: mapa de fuentes por pestaña

La franja de cada lámina decía de qué markdown salía. Se conserva aquí para que el equipo siga encontrando el origen.

| Pestaña | Sección de la plantilla | Markdown de origen |
|---------|------------------------|--------------------|
| 0 · Resumen | — | `01` a `11` |
| 1 · Punto de partida | §1 | `01` §1 a §5 |
| 2 · Arqueología | §2 | `02` §2, §3 y §10 a §12 |
| 3 · Matriz y retrato | §3 y §4 | `03` §2 a §7 y §12 a §14 |
| 4 · Estilo | §5 | `04` §2 a §5 y §9 |
| 5 · C4 | §6 a §8 | `05`; nivel 2 y 3 desde `10` §10.3 y §10.1 |
| 6 · Dinámico | §9 | `06`; parte 1 desde `10` §10.2, parte 2 desde `06` §2.2 |
| 7 · Código y datos | §10 | `07` §1 a §4 |
| 8 · Comunicación | §11 | `07` §5 y §6 |
| 9 · ADR-06 | §12 | `08` §2, §3 y §5 |
| 10 · X1 y décima parte | §13 | `09` §1 a §8 |
| 11 · Punto débil | §15 y §16 | `10` §6 y §7; `11` §2 y §3 |
| Anexo | — | `01` §4.2 (S51), `05` §1.5 (S52), `07` §7 (S53) |

**Fuentes Mermaid de los diagramas** (la plantilla las citaba en "Dónde está en la entrega"): nivel 1, `05` §3; nivel 2, `10` §10.3; nivel 3, `10` §10.1; dinámico parte 1, `10` §10.2; parte 2, `06` §2.2.

**Citas internas que se reemplazaron por su contenido:** el origen de RES-18 y RES-19 (`05` §1.2), de RES-20 (`05` §1.2 y `06` §5.2) y de RES-21 (`05` §1.2 y `07` §6.3); la regla 3 de `07` §4.2 (retiros y depósitos sin transacción entre módulos); la nota de ADR-02 en `bloque-3/06-adrs.md` §10.

## 5. Verificación

- [x] Ninguna cifra cambió: el diff solo toca referencias, etiquetas y maquetación.
- [x] Búsqueda en la presentación y la plantilla de `.md`, `§` de fase, "fase N", "punto de control", "borrador", `H#` y `R14` a `R21` de riesgo: solo quedan las secciones de la plantilla del profesor (`Plantilla §N`) y las secciones de documentación externa en las fuentes F52 y ArchUnit.
- [x] "Aceptado" solo queda en el estado de ADR-06 (pestaña 9, plantilla §12), en el de ADR-05 y en "la interacción I1, aceptada en el Bloque 3".
- [x] La presentación abre sin errores de consola; las trece secciones pintan todas sus tablas; ningún cálculo tiene barra de desplazamiento a 1440 px.
- [x] La pestaña 6 tiene la tabla y la tarjeta alineadas arriba.
