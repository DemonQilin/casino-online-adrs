# Guion de sustentación del Bloque 4: el modelo C4

**Duración:** 10 minutos.
**Se proyecta:** `bloque-4/Casino-Andino-C4.html`, en modo presentación (`F`).
**Fuente de las cifras:** `bloque-4/plantilla-entrega.md`, secciones 6 a 9, que es lo que lee el profesor.
**Guion hermano:** `guion-sustentacion-entregable.md`, otros 10 minutos con la presentación. Si el profesor abre esta sesión con "¿qué cambió?", la respuesta es el bloque 0 de ese guion.

## Cómo usar este guion

- **Se dice, no se lee.** En el Bloque 3 el profesor avisó: "Vamos a conversar sobre los números, no sobre el texto".
- **La pregunta que se espera es "¿de qué decisión sale esto?"**, señalando una caja o una flecha. El material del curso lo anuncia así. Cada bloque nombra las cajas y flechas que más conviene tener listas.
- **Ritmo de referencia:** ~130 palabras por minuto. Cada bloque trae su tiempo; el total suma 10:00.
- **Cada bloque tiene la misma forma:** vista, qué señalar, qué decir y la cuenta que hay que poder rehacer en el tablero.
- **Manejo del visor:** teclas `1` a `5` para las vistas; pasar el mouse por una caja apaga lo que no está conectado con ella; clic en una caja o flecha abre su ficha en el panel lateral, `Esc` lo cierra; en el dinámico, `←` y `→` recorren los pasos. La lente y la ficha son la mejor respuesta a "¿de dónde sale esta caja?": se señala y se lee el ADR o la restricción que cita.
- **Identificadores.** El visor dice `RES-05`; la plantilla, `R5`. Es la misma restricción. Al hablar se dice "R5".

## Resumen de tiempos

| # | Tiempo | Vista | Idea que tiene que quedar |
|---|--------|-------|---------------------------|
| 0 | 0:00–0:40 | Nivel 1 (tecla `1`) | Cómo se lee: continua espera, punteada no; cada caja cita su decisión |
| 1 | 0:40–2:00 | Nivel 1 · Contexto | Un límite, 4 personas, 6 sistemas externos; el dinero cruza en una sola flecha |
| 2 | 2:00–4:30 | Nivel 2 · Contenedores | Cuatro procesos de una imagen, separados por fallo; cada tecnología con su mecanismo |
| 3 | 4:30–6:15 | Nivel 3 · Componentes | Hexagonal del saldo: orden fijo y dependencias hacia adentro, verificadas |
| 4 | 6:15–8:00 | Dinámico · Parte 1 | Dónde se cumple la medida: pasos 4 a 7, 97 % de 43,1 ms |
| 5 | 8:00–9:30 | Dinámico · Parte 2 | La caída: ≈ 28 s, reenvíos sin duplicar, drenaje en ~52 s |
| 6 | 9:30–10:00 | Dinámico · Parte 2 | Dónde se arriesga la medida |

---

## 0. Cómo se lee (0:00–0:40)

**Vista:** Nivel 1 · Contexto. **Señalar:** la leyenda.

**Qué decir:**
El visor tiene las cinco vistas del modelo. Dos reglas para leerlo. Una: línea continua es una interacción que espera la respuesta; punteada, una que no espera. Dos: cada caja y cada flecha importante cita su ADR o su restricción, y al hacer clic la ficha lo muestra. No hay una caja que no salga de una decisión: no hay gateway, ni broker, ni caché, porque ningún ADR los pide.

## 1. Nivel 1 · Contexto (0:40–2:00)

**Vista:** Nivel 1 · Contexto. **Señalar:** la caja "Casino Andino", la flecha de los proveedores de juego y las dos punteadas hacia el sistema alterno y el de inspección.

**Qué decir:**
El límite es la caja Casino Andino: cuentas, saldo, pagos y cumplimiento de un casino online con juegos de terceros. Todo lo demás es persona o sistema externo. Hay cuatro personas: el jugador, el oficial de cumplimiento, el equipo de seguridad y el personal de operación, de donde sale la guardia de 4. Y seis sistemas externos: los 5 proveedores de juego, la pasarela de pagos, el proveedor de listas restrictivas, el sistema alterno, el sistema de inspección de Coljuegos y la UIAF. La flecha que importa es proveedores → Casino Andino: descuento, abono y reversión, con su identificador y su firma, por el protocolo de cada proveedor, y espera la respuesta. Ahí viven ADR-02, ADR-03 y ADR-04. Las dos punteadas son la copia al alterno, después de confirmar (R4), y cada transacción a la inspección, en XML (R17). Y el juego no pasa por nosotros: corre en el cliente del proveedor, y el operador solo maneja el dinero.

**Si preguntan:** son 13 relaciones; cuatro no citan ADR ni restricción (jugador → Casino Andino, lanzamiento de juego, confirmación de la pasarela y personal de operación → Casino Andino), porque no nacen de una decisión: son lo que el negocio hace.

