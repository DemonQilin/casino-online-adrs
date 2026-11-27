# Corrección 1: la línea base es la más simple, no la más débil

**Fecha:** 26 de noviembre de 2026
**Punto del profesor:** 1 de `bloque-3/feedback.md`
**Qué supera:** el párrafo "Por qué así" de `02-linea-base.md` §1 y la columna "En contra" de la variante V3 en `02` §8. El resto de `02` (componentes, frontera con la regulación, chequeo de tácticas) no cambia. `02` no se edita: esta corrección prevalece donde difieran.

> **Lo que dijo el profesor.** "La línea base se armó para perder. En el widget escriben: 'las cuatro opciones incumplen su medida; si no, las tácticas no tendrían contra qué compararse'. La línea base es la versión más simple que funcionaría, y si alguna cumpliera, la conclusión correcta sería que esa táctica sobra. Defiendan por qué cada opción A es la más simple y no la más débil."

---

## 1. Qué estaba mal

La frase de `02` §1 invertía el orden del razonamiento. Decía que incumplir **era lo que se buscaba**, como si la línea base se eligiera para que las tácticas tuvieran contra qué ganar. El orden correcto es el contrario:

1. Se elige **la versión más simple que funcionaría**: cumple el reglamento y opera de verdad.
2. Se compara con la medida de cada escenario.
3. **Si cumple, la táctica sobra** y el ADR se cierra sin ella. Si incumple, la táctica tiene que mostrar cuánto mueve la métrica.

Que las cuatro incumplan es un **resultado** del paso 2, no un criterio del paso 1. Esta corrección lo demuestra ADR por ADR: cada opción incumple por cómo funciona su mecanismo, y se dice en qué condiciones cumpliría.

---

## 2. Texto que reemplaza "Por qué así" (`02` §1)

*Texto para la presentación, pestaña "2 · Línea base".*

> **Por qué estas opciones.** De cada ADR se tomó la opción con menos piezas que cumple el reglamento y opera. No se eligieron para incumplir: se compararon después con la medida de su escenario. Si alguna hubiera cumplido, la conclusión habría sido que su táctica sobra. Las cuatro incumplen por su mecanismo, no por elección, y la sección 3 dice en qué condición cumpliría cada una.

---

## 3. ADR por ADR: más simple, no más débil

Para cada opción: por qué es la más simple, por qué funciona, por qué incumple y **en qué condición cumpliría**. Esa última columna es la prueba de que no se eligió para perder: si la condición se diera, el ADR se cerraría sin táctica.

| ADR | Opción | Por qué es la más simple | Por qué funciona | Por qué incumple (mecanismo) | Cumpliría si… |
|-----|--------|--------------------------|------------------|------------------------------|---------------|
| ADR-02 | **B** · Confirmar tras la grabación local y copiar después | 1 servidor de base de datos y 1 proceso de copia. A y C agregan un segundo sitio o dos servidores más en el camino de cada operación | Cumple E1 en su lectura mínima (alterno certificado que recibe los cambios) y C6 (saldo en una transacción) [F1]. La opción aún más simple, un repuesto en frío, no cumple E1 (`02` §4) | Confirma **antes** de que exista una segunda copia. Todo lo confirmado en la ventana del atraso de la copia se pierde si cae el servidor: 3.000 a 15.000 operaciones (corrección 3, §2) | …el atraso de la copia fuera **cero**, y eso es confirmar después de copiar: la opción A o la C. **No existe una forma de B que cumpla**, y por eso la táctica no sobra |
| ADR-03 | **A** · Buscar el identificador en el historial | No agrega ninguna estructura: usa el historial que C11 ya obliga a guardar ≥ 6 meses [F1] | Detecta toda copia que llega después de que la primera quedó grabada: el caso normal | La búsqueda y la escritura son **dos pasos**. Dos copias que llegan a la vez ven las dos "no está" y se aplican las dos | …las copias **nunca se solaparan**. En operación normal cumple. Deja de cumplir con la base saturada o tras un cambio de servidor, que deja hasta ~90.000 reenvíos (TAC-03, `07` I1). **Si el sistema no tuviera cambios de servidor ni saturación, TAC-04 sobraría**; con ADR-02 los cambios de servidor son parte del diseño |
| ADR-04 | **A** · Clave fija y lista de direcciones permitidas | Una clave por proveedor y un filtro en la entrada: lo mínimo que cumple E11 (autenticar todo acceso) [F1] | Rechaza la petición sin credencial y la que viene de una dirección no registrada o con la credencial de otro proveedor: 2 de 3 tipos de la batería | La clave autentica **quién envía**, no **qué envía**. La copia legítima con el monto modificado trae la clave y sale de la dirección correcta | …el contenido no pudiera alterarse en ningún punto antes de llegar al operador. ESC-05 parte de que sí puede: la copia de una petición legítima con el monto modificado es uno de los tres tipos de su batería |
| ADR-01 | **A** · Retener los retiros hasta que termine la reconsulta | Ninguna pieza nueva: aplica el fallo cerrado de la restricción 9 a la reconsulta que el reglamento obliga a hacer | Ningún retiro se paga sin evaluar contra la lista vigente | Mientras dura la reconsulta, **todo** retiro espera. La reconsulta tarda ~19,4 h (`04` §2.7) y ocurre varias veces al mes [S19] | …la reconsulta ocupara **menos del 5 % del mes**: el p95 tolera que espere 1 de cada 20 retiros. Ver la cuenta del §4 |

