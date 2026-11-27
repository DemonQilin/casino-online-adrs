# Correcciones por la retroalimentación del profesor (Bloque 3)

**Fecha:** 26 de noviembre de 2026
**Origen:** `bloque-3/feedback.md`, retroalimentación del profesor a la entrega del Bloque 3.

## Cómo leer esta carpeta

Los archivos de fase (`02` a `09`) **no se editaron**: son el registro de lo que se entregó. Cada corrección vive en un archivo de esta carpeta, uno por punto del profesor, con la misma forma:

1. **Lo que dijo el profesor**, citado tal cual.
2. **Qué supera**: el archivo y la sección de la fase que deja de valer donde difieran.
3. **El contenido corregido**, con sus cuentas.
4. **Dónde se propaga** en la plantilla y en la presentación.
5. **Verificación** y **punto de control**.

Donde un archivo de fase y una corrección digan cosas distintas, **prevalece la corrección**. La plantilla de entrega y la presentación HTML sí se actualizaron, porque son lo que se entrega y se presenta; su fuente para estos cambios es esta carpeta.

## Índice

| Punto | Archivo | Qué corrige | Secciones de fase que supera |
|-------|---------|-------------|------------------------------|
| 1 | `01-linea-base-mas-simple.md` | La línea base es la más simple que funcionaría; cada opción incumple por su mecanismo y tiene una condición en la que cumpliría | `02` §1 ("Por qué así") y §8 (V3, "En contra") |
| 2 | `02-limite-de-la-base.md` | El límite de la base como rango (7.000 a 14.000); el tope de X1 como regla (65 % del límite medido, 6.500/s) con margen 1,3 que no depende de S36 | `04` §2.1 (lectura de un solo número); `06` ADR-02, condición (a); `08` §5 y §8.2; ADR-05 |
| 3 | `03-supuestos-sin-fuente.md` | Fuentes para S37 (F43), las copias por operación (F24 → 4 copias, S46) y la mezcla y el ritmo de los juegos (F44, F45), con sensibilidad | `05` §2.1 (TAC-01) y §7.2 (S37); `07` I1; `08` §8.2; `09` R6 |
| 4 | `04-inconsistencias.md` | 6.900/s en todo el drenaje; los dos volúmenes con nombre; tipos de estimación válidos (S49, S50); sección 11 de la plantilla | `03` §5.1 (fila de 3.000 M); `05` §2.2 (TAC-05, TAC-06); `06` ADR-02 (drenaje) y ADR-04 (TAC-06) |
| 5 | `05-para-sustentar.md` | La pestaña "Para sustentar" sale del HTML; su contenido queda como material de estudio, con "Rehacer la cuenta" en cada respuesta | Pestaña "Para sustentar" de `Casino Andino.html` |

## Cifras nuevas

| ID | Tipo | Qué es | Dónde nace |
|----|------|--------|------------|
| F43 | Referencia | Copia asíncrona entre regiones, "típicamente menos de un segundo" | Corrección 3 |
| F44 | Referencia | Mínimo de 2,5 s entre giros de tragamonedas en línea | Corrección 3 |
| F45 | Referencia | Tragamonedas, ~84 % del ingreso del casino en línea | Corrección 3 |
| S46 | Supuesto | Hasta 4 envíos por operación sin respuesta (1 + 3 reintentos [F24]) | Corrección 3 |
| S47 | Supuesto | Caso pesimista del límite de la base, −50 % (~7.000/s) | Corrección 2 |
| S48 | Supuesto | Tope de admisión de ADR-05 = 65 % del límite medido | Corrección 2 |
| S49 | Supuesto | Repetición que cambia el saldo difiere en tipo o monto (premisa de TAC-05) | Corrección 4 |
| S50 | Supuesto | Un proveedor nuevo usa las mismas tres operaciones de saldo (premisa de TAC-06) | Corrección 4 |

F24 no es nueva: se usa su parte sobre reintentos, que no se había leído.

## Cifras que cambian

| Cifra | Antes | Ahora | Corrección |
|-------|-------|-------|------------|
| Límite de la base | ~10.000/s (rango declarado pero no usado) | 10.000/s de diseño; resultados con 7.000, 10.000 y 14.000 | 2 |
| Margen sobre el pico | 3,3 | 3,3 (de 2,3 a 4,7) | 2 |
| Copias por operación en un cambio de servidor | 3, sin fuente | 4 [F24][S46] | 3 |
| Drenaje tras un cambio de servidor | 12,9 s / 13 s; ~39 s con 3 copias | 13,0 s; ~52 s con 4 copias | 3 y 4 |
| TAC-03 deja de alcanzar desde | ~7.600/s | ~7.100/s | 2 |
| Tope de ADR-05 | 7.500/s, margen 1,07 | 65 % del límite medido: 6.500/s, margen 1,3 | 2 |
| Jugadas rechazadas en X1 | 50 %, 27 M en 2 h | 57 %, 30,6 M en 2 h | 2 |
| Pérdida del sitio completo (ADR-02, "No resuelve") | ~3.000 operaciones | 3.000 a 15.000 [F43][S37] | 3 |
| Condición de revisión (a) de ADR-02 | pico > ~7.500/s | pico > 75 % del límite medido (~7.500/s) | 2 |

## Lo que no cambia

- Las opciones elegidas de ADR-01 a ADR-04 y sus tácticas.
- La conclusión del resumen: "las tácticas compran garantías, no capacidad".
- La matriz táctica × escenario, la interacción I1 (con 52 s en lugar de 39 s) y la respuesta a X1 (admitir hasta un tope y priorizar abonos, no más servidores).

## Archivos tocados fuera de esta carpeta

| Archivo | Qué cambió |
|---------|------------|
| `bloque-3/plantilla-entrega.md` | §3, §4, ADR-2, ADR-3, ADR-4, §6, §7, §8, §10 y §11 |
| `bloque-3/Casino Andino.html` | Pestaña "Para sustentar" eliminada (`QA`); `CHAIN`, `TACS`, `ADR`, `INTER`, `LIM`, `X1STEP`, `X1TAC`, `RULER_*`, `SUPS`, `SRCS` y textos fijos de las pestañas afectadas |
| `README.md` y `CLAUDE.md` | La carpeta nueva y la convención de correcciones por retroalimentación |

## Verificación del conjunto

| Comprobación | Estado |
|--------------|--------|
| Ningún archivo `bloque-3/0N-*.md` cambió | `git diff --stat` sobre `bloque-3/0[0-9]-*.md` vacío |
| Cada `F#` y `S#` nuevo aparece en su corrección y en `SUPS` o `SRCS` del HTML | Se comprueba al integrar |
| La plantilla y el HTML dicen lo mismo que las correcciones | Se comprueba al integrar |
