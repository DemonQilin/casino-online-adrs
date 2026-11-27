# Discusión del equipo antes de la sustentación

Guía para una sesión de 60 minutos en la que el equipo discute en voz alta las trece decisiones más probables de los Bloques 3 y 4: las cinco ★ de [`bloque-3/decisiones.md`](../bloque-3/decisiones.md) y las ocho ★ de [`decisiones.md`](./decisiones.md).

**Para qué.** El profesor va a preguntar "qué discutieron, qué descartaron y por qué". Esta sesión hace que la respuesta sea cierta y que cada integrante la pueda contar con sus palabras. También sirve de ensayo para las repreguntas, porque cada decisión se pone a prueba con su opción descartada más fuerte.

**Qué no es.** No es un libreto ni un registro de una discusión pasada. Lo que se anota aquí es lo que el equipo concluya en la sesión.

## Cómo contar el proceso

El curso cuenta con el uso de IA: la plantilla de cada bloque tiene una sección "Inconsistencias detectadas por la IA". El proceso real fue este:

1. La IA propuso cada fase con una recomendación y sus variantes.
2. El equipo eligió en cada punto de control.

Eso se cuenta tal cual:

> "Nos propusieron A y B. Elegimos A porque… Lo que más nos costó aceptar fue…"

No se finge que el equipo llegó solo a cada opción. Se demuestra que entiende por qué la eligió, y eso es lo que el profesor evalúa.

## Roles y reglas

| Rol | Qué hace | Rota |
|-----|----------|------|
| **Moderador** | Lleva el tiempo (4 min por decisión) y corta cuando se agota | Cada 4 o 5 decisiones |
| **Abogado del diablo** | Defiende en serio la opción descartada, con el argumento de la hoja y los suyos | En cada decisión |
| **El que responde** | Defiende la decisión sin mirar el archivo, en unos 20 segundos | En cada decisión, alguien distinto al abogado |
| **Secretario** | Anota en la tabla de cada hoja lo que se concluyó y quién lo dijo | Fijo |

- **Primero se responde sin mirar.** Si nadie sabe responder, se anota "estudiar", se lee la entrada en `decisiones.md` y se sigue. No se discute el texto, sino la razón.
- **El abogado puede ganar.** Si el equipo no logra rebatir el argumento, eso se anota como lo que el equipo reconoce: es una respuesta válida ante el profesor.
- **Se vale estar en desacuerdo.** Si alguien no está convencido, se anota con su razón. "Lo discutimos y X pensaba que…" es una respuesta fuerte.

## Agenda

| Tiempo | Qué |
|--------|-----|
| 0:00–0:03 | Repartir roles y leer en voz alta las reglas |
| 0:03–0:23 | Bloque 3: cinco decisiones |
| 0:23–0:55 | Bloque 4: ocho decisiones |
| 0:55–1:00 | Cierre: cada integrante dice en una frase la decisión de la que está menos seguro |

Al terminar, el secretario copia las conclusiones en la tabla "Lo que no quedó escrito" de cada `decisiones.md`.

---

## Bloque 3

### 1. La tensión dominante es T2 (D3-01)

**Abogado del diablo, defiende T1:** "Seguridad es el único atributo con 4 puntos, y el mapa del Bloque 2 pone a T1 en el centro del sistema. ¿Cómo encabezan la entrega con una tensión que ni siquiera incluye la Seguridad?"

**Preguntas que la ponen a prueba:**
- ¿Qué se pierde al no encabezar con Seguridad, y dónde aparece la Seguridad en la entrega de todos modos?
- Si el sizing se hubiera hecho sobre T1, ¿sobre qué operación se habría hecho?

| Quién defendió qué | Qué concluimos | Qué nos costó aceptar |
|--------------------|----------------|-----------------------|
| | | |

### 2. La línea base es la opción más simple (D3-04)

**Abogado del diablo, repite el feedback del profesor:** "La línea base está armada para perder. Escogieron justo las opciones que incumplen para que las tácticas se vean bien."

**Preguntas que la ponen a prueba:**
- ¿Cuál de las opciones de la línea base cumpliría su medida, y en qué condición?
- ¿Por qué no dos servidores de aplicación, si es lo que haría cualquier equipo?
- ¿Qué aprendimos de que el profesor señalara esto?

| Quién defendió qué | Qué concluimos | Qué nos costó aceptar |
|--------------------|----------------|-----------------------|
| | | |

### 3. El cuello es la base única (D3-05)

**Abogado del diablo, defiende la variante B:** "En el pico la base no se satura y el proveedor de listas sí. ¿Por qué llaman cuello a algo que no se llena?"

**Preguntas que la ponen a prueba:**
- ¿Qué habría escrito la plantilla en "hasta cuánta carga aguanta" con la variante B?
- Si la base rinde lo que midió la prueba de referencia, ¿qué se satura primero, y cómo se resuelve?

| Quién defendió qué | Qué concluimos | Qué nos costó aceptar |
|--------------------|----------------|-----------------------|
| | | |

### 4. ADR-02 confirma por mayoría en el sitio principal (D3-08)

**Abogado del diablo, defiende la opción A:** "Confirmar en dos sitios es lo único que sobrevive a perder el sitio completo. Su opción C no lo resuelve."

**Preguntas que la ponen a prueba:**
- ¿Qué pasa si cae el sitio completo con la opción C, y por qué lo aceptamos?
- ¿Y si se contratan dos enlaces? ¿Qué gana y qué cuesta "A sobre C"?
- ¿Qué cifra nos obligaría a volver a abrir esta decisión?

| Quién defendió qué | Qué concluimos | Qué nos costó aceptar |
|--------------------|----------------|-----------------------|
| | | |

