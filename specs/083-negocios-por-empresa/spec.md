# 083 — Varios negocios con el mismo cliente

**Feature Branch**: `083-negocios-por-empresa` (encima de la 082)

**Created**: 2026-12-10

**Status**: Propuesta. Depende de la [082](../082-empresas/spec.md), que
introduce `company`. No se despliega sin ella.

**Input**: «Blizz tiene chatbot, Blizz tiene Google Mi Negocio. Son diferentes
negocios y vamos creándolos en el forecast cada uno.»

**Carril**: completo, y con **migración de datos**. Es la spec delicada de la
tanda: toca la tabla de la que cuelga todo lo histórico.

## Problema

```sql
uniqueIndex("lead_contact_uq").on(t.contactId)
```

Un contacto tiene como máximo un lead. Una agencia que le vende cinco
servicios distintos al mismo cliente no puede seguirle dos ventas a la vez:
pisa la primera o inventa un contacto.

Y un lead **no tiene nombre**. No le hace falta: como hay uno solo por
contacto, el nombre del contacto lo identifica. En cuanto haya dos, la tarjeta
tiene que decir cuál es cuál.

### La trampa: ese índice no solo prohíbe, también protege

`lead-activity.ts` crea el lead cuando alguien escribe por primera vez, y lo
hace así:

```ts
.onConflictDoNothing({ target: [schema.lead.contactId] })
```

**La idempotencia de esa ruta ES el índice.** Dos webhooks de Meta que lleguen
a la vez, o un cliente que mande tres mensajes seguidos, hoy producen un solo
lead porque el segundo choca contra el índice y no hace nada.

Quitar el índice sin reemplazar esa garantía no da un error: da **un negocio
nuevo por cada mensaje entrante**. El tablero se llena de tarjetas duplicadas y
el embudo cuenta prospectos que nunca existieron. Nada truena.

## Qué hace

### El negocio pasa a ser una cosa con nombre

`lead` gana:

- **`company_id`** — de quién es el negocio. NULLABLE mientras existan
  contactos sin empresa (la 082 los permite).
- **`title`** — «Chatbot», «Google Mi Negocio». Es lo que se lee en la tarjeta.
- **`origen`** — `automatico` (lo creó la llegada de un mensaje) o `manual`
  (lo creó una persona). Esta columna es la que sustituye al índice.

`contact_id` se queda y pasa a significar **con quién se habla de este
negocio**. Sigue NOT NULL: todo negocio tiene un interlocutor.

### El índice se vuelve parcial

```sql
CREATE UNIQUE INDEX lead_contact_auto_uq
  ON lead (contact_id) WHERE origen = 'automatico';
```

Un contacto tiene **como máximo un negocio automático** — el que nació cuando
escribió. Los demás los crea una persona y son los que pueden ser varios.

Con eso `onConflictDoNothing` sigue funcionando igual, apuntando al índice
nuevo, y la ruta de ingesta no cambia de comportamiento.

### En pantalla

- La tarjeta del tablero muestra la empresa arriba y el título abajo.
- Desde la ficha de la empresa se crea un negocio nuevo.
- Un negocio sin título muestra el nombre de su contacto, como hoy.

## Qué NO hace

- **No añade tareas ni fechas.** Eso es la 084.
- **No cambia el forecast.** Sigue siendo la suma de lo abierto. Lo ponderado
  y lo recurrente son la 085.
- **No mueve `lead_stage_event`.** Sigue colgando del `lead_id`, así que la
  historia de los 42 negocios existentes queda intacta sin tocar una fila.
- No permite mover un negocio de una empresa a otra. Hace falta, pero arrastra
  la pregunta de qué pasa con su historial y no cabe aquí.

## La migración

42 leads hoy, uno por contacto. La migración es:

1. `origen = 'automatico'` en los 42. Son exactamente lo que esa palabra
   describe: nacieron de un mensaje entrante.
2. `title = NULL`. Un título inventado («Negocio de Juan») es peor que
   ninguno: la pantalla ya sabe caer al nombre del contacto.
3. `company_id` = el `company_id` de su contacto, que la 082 ya llenó. Queda
   nulo donde el contacto no tenga empresa.
4. Crear `lead_contact_auto_uq` y **después** borrar `lead_contact_uq`. En ese
   orden: entre las dos sentencias nunca hay una ventana sin protección.

Reversible: borrar las tres columnas y recrear el índice viejo devuelve el
estado anterior, siempre que no se haya creado ningún negocio manual.

### Cómo se comprueba que no rompió nada

Con 42 filas se revisan una por una, y además:

- Los 42 siguen en su etapa, con su monto, su moneda y su prioridad.
- `select count(*) from lead_stage_event` no cambió.
- El bloque de Resultados da los mismos números antes y después.
- Mandar dos mensajes seguidos desde un número nuevo crea **un** negocio.

## Riesgos

- **El de arriba: perder la idempotencia.** Es el riesgo real de esta spec, no
  la migración. Se mitiga con el índice parcial y con una prueba que mande dos
  entrantes a la vez y exija un solo lead.
- **Los números de Resultados cambian de significado.** «Prospectos que
  entraron» cuenta leads. Con negocios manuales, un cliente que compra tres
  servicios cuenta como tres. Puede estar bien —son tres oportunidades— pero
  hay que decidirlo y escribirlo, no dejar que se descubra en un reporte.
  Propuesta: contar solo los `automatico` como prospectos, y los manuales como
  oportunidades. Queda abierto como **NEEDS CLARIFICATION**.
- **La vigilancia de `stage-history`.** Un unit test escanea `src/` y falla si
  alguien escribe `stageId` fuera de `stage-history.ts`. Crear un negocio
  manual escribe `stageId`: tiene que pasar por `recordLeadCreated`, no por un
  insert suelto. El test lo va a atrapar, que para eso está.
- **Desplegar la 082 sin esta.** Queda una agenda de contactos agrupada. Las
  dos se construyen seguidas y se despliegan juntas.
