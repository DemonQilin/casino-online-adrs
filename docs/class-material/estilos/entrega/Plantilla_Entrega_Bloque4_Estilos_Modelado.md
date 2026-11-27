---
equipo:
integrantes:
nivel: pregrado | posgrado
caso: semilla TicketFlow | semilla HistoriaViva | semilla RiegoCampo | proyecto propio | proyecto final (pregrado)
nombre_del_sistema:
formato_de_entrega: widget | diapositivas | documento | otro
herramienta_de_diagramas:
enlace_o_archivo_de_la_entrega:
---

# Entrega Bloque 4: estilos y modelado (texto plano)

## 0. Instrucciones para la IA (borre esta sección del archivo final)

Usted ayuda a un equipo de estudiantes a pasar su entrega, hecha en widget, diapositivas o documento, a este formato de texto plano. El docente leerá este archivo para entender rápido qué estilo deduce el equipo de sus propias decisiones, cómo lo modela y para preparar las preguntas de sustentación. Siga estas reglas sin excepción:

1. **Transcriba, no mejore.** Use solo lo que el equipo planteó en su entrega o le dicta ahora. No agregue restricciones, estilos, componentes, flechas, cifras ni justificaciones propias. Si el equipo no definió algo, escriba `[FALTA]` en ese campo.
2. **No nombre estilos por el equipo.** Si el equipo no dijo cómo se llama el estilo de un eje, escriba `[FALTA]`. No deduzca el estilo a partir de los diagramas.
3. **Describa los diagramas elemento por elemento.** Para cada diagrama C4, liste cada caja con su nombre, su tipo y su tecnología tal como aparecen, y cada flecha con origen, destino, qué cruza y cómo (protocolo o mecanismo). Si una caja o flecha no tiene alguno de esos datos en el diagrama, escriba `[NO DICE]`. No agregue cajas ni flechas que no estén dibujadas.
4. **Respete los números y las palabras del equipo.** Las cifras se copian literales, con sus unidades. No haga cuentas.
5. **Mantenga la estructura.** No cambie los títulos ni agregue o quite secciones. Duplique un bloque (R2, ADR-2…) solo cuando el equipo tenga más elementos.
6. **Marcas, sí; mecanismos, también.** Si el equipo nombra una herramienta o producto, déjelo y agregue `[MARCA: describa el mecanismo]` si el equipo no explicó qué hace.
7. **No juzgue.** Si ve incoherencias (una caja sin ADR que la justifique, una flecha que contradice una restricción, un estilo que no corresponde a la matriz, una cifra distinta de la de la entrega 3), regístrelas solo en la sección 17.
8. **Texto plano.** Sin imágenes. Diga en qué diapositiva, página o pestaña está cada diagrama.
9. **Borre los comentarios `<!-- -->`** y las secciones o marcas `(solo posgrado)` que no apliquen al nivel del equipo.

Prompt sugerido para el estudiante: “Diligencia esta plantilla con el contenido de nuestra entrega, que te pego a continuación junto con los diagramas. Sigue las instrucciones de la sección 0 al pie de la letra. No nombres estilos ni agregues elementos por nosotros. Al final, dime qué campos quedaron en [FALTA] o [NO DICE].”

---

## 1. Punto de partida (lo que viene de la entrega 3)

**Tensión dominante, en una línea:**
En este sistema, ___ choca con ___ porque ___.

**ADR de la entrega 3, una línea cada uno (Decision en voz activa):**
- ADR-1:
- ADR-2:

**Cifras que vienen del sizing:**
- Carga del pico de la operación crítica:
- Límite con todas las tácticas:
- Margen sobre el pico:
- Siguiente componente que se satura:
- Pista para el Bloque 4 (sección 7 de la entrega 3, copiada):

**Equipos u organizaciones que construyen y operan el sistema (cuántas personas, cuántos equipos):**

**Qué cambió desde la entrega 3 y por qué:**
<!-- Un ADR corregido tras la retroalimentación, una cifra ajustada. Si no cambió nada, escriba "Nada". -->

---

## 2. Arqueología: de las decisiones a las restricciones

<!-- Una restricción por cada táctica o decisión que la produzca. Formato: "Como decidimos X, nuestro sistema ya no puede / siempre debe Y". -->

**R1**
- Viene de: (ADR-…, táctica T…)
- Restricción: Como decidimos ___, nuestro sistema ya no puede / siempre debe ___.
- Eje que afecta: código | despliegue | comunicación | datos

**R2**
- Viene de:
- Restricción:
- Eje que afecta:

**R3**
- Viene de:
- Restricción:
- Eje que afecta:

---

## 3. Matriz táctica → restricción → estilo

<!-- Una línea por restricción. El estilo es el que esa restricción empuja, no el que el equipo prefiere. -->

- R1 | atributo de calidad: | táctica: | estilo que empuja: | eje:
- R2 | atributo de calidad: | táctica: | estilo que empuja: | eje:
- R3 | atributo de calidad: | táctica: | estilo que empuja: | eje:

---

## 4. Retrato del sistema por ejes

**Código:** Nuestro sistema organiza el código ___.
- Presión que lo justifica (R…, ADR… o cifra):

**Despliegue:** Nuestro sistema se despliega como ___.
- Presión que lo justifica:

**Comunicación:** Nuestro sistema se comunica ___.
- Presión que lo justifica:

**¿Alguna frase no tiene una presión detrás?** (sí | no; si sí, cuál y por qué la conservan)

---

## 5. Estilo deducido y alternativa descartada

**Estilo resultante por eje:**
- Código:
- Despliegue:
- Comunicación:

**La combinación, en una frase:**

