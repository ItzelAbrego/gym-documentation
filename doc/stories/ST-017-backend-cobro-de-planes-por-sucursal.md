---
id: ST-017
tipo: story
titulo: Backend de cobro de planes Kluby Fit por sucursal
grupo: Planes
estado: pendiente
depende_de:
  - ST-015
  - ST-016
adrs:
  - ADR-0016
  - ADR-0010
---

# ST-017 — Backend de cobro de planes Kluby Fit por sucursal

**Grupo**: Planes · **Depende de**: ST-015, ST-016 · **ADRs**: [ADR-0016](../adr/ADR-0016-cobro-de-planes-kluby-fit-por-sucursal.md), [ADR-0010](../adr/ADR-0010-sucursales-contabilidad-aislada.md)

## Historia de usuario

**Como** `CENTER_ADMIN` **quiero** pagar un plan Kluby Fit para una o varias de mis
sucursales en una sola transacción **para** activarlas sin gestionar un cobro por
cada una.

## Criterios de aceptación

- [ ] Migración Flyway crea `branch_plans`, `billing_payments`,
      `billing_payment_items` y `payment_methods`, todas con `center_id` y FK
      compuesta `(branch_id, center_id)` donde aplique. `id` BIGINT, UUID externo
      en `billing_payments`; montos en enteros de unidad menor + `currency`.
- [ ] Migración agrega `branches.billing_exempt BOOLEAN NOT NULL DEFAULT FALSE` y
      marca como exentas las sucursales de los dos gimnasios actuales.
- [ ] `POST` de pago recibe plan, lista de `branch_uuid`, `PaymentMethod` id de Stripe y
      cabecera `Idempotency-Key` (se reenvía a Stripe). Responde con el pago en `PENDING`.
- [ ] Un reintento con la misma `Idempotency-Key` devuelve el pago original y no
      genera un segundo cobro.
- [ ] El backend **recalcula** el total (precio × n sucursales + impuestos) y no
      confía en el monto del cliente.
- [ ] Rechaza con `409` si alguna sucursal está exenta (`billing_exempt`), ya tiene
      plan activo del mismo plan, está inactiva o no pertenece al centro del token.
- [ ] Endpoint de webhook de Stripe sin JWT: verifica `Stripe-Signature`, rechaza
      firmas inválidas con `401` y procesa cada `event.id` una sola vez.
- [ ] `SUCCEEDED` crea un `branch_plans` activo por ítem, con fecha de inicio y el
      cargo asociado. `FAILED` no activa nada y deja el motivo.
- [ ] Un pago parcialmente válido no existe: o se activan todas las sucursales del
      pago o ninguna.
- [ ] Un `Customer` de Stripe por centro; su id se guarda en el centro.
- [ ] **Kluby Pro**: suscripción de Stripe Billing con un ítem por sucursal
      (`branch_uuid` en metadatos). Sin job recurrente propio: `branch_plans` se
      sincroniza con `invoice.paid`, `invoice.payment_failed` y
      `customer.subscription.deleted`.
- [ ] **Vitalicio**: un solo `PaymentIntent` por sucursal, `ends_at` NULL.
- [ ] **Plan Prueba** (Free en el ticket), según la opción que cierre P-25:
  - **Opción A (con tarjeta)**: `SetupIntent` (sin cargo) y suscripción de Kluby Pro
    con 30 días de prueba. Al terminar, Stripe cobra y la sucursal pasa de `PRUEBA` a
    `PRO` con `invoice.paid`.
  - **Opción B (sin tarjeta)**: la Prueba se activa sin pedir tarjeta y guarda su
    fecha de fin. Al vencer sin plan contratado, la sucursal pasa a `EXPIRED` y se
    aplica B1 (bloquear el acceso de la sucursal; el `CENTER_ADMIN` conserva acceso
    para pagar) o B2 (desactivar el centro). Avisos antes del vencimiento y periodo de
    gracia configurables.
  - En ambas, la Prueba se ofrece una sola vez por centro, para una sucursal
    (propuesta de P-22); un segundo intento responde `409`.
- [ ] Precios de $500 MXN (Pro) y $8,300 MXN (Vitalicio) salen de configuración, no
      de código; el backend valida el monto contra esa configuración. Los montos
      incluyen IVA (supuesto de P-20); el desglose es informativo.
- [ ] Una sucursal nueva nace sin plan vigente (propuesta de P-22).
- [ ] Solo un `SUPERADMIN` cambia `branches.billing_exempt`, con registro en
      `audit_log`.
- [ ] *(Propuesta P-24)* Mantenimiento anual opcional de Vitalicio ($1,500 MXN):
      suscripción anual de Stripe; `maintenance_ends_at` indica la vigencia. Si
      vence, la sucursal sigue operando.
- [ ] *(Propuesta P-21)* Cobro mensual fallido: 7 días de gracia con reintentos de
      Stripe y luego bloqueo de la sucursal; el `CENTER_ADMIN` conserva acceso.
      Cancelación al final del periodo pagado. Reembolsos solo por un `SUPERADMIN`,
      con registro en `audit_log`.
- [ ] Soporta 3D Secure (`requires_action`) en el pago inicial.
- [ ] Un pago incluye un solo plan; mezclar Pro y Vitalicio responde `400`.
- [ ] Ni número de tarjeta ni CVV se persisten ni aparecen en logs. Solo marca,
      últimos 4 y vencimiento. Las llaves de Stripe salen de variables de entorno.
- [ ] Solo `CENTER_ADMIN` (o `SUPERADMIN` impersonando). Cada alta, cobro y cambio de
      estado escribe en `audit_log`.
- [ ] El dominio depende de una interfaz `PaymentGateway`; la implementación de
      Stripe (`stripe-java`) es la única.
- [ ] Tests: idempotencia, firma de webhook inválida, webhook duplicado, sucursal
      exenta, sucursal de otro centro, pago atómico, y que no se loguee el token.

## Notas técnicas

- No exponer `id` numéricos en contratos; solo `branch_uuid` y el UUID del pago.
- Las sucursales exentas deben quedar documentadas como excepción en el esquema
  (comentario en la columna), no solo en esta story.
- Pasarela decidida en [ADR-0016](../adr/ADR-0016-cobro-de-planes-kluby-fit-por-sucursal.md):
  Stripe. Los criterios marcados como propuesta (P-21, P-22, P-24, P-25) y el supuesto
  de IVA incluido (P-20) esperan la confirmación de negocio; se puede avanzar con
  Stripe en modo de prueba. P-23 quedó resuelta: no se emite CFDI por ahora.
