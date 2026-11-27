# Casino online regulado en Colombia — Arquitectura por bloques

Proyecto final de Arquitectura de Software (ITM, Equipo 8). Desarrolla de forma teórica la arquitectura de *Casino Andino*, un casino online hipotético (tragamonedas, ruleta, blackjack en vivo y *crash*; sin apuestas deportivas), bloque a bloque: de la regulación y los atributos de calidad a cuatro ADR (Bloque 2), de ahí a las tácticas, el sizing y los ADR aceptados (Bloque 3), y de esas decisiones al estilo arquitectónico deducido y su modelo C4 (Bloque 4).

## Empieza por aquí

- **La entrega más reciente:** la [presentación del Bloque 4](./bloque-4/Casino-Andino-Bloque-4.html) (ábrela en el navegador), el [ADR de estilo](./bloque-4/08-adr-estilo.md) (ADR-06) y la [plantilla de la entrega](./bloque-4/plantilla-entrega.md).
- **Las decisiones de las que sale el estilo:** los [ADR aceptados](./bloque-3/06-adrs.md) del Bloque 3, con su Decision, su "hasta dónde" y sus Consequences.
- **De dónde salen los ADR:** los [escenarios](./bloque-2/06-escenarios.md) y las [opciones consideradas](./bloque-2/07-adrs.md) del Bloque 2.
- **Cómo se llegó:** lee las fases de cada bloque en orden.
- **Estado de la revisión:** [Bloque 2](./bloque-2/08-revision.md), [Bloque 3](./bloque-3/09-revision.md), con las [correcciones por la retroalimentación del profesor](./bloque-3/correcciones-feedback/00-indice.md), y [Bloque 4](./bloque-4/10-revision.md).

## Estado

| Bloque | Tema | Estado | Presentación |
|:-:|---|---|---|
| 2 | Atributos de calidad, escenarios y ADR | Entregado | [Casino Andino.html](./bloque-2/Casino%20Andino.html) |
| 3 | Tácticas y sizing | Entregado | [Casino Andino.html](./bloque-3/Casino%20Andino.html) |
| 4 | Estilos arquitectónicos y modelado C4 | Entregado | [Casino-Andino-Bloque-4.html](./bloque-4/Casino-Andino-Bloque-4.html) y el [visor C4](./bloque-4/Casino-Andino-C4.html) |

## Índice del Bloque 4 · Estilos arquitectónicos y modelado C4

| Fase | Documento | Qué responde |
|:-:|---|---|
| 0 | [Plan de trabajo](./bloque-4/00-plan-de-trabajo.md) | Qué hay que entregar y cómo se organiza el trabajo |
| 1 | [Punto de partida](./bloque-4/01-punto-de-partida.md) | Qué llega del Bloque 3 corregido y quiénes construyen el sistema |
| 2 | [Arqueología](./bloque-4/02-arqueologia.md) | Cada táctica y decisión convertida en una restricción (RES-01 a RES-21) |
| 3 | [Matriz y retrato](./bloque-4/03-matriz-y-retrato.md) | Qué estilo empuja cada restricción y el retrato del sistema por ejes |
| 4 | [Estilo deducido](./bloque-4/04-estilo-deducido.md) | El estilo de cada eje y por qué no microservicios |
| 5 | [Modelo C4](./bloque-4/05-modelo-c4.md) | Contexto, contenedores y componentes, con la decisión de cada caja |
| 6 | [Diagrama dinámico](./bloque-4/06-diagrama-dinamico.md) | La operación de saldo en el pico, paso a paso, y dónde se cumple la medida |
| 7 | [Código, datos y comunicación](./bloque-4/07-codigo-datos-comunicacion.md) | Carpetas, regla de dependencias, dueño de cada dato y qué pregunta o avisa |
| 8 | [ADR de estilo](./bloque-4/08-adr-estilo.md) | ADR-06, con umbrales para separar y para volver a juntar |
| 9 | [Extensión y décima parte](./bloque-4/09-extension-y-decima-parte.md) | Qué cambia con X1 y qué se quita con la décima parte de la carga |
| 10 | [Revisión integral](./bloque-4/10-revision.md) | Autoevaluación, hallazgos H26 a H38 y riesgos; prevalece sobre las fases |
| 11 | [Integración](./bloque-4/11-integracion.md) | El punto débil, lo que el equipo reconoce y lo que se integró en la entrega |
| 12 | [Limpieza de la entrega](./bloque-4/12-limpieza-de-la-entrega.md) | La entrega sin referencias internas, y dónde vive lo que se quitó |
| 13 | [Visor C4](./bloque-4/13-visor-c4.md) | Los cinco diagramas sacados de la presentación a un visor a pantalla completa |
| 14 | [Revisión de la plantilla](./bloque-4/14-revision-de-la-plantilla.md) | Una cita, una cifra, un dato y el autochequeo corregidos antes de la entrega |
| — | [Plantilla de la entrega](./bloque-4/plantilla-entrega.md) | El resumen en texto plano que lee el docente, transcrito de las fases |

