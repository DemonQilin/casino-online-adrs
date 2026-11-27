# 14 — Revisión de la plantilla antes de la entrega

**Proyecto:** Casino Andino, casino online regulado en Colombia
**Fecha:** 27 de noviembre de 2026
**Archivos tocados:** `bloque-4/plantilla-entrega.md`, `bloque-4/Casino-Andino-Bloque-4.html`, `bloque-4/Casino-Andino-C4.html`, `README.md` y este archivo

**Insumos:**
- `bloque-4/plantilla-entrega.md`, tal como quedó en `13-visor-c4.md`.
- `docs/class-material/estilos/entrega/Plantilla_Entrega_Bloque4_Estilos_Modelado.md`: secciones 14 y 17 de la plantilla del profesor.
- `docs/class-material/estilos/desarrollo/07-secuencia.html`: participante "Proceso de ingesta", "mismo código, otro proceso".
- `09-extension-y-decima-parte.md` §2 (tabla de la décima parte, líneas 152 y 179, y respuesta de la línea 274).

El profesor lee la plantilla y la pasa por una IA de revisión. Antes de entregarla, el equipo la revisó buscando lo que esa IA marcaría. No cambia ninguna decisión, ningún ADR ni ningún diagrama. Corrige una cita, una cifra, un dato que dos secciones contaban distinto y el autochequeo.

Las fases `09` y `10` quedan como registro de lo que se hizo. Donde difieran de este archivo, prevalece este archivo.

---

## 1. Hallazgos y correcciones

| # | Hallazgo | Evidencia | Corrección |
|---|----------|-----------|------------|
| 1 | La sección 17 citaba al material: *"si se despliega junto, es un solo contenedor"* | La frase no está en `docs/class-material/`. Es redacción del equipo y viene de `00-plan-de-trabajo.md` (líneas 24, 166 y 292). El material respalda lo contrario: en `07-secuencia.html` el proceso de ingesta es un participante aparte, "mismo código, otro proceso", igual que los procesos de fondo del nivel 2 | Se quita el ítem de la sección 17 |
| 2 | Quién escribe las marcas de listas: según la sección 7, la reconsulta; según la sección 10, el módulo de cuenta, en el proceso de peticiones y en el de reconsulta | La presentación ya decía lo mismo que la sección 10 (almacén "Base del saldo", constante `L2C`) | La sección 7 copia el texto de la presentación. La relación "Proceso de peticiones → Base del saldo" agrega a lo que cruza "las cuentas, los retiros y las marcas del módulo de cuenta", en la plantilla, en `L2R` y en `TABLES` del visor. La etiqueta dibujada no cambia: ya es la versión corta de la tabla. Se quita el ítem de la sección 17 |
| 3 | Sección 13: "la ráfaga baja a 400/s, con margen de 33" | 10.000 ÷ 400 = 25. El 33 es el margen del pico: 10.000 ÷ 300 = 33,3 (`09` línea 152) | Plantilla: "el pico baja a 300/s y la ráfaga a 400/s, con márgenes de 33 y 25". Presentación, tabla de la décima parte: "la ráfaga es de 400/s, con un margen de 25 (33 sobre el pico de 300/s)" |
| 4 | El autochequeo marcaba "Cada restricción viene de un ADR o táctica de la entrega 3", y la misma plantilla dice que R15 a R21 no vienen de ahí | Sección 16 (matiz) y sección 17, primer ítem | **Decisión del equipo:** se desmarca y el matiz explica por qué. En la presentación, la constante `AUTO` pasa de "✔ con matiz" a "Sin marcar", con una etiqueta ocre en lugar de la verde |

## 2. Ajustes menores

| Punto | Antes | Después |
|-------|-------|---------|
| Sección 1, nota de identificadores | "En los documentos del proyecto los identificadores son…" | "En la presentación los identificadores son…", para no nombrar documentos internos |
| Sección 7, personas del nivel 2 | "Personal del operador" sin explicación, mientras que el nivel 1 tiene tres personas | Una línea dice que reúne a las tres personas del nivel 1 y que la alerta va al equipo de seguridad. La misma nota se agrega en la pestaña 5 de la presentación |
| Sección 14 | No estaba | El encabezado de la plantilla del profesor, con "No aplica: la entrega es de pregrado", para que no parezca una sección olvidada |

## 3. La sección 17 después de la revisión

Quedan seis ítems, todos ciertos y sustentados en otra parte de la plantilla: R15 a R21 sin ADR, el monolito modular sin nombre en la matriz, ADR-06 sin escenario, la señal de vida de ADR-02 frente a los ≈ 28 s (respondido en la sección 15), el Contexto de ADR-06 sin R12, R18 ni R19, y las relaciones sin ADR ni restricción.

El Contexto de ADR-06 no se completa: los ADR no se reescriben.

## 4. Verificación

- [x] `grep -F "despliega junto, es un solo"` en la plantilla: sin resultados.
- [x] "margen de 33" queda ligado solo al pico, en la plantilla y en la presentación.
- [x] La plantilla tiene las secciones 1 a 17, sin saltos.
- [x] "Base del saldo · quién escribe" dice lo mismo en la plantilla, en la presentación y en el visor.
- [x] Lo que cruza en "Proceso de peticiones → Base del saldo" es igual en la plantilla, en `L2R` y en `TABLES`.
- [x] Cuentas: 10.000 ÷ 300 = 33,3; 10.000 ÷ 400 = 25.