**Estilo tentador que no elegimos:**
<!-- Casi siempre microservicios o eventos con broker. -->
- Estilo:
- Por qué es tentador en este sistema:
- Cifra o restricción que lo descarta (de la entrega 3 o de este bloque):
- Qué tendría que pasar para elegirlo (umbral medible):

---

## 6. C4 nivel 1: contexto

**Dónde está en la entrega:**

**Personas (nombre y qué hacen):**
-

**Sistemas externos (nombre y qué aportan):**
-

**Relaciones (origen → destino: qué cruza, cómo):**
-

---

## 7. C4 nivel 2: contenedores

**Dónde está en la entrega:**

**Contenedores (nombre | tipo | tecnología | qué hace | ADR o restricción que lo justifica):**
-

**Almacenes de datos (nombre | tecnología | qué guarda | quién escribe):**
-

**Relaciones (origen → destino: qué cruza, cómo, síncrona o asíncrona | ADR o restricción):**
-

---

## 8. C4 nivel 3: componentes de un contenedor

**Contenedor elegido y por qué (el que más reglas tiene):**

**Dónde está en la entrega:**

**Componentes (nombre | responsabilidad | capa, anillo o módulo al que pertenece):**
-

**Relaciones entre componentes (origen → destino: qué cruza):**
-

**Regla de dependencias que muestra este diagrama:**

---

## 9. Diagrama dinámico de la operación crítica

**Escenario que recorre (E… y su medida de la respuesta):**

**Dónde está en la entrega:**

**Pasos, en orden (origen → destino: mensaje | síncrono o asíncrono):**
1.
2.
3.

**Dónde se cumple o se arriesga la medida de la respuesta en esta secuencia:**

---

## 10. Código y datos

**Estructura de carpetas del contenedor principal (copiada como la dibujó el equipo):**
```
```

**Regla de dependencias y cómo se verifica (herramienta, prueba o revisión):**

**Dueño de cada dato (dato | quién escribe | quién lee y cómo):**
-

**¿Una base o varias? Por qué:**

---

## 11. Mapa de comunicación

<!-- Cada interacción importante: ¿pregunta y espera, o avisa? -->

- Interacción: | pregunta o avisa: | por qué:
- Interacción: | pregunta o avisa: | por qué:

**Si hay comunicación asíncrona:**
- Modelo: cola | publicar y suscribir | log | bus en proceso | otro:
- Cómo evitan perder mensajes (outbox, ack, otra):
- Cómo toleran duplicados (idempotencia):
- Qué hacen con los mensajes que fallan siempre:

---

## 12. ADR de estilo

- Título:
- Estado: Aceptado
- Contexto (con cifras de la entrega 3 y del equipo):
- Decision, en voz activa:
- Alternativas consideradas (una línea cada una):
- Consecuencias: gana | paga | no resuelve:
- Umbral para separar más (cifra medible):
- Umbral para volver a juntar (cifra medible):

---

## 13. Con la extensión y con la décima parte

**Con la carga de la extensión X1 de la entrega 3:**
- Nueva carga del pico (copiada de la entrega 3):
- ¿Cambia el estilo en algún eje? (sí | no) ¿Cuál y por qué?:
- Qué separarían o agregarían primero, y por qué esa parte:

**Con la décima parte de la carga o de los usuarios:**
- Qué quitarían o simplificarían:
- Qué conservarían aunque la carga baje, y por qué:

---

## 14. Profundización (solo posgrado)

**Alternativa completa:**
- Estilo alternativo modelado:
- Dónde está su C4 nivel 2 en la entrega:
- Comparación por atributo (atributo | nuestra decisión | alternativa | cuál gana y por qué):
  -
- Costo de operación comparado (personas, componentes, dinero u otra unidad):

**Con la extensión X2 de la entrega 3:**
- Qué le pasa al estilo cuando se degrada la dependencia:
- Qué contenedor o flecha del C4 se ve afectado:

**Sensibilidad:**
- Supuesto que, si se duplica, cambia el estilo:
- Qué cambiaría:

**Organización (Conway):**
- Cómo la estructura del equipo u organización empuja el despliegue:

---

## 15. El punto débil

**La pregunta que más tememos en la sustentación:**

**Nuestra respuesta:**

**Qué cifra o evidencia la respalda:**

---

## 16. Lo que el equipo reconoce

**La decisión de estilo de la que menos estamos seguros, y por qué:**

**Autochequeo del equipo (marque lo que se cumple):**
- [ ] Cada restricción viene de un ADR o táctica de la entrega 3.
- [ ] Cada frase del retrato tiene una presión detrás, o decimos que no la tiene.
- [ ] El estilo se deduce de la matriz; no lo escogimos antes.
- [ ] Descartamos el estilo tentador con una cifra o restricción, y dimos el umbral para elegirlo.
- [ ] En C4, cada caja tiene nombre, tipo y tecnología, y cada flecha dice qué cruza y cómo.
- [ ] Cada contenedor y cada flecha importante cita su ADR o restricción.
- [ ] El nivel 3 y la estructura de carpetas cuentan la misma historia.
- [ ] El diagrama dinámico recorre la operación crítica y muestra dónde se cumple la medida.
- [ ] Si hay asincronía, explicamos cómo no perder ni duplicar.
- [ ] El ADR de estilo tiene umbrales en las dos direcciones.

---

## 17. Inconsistencias detectadas por la IA (solo la IA diligencia; no corrija lo anterior)

<!-- Lista corta, sin corregir nada: un contenedor sin ADR ni restricción que lo justifique, una flecha síncrona donde una restricción dice que no se espera, un estilo en la sección 5 que no aparece en la matriz, una cifra distinta de la entrega 3, un nivel 3 que no coincide con la estructura de carpetas, una herramienta sin mecanismo, un umbral sin número. Si no hay, escriba "Ninguna detectada". -->

-
