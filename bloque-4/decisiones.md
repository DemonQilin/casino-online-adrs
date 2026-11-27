# Mapa de decisiones del Bloque 4

Cada decisión del Bloque 4 con lo que se descartó, por qué y qué la reabriría. Sirve para responder en voz alta en unos 20 segundos.

**Para qué.** El profesor anunció cómo pregunta en la sustentación:

> A cada integrante le haré una pregunta del Bloque 3 y al menos dos del Bloque 4. Ninguna pregunta será sobre un dato exacto de una línea del escenario o de la plantilla. Les preguntaré cómo llegaron a sus decisiones: qué discutieron, qué descartaron y por qué.

El Bloque 4 pesa el doble que el Bloque 3 en la sustentación. Las cuentas están en [`preguntas.md`](./preguntas.md). Los recorridos están en [`guion-sustentacion-entregable.md`](./guion-sustentacion-entregable.md) y [`guion-sustentacion-c4.md`](./guion-sustentacion-c4.md).

**Fuente.** `bloque-4/plantilla-entrega.md` y `bloque-4/10-revision.md`. Donde una fase y la revisión difieren, prevalece la revisión. Las rutas `archivo:línea` de cada entrada sirven para estudiar; no se citan en la sustentación.

**Qué es "lo que discutimos".** Lo que quedó escrito: las variantes de cada punto de control y las alternativas de ADR-06. Los debates en persona que no quedaron escritos los agrega el equipo en [Lo que no quedó escrito](#lo-que-no-quedó-escrito).

## Cómo responder

- **Forma fija, tres frases:** "Decidimos X. Descartamos Y porque Z. Lo reabriría W." Si hay tiempo, una cuarta: qué cambió en el camino.
- **Unos 20 segundos.** Son unas 45 palabras a 130 por minuto. El texto de **En 20 segundos** es una guía de lo que se dice, no un libreto.
- **Una cifra, solo si es el argumento.** El profesor no pregunta datos exactos. Una cifra entra cuando es la razón del descarte, no para mostrar que se sabe.
- **Si no se sabe, se dice de una vez:** "Eso no lo discutimos; lo que sí decidimos es…" o, sin más, "No lo sé". Después se calla.
- **Si interrumpe, se cierra.** Una frase con la decisión y se suelta la palabra. No se retoma el hilo anterior.
- **Al hablar** se citan pestañas o secciones de la plantilla. No se nombran archivos, fases, puntos de control ni hallazgos. Las restricciones se dicen como en la plantilla: "R5", no "RES-05".

## Índice

| # | Grupo | Entradas |
|---|-------|----------|
| 1 | [Método](#1-método) | D4-01 a D4-05 |
| 2 | [El estilo](#2-el-estilo) | D4-06 a D4-10 |
| 3 | [Tecnología y C4](#3-tecnología-y-c4) | D4-11 a D4-15 |
| 4 | [El diagrama dinámico](#4-el-diagrama-dinámico) | D4-16 a D4-18 |
| 5 | [Código, datos y comunicación](#5-código-datos-y-comunicación) | D4-19 a D4-25 |
| 6 | [ADR-06](#6-adr-06) | D4-26 a D4-28 |
| 7 | [Extensión X1 y la décima parte](#7-extensión-x1-y-la-décima-parte) | D4-29 a D4-31 |
| 8 | [Lo que reconocemos](#8-lo-que-reconocemos) | D4-32 y D4-33 |
| — | [Lo que no quedó escrito](#lo-que-no-quedó-escrito) | Para completar el equipo |

**Las más probables (★):** D4-07, D4-08, D4-10, D4-12, D4-13, D4-21, D4-27 y D4-32. Son las decisiones que sostienen el estilo y las que el equipo marcó como débiles. A "¿cómo llegaron al estilo?" se responde con D4-06.

**Convenciones:**
- `F#` es una referencia y `S#` un supuesto con su razón.
- `R#` es una restricción de la sección 2 de la plantilla.
- Los identificadores `D4-NN` son estables: una entrada nueva va al final de su grupo con el número siguiente libre.

---

## 1. Método

### D4-01. Tecnologías reales en el C4

**Decidimos:** nombrar productos reales en tres lugares: el campo tecnología del C4, la estructura de carpetas y la herramienta que verifica las dependencias. Cada uno va con el mecanismo que garantiza. Restricciones, retrato, matriz y ADR siguen sin marcas (`00-plan-de-trabajo.md:320`).

**Descartamos:**
- **Categorías genéricas, como "base de datos relacional".** Arriesgaban quedar en "En desarrollo" en el criterio de C4. Además dejaban implícita la cadena con la prueba de referencia que midió el límite [F34] (`00-plan-de-trabajo.md:320`).

**En 20 segundos:** "Nombramos productos reales solo donde el material los pide, y cada uno con el mecanismo que garantiza. Una categoría genérica escondía algo importante: nuestro límite de la base sale de una prueba hecha sobre un producto concreto, y elegir otro la dejaba sin fuente."

**Si repregunta:** B3-08.

### D4-02. Tres equipos de 5, 5 y 4

**Decidimos:** organizar a las 14 personas en tres equipos [S51]: uno por cada fuente de cambio del caso, más la guardia.

**Descartamos:**
- **A, un solo equipo de 14.** Tiene 91 pares de coordinación, y las fuentes de cambio (proveedores y reglamento) comparten una sola fila de trabajo (`01-punto-de-partida.md:133`).
- **B, dos equipos de 7.** El equipo de producto mezcla las dos fuentes de cambio (`01-punto-de-partida.md:134`).

**Lo reabriría:** la mitad del equipo. Con 7 personas vuelve la forma de B, y se simplifica la organización, no la arquitectura (`09-extension-y-decima-parte.md:211`).

**Regla de método:** si un filtro de estilo necesita una cifra que este reparto no da, la respuesta es "no separa", no cambiar el reparto (`01-punto-de-partida.md:144`).

**En 20 segundos:** "Partimos por fuente de cambio: los proveedores cambian por su lado y el reglamento por el suyo. Un solo equipo los ponía en la misma fila de trabajo; dos equipos los mezclaban en producto. Con la mitad de la gente volveríamos a dos, sin tocar la arquitectura."

**Si repregunta:** B3-06, YSI-01.

### D4-03. Del reglamento entran solo las reglas que tocan un eje

**Decidimos:** incluir R15, R16 y R17, marcadas "Viene de: reglamento" (`02-arqueologia.md:302`).

**Descartamos:**
- **B, solo tácticas y ADR.** Pierde R16, la validación del laboratorio, que pesa en el despliegue (`02-arqueologia.md:302`).
- **C, toda la frontera regulatoria.** Mete cuatro filas que no empujan ningún eje (`02-arqueologia.md:302`).

**Lo que cedimos:** el primer punto del autochequeo quedó sin marcar, porque R15 a R21 no vienen de un ADR. Lo dijimos en la plantilla en lugar de marcarlo.

**En 20 segundos:** "Del reglamento tomamos solo lo que mueve un eje del estilo. Sin él perdíamos la validación del laboratorio, que pesa en el despliegue. Con todo el reglamento entraban filas que no deciden nada. Y por eso dejamos sin marcar un punto del autochequeo."

**Si repregunta:** ORI-11, DEB-04.

### D4-04. Las 17 restricciones se quedan separadas

**Decidimos:** conservar las 17 restricciones, aunque cuatro pares se parecen (`02-arqueologia.md:303`).

**Descartamos:**
- **Fusionar los cuatro pares y quedar en 13.** Cada restricción del par empuja un eje distinto, y al fusionarlas se pierde esa distinción (`02-arqueologia.md:237`).

**En 20 segundos:** "Había cuatro pares que se parecían. No los fusionamos porque cada uno empuja un eje distinto, y la matriz tiene que mostrar qué restricción decide cada eje. Fusionarlos dejaba más corta la tabla, pero más pobre."

**Si repregunta:** ORI-12.

### D4-05. Las alertas no son críticas: van en un proceso aparte del mismo despliegue

**Decidimos:** no tratar como crítica la agrupación de alertas, porque no cambia dinero ni reporta al regulador, y ponerla en un proceso aparte dentro del mismo despliegue (`03-matriz-y-retrato.md:274`).

**Descartamos:**
- **Que todo sea crítico.** Entonces R16 no empujaría ninguna separación (`03-matriz-y-retrato.md:274`).
- **Un despliegue aparte, con su propio ritmo y sin laboratorio.** Exigía una cifra que no tenemos, cuántas veces cambian las reglas de alerta, y un despliegue más para la guardia de 4 [S51] (`03-matriz-y-retrato.md:275`).

**Lo que cedimos:** cada cambio de reglas de alerta espera de 2 a 4 semanas [S10] para salir con la aplicación.

**Lo reabriría:** la condición (b) de ADR-06, el ritmo de cambios.

**En 20 segundos:** "Las alertas no mueven dinero, así que no son críticas, pero tampoco les dimos un despliegue propio, porque no teníamos una cifra de cuánto cambian. Quedaron en su propio proceso, que aísla el fallo sin sumarle un despliegue a la guardia."

**Si repregunta:** GAN-08.

[↑ Volver al índice](#índice)

---

## 2. El estilo

### D4-06. El estilo se deduce de las restricciones, no se escoge

**Decidimos:** sacar cada eje (código, despliegue, comunicación) de las filas de la matriz. "La restricción decide, no el nombre". TAC-06 se llama "Usar un intermediario", pero impone una capa anticorrupción, no eventos. TAC-10 y TAC-11 se llaman igual, pero solo la reconsulta es una cola: en la admisión, lo que sobra se rechaza (`03-matriz-y-retrato.md:118`).

**Descartamos:**
- **Partir de un estilo y justificarlo después.** Es lo que la rúbrica castiga: "El estilo se deduce de la matriz; no lo escogimos antes" es un punto del autochequeo.

**Lo que cedimos:** el monolito modular no aparece con ese nombre en ninguna fila. Sale de R2, R5 y R13 juntas, y lo dijimos en la plantilla.

**En 20 segundos:** "No elegimos un estilo y lo justificamos. Bajamos cada ADR a restricciones y vimos qué eje empujaba cada una. El monolito modular no aparece en ninguna fila: sale de tres restricciones juntas, y eso lo dejamos escrito."

**Si repregunta:** ORI-09, ORI-10.

### D4-07. Código: hexagonal en el saldo y una capa anticorrupción por proveedor ★

**Decidimos:** hexagonal en el módulo de saldo e integraciones (R6, R8, R14), con una capa anticorrupción por proveedor (R7). Cuenta y cumplimiento quedan sin estilo impuesto.

**Descartamos:**
- **Capas en el saldo.** Cada protocolo nuevo, 1 o 2 al año [S11], tocaría la presentación, y R7 lo prohíbe (`08-adr-estilo.md:74`).
- **Limpia.** Agrega anillos que ninguna fila pide: las reglas son de frontera, no de casos de uso (`08-adr-estilo.md:75`).
- **Hexagonal en todos los módulos.** Sería un estilo sin restricción detrás, y "¿de qué restricción sale?" no tendría respuesta (`04-estilo-deducido.md:227`).

**En 20 segundos:** "En el saldo, hexagonal, porque cada proveedor trae su protocolo y no puede tocar el núcleo. En capas, un protocolo nuevo tocaba la presentación. En cuenta no impusimos nada: no hay restricción que lo pida, y hexagonal en todo no tenía de dónde salir."

**Si repregunta:** GAN-02, GAN-03, ORI-10.

### D4-08. Despliegue: monolito modular ★

**Decidimos:** una sola aplicación, desplegada como una imagen en varios procesos sobre una base (R2, R5, R13).

**Descartamos:**
- **Basada en servicios, con las piezas de proveedor desplegadas aparte.**
  - Cabe en el tiempo, pero ninguna fila la pide: las piezas no tienen carga ni ritmo distintos y son del mismo equipo de 5 [S51], que operaría un despliegue más (`04-estilo-deducido.md:228`).
  - Lo crítico espera de 2 a 4 semanas de laboratorio [S10] junto o separado (R16).

**Lo reabriría:** la condición (b) de ADR-06, más cambios al año de los que un despliegue puede validar uno tras otro. Lleva a basada en servicios.

**En 20 segundos:** "Elegimos monolito modular porque separar no compraba nada con cifra. Las piezas de proveedor no tienen otra carga ni otro ritmo, el laboratorio tarda lo mismo junto o separado, y la guardia es de cuatro personas. Lo que sí pedimos son módulos con frontera verificada."

**Si repregunta:** GAN-01, UMB-05.

### D4-09. Comunicación: preguntar y esperar en el saldo y el retiro, avisar fuera de ellos

**Decidimos:** el proveedor espera a que la operación esté en 2 de 3 servidores (R1) y el retiro espera su evaluación (R15). Fuera de ese camino, el alterno, la inspección y las alertas leen lo que ya pasó (R4, R10, R17).

**Descartamos:**
- **Fijar ya en el estilo "sin intermediario de mensajes".** Adelantaba una decisión sin el contraste de volumen, orden, relectura y operación. Esa decisión se tomó después, en el mapa de comunicación (D4-21) (`04-estilo-deducido.md:229`).

**En 20 segundos:** "Donde hay dinero en juego, se espera: el proveedor no recibe el sí hasta que la operación está en dos servidores. Todo lo demás llega después y lee lo que ya pasó. No decidimos el mecanismo en el estilo; eso lo decidimos aparte, con números."

**Si repregunta:** GAN-06.

### D4-10. Microservicios: el estilo tentador que no elegimos ★

**Decidimos:** no elegir microservicios, y escribir el umbral que los traería.

**Por qué tienta:** cinco proveedores con protocolo propio [S11], tres equipos [S51], X1 por encima del límite de la base [F34][S36] y una pista del Bloque 3 que habla de repartir.

**Por qué no:**
- Separar saldo y registro exige una saga en cada una de las ~3.000 operaciones/s [S6] (R5).
- El siguiente cuello es la base única, que no se mueve al partir la aplicación.
- El tope de admisión [S48] necesita un solo conteo (R13).
- El laboratorio aplica igual, junto o separado (R16), y la guardia es de 4.

**Lo que reconocimos:** la latencia no los descarta (`04-estilo-deducido.md:148`). Lo dijimos en lugar de usarla como argumento.

**Lo reabriría:** un pico sostenido que el negocio decida atender por encima del 75 % del límite medido (D4-27).

**En 20 segundos:** "Tientan por los cinco proveedores y por la carga de X1. Pero separar el saldo de su registro pide una saga en cada jugada, y el cuello es la base, que no se mueve al partir la aplicación. No usamos la latencia como excusa: cabía."

**Si repregunta:** UMB-01, UMB-02.

[↑ Volver al índice](#índice)

---

## 3. Tecnología y C4

### D4-11. Java 21, Spring Boot y Spring Modulith

**Decidimos:** este lenguaje y este framework para los cuatro procesos. Los criterios fueron tres: reglas de dependencia verificables, transacciones explícitas y un solo lenguaje para los cuatro procesos (`05-modelo-c4.md:48`).

**Descartamos:**
- **C# con ASP.NET Core y NetArchTest.** Cumple igual los tres criterios, pero no trae la noción de módulo de aplicación, y habría que escribir las reglas una por una (`05-modelo-c4.md:518`).
- **Python con Django e import-linter, como el ejemplo de clase.** El costo por petición de ~1 ms [S33] es el supuesto más débil del sizing y no tiene fuente para Python (`05-modelo-c4.md:518`).

**En 20 segundos:** "Pedíamos tres cosas: verificar la frontera entre módulos, abrir transacciones explícitas y un solo lenguaje. C# cumplía, pero no trae la noción de módulo. Python era el del ejemplo de clase, pero nuestro costo por petición no tiene fuente para Python."

**Si repregunta:** MEC-01, MEC-08.

### D4-12. PostgreSQL con Patroni y etcd, aunque la caída se declare en ~25 s ★

**Decidimos:** la base que midió la prueba de referencia [F34][F35], con elección por mayoría. Cumple ≤ 30 s [S40] y cero pérdida, pero no los 150 a 300 ms literales del latido de ADR-02 (`05-modelo-c4.md:520`).

**Descartamos:**
- **Una base con consenso sobre sus propios datos, que detecta la caída tan rápido como dice TAC-02.** El límite de la base, el margen y el tope de ADR-05 se quedaban sin fuente, y había que rehacer el sizing del Bloque 3 (`05-modelo-c4.md:520`).

**En el camino:** el hallazgo se escribió como nota fechada en ADR-02, sin reescribirlo, y se convirtió en la pregunta que más tememos (D4-32).

**En 20 segundos:** "Elegimos la base que midió nuestra prueba de referencia, aunque detecta la caída más lento de lo que dice ADR-02. Una base más rápida para detectar dejaba sin fuente todo el sizing. Preferimos cumplir la medida con un mecanismo distinto antes que perder la fuente."

**Si repregunta:** DEB-01, MEC-05, NUM-03.

### D4-13. Cuatro procesos de una misma imagen ★

**Decidimos:** cuatro procesos: peticiones, copia y reporte, reconsulta, y alertas.

**Descartamos:**
- **Dos procesos, peticiones y uno de fondo, como en el ejemplo de ReservaLab.**
  - Un fallo de la agrupación de alertas detendría la copia al alterno, que exige el reglamento [F1].
  - Un proceso de fondo tendría dueños de dos equipos (`05-modelo-c4.md:519`).

**Lo reabriría:** con la mitad del equipo cae la razón de los dueños, pero se sostiene la del fallo (`09-extension-y-decima-parte.md:213`).

**En 20 segundos:** "Los separamos por fallo, no por carga. Si juntábamos todo el fondo en un proceso, un error en las alertas paraba la copia al alterno, que es reglamento. Con la mitad del equipo cae la razón de los dueños, pero la del fallo sigue en pie."

**Si repregunta:** GAN-08, C4-03, YSI-02.

### D4-14. Los rechazos van a un archivo local, no a una tabla

**Decidimos:** guardar el evento de rechazo en un archivo de solo agregar, en el disco local (`05-modelo-c4.md:521`).

**Descartamos:**
- **Una tabla en la base del saldo.** Es más simple de leer y de respaldar. Pero cada petición falsa costaría una escritura en la base, que es el siguiente cuello, y un ataque consumiría la capacidad del saldo (`05-modelo-c4.md:521`).

**Lo que cedimos:** las líneas que todavía no llegaron al disco se pierden si el proceso cae.

**En 20 segundos:** "Una tabla era más cómoda, pero cada petición falsa le costaba una escritura a la base, que es nuestro cuello. Un ataque se habría comido la capacidad del saldo. El archivo local lo evita, y aceptamos perder las últimas líneas si el proceso cae."

**Si repregunta:** ORI-04.

### D4-15. Qué no se dibuja y cómo se dibuja

**Decidimos:**
- **Lo que no tiene ADR ni restricción no es una caja.** Así quedan afuera el distribuidor de entrada, el intermediario de mensajes, el correo, los nodos de etcd, el interior del alterno y una aplicación del jugador aparte. Cada omisión tiene su razón escrita (`05-modelo-c4.md:302`).
- **Cada vista va en un visor aparte, con SVG ubicado a mano** (`13-visor-c4.md:27`).

**Descartamos:**
- **La sintaxis C4 de Mermaid.** Encimaba las etiquetas y no deja mover las cajas.
- **Mermaid con otro estilo.** Se ve mejor, pero el layout, que es lo que enredaba el nivel 2, sigue siendo el de Mermaid (`13-visor-c4.md:27`).
- **Dejar los diagramas en la presentación con un botón de ampliar** (`13-visor-c4.md:28`).

**En 20 segundos:** "Si una pieza no sale de un ADR o de una restricción, no la dibujamos: el balanceador o el correo no deciden nada. Y redibujamos a mano porque la herramienta automática cruzaba las flechas del nivel 2 y no dejaba leerlo."

**Si repregunta:** C4-01, C4-02, C4-08.

[↑ Volver al índice](#índice)

---

## 4. El diagrama dinámico

### D4-16. El dinámico recorre ESC-02, en dos partes

**Decidimos:** recorrer el abono en el pico y la misma operación cuando cae el servidor que atiende (`06-diagrama-dinamico.md:338`).

**Descartamos:**
- **ESC-03, el abono que llega tres veces.** Recorre ADR-03 y ADR-04 igual de bien, pero no es la tensión dominante y no muestra la espera de la réplica como riesgo.
- **La operación sin escenario.** Sin escenario, la secuencia no tiene contra qué marcar dónde se cumple la medida.
- **ESC-05, la petición falsificada.** Es de seguridad y casi no toca la base.

**En 20 segundos:** "Elegimos ESC-02 porque es la tensión dominante y obliga a mostrar la espera de la réplica y la caída del servidor. El de duplicados recorría bien los ADR, pero no mostraba ese riesgo, y sin escenario no había contra qué marcar dónde se cumple la medida."

**Si repregunta:** DEB-09.

### D4-17. Sin réplica disponible, la base deja de confirmar

**Decidimos:** modo estricto. Si no hay segunda copia, la base no confirma (`06-diagrama-dinamico.md:339`).

**Descartamos:**
- **Seguir confirmando con una sola copia.** Mantiene el tiempo de respuesta si caen dos servidores, pero rompe R1 y la medida de cero operaciones confirmadas perdidas (`06-diagrama-dinamico.md:339`).

**Lo que cedimos:** con dos servidores caídos, el juego se detiene.

**En 20 segundos:** "Si no hay a quién copiar, preferimos que la base deje de confirmar antes que confirmar algo que se puede perder. Seguir con una copia mantenía el tiempo de respuesta, pero rompía la promesa de cero operaciones perdidas, que es la razón de ADR-02."

**Si repregunta:** GAN-07, MEC-04.

### D4-18. La espera cancelada se volvió una restricción, R20

**Decidimos:** registrar como R20, con origen "tecnología", que la aplicación no puede cancelar la espera de la confirmación (`06-diagrama-dinamico.md:340`).

**Descartamos:**
- **Anotarlo solo como configuración del adaptador.** Es más liviano, pero la regla quedaría fuera de la matriz y de la trazabilidad (`06-diagrama-dinamico.md:340`).

**Lo que cedimos:** R20 cubre lo que controla la aplicación, no un fallo del propio proceso de la base. Ese riesgo queda escrito en ADR-06.

**En 20 segundos:** "Encontramos que, si la aplicación cancela la espera, un reenvío puede ver como confirmada una operación que no se copió. Dejarlo como configuración era más liviano, pero nadie lo vería en la matriz. Lo volvimos restricción para que tenga dueño."

**Si repregunta:** MEC-09, DEB-05.

[↑ Volver al índice](#índice)

---

## 5. Código, datos y comunicación

### D4-19. La regla de dependencias la verifican cuatro mecanismos

**Decidimos:** repartir la regla entre cuatro mecanismos (`07-codigo-datos-comunicacion.md:166`):
- `verify()` de Spring Modulith revisa las fronteras entre módulos;
- ArchUnit revisa los anillos de la hexagonal;
- el compilador impone el orden fijo;
- los roles de la base imponen un esquema por módulo.

Corren en cada integración, antes del laboratorio.

**Descartamos:**
- **Correr las reglas de jMolecules dentro de `verify()`.** Hace lo mismo, pero preferimos la prueba explícita, porque se lee en la sustentación sin conocer esa biblioteca (`07-codigo-datos-comunicacion.md:170`).

**En 20 segundos:** "Ninguna herramienta sola cubre la regla. Una prueba revisa las fronteras entre módulos, otra los anillos de la hexagonal, y el compilador y los permisos de la base cierran el resto. Si una falla, el cambio ni siquiera llega al laboratorio."

**Si repregunta:** MEC-01, C4-06, DEB-06.

### D4-20. Una base, con un esquema por módulo

**Decidimos:** una sola base con un esquema y un rol por módulo (`07-codigo-datos-comunicacion.md:210`).

**Descartamos:**
- **Una segunda base para cuenta y cumplimiento.** Mueve ≈ 0,17 operaciones/s [S7][S8], no le quita carga a la base del saldo y suma 3 servidores con su elección (`08-adr-estilo.md:77`).

**Lo reabriría:** separar el saldo, si se cruza el umbral de ADR-06. Retiros y depósitos ya no abren una transacción entre módulos, así que la base de cuenta se separa sin rehacer el código.

**En 20 segundos:** "Una segunda base para cuenta no aliviaba en nada a la del saldo, porque cuenta casi no mueve carga, y le sumaba a la guardia tres servidores y una elección. Separamos por esquema y por permisos, para que separar la base después no exija reescribir código."

**Si repregunta:** GAN-04, NUM-06.

### D4-21. La libreta ya es el log: sin intermediario y sin outbox ★

**Decidimos:** el alterno y el reporte leen la libreta de la base desde su propia posición (`07-codigo-datos-comunicacion.md:292`).

**Descartamos:**
- **Un intermediario de mensajes.** Es una pieza crítica más para la guardia de 4 y pasa por laboratorio.
- **Outbox.** Lleva de 6.000 a 12.000 escrituras/s al componente que se satura primero (`08-adr-estilo.md:76`).
- **Un bus en proceso.** Pierde el evento si el proceso cae, y el registro de publicaciones de Spring Modulith que lo evita es, en realidad, un outbox (`07-codigo-datos-comunicacion.md:274`).

**Lo reabriría:** la condición (c) de ADR-06: más de 2 consumidores de la libreta, o uno fuera del despliegue.

**En 20 segundos:** "La base ya guarda cada operación en orden; eso es un log. Un intermediario era una pieza más para la guardia y para el laboratorio, y un outbox duplicaba las escrituras en nuestro cuello. Lo reabriríamos con un tercer consumidor."

**Si repregunta:** GAN-05, UMB-06, NUM-05.

### D4-22. La copia lee la libreta por la API de saldo

**Decidimos:** el proceso de copia lee a través de un puerto de salida nuevo de la API de saldo, `LecturaDeLibreta` (`07-codigo-datos-comunicacion.md:433`).

**Descartamos:**
- **Lectura directa de la base, de solo lectura, dentro del módulo de copia.** Rompe la regla de que ningún módulo entra a otro sino por su API, y `verify()` no ve la excepción porque es SQL. Un cambio en la libreta rompería el código de otro equipo (`07-codigo-datos-comunicacion.md:433`).

**En 20 segundos:** "Leer la base directo era más rápido de escribir, pero rompía la frontera sin que la prueba lo viera, porque es SQL. Y el día que el saldo cambie su libreta, se rompe el código de otro equipo. Por la API, la frontera se puede verificar."

**Si repregunta:** MEC-10.

### D4-23. Solo se leen transacciones terminadas, con R21

**Decidimos:** leer solo transacciones terminadas, con el `xmin` de la instantánea [F52], y registrar R21 (`07-codigo-datos-comunicacion.md:434`).

**Descartamos:**
- **Decodificar el registro de transacciones (CDC).** Entrega en orden de confirmación, pero agrega ranuras de replicación que deben sobrevivir a la elección: una pieza más que operar y que certificar (R16) (`07-codigo-datos-comunicacion.md:434`).

**En 20 segundos:** "El problema era leer una operación que todavía no terminó. La captura de cambios lo resolvía, pero agregaba una pieza que tiene que sobrevivir a cada elección del servidor y pasar por el laboratorio. Con leer solo lo terminado bastaba."

**Si repregunta:** MEC-10, MEC-11.

### D4-24. Lo que falla siempre se aparta y el canal sigue

**Decidimos:** después de 3 intentos [S53], apartar la operación a pendientes, alertar y seguir (`07-codigo-datos-comunicacion.md:435`).

**Descartamos:**
- **Detener el canal hasta que alguien lo resuelva.** Una operación mala dejaría atrasado todo el alterno, y con él la continuidad que exige el reglamento [F1] (`07-codigo-datos-comunicacion.md:435`).

**Lo que reconocimos:** los 3 intentos se tomaron de un caso de clase. Es uno de los números débiles de la sección 16.

**En 20 segundos:** "Si una operación falla siempre, la apartamos y avisamos, pero el canal sigue. Detenerlo dejaba al alterno atrasado por una sola operación mala, y el alterno es reglamento. Los tres intentos los reconocemos como un número débil."

**Si repregunta:** MEC-12, MEC-02.

### D4-25. En la inspección, la jugada no espera y el reporte sí

**Decidimos:** el proceso de reporte espera el acuse del regulador para avanzar su posición. La jugada no lo espera (`07-codigo-datos-comunicacion.md:257`).

**Descartamos:**
- **Enviar sin acuse.** Los huecos no se verían, y R17 no admite ninguno (`07-codigo-datos-comunicacion.md:436`).

**En el camino:** el diagrama dinámico decía "no espera" en ese paso. Se corrigió con una nota fechada, sin tocar el texto aprobado.

**En 20 segundos:** "El jugador no puede esperar al regulador, así que la jugada sigue. Pero el proceso de reporte sí espera el acuse antes de avanzar, porque sin acuse un hueco en la inspección no se ve, y el reglamento no admite huecos."

**Si repregunta:** ORI-08.

[↑ Volver al índice](#índice)

---

## 6. ADR-06

### D4-26. ADR-06 no tiene escenario

**Decidimos:** escribir el Context de ADR-06 con las cifras del sizing corregido, las del equipo [S51] y las restricciones que deciden cada eje, no con un escenario copiado (`08-adr-estilo.md:27`).

**Por qué:** ADR-06 no responde a una tensión entre atributos. Responde a todas las decisiones anteriores juntas, y la plantilla pide para él un "Contexto (con cifras de la entrega 3 y del equipo)". ADR-05 ya era la primera excepción a la regla.

**Lo que reconocimos:** su Context no lista R12, R18 ni R19, que también sostienen la Decision. No se reescribió; quedó señalado en la sección 17 de la plantilla.

**En 20 segundos:** "Los demás ADR nacen de un escenario. El de estilo no: responde a todas las decisiones juntas. Por eso su contexto son las cifras del sizing, las del equipo y las restricciones de cada eje, y lo dejamos dicho en la plantilla."

**Si repregunta:** B3-05.

### D4-27. Umbral para separar en 75 % y para juntar en 65 % ★

**Decidimos:**
- **Separar** el saldo y repartir su base por cuenta si el pico sostenido que el negocio decide atender supera el 75 % del límite medido de la base. Hay dos condiciones más hacia el mismo lado: (b) el ritmo de cambios que pasan por el laboratorio y (c) más de 2 consumidores de la libreta.
- **Volver a juntar** por debajo del 65 % [S48]. Los 10 puntos de diferencia evitan ir y venir con cada temporada (`08-adr-estilo.md:106`).

**Descartamos:**
- **El ritmo como umbral principal.** Hoy queda lejos, no viene del sizing y lleva a basada en servicios, no al estilo tentador (`08-adr-estilo.md:249`).
- **Un umbral para juntar los cuatro procesos.** No hay cifra de carga detrás, porque se separaron por fallo. Había que inventar un supuesto (`08-adr-estilo.md:250`).

**En 20 segundos:** "Separamos si el pico pasa del 75 % del límite medido: ahí una base ya no alcanza. Juntamos por debajo del 65 %, y la diferencia evita ir y venir con cada temporada. El ritmo quedó como condición secundaria porque no sale del sizing."

**Si repregunta:** UMB-02, UMB-03, UMB-04, UMB-07.

### D4-28. Notas solo en ADR-02, ADR-03 y ADR-05

**Decidimos:** dejar notas fechadas solo en los ADR del Bloque 3 que el modelo cambia, sin reescribirlos (`08-adr-estilo.md:251`).

**Descartamos:**
- **Notas en los cinco.** ADR-01 y ADR-04 se cumplen tal cual, y sus notas solo dirían en qué proceso corren, que ya está en el nivel 2 (`08-adr-estilo.md:251`).

**En 20 segundos:** "Los ADR no se reescriben: se les agrega una nota. La pusimos solo donde el modelo cambia algo, como el tiempo de detección en ADR-02. En los otros dos la nota solo habría repetido lo que ya muestra el diagrama."

**Si repregunta:** B3-02.

[↑ Volver al índice](#índice)

---

## 7. Extensión X1 y la décima parte

### D4-29. X1 no cambia el estilo en ningún eje

**Decidimos:** X1 es un evento de 2 h y lo responde ADR-05, no el estilo. La base queda en el tope del 65 %, por debajo del umbral de 75 % (`09-extension-y-decima-parte.md:254`).

**Descartamos:**
- **Tratar X1 como pico sostenido y repartir la base desde ya.** Suma 6 servidores de base, ~USD 72.000 al año [F41] y tres elecciones para la guardia de 4, para 2 horas. Es separar sin que el negocio haya decidido atender X1 (`09-extension-y-decima-parte.md:254`).

**En 20 segundos:** "X1 dura dos horas y la responde la admisión, no el estilo. Repartir la base costaba seis servidores y tres elecciones más para la guardia, todo el año, por un evento de dos horas. Si el negocio decide atenderlo completo, el umbral ya dice qué hacer."

**Si repregunta:** YSI-03, NUM-08.

### D4-30. Qué va primero si crece la carga

**Decidimos:**
- **Primero se agrega** una segunda instancia del proceso de peticiones.
- **Solo si el negocio decide atender todo X1, se separa** la base del saldo, repartida por cuenta en 3 grupos (`09-extension-y-decima-parte.md:255`).

**Descartamos:**
- **Separar primero las piezas de proveedor.** No mueve la base, que es el cuello: por las piezas pasan las mismas operaciones. Sería responder con "separar servicios", lo que el ejemplo de ReservaLab descarta (`09-extension-y-decima-parte.md:255`).

**En 20 segundos:** "Primero otra instancia del mismo proceso. Si el negocio decide atender todo X1, se reparte la base por cuenta, porque es el cuello. Separar las piezas de proveedor era tentador, pero no le quita ni una escritura a la base."

**Si repregunta:** YSI-04, NUM-09.

### D4-31. Con la décima parte, se quita lo que compró capacidad

**Decidimos:**
- **Devolver** el segundo servidor y la pausa de la reconsulta.
- **Simplificar** la admisión y el tamaño de los servidores.
- **Conservar** lo de dinero, reglamento, proveedores, ataques y organización del código.
- **Revisarlo con 14 personas**, y la mitad del equipo va en una sección aparte (`09-extension-y-decima-parte.md:256`).

**Descartamos:**
- **Devolver también la admisión.** Ahorra poco, porque el conteo está en el código, y un evento sin tope llegaría a la base sin rechazo a tiempo (`09-extension-y-decima-parte.md:256`).
- **Revisarlo con un equipo menor.** Exigía un supuesto nuevo sin fuente sobre el costo de una persona (`09-extension-y-decima-parte.md:257`).

**En 20 segundos:** "Con menos carga devolvemos lo que compró capacidad y conservamos lo que protege el dinero y el reglamento, porque un abono perdido es dinero a cualquier tasa. El estilo no compró plataforma, así que casi no hay nada que devolver."

**Si repregunta:** YSI-05, YSI-01.

[↑ Volver al índice](#índice)

---

## 8. Lo que reconocemos

### D4-32. El punto débil: el latido de ADR-02 frente a la elección real ★

**Decidimos:** declarar como la pregunta que más tememos que ADR-02 promete detectar la caída en 150 a 300 ms, y la base elegida la declara en ~25 s, con una elección completa de ≈ 28 s (`11-integracion.md:132`).

**Descartamos como pregunta temida:**
- **"¿Por qué no microservicios?"** Tiene respuesta con cifra (D4-10).
- **"Si cuenta y cumplimiento falla, ¿se cae el saldo?"** Quedó como la decisión menos segura (D4-33) (`11-integracion.md:132`).

**Nuestra respuesta:** contradice el mecanismo, no la medida. El servidor vuelve a atender en ≤ 30 s [S40] y no se pierde nada confirmado, porque la base no promueve a un servidor sin la libreta completa [F47]. Queda poco margen, y depende de un supuesto sin fuente [S52].

**En 20 segundos:** "Contradice el mecanismo, no la medida. ADR-02 promete volver en menos de 30 segundos sin perder nada, y eso se cumple. Lo que no se cumple es el latido rápido. Lo escribimos como nota en el ADR en lugar de esconderlo, y el margen es poco."

**Si repregunta:** DEB-01, YSI-06, NUM-03.

### D4-33. La decisión menos segura: cuenta y cumplimiento en el mismo proceso que el saldo

**Decidimos:** reconocer como la decisión de estilo menos segura que cuenta y cumplimiento compartan proceso con el saldo. Comparten el fallo: un error que tumbe el proceso en el módulo de cuenta deja sin atender también el saldo (`11-integracion.md:133`).

**Descartamos como decisión menos segura:**
- **Leer la libreta en lugar de usar un intermediario.**
- **Guardar los rechazos en un archivo local.**

Las dos tienen una cifra que las sostiene (`11-integracion.md:133`).

**La defensa:** no hay incidente ni cifra que pida separarlos. El requisito más bajo, 99,5 %, se cumple junto al más alto, 99,9 % [S13]. Si apareciera la cifra, la base de cuenta se separa sin rehacer el código (D4-20).

**En 20 segundos:** "Cuenta y saldo comparten proceso, así que un error en cuenta puede tumbar el saldo. No los separamos porque no hay una cifra que lo pida, y los dejamos listos para separarlos sin rehacer código. Es lo que cedemos a conciencia."

**Si repregunta:** DEB-02.

[↑ Volver al índice](#índice)

---

## Lo que no quedó escrito

**Decisión del equipo.** Este archivo solo trae lo que está en los documentos. La guía para discutir las decisiones ★ en una sesión de 60 minutos está en [`discusion-del-equipo.md`](./discusion-del-equipo.md); sus conclusiones se copian aquí. Si el equipo discutió en persona algo que no quedó escrito, lo agrega aquí, con el mismo formato: qué se discutió, quién lo planteó, qué se descartó y por qué. Conviene tener resueltas estas preguntas:

- ¿Quién defendió microservicios, aunque fuera para probar el argumento, y qué lo convenció?
- ¿Hubo desacuerdo sobre los cuatro procesos o sobre la base elegida, frente a los ~25 s?
- ¿Qué decisión cambiarían hoy, con lo que saben?

| Decisión | Qué se discutió | Qué se descartó y por qué |
|----------|-----------------|---------------------------|
| | | |
