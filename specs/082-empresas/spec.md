# 082 — La empresa como dueña de la relación

**Feature Branch**: `082-empresas` (sobre la 2.13.0)

**Created**: 2026-12-10

**Status**: Propuesta. Aprobada por el dueño del negocio el 10 de diciembre;
sin implementar. Tiene tres `NEEDS CLARIFICATION` abiertos.

**Input**: una agencia que le vende varios servicios al mismo cliente y habla
con dos personas distintas de ese cliente. Hoy el CRM no sabe que son el mismo
cliente.

**Carril**: completo. Toca el modelo de datos y una pantalla publicada.

## Problema

El CRM tiene una sola entidad de cliente: el **contacto**, y un contacto es
alguien que escribió por WhatsApp. De ahí salen dos problemas que no se
arreglan por separado.

**Uno: la gente de un mismo cliente no se reconoce.** La gerente escribe por un
servicio, la persona de pagos por otro. Para el CRM son dos clientes sin
relación. Nadie puede responder «qué tenemos con este cliente» porque la
pregunta no tiene dónde apoyarse.

**Dos: un cliente, una sola venta.** `lead_contact_uq` es un índice único sobre
`lead.contact_id`: un contacto tiene como máximo un lead. Si un cliente ya está
en el embudo por el chatbot y ahora pide otro servicio, hay que pisar el
primero o inventar un contacto. La agencia que motivó esto vende cinco
servicios distintos y le vende varios al mismo cliente.

Las dos cosas son la misma: falta la entidad de arriba.

## Qué hace

Introduce **`company`** y la pone como dueña de la relación.

- Un contacto puede pertenecer a una empresa, o a ninguna. `company_id` es
  NULLABLE: el contacto suelto sigue siendo un caso de primera clase (alguien
  escribió y todavía no se sabe de qué empresa es).
- Una empresa tiene nombre y los datos que la identifican fuera de WhatsApp.
- Pantalla de la empresa: sus contactos y, cuando exista la 083, sus negocios.
- Desde el contacto se puede asignar o cambiar su empresa.

**No rompe nada de lo que existe.** Todo contacto actual queda con
`company_id` nulo y se comporta igual que hoy: misma bandeja, mismo embudo,
mismo despacho al cerebro.

## Qué NO hace

- **No toca `lead`.** Varios negocios por empresa es la **083**, y es donde
  vive la migración delicada. Esta spec deja el terreno listo y nada más.
- **No crea empresas sola.** Nada adivina la empresa de un contacto a partir
  del nombre, del dominio del correo ni del teléfono: adivinar mal fusiona dos
  clientes y eso no se deshace mirando la pantalla.
- **No cambia la identidad de WhatsApp.** La llave sigue siendo
  `contact.wa_identity`. La empresa no tiene teléfono ni conversación.
- No añade permisos nuevos: la empresa se gobierna con los del contacto.

## Decisiones

**La empresa no es un contacto con bandera.** Reusar `contact` con un
`es_empresa` ahorraría una tabla y envenenaría todas las consultas de la
bandeja, del despacho y del embudo, que hoy pueden asumir que un contacto es
alguien a quien se le puede escribir.

**`company_id` en el contacto, no una tabla de unión.** Una persona trabaja en
una empresa a la vez. Una tabla de unión permitiría que Laura esté en dos
clientes, que es justo el enredo que esto viene a quitar.

**Borrar una empresa no borra a su gente.** Los contactos vuelven a quedar
sueltos. Las conversaciones son el activo; la agrupación es una opinión.

## NEEDS CLARIFICATION

1. **Qué campos lleva la empresa.** Depende del listado real de clientes, que
   todavía no se ha visto. Candidatos: nombre, NIT, ciudad, dirección, sitio
   web, desde cuándo es cliente. Hasta tener el listado, el mínimo defendible
   es nombre + ciudad.
2. **Dos empresas con el mismo nombre.** ¿Se impide (único por organización) o
   se permite y se distingue por NIT? Impedirlo es más simple y se puede
   relajar después; al revés no.
3. **Contactos sin WhatsApp.** El listado traerá personas que nunca han
   escrito. Hoy `contact.wa_identity` es NOT NULL, así que un contacto siempre
   tiene con qué resolverse. Hay que decidir si se admite una persona sin
   identidad de canal, y eso toca la 003. Puede quedar fuera de esta spec.

## Riesgos

- **Fusionar dos clientes que no eran el mismo.** El daño no es visible: las
  conversaciones siguen ahí, pero la ficha miente y los reportes de la 084
  suman mal. Por eso nada agrupa solo.
- **El índice que falta.** Toda consulta nueva arranca por `organization_id`;
  una que arranque por `company_id` se escapa del `scoped()` y es el camino
  clásico al cruce de datos entre organizaciones (constitución III).
- **Dejarlo a medias.** Esta spec sin la 083 es una agenda de contactos
  agrupada: útil, pero no es lo que se aprobó. Las dos se construyen seguidas y
  se despliegan juntas.
