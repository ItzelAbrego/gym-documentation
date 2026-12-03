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
      (`branch_uuid` en metadatos del ítem; el id del ítem se guarda en
      `billing_payment_items.stripe_subscription_item_id`). Sin job recurrente
      propio: `branch_plans` se sincroniza con `invoice.paid`,
      `invoice.payment_failed` y `customer.subscription.deleted`.
- [ ] El handler de `invoice.paid` e `invoice.payment_failed` recorre todas las
      líneas de la factura, incluidas las de prorrateo, y actualiza el `branch_plans`
      de cada sucursal. La sucursal sale del id del ítem de suscripción de la línea,
      no de `line.metadata` (que trae los metadatos de la suscripción). Si
      `invoice.lines.has_more` es verdadero, pide el resto a la API.
- [ ] Test: factura con más de 10 sucursales (líneas paginadas) y factura con una
      línea de prorrateo.
- [ ] **Vitalicio**: un solo `PaymentIntent` por sucursal, siempre con el `customer`
      del centro, `ends_at` NULL.
- [ ] **Plan Prueba** (Free en el ticket), **con tarjeta desde el inicio** (decidido en
      P-25): el backend crea la suscripción de Kluby Pro con `trial_period_days: 30`
      y `payment_behavior: default_incomplete`, sin `SetupIntent` separado, y
      devuelve el `client_secret` del `pending_setup_intent` para que el frontend
      confirme la tarjeta. La Prueba se activa solo cuando la tarjeta queda
      confirmada. Al terminar el mes, Stripe cobra y la sucursal pasa de `TRIAL` a
      `ACTIVE` con `invoice.paid`. Si el cobro falla, entra el flujo de cobro fallido.
  - Al recibir `customer.subscription.deleted`, el backend cancela el
    `pending_setup_intent` si sigue abierto.
  - *(Propuesta P-22)* Mientras haya una Prueba activa, contratar Kluby Pro para otra
    sucursal responde `409`, salvo que el admin pida terminar la Prueba antes
    (`trial_end: now`). Contratar Vitalicio sí se permite.
  - La Prueba se ofrece una sola vez por centro, para una sucursal (propuesta de
    P-22); un segundo intento responde `409`.
  - Aviso al `CENTER_ADMIN` antes del primer cobro (días por definir en P-25).
- [ ] Los precios salen del catálogo `plan_prices`, no del código: $500 MXN (Pro) y
      $8,300 MXN (Vitalicio) como precio general, con vigencia y con la posibilidad de
      un precio especial por centro (P-20). El backend valida el monto contra el
      catálogo y guarda en `billing_payment_items.unit_amount` el precio contratado.
      Los montos incluyen IVA (confirmado); el desglose es informativo.
- [ ] Un `SUPERADMIN` puede crear y cambiar precios del catálogo, con registro en
      `audit_log`.
- [ ] Una sucursal nueva nace sin plan vigente (propuesta de P-22).
- [ ] Solo un `SUPERADMIN` cambia `branches.billing_exempt`, con registro en
      `audit_log`.
- [ ] *(Propuesta P-24)* Mantenimiento anual opcional de Vitalicio ($1,500 MXN):
      suscripción anual de Stripe; `maintenance_ends_at` indica la vigencia. Si
      vence, la sucursal sigue operando.
- [ ] **Sucursal sin plan vigente: solo lectura** (decidido en P-18). Toda escritura
      sobre datos de esa sucursal responde `403` con un mensaje claro; el
      `CENTER_ADMIN` conserva acceso completo. Alternativa aceptada para la primera
      entrega: desactivar los usuarios de la sucursal, excepto el `CENTER_ADMIN`.
- [ ] *(Propuesta P-21)* Cobro mensual fallido: 7 días de gracia con reintentos de
      Stripe y luego solo lectura; el `CENTER_ADMIN` conserva acceso.
      Cancelación al final del periodo pagado. Reembolsos solo por un `SUPERADMIN`,
      con registro en `audit_log`.
- [ ] Soporta 3D Secure (`requires_action`) en el pago inicial.
- [ ] Tras `SUCCEEDED`, el backend lee la `BalanceTransaction` del cargo y guarda la
      comisión real (`stripe_fee`) y el neto (`net_amount`); no calcula comisiones.
- [ ] Un pago incluye un solo plan; mezclar Pro y Vitalicio responde `400`.
- [ ] Un centro puede tener varias sucursales con Vitalicio; cada una es un plan
      independiente.
- [ ] El límite de dispositivos de cada plan lo aplica [ST-019](ST-019-limite-de-dispositivos-por-sucursal.md).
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
  Stripe. Los criterios marcados como propuesta (P-21, P-22, P-24) esperan la
  confirmación de negocio; se puede avanzar con Stripe en modo de prueba. Quedaron
  resueltas P-18 (qué incluye cada plan, solo lectura sin plan), P-20 (IVA incluido,
  precios configurables), P-23 (sin CFDI) y P-25 (Prueba con tarjeta).