## Índice del Bloque 3 · Tácticas y sizing

| Fase | Documento | Qué responde |
|:-:|---|---|
| 0 | [Plan de trabajo](./bloque-3/00-plan-de-trabajo.md) | Qué hay que entregar y cómo se organiza el trabajo |
| 1 | [Punto de partida](./bloque-3/01-punto-de-partida.md) | Tensión dominante, operación crítica y tipos de cifra |
| 2 | [Línea base](./bloque-3/02-linea-base.md) | La versión más simple que funcionaría, sin tácticas |
| 3 | [Perfil de carga](./bloque-3/03-perfil-de-carga.md) | De 350.000 cuentas a 3.000 operaciones de saldo por segundo en el pico |
| 4 | [Cuello de botella](./bloque-3/04-cuello-de-botella.md) | Qué componente se satura primero y con cuánta carga |
| 5 | [Tácticas y efecto](./bloque-3/05-tacticas-y-efecto.md) | Diez tácticas: mecanismo, efecto estimado y costo |
| 6 | [ADR completados](./bloque-3/06-adrs.md) | Decision, descartes, hasta dónde y Consequences de cada ADR |
| 7 | [Interacción y límites](./bloque-3/07-interaccion-y-limites.md) | Qué táctica empeora otro escenario y cuál es el límite con todas |
| 8 | [Extensión X1](./bloque-3/08-extension.md) | Qué se sostiene y qué se rompe con el pico multiplicado por 5 |
| 9 | [Revisión integral](./bloque-3/09-revision.md) | Autoevaluación, coherencia y lo que el equipo reconoce |
| 10 | [Plantilla de la entrega](./bloque-3/plantilla-entrega.md) | El resumen en texto plano que lee el docente, transcrito de las fases |
| — | [Correcciones por la retroalimentación](./bloque-3/correcciones-feedback/00-indice.md) | Lo que cambió tras la revisión del profesor, un archivo por punto; prevalece sobre las fases |

## Índice del Bloque 2 · Atributos de calidad, escenarios y ADR

| Fase | Documento | Qué responde |
|:-:|---|---|
| 0 | [Plan de trabajo](./bloque-2/00-plan-de-trabajo.md) | Qué hay que entregar y cómo se organiza el trabajo |
| 1 | [Investigación del dominio](./bloque-2/01-investigacion-dominio.md) | Qué exige la regulación y cómo opera un casino online |
| 2 | [Ficha de contexto](./bloque-2/02-ficha-contexto.md) | Requisitos no funcionales con cifras, restricciones y supuestos |
| 3 | [Mapa de tensiones](./bloque-2/03-mapa-tensiones.md) | Qué atributos de calidad chocan entre sí |
| 4 | [Priorización](./bloque-2/04-priorizacion.md) | Cómo se reparten los 18 puntos entre los 8 atributos |
| 5 | [Selección de escenarios](./bloque-2/05-seleccion-escenarios.md) | Qué escenarios son críticos y por qué |
| 6 | [Escenarios de calidad](./bloque-2/06-escenarios.md) | Los escenarios redactados (fuente, estímulo… medida) |
| 7 | [ADRs](./bloque-2/07-adrs.md) | Opciones consideradas para cada decisión |
| 8 | [Revisión integral](./bloque-2/08-revision.md) | Autoevaluación, coherencia y riesgos pendientes |

## Cómo está armado

- Cada fase usa como insumo a las anteriores y lo declara al inicio.
- Cada fase cierra con un **punto de control** donde el equipo valida lo decidido.
- La presentación HTML de cada bloque se integra al final desde los markdown, que son la fuente.
- Los ADR no se reescriben: el Bloque 2 los deja en Propuesto, el Bloque 3 los pasa a Aceptado y el Bloque 4 les agrega notas fechadas que enlazan el ADR de estilo.