## 2. Nivel 2 · Contenedores (2:00–4:30)

**Vista:** Nivel 2 · Contenedores (tecla `2`). **Señalar:** los cuatro procesos, la base del saldo con su tecnología, la flecha proceso de peticiones → base y las punteadas de la copia y de las alertas.

**Qué decir:**
Adentro hay cuatro procesos y tres almacenes. Los cuatro procesos salen de la misma imagen y del mismo despliegue, y el perfil elige cuál arranca. Por eso es un monolito modular y no cuatro servicios. ¿Por qué cuatro y no uno? Por fallo, no por carga: si la agrupación de alertas falla, los rechazos y el saldo siguen sin alerta (R10), pero la copia al alterno no puede detenerse con ella, porque es reglamento. Con el pico normal corren en un solo servidor de aplicación.

Los almacenes son una sola base del saldo, como pide R5, y dos archivos locales, la lista vigente y el registro de rechazos, que no guardan nada que deba cambiar en el mismo paso que el saldo.

Cada tecnología dice qué garantiza. La base es PostgreSQL en 3 servidores, la misma que midió la prueba de referencia de la que sale el límite de ~10.000. La confirmación espera a que al menos una réplica tenga el registro en disco: con el que atiende, 2 de 3 (R1). Con el modo estricto, si no hay réplica, la base deja de confirmar en vez de confirmar con una sola copia. Patroni sobre etcd elige al servidor nuevo y no promueve una réplica a la que le falte algo confirmado. El controlador JDBC prueba los tres servidores y se queda con el que acepta escrituras (R3).

Las flechas son síncronas donde una regla obliga a esperar, R1 y R15, y punteadas donde la regla dice que nadie espera: R4, R10, R12 y R17. Ninguna flecha síncrona contradice una restricción.

**Cuenta:** 2 de 3 = el servidor que atiende + la más rápida de las 2 réplicas (quórum `ANY 1` con `synchronous_commit = on` [F46]).

**Si preguntan:** "Personal del operador" reúne a las tres personas del nivel 1, porque entran por el mismo panel; son 17 relaciones.

## 3. Nivel 3 · Componentes (4:30–6:15)

**Vista:** Nivel 3 · Componentes (tecla `3`). **Señalar:** los tres anillos, el núcleo sombreado, la cadena pieza → AplicarOperacion → Admisión → caso de uso y una flecha "implementa".

**Qué decir:**
Elegimos el proceso de peticiones, y dentro el módulo de saldo e integraciones, porque es el que más reglas tiene, R5, R6, R7, R8, R13, R14 y R19, y el único con un estilo deducido en el código. Los recuadros son los anillos: adaptadores de entrada, núcleo y adaptadores de salida, con 11 componentes. A la entrada están las 5 piezas de proveedor, la capa anticorrupción: traducen el protocolo a la petición común y verifican la firma. El orden es fijo: pieza, AplicarOperacion, Admisión y caso de uso (R14). La admisión cuenta la tasa hacia la base y, en 6.500, rechaza descuentos y deja pasar abonos. El caso de uso pide el paso indivisible al puerto LibretaEnUnPaso, y lo implementa Libreta en PostgreSQL, que abre la transacción de forma explícita (R19) y nunca cancela la espera de la confirmación (R20). Las flechas "implementa" van del adaptador al puerto: la dependencia apunta hacia adentro, y el núcleo sombreado no importa el framework, JDBC ni protocolos. Se verifica así: `verify()` para las fronteras de módulo, ArchUnit para los anillos y el compilador para el orden fijo, porque Admisión y el caso de uso no son públicos.

**Si preguntan:** la carpeta `saldo/` del código tiene una carpeta o un archivo por cada uno de los 11 componentes, y ninguna que no lo sea (presentación, pestaña 7 · Código y datos).

## 4. Dinámico · Parte 1 (6:15–8:00)

**Vista:** Dinámico · Parte 1 (tecla `4`), recorriendo con `→`. **Señalar:** los pasos 1, 4 a 7, 8 y 9.

**Qué decir:**
El dinámico recorre ESC-02 en dos partes. La parte 1 es el abono de una ronda de *crash* en el pico. En el paso 1, el proveedor envía el abono firmado y espera hasta ~3 s. Dentro del proceso, la pieza traduce y verifica la firma en 0,045 ms. Si la firma no es válida, pasos 2 y 3: deja el rechazo en el registro, sin esperar la alerta, y responde. La admisión cuenta 3.000 de un tope de 6.500, y un abono pasa aun en el tope. En los pasos 4 a 7 va el paso indivisible en la base: el servidor que atiende manda el registro a las réplicas y confirma cuando una lo tiene en disco. En el paso 8 vuelven el resultado y el saldo nuevo, en ~43 ms de 250. Ahí se cumple la medida: los pasos 4 a 7 ponen el 97 % del tiempo, y la espera de la réplica cuesta ~1 ms. De los pasos 9 a 14, la copia y el reporte leen la libreta por su cuenta, solo transacciones terminadas, y esperan el acuse para avanzar. Ningún mensaje va del proceso de peticiones a la copia: R4 se cumple por construcción.