### 5. Ante X1, admitir hasta un tope y priorizar abonos (D3-16)

**Abogado del diablo:** "Rechazar más de la mitad de las jugadas en el evento más grande del año es un desastre de negocio. Compren servidores."

**Preguntas que la ponen a prueba:**
- ¿Por qué comprar servidores no alcanza? ¿Qué componente no se multiplica?
- ¿Por qué el 65 % del límite y no el 70 %?
- ¿Qué nos enseñó que el tope cambiara al leer completa la fuente de los reintentos?

| Quién defendió qué | Qué concluimos | Qué nos costó aceptar |
|--------------------|----------------|-----------------------|
| | | |

---

## Bloque 4

### 6. Hexagonal en el saldo y una capa anticorrupción por proveedor (D4-07)

**Abogado del diablo:** "Si la hexagonal es tan buena, úsenla en todos los módulos. Que cuenta no tenga estilo es inconsistente."

**Preguntas que la ponen a prueba:**
- ¿De qué restricción sale la hexagonal en el saldo? ¿Y cuál pediría hexagonal en cuenta?
- ¿Qué tocaría un protocolo nuevo de proveedor si el saldo fuera en capas?

| Quién defendió qué | Qué concluimos | Qué nos costó aceptar |
|--------------------|----------------|-----------------------|
| | | |

### 7. Monolito modular (D4-08)

**Abogado del diablo, defiende basada en servicios:** "Cinco proveedores, cada uno con su protocolo y uno o dos nuevos al año. Eso pide piezas que se desplieguen por su lado."

**Preguntas que la ponen a prueba:**
- ¿Qué gana un despliegue aparte si el laboratorio tarda lo mismo junto o separado?
- ¿Qué cifra nos llevaría a basada en servicios?
- ¿Quién opera un despliegue más, y cuántas personas son?

| Quién defendió qué | Qué concluimos | Qué nos costó aceptar |
|--------------------|----------------|-----------------------|
| | | |

### 8. Microservicios, la tentación (D4-10)

**Abogado del diablo, defiende microservicios:** "Tienen tres equipos, una carga en X1 que pasa el límite de la base, y su propio Bloque 3 dejó la pista de repartir. Todo apunta a microservicios."

**Preguntas que la ponen a prueba:**
- ¿La latencia los descarta? Ojo: no los descarta, y hay que decirlo.
- La pista del Bloque 3 pedía repartir. ¿Repartir qué: cuentas o servicios?
- ¿Qué cifra exacta del sizing los traería?

| Quién defendió qué | Qué concluimos | Qué nos costó aceptar |
|--------------------|----------------|-----------------------|
| | | |

### 9. La base elegida declara la caída en ~25 s (D4-12)

**Abogado del diablo:** "Eligieron una base que contradice su propio ADR-02. Cambien de base o reescriban el ADR."

**Preguntas que la ponen a prueba:**
- ¿Qué promete ADR-02: un mecanismo o una medida?
- ¿Qué se perdía al cambiar de base?
- ¿Y si la elección tardara el doble?

| Quién defendió qué | Qué concluimos | Qué nos costó aceptar |
|--------------------|----------------|-----------------------|
| | | |

### 10. Cuatro procesos (D4-13)

**Abogado del diablo:** "El ejemplo de clase usa dos procesos, y la guardia es de cuatro personas. Cuatro procesos es complicarse."

**Preguntas que la ponen a prueba:**
- ¿Los separamos por carga o por fallo?
- ¿Qué deja de funcionar si las alertas fallan dentro de un solo proceso de fondo?
- Con la mitad del equipo, ¿qué razón cae y cuál se sostiene?

| Quién defendió qué | Qué concluimos | Qué nos costó aceptar |
|--------------------|----------------|-----------------------|
| | | |

### 11. La libreta ya es el log (D4-21)

**Abogado del diablo:** "Lo estándar es un intermediario de mensajes. Leer la base de otro módulo es acoplarse a ella."

**Preguntas que la ponen a prueba:**
- ¿Qué pasa si el mismo mensaje llega dos veces?
- ¿Por qué no un outbox, si es el patrón para no perder eventos?
- ¿Qué tendría que pasar para poner un intermediario?

| Quién defendió qué | Qué concluimos | Qué nos costó aceptar |
|--------------------|----------------|-----------------------|
| | | |

### 12. Separar en 75 % y juntar en 65 % (D4-27)

**Abogado del diablo:** "Dos umbrales es complicarse. Pongan uno solo y listo."

**Preguntas que la ponen a prueba:**
- ¿Qué pasa con un solo umbral cuando la carga sube y baja con las temporadas?
- ¿Por qué el ritmo de cambios no es el umbral principal?
- ¿Qué pasa con los umbrales si el límite real de la base es el pesimista?

| Quién defendió qué | Qué concluimos | Qué nos costó aceptar |
|--------------------|----------------|-----------------------|
| | | |

### 13. El punto débil (D4-32)

**Abogado del diablo:** "Si su punto débil contradice un ADR, ¿por qué no reescribieron ADR-02? Lo están escondiendo en una nota."

**Preguntas que la ponen a prueba:**
- ¿Por qué los ADR no se reescriben?
- ¿Cuánto margen queda, y de qué supuesto depende?
- ¿Cuál fue la otra candidata a "pregunta que más tememos", y por qué no la elegimos?

| Quién defendió qué | Qué concluimos | Qué nos costó aceptar |
|--------------------|----------------|-----------------------|
| | | |

---

## Cierre

Cada integrante dice en una frase la decisión de la que está menos seguro. El secretario anota también si coincide con la que reconoce la plantilla en "Lo que el equipo reconoce".

| Integrante | Decisión menos segura | Por qué |
|------------|-----------------------|---------|
| | | |
| | | |
| | | |