---

## 4. La cuenta de ADR-01: cuándo la opción A cumpliría

El p95 ≤ 1 s de ESC-01 tolera que hasta el 5 % de los retiros tarde más. Con los retiros repartidos en el mes (~125 por hora, `03` §5.2), la fracción de retiros retenidos es la fracción del mes que dura la reconsulta.

```
mes                              30 días × 24 h = 720 h
5 % del mes                      0,05 × 720 h = 36 h de reconsulta como máximo
reconsulta en la línea base      ~19,4 h cada vez                         (`04` §2.7)
1 reconsulta al mes              19,4 ÷ 720 = 2,7 %   → cumpliría el p95
2 reconsultas al mes             38,8 ÷ 720 = 5,4 %   → incumple
3 reconsultas al mes             58,2 ÷ 720 = 8,1 %   → incumple
```

S19 dice "varias veces al mes", es decir, 2 o más. Con 2, la opción A ya incumple. **Con una sola lista al mes, la opción A cumpliría el p95 y las tácticas de ADR-01 sobrarían para esa medida.** Seguirían haciendo falta para otra: la reconsulta de ~19,4 h incumple las 6 h de S19, que no depende de cuántas veces al mes ocurra.

Supuesto de lectura: el p95 se mide sobre los retiros de un mes. Si se midiera por día, el día de una reconsulta incumpliría siempre.

---

## 5. Variante V3: el argumento que se retira

`02` §8 descartaba V3 (consultar al proveedor de listas en cada retiro) con dos razones. La segunda era: "la línea base podría cumplir el p95 ≤ 1 s y ADR-01 perdería contra qué compararse". **Esa razón se retira**: si una opción simple cumple, el ADR se cierra sin táctica, no se descarta la opción.

V3 se descarta solo por la primera razón: **no es la más simple**. Agrega una dependencia externa en el camino de cada retiro y exige que el proveedor de listas responda en menos de 1 s, una cifra que ninguna fuente da. Es la opción B de ADR-01 en el Bloque 2, y como tal se evaluó en la fase 5.

---

## 6. Dónde se propaga

| Destino | Qué cambia |
|---------|------------|
| `Casino Andino.html`, pestaña "2 · Línea base" | El subtítulo deja de decir que las opciones incumplen "si no, las tácticas no tendrían contra qué compararse" y toma el texto del §2. La tabla de opciones agrega la columna "Cumpliría si…" del §3 |
| `plantilla-entrega.md` §2 | Sin cambio: la sección de la plantilla no pide justificar la elección de la línea base |

---

## 7. Verificación

| Comprobación | Estado |
|--------------|--------|
| Las cuentas cuadran | ✔ 30 × 24 = 720; 0,05 × 720 = 36; 19,4 ÷ 720 = 2,7 %; 38,8 ÷ 720 = 5,4 %; 58,2 ÷ 720 = 8,1 % |
| Cada opción tiene una condición en la que cumpliría | ✔ §3, columna "Cumpliría si…"; para ADR-02 se declara que no existe |
| Ninguna cifra nueva | ✔ Solo se usan S19, F1, `04` §2.7, `03` §5.2 y la corrección 3 |
| Ningún archivo de fase se editó | ✔ |

---

## 8. Punto de control (cerrado el 26 de noviembre de 2026)

**Aprobado por el equipo:** las recomendaciones de cada decisión. Las variantes quedan registradas.

**Decisión del equipo:** leer el p95 de ESC-01 sobre los retiros de un mes (§4). Variante: por día, que hace incumplir a la opción A el día de cada reconsulta, sin importar cuántas haya.