**Cuenta:** 40 (base, cota) + 1 (identificador) + 1 (réplica) + 1 (interpretar y admitir) + 0,045 (firma) + 0,1 (llamada interna) = 43,1 ms. Pasos 4 a 7: 40 + 1 + 1 = 42; 42 ÷ 43,1 = 97 %.

## 5. Dinámico · Parte 2 (8:00–9:30)

**Vista:** Dinámico · Parte 2 (tecla `5`). **Señalar:** el paso 2 con su X, la nota de la elección, el paso 6 con la nota de la réplica promovida y la nota final.

**Qué decir:**
La parte 2 es el estímulo de ESC-02. En el paso 2, el servidor que atiende deja de responder con el abono en curso. Entre los tres servidores corre la elección: vence el candado de 20 s, las réplicas lo notan en ≤ 5 s y Patroni promueve a la que tiene la libreta completa en ~3 s: ≈ 28 s, dentro de los 30. Mientras tanto, el proveedor no recibe respuesta y reenvía con el mismo identificador, hasta 4 envíos; durante la elección recibe un error. Después, el controlador encuentra al nuevo primario y el reenvío llega a la réplica promovida. Esta es la clave: si el original no se había confirmado, no está en la libreta y se aplica una vez; si se confirmó y se perdió la respuesta, está en la libreta y se devuelve la respuesta guardada. Cero perdidas, cero duplicadas. La nota final: ~90.000 operaciones que drenan a 6.900 por segundo en ~52 s con 4 envíos, y el p99 vuelve antes de 5 minutos.

**Cuenta:** 20 + 5 + ~3 ≈ 28 s ≤ 30 s [S52][S40]. 3.000/s × 30 s = 90.000; 90.000 ÷ 6.900/s = 13,0 s; × 4 envíos ≈ 52 s < 300 s.

## 6. Dónde se arriesga (9:30–10:00)

**Vista:** Dinámico · Parte 2. Si piden el detalle, presentación, pestaña 6 · Dinámico, recuadro "Dónde se arriesga".

**Qué decir:**
La medida se arriesga en cuatro puntos. Uno: sin réplica, la base confirmaría con una copia; por eso el modo estricto. Dos: si la aplicación cancela la espera, un reenvío vería confirmada una operación sin copiar; por eso R20. Tres: la elección deja ~2 s de holgura. Cuatro: el drenaje toma ~52 s, dentro de 5 minutos. El tercero es nuestro punto débil.

---

## Si el tiempo aprieta

Cortar en este orden, sin tocar los bloques 2, 4 y 5:

1. Bloque 1: la lista de las seis personas y sistemas externos; basta señalarlos (ahorra ~20 s).
2. Bloque 3: la verificación; remitir a la pestaña 7 de la presentación (ahorra ~15 s).
3. Bloque 4: el rechazo por firma de los pasos 2 y 3 (ahorra ~10 s).

## Si preguntan por fuera del guion

Las respuestas están en `bloque-4/preguntas.md`. No se leen: se estudian antes.

| Pregunta probable | Sección |
|-------------------|---------|
| Esta caja o esta flecha, ¿de qué decisión sale? Si la quitamos, ¿qué se rompe? | 2. ¿De dónde sale? |
| ¿Por qué esta flecha es punteada? ¿Por qué el nivel 3 es de este contenedor? | 7. Leer el C4 |
| ¿Cómo garantiza la base los 2 de 3? ¿Qué pasa con la operación en curso? | 6. Cómo funciona |
| Esta flecha es asíncrona, ¿qué pasa si el mensaje llega dos veces? | 6. Cómo funciona |
| ¿De dónde salen los 43,1 ms, los 28 s y los 52 s? | 8. Rehacer la cuenta |
| ¿Y si la elección tarda el doble? | 5. ¿Y si…? |
| ¿El modelo no contradice al ADR-02? | 9. El punto débil y lo que reconocemos |

## Reparto entre los integrantes

**Decisión del equipo.** Propuesta: una vista por persona en los niveles y el dinámico en manos de quien domina las cuentas de tiempo.

| Integrante | Bloques | Tiempo |
|------------|---------|--------|
| A | 0 y 1 | 2:00 |
| B | 2 | 2:30 |
| C | 3 | 1:45 |
| D | 4, 5 y 6 | 3:45 |

Variante: el dinámico se parte, D toma la parte 1 (1:45) y C la parte 2 con el cierre (2:00), y C cede el nivel 3 a B, que queda con los niveles 2 y 3 (4:15). Así quien explica la tecnología de la base explica también el adaptador que la usa.
