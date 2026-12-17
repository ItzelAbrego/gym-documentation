---
id: ADR-0016
tipo: adr
titulo: Cobro de planes Kluby Fit por sucursal con Stripe
estado: aceptada
fecha: 2026-12-02
actualizado: 2026-12-04
aceptada: 2026-12-17
---

# ADR-0016: Cobro de planes Kluby Fit por sucursal con Stripe

**Estado**: Aceptada (2026-12-17) · **Fecha**: 2026-12-02 · **Actualizado**: 2026-12-04 (segunda ronda de la revisión del PR #10) · **Ticket**: ClickUp 17tjnm330eu
(*Pasarela de pago — Upgrade Kluby Fit Plan*)

La **pasarela está decidida: Stripe** (México, MXN). En las dos rondas de revisión del
PR #10, negocio cerró los precios (con IVA y configurables), la Prueba, el cobro
fallido, la cancelación, los reembolsos de Kluby Pro, el prorrateo, las sucursales
exentas, los dispositivos y la retención de datos. Quedan sin definir, y no bloquean la
primera entrega, el detalle del mantenimiento de Vitalicio (P-24), cómo se mantiene su
versión fija (P-27) y los reembolsos de Vitalicio, que serán manuales. **Aprobado en
la revisión del PR #10** y aceptado el 2026-12-17. La implementación está planeada en
los tickets de ClickUp de la sección [Tickets de implementación](#tickets-de-implementación).

## Contexto

[ADR-0009](ADR-0009-planes-diferidos.md) difirió los planes del SaaS porque el modelo
comercial no existía. Ya existe: la vista de planes del `CENTER_ADMIN` muestra los
planes, pero es solo visual. La iniciativa pide que el admin pueda **contratar** un
plan desde un único componente, **Upgrade Kluby Fit Plan**, pagando con tarjeta.

Los planes son tres. Los nombres y precios son los que publican
[klubyfit.com](https://klubyfit.com/) y la sección de planes de `gym-landing`
(`Plans.astro`), consultados el 2026-12-02:

| Plan (nombre público) | Precio publicado | Cobro | Alcance publicado |
| --- | --- | --- | --- |
| **Prueba** (el ticket lo llama *Free*) | Gratis, 1 mes | Sin cargo; al terminar el mes pasa solo a Kluby Pro | 1 sucursal, 1 dispositivo, asistencia por número de socio |
| **Kluby Pro** | $500 MXN al mes por sucursal | Mensual, recurrente | 1 sucursal por cada $500 (el centro puede tener varias, cada una con su plan), hasta 4 dispositivos, huella dactilar, actualizaciones y soporte |
| **Vitalicio** | $8,300 MXN por sucursal | Pago único | 1 sucursal, 1 dispositivo, versión fija sin actualizaciones ni soporte. Mantenimiento opcional de $1,500 MXN al año |

En este documento "Prueba" es el plan que el ticket llama "Free". El detalle de lo que
incluye cada plan está en P-18.

**Impuestos (P-20)**: los precios publicados **incluyen IVA** (confirmado por negocio
en la revisión del PR #10). El monto que se cobra y se guarda es el publicado; el IVA
es un desglose informativo (Kluby Pro: $431.03 + $68.97; Vitalicio: $7,155.17 +
$1,144.83).

**Precios configurables (P-20)**: hoy son fijos y lineales, pero negocio pidió poder
cambiarlos y definir un precio distinto para un centro. Los precios viven en un
catálogo (`plan_prices`), no en código.

El precio es **por sucursal** ([ADR-0010](ADR-0010-sucursales-contabilidad-aislada.md)).
Un admin puede pagar varias sucursales en una sola transacción, y más tarde agregar
otras con un pago nuevo sin tocar las anteriores.

Este ADR cubre el cobro **del SaaS al centro**. No cubre los cobros de membresías que
un gimnasio hace a sus socios (`rates`, `subscriptions`, `transactions`), que siguen
como están. Ver [plan Kluby Fit](../glossary.md) en el glosario.

## Decisión

### Pasarela

1. **Se usa Stripe** (Payments + Billing) para tarjetas en MXN. Cubre los tres
   planes con un solo proveedor: tarjeta guardada sin cargo (Prueba), suscripción
   mensual con reintentos (Pro) y cobro único (Vitalicio).
2. El dominio depende de una interfaz `PaymentGateway`; la implementación de Stripe
   (`stripe-java`) es la única por ahora. Las llaves van en variables de entorno,
   nunca en el repositorio.

### Modelo

3. **El plan se asigna a la sucursal, no al centro.** Tabla `branch_plans` (una fila
   por sucursal y periodo de vigencia, con plan, estado, inicio y fin). El centro no
   tiene plan propio; se deriva de sus sucursales.
4. **Un pago puede cubrir varias sucursales, pero cada sucursal queda registrada
   individualmente.** Tablas `billing_payments` (el pago: monto total, estado,
   referencia de Stripe, llave de idempotencia) y `billing_payment_items` (una fila
   por sucursal con plan, precio y periodo). Así se agregan sucursales después sin
   renegociar las existentes.
5. **Un `Customer` de Stripe por centro.** Se guarda su id en el centro. Cada
   sucursal de Kluby Pro es un ítem de la suscripción de ese cliente, con
   `branch_uuid` en los metadatos del ítem, y el id del ítem
   (`stripe_subscription_item_id`) se guarda en `billing_payment_items`. Un pago
   incluye un solo plan; no se mezclan Pro y Vitalicio en la misma transacción.
   **Todo cobro lleva el `customer` del centro**, incluido el `PaymentIntent` de
   Vitalicio, para que el historial de pagos quede en un solo cliente de Stripe. El
   `PaymentIntent` de Vitalicio no pasa por Billing, así que no paga el 0.7%.

### Seguridad

6. **La tarjeta nunca toca nuestro backend.** El frontend la captura con Stripe
   Elements, dentro de nuestro propio dominio, y envía solo el `PaymentMethod` id. Por
   eso no hace falta el dominio personalizado de Stripe (opcional y con costo, solo
   aplica a sus páginas alojadas). Se persiste únicamente marca, últimos
   4 dígitos y vencimiento (`payment_methods`). Ni número ni CVV se guardan ni se
   registran en logs. Esto mantiene a FitRoom en el alcance PCI más bajo (SAQ A).
7. Las validaciones de formato del formulario (Luhn, vencimiento, CVV) son ayuda de
   UX, no control de seguridad. La validación real la hace Stripe.
8. **3D Secure**: el flujo debe soportar autenticación del banco emisor
   (`requires_action`) tanto en el pago inicial como en los cobros recurrentes que la
   exijan.

### Estados y cobros

9. **Stripe confirma el estado por webhook.** El `POST` de pago deja el pago en
   `PENDING`. El webhook firmado (`Stripe-Signature`) lo pasa a `SUCCEEDED` o
   `FAILED` y, solo entonces, activa los `branch_plans`. Se procesa cada `event.id`
   una sola vez.
10. **Idempotencia**: el frontend envía una `Idempotency-Key`, que el backend reenvía
    a Stripe. Un reintento con la misma llave devuelve el pago original y nunca cobra
    dos veces.
11. **Prueba (decidido: con tarjeta desde el inicio)**. El backend crea **directamente**
    la suscripción de Kluby Pro con `trial_period_days: 30` y
    `payment_behavior: default_incomplete`, sin un `SetupIntent` separado. Como la
    primera factura es de $0, Stripe genera el `pending_setup_intent` de la
    suscripción; el frontend lo confirma con Stripe Elements (`confirmCardSetup`),
    incluido el desafío 3D Secure si el banco lo pide. Así no puede quedar una tarjeta
    guardada sin suscripción. Si el admin abandona antes de confirmar la tarjeta, la
    suscripción queda sin método de pago y el backend no activa la Prueba. Al terminar
    el mes, Stripe cobra y `branch_plans` pasa de `TRIAL` a `ACTIVE` con
    `invoice.paid`. Si el cobro falla, entra el flujo de cobro fallido (P-21). El
    `pending_setup_intent` no se cancela solo cuando la suscripción termina: el
    backend lo cancela al recibir `customer.subscription.deleted`.
    **Reglas de la Prueba** (P-22):
    - **Se da una sola vez por centro y cubre una sucursal.** Si el centro ya la usó,
      la perdió.
    - **Solo se ofrece mientras el centro no paga ninguna sucursal.** Si ya paga una,
      las sucursales nuevas se contratan pagando desde el primer día. Así el centro
      tiene siempre una sola suscripción y no hay que mover sucursales entre
      suscripciones.
    - **Contratar otra sucursal durante la Prueba la cierra** (`trial_end: now`) y se
      cobran ambas sucursales en ese momento. Aplica a cualquier plan.
    - No se valida el abuso (crear sucursales nuevas para obtener más pruebas): el
      riesgo es bajo, porque cada sucursal nueva empieza vacía y el gimnasio perdería
      socios, historial y ventas. Queda para una fase 2, junto con la Prueba para
      sucursales nuevas de un centro que ya paga.

    Las opciones sin tarjeta se evaluaron y se descartaron; ver
    [Opciones consideradas para la Prueba](#opciones-consideradas-para-la-prueba).
12. **Kluby Pro**: suscripción mensual de Stripe Billing. **No hay job recurrente
    propio**: las renovaciones, los reintentos y los correos de pago fallido los
    gestiona Stripe, y el backend sincroniza `branch_plans` con los eventos
    `invoice.paid`, `invoice.payment_failed` y `customer.subscription.deleted`.
    **Una factura cubre varias sucursales**, así que el handler recorre las líneas de
    la factura y actualiza el `branch_plans` de cada una, incluidas las líneas de
    prorrateo. Dos detalles de Stripe:
    - La sucursal de cada línea se identifica por el **id del ítem de suscripción**
      de la línea, buscándolo en `billing_payment_items`. El campo `metadata` de una
      línea de tipo suscripción refleja los metadatos de la **suscripción**, no los
      del ítem, así que no trae el `branch_uuid`.
    - `invoice.lines` llega paginada en el evento. Si `has_more` es verdadero, el
      handler pide el resto de las líneas a la API antes de procesar.
13. **Vitalicio**: un solo cobro (`PaymentIntent`) por sucursal; `ends_at` queda en
    `NULL` y no hay renovación del plan. El **mantenimiento anual opcional**
    ($1,500 MXN) incluye soporte y actualizaciones, cubre un año a partir del pago y no
    cobra años atrasados. Su alcance (por centro o por sucursal) y si se renueva solo o
    se paga a mano quedan por definir (P-24); no bloquean la primera entrega.
14. **Sucursales exentas (legacy)**: las sucursales que **ya existen** de Fit Room y
    Fussion no se cobran nunca; la exención es permanente. Las sucursales **nuevas** de
    esos centros sí se cobran. Por eso la exención es por sucursal y no por centro:
    columna `branches.billing_exempt BOOLEAN NOT NULL DEFAULT FALSE`, que la migración
    marca solo en las sucursales actuales de esos dos centros. Es un dato, no un
    filtro de UI: el backend rechaza con `409` cualquier pago que incluya una sucursal
    exenta.
15. **Sucursal con plan activo**: no se puede incluir en un pago nuevo del mismo plan.
    El componente la muestra deshabilitada ("ya activa") y el backend lo valida igual.
16. **Solo `CENTER_ADMIN`** contrata y solo sobre sucursales de su centro (el centro
    sale del token, [ADR-0004](ADR-0004-jwt-claim-de-centro.md)). `SUPERADMIN` solo lo
    hace impersonando. Cada alta, cambio de estado y cobro se escribe en `audit_log`.
17. **Montos** en enteros de la unidad menor (centavos) con código de moneda (`MXN`);
    nunca `FLOAT`. El backend recalcula el total y no confía en el del cliente.
18. **Sucursal sin plan vigente: el personal se queda sin acceso** (decidido en la
    segunda ronda; reemplaza el "solo lectura" de la primera). Aplica a una sucursal
    `CANCELED`: cobro fallido tras la gracia, cancelación o Prueba no convertida. Los
    usuarios de esa sucursal no pueden iniciar sesión; el `CENTER_ADMIN` conserva su
    acceso para contratar. Los datos no se tocan. **Se implementa validando el estado
    del plan de la sucursal en el login, sin tocar `users.enabled`**: ese campo ya
    significa "desactivado a mano por un administrador" (`USER_DISABLED`), y reusarlo
    haría que al pagar se reactivara a usuarios que un administrador había desactivado a
    propósito.
19. **Dispositivos**: los límites del plan (Prueba 1, Kluby Pro 4, Vitalicio 1 por
    sucursal) **se hacen cumplir**. Un dispositivo es la computadora o tableta desde
    donde se abre el sistema; no es el lector de huella Digital Persona. El límite es
    **por sucursal**, y cuentan también el `CENTER_ADMIN` y el quiosco de asistencia.
    Como el dispositivo es el navegador, el mismo navegador cuenta una sola vez aunque
    entren varios usuarios. Requiere una funcionalidad nueva,
    [ST-019](../stories/ST-019-limite-de-dispositivos-por-sucursal.md).
20. **Precios en catálogo**: tabla `plan_prices` con vigencia y precio general, más
    precios especiales por centro. Cada `billing_payment_items.unit_amount` guarda el
    precio con el que se contrató, de modo que un cambio posterior no altera lo ya
    cobrado. **Si un aumento aplica a quienes ya contrataron es configurable** en cada
    cambio de precio (P-20): se respeta el precio contratado o se aplica desde la
    siguiente renovación.
21. **Vitalicio**: un centro puede tener varias sucursales con Vitalicio; cada una
    tiene su propio plan y su propio dispositivo (el límite es por sucursal).
22. **Conciliación**: el backend no calcula las comisiones de Stripe. Lee la
    `BalanceTransaction` del cargo (`fee` y `fee_details`) y guarda la comisión real y
    el neto en `billing_payments`, con IVA o recargos internacionales incluidos.

### Políticas de cobro (P-21, P-25)

23. **Cobro mensual fallido**: 7 días de gracia en los que la sucursal opera normal
    mientras Stripe reintenta. Si no se recupera, la sucursal pasa a `CANCELED` y su
    personal se queda sin acceso (decisión 18).
24. **Cancelación de Kluby Pro**: al final del periodo pagado, sin reembolso.
25. **Reembolsos**: solo por error en Kluby Pro. Los de Vitalicio no tienen política
    definida. En ambos casos son manuales: los hace un `SUPERADMIN` desde el panel de
    Stripe. El backend escucha `charge.refunded` para registrar el reembolso y ajustar
    el plan de la sucursal, porque si no la base no se entera.
26. **Prorrateo**: una sola fecha de cobro por centro. Al agregar una sucursal a mitad
    de mes, la parte proporcional **se cobra en ese momento** y la sucursal se activa
    al pagar. Ese cobro paga su propia parte fija de MXN 3; se acepta a cambio de no
    dejar operar una sucursal sin pagar.
27. **Avisos por correo**: en la primera entrega los envía Stripe, sin costo extra:
    el aviso 7 días antes de que termine la prueba (hay que activarlo en su
    configuración), los avisos de pago fallido y las facturas. Stripe no envía avisos a
    3 y 1 día. Esos, y cualquier correo propio, quedan para cuando se integre el envío
    de correos, cuyo costo falta estimar. Stripe emite `customer.subscription.trial_will_end`
    3 días antes del fin de la prueba, y sirve como disparador de ese correo.
28. **Centro que no paga**: a los 30 días se le aplica **soft delete** a nivel centro
    (`centers.deleted_at`). Todo lo que cuelga del centro queda oculto sin tener que
    marcar tabla por tabla, y no se borra nada físicamente, en línea con ADR-0010. Los
    registros de cobro de Kluby (`billing_*`) se conservan siempre. Si solo una
    sucursal deja de pagar y el centro sigue activo, la sucursal queda sin acceso
    (decisión 18) y no se aplica soft delete. Si en el futuro se purgan los datos
    personales de los socios (lo favorece la ley de protección de datos), se decide
    aparte.

## Opciones consideradas para la Prueba

**Decisión: opción A, con tarjeta desde el inicio** (confirmada en la revisión del
PR #10). Las opciones B1 y B2 se dejan como historia de la decisión.

La Prueba dura un mes y es gratuita. Se evaluó si exigía tarjeta y qué pasaba cuando
el mes terminaba sin pago.

### Opción A (elegida): con tarjeta, conversión automática

- Al iniciar, se crea una suscripción de Kluby Pro con 30 días de prueba de Stripe, y
  la tarjeta se guarda al confirmar su `pending_setup_intent` (sin cargo).
- Al terminar el mes, Stripe cobra los $500 MXN por sucursal y `invoice.paid` pasa la
  sucursal de `TRIAL` a `ACTIVE`.
- Si el cobro falla, entra el flujo de cobro fallido de Kluby Pro (P-21).
- Cumple lo que pide el ticket y lo que promete el sitio ("pasa automáticamente").
- **A favor**: sin fricción de cobro al terminar; menos abandono; se valida que la
  tarjeta sirve desde el inicio.
- **En contra**: pide tarjeta a quien solo quiere probar, lo que baja el registro; hay
  riesgo de quejas por un cobro que el admin no recuerda haber autorizado, por lo que
  hay que avisar antes (por ejemplo, 3 días) y facilitar la cancelación.

### Opción B (descartada): sin tarjeta, con desactivación si no se paga

- La Prueba se activa sin pedir tarjeta. Se registra solo la fecha de fin.
- Al terminar el mes sin que el admin haya contratado un plan desde el componente
  *Upgrade Kluby Fit Plan*, se aplica una **consecuencia**. Se evaluaron dos:

| Consecuencia | Qué ocurre | Observaciones |
| --- | --- | --- |
| **B1. Desactivar el acceso de la sucursal** | El personal de esa sucursal no puede operar (login, quiosco y registro de asistencia bloqueados). El centro y sus datos siguen. El `CENTER_ADMIN` sí entra, para poder contratar. | Reversible al instante al pagar. No usa `branches.active`: ADR-0010 impide desactivar la última sucursal activa, y esa bandera es de operación. Se necesita un estado propio en `branch_plans` y un chequeo en el backend. |
| **B2. Desactivar el centro** | `centers.active = false`: nadie del centro entra, incluido el `CENTER_ADMIN`. | Más drástico. El `CENTER_ADMIN` no podría pagar, salvo que la pantalla de pago quede exenta. Hoy el backend **no revisa el centro activo en cada request** (ST-006, por confirmar), así que el bloqueo todavía no existe. |

- Para que el cobro posterior sea posible, la tarjeta se captura **en el momento de
  contratar**, no al iniciar la Prueba. Con Stripe, una suscripción en prueba sin
  tarjeta se cancela o se pausa al terminar si falta el método de pago; este
  comportamiento se configura en la suscripción y debe verificarse al implementar.
- Debería haber un **periodo de gracia** y avisos antes del bloqueo (por ejemplo, 7, 3
  y 1 día antes). Cuántos días queda sin definir.
- **A favor**: no pide tarjeta, así que probar es más fácil; no hay cobros inesperados.
- **En contra**: la conversión depende de que el admin actúe; hay que construir el
  bloqueo y sus avisos; los datos de un centro desactivado exigen una política de
  retención (hay una pregunta abierta sobre el borrado tras desactivar).

### Comparación

| Criterio | A: con tarjeta | B1: sin tarjeta, bloquea sucursal | B2: sin tarjeta, bloquea centro |
| --- | --- | --- | --- |
| Coincide con el ticket | Sí | No | No |
| Coincide con el sitio ("pasa automáticamente") | Sí | No | No |
| Fricción al registrarse | Alta | Baja | Baja |
| Cobro sin acción del admin | Sí | No | No |
| Trabajo extra en backend | Bajo (Stripe lo gestiona) | Medio (chequeo y avisos) | Alto (chequeo de centro activo en cada request, hoy inexistente) |
| Riesgo de dejar sin operar a un gimnasio | Bajo | Medio | Alto |

Se eligió A porque es lo que piden el ticket y el sitio ("pasa automáticamente") y lo
que Stripe resuelve sin construir un bloqueo propio. Queda abierto el texto "sin
compromiso de pago" del sitio, que habría que ajustar (P-25).

## Pasarelas analizadas

Se compararon cuatro opciones para tarjeta en México con suscripciones (investigación
del 2026-12-02, con las tarifas públicas de cada proveedor). Se comparan las tarifas
estándar: por ahora no se negocia ninguna.

| | Comisión publicada, tarjeta nacional | Suscripciones y tarjeta guardada | Resultado |
| --- | --- | --- | --- |
| **Stripe** | [3.6% + MXN 3](https://stripe.com/mx/pricing) por cobro con tarjeta nacional, sin cuotas mensuales ni de instalación; Billing suma [0.7% del volumen](https://stripe.com/mx/billing/pricing) | Billing con reintentos y correos de pago fallido; [SetupIntent](https://docs.stripe.com/payments/save-and-reuse?payment-ui=elements) guarda tarjeta sin cargo | **Elegida** |
| **Conekta** | [Desde 3.4% + $3 + IVA](https://conekta-ui-calculator.netlify.app/) | [Planes por API](https://developers.conekta.com/docs/crea-un-plan) con reintentos configurables | Descartada |
| **Mercado Pago** | [3.49% + $4 + IVA](https://www.mercadopago.com.mx/ayuda/220) con dinero disponible al momento | [Suscripciones](https://www.mercadopago.com.mx/developers/es/docs/subscriptions/overview) y [cobros con tarjeta guardada](https://www.mercadopago.com.mx/developers/es/docs/automatic-payments/recurring-charges) | Descartada |
| **Openpay (BBVA)** | Sin cifra oficial confirmada (la tarifa depende de la evaluación de la cuenta) | [Planes con reintentos](https://documents.openpay.mx/docs/suscriptions.html) | Descartada |

### Por qué no las otras

- **Conekta.** Tiene comisión menor y soporte local, pero no encontramos en su
  documentación una forma de validar una tarjeta **sin cargo**, que el plan Prueba
  necesita; habría que usar el micro-cargo reembolsable. Solo opera en MXN, lo que
  limita crecer a otro país. Su ecosistema de herramientas y ejemplos es menor.
  Es la mejor alternativa si el costo de comisión pesa más que el de integración.
- **Mercado Pago.** Está pensada para comercio y consumidor final (checkout con
  cuenta de Mercado Pago, meses sin intereses), no para suscripciones SaaS B2B. Una
  fuente secundaria reporta retención de fondos en cuentas nuevas; no lo
  confirmamos con documentación oficial. Su marca aparece en el flujo de cobro.
- **Openpay.** La tarifa depende de una evaluación comercial de la cuenta y no
  pudimos confirmar cifras oficiales. Sus planes cubren lo básico, pero no hay un
  equivalente al portal de cobros, a la recuperación de pagos fallidos ni a los
  `SetupIntent` de Stripe.
- **Costo de elegir Stripe.** Es la opción con mayor comisión efectiva: a la tarifa
  de tarjeta se suma el 0.7% de Billing en los cobros de Pro. Se acepta a cambio de
  no construir ni mantener el cobro recurrente, los reintentos ni la página de
  gestión de tarjeta. Por ahora se paga la tarifa estándar y no se negocia
  nada. Si el volumen crece, se puede reevaluar con la interfaz `PaymentGateway` ya
  aislada.
- Dos fuentes secundarias de comparación dan 4.49% para Mercado Pago y Conekta. Se
  descartaron porque contradicen las páginas oficiales de cada proveedor.

### Costo de Stripe sobre los precios publicados

Tarifas de la [página oficial de precios de Stripe México](https://stripe.com/mx/pricing):
3.6% + MXN 3 por cobro con tarjeta nacional, 0.5% adicional por tarjeta internacional
y MXN 150 por disputa recibida. Billing suma 0.7% en las suscripciones
([página de Billing](https://stripe.com/mx/billing/pricing)). **Todas las comisiones
excluyen el IVA**: se suma el 16% sobre la comisión, no sobre el monto que paga el
cliente. Cálculo con la tarifa estándar, sin descuentos, con tarjeta nacional:

| Cobro | Comisión | IVA sobre la comisión | Total que descuenta Stripe | Porcentaje del precio | Neto |
| --- | --- | --- | --- | --- | --- |
| Kluby Pro, $500 al mes (con Billing) | $24.50 | $3.92 | $28.42 | 5.68% | $471.58 |
| Vitalicio, $8,300 (pago único) | $301.80 | $48.29 | $350.09 | 4.22% | $7,949.91 |
| Mantenimiento, $1,500 al año (con Billing) | $67.50 | $10.80 | $78.30 | 5.22% | $1,421.70 |

Estas cifras reemplazan una primera estimación que no incluía el IVA. Con el cobro de
varias sucursales en una sola transacción, la parte fija de MXN 3 se paga una vez.

**Billing frente a un motor de cobro propio.** Cobrar con `SetupIntent` y
`PaymentIntent` fuera de sesión desde un proceso programado propio evita el 0.7% de
Billing. En una mensualidad de $500 el ahorro es de **$4.06 al mes por sucursal**
(IVA incluido): $406 al mes con 100 sucursales en Kluby Pro y $4,060 con 1,000. A
cambio habría que construir y mantener el calendario de cobros, los reintentos, los
cambios de plan, el prorrateo (P-21), el periodo de prueba de la Prueba y el portal
para actualizar la tarjeta. Se mantiene Billing; conviene reevaluar si el volumen de
suscripciones hace que el ahorro supere el costo de construir y mantener ese motor.

Fuentes: tarifas verificadas en la página oficial de Stripe México. El cálculo y la
comparación con el motor propio salen de la *Guía de costos y arquitectura de Stripe
para México* del equipo, recibida el 2026-12-03 durante la revisión del PR #10; lo que esa guía dice y la página oficial no
confirma (por ejemplo, que los reembolsos no devuelven la comisión) está marcado
como por confirmar.

## Decisiones de negocio y temas abiertos

Resueltas en la revisión del PR #10 (2026-12-03 y 2026-12-04):

| Tema | Respuesta | Pregunta |
| --- | --- | --- |
| Precios con IVA | Los precios publicados incluyen IVA | P-20 |
| Precios configurables | Hoy fijos y lineales, con capacidad de definirlos y de dar precio especial a un centro | P-20 |
| Aumento de precio a quien ya contrató | Configurable en cada cambio de precio | P-20 |
| Qué incluye Kluby Pro | Una sucursal por cada $500; el centro puede tener varias | P-18 |
| Sucursal sin plan | El personal se queda sin acceso; el `CENTER_ADMIN` conserva el suyo | P-18, P-21 |
| Cobro mensual fallido | 7 días de gracia con operación normal | P-21 |
| Cancelación | Al final del periodo pagado | P-21 |
| Reembolsos de Kluby Pro | Solo por error, manuales | P-21 |
| Prorrateo | Una fecha de cobro por centro; la parte proporcional se cobra al momento | P-21 |
| Sucursales exentas | Las actuales de Fit Room y Fussion, permanente; sus sucursales nuevas pagan | P-22 |
| Prueba | Con tarjeta; una vez por centro y para una sucursal; solo si el centro no paga otra; contratar otra la cierra y cobra ambas | P-22, P-25 |
| Avisos | Los de Stripe en la primera entrega; correos propios después | P-25 |
| Texto "sin compromiso de pago" del sitio | Se ajusta | P-25 |
| Centro que no paga | Soft delete del centro a los 30 días | P-25 |
| Dispositivos | Por sucursal; cuentan el `CENTER_ADMIN` y el quiosco | P-26 |
| Varios Vitalicio en un centro | Sí, cada sucursal con su dispositivo | P-18 |

Sin definir, sin bloquear la primera entrega:

| Tema | Estado | Pregunta |
| --- | --- | --- |
| Mantenimiento de Vitalicio | Incluye soporte y actualizaciones y cubre un año sin cobrar atrasos; falta el alcance (centro o sucursal) y si se renueva solo | P-24 |
| Reembolsos de Vitalicio | Manuales; sin política | P-21 |
| Versión fija de Vitalicio | Cómo se mantiene (rama aparte u ocultar funciones) | P-27 |
| Integración de correos propios y su costo | Para avisos a 3 y 1 día y otros | P-25 |
| Prueba para sucursales nuevas de un centro que ya paga, y validación contra abuso | Fase 2 | P-22 |
| Validar dispositivos en todos los endpoints y liberación más sencilla | Fase 2 | P-26 |

## Consecuencias

- Reemplaza la regla 2 de ADR-0009 ("los centros se crean sin plan") para los centros
  nuevos. Una sucursal sin plan vigente se queda sin acceso para su personal
  (decisión 18).
- Los límites de dispositivos exigen una funcionalidad nueva que hoy no existe
  ([ST-019](../stories/ST-019-limite-de-dispositivos-por-sucursal.md)).
- Dependencia externa con webhooks públicos que requieren verificación de firma y un
  endpoint accesible sin JWT.
- Tablas nuevas con `center_id` y `branch_id`, con la misma FK compuesta
  `(branch_id, center_id)` que usan las tablas operativas.
- Stripe no emite CFDI a los centros. El equipo aceptó no emitirla en esta fase (P-23).
  Si un cliente la pide, hará falta un proveedor de facturación aparte. No confundir
  con la factura mensual que, según la guía del equipo (por confirmar), Stripe emite a
  Kluby por sus propias comisiones.
- Cada disputa de tarjeta cuesta MXN 150 aunque se gane; conviene responderlas con
  evidencia y vigilar la tasa de disputas.
- Una sola suscripción por centro implica que el prorrateo se cobra aparte al agregar
  una sucursal a mitad de mes (decisión 26) y que la Prueba solo se ofrece mientras el
  centro no paga otra sucursal (decisión 11).
- El soft delete de un centro (decisión 28) exige que las consultas filtren por
  `centers.deleted_at` en el mismo punto donde hoy se resuelve el centro del token.

## Alternativas consideradas

- **Plan a nivel centro**: más simple, pero contradice el cobro por sucursal que
  pide el negocio y obliga a renegociar al agregar sucursales.
- **Un cobro por sucursal**: más fácil de modelar, pero obliga al admin a pagar n
  veces y a pagar n comisiones fijas. Se prefiere un pago con n ítems.
- **Job recurrente propio contra tarjetas tokenizadas**: evita la comisión de Billing,
  pero obliga a construir reintentos, avisos y conciliación. Descartada.
- **Capturar la tarjeta en nuestro backend**: lleva a FitRoom a PCI SAQ D. Descartada.
- **Marcar los gimnasios legacy solo ocultándolos en UI**: se rompe con una llamada
  directa a la API. Descartada.

## Tickets de implementación

Epic en ClickUp: [Pasarela de pago — Upgrade Kluby Fit Plan](https://app.clickup.com/t/17tjnm330eu) (`17tjnm330eu`). Los 14
tickets son subtareas suyas; las dependencias están registradas también en ClickUp.
El ticket 3 (integración con Stripe) es el cuello de botella del backend.

| # | Ticket | Depende de |
| --- | --- | --- |
| 1 | [Pagos — Cuenta de Stripe y configuración del entorno](https://app.clickup.com/t/17tjnm39v0q) | — |
| 2 | [ST-017 — Modelo de datos de planes y cobros](https://app.clickup.com/t/17tjnm39v0r) | — |
| 3 | [ST-017 — Integración con Stripe: PaymentGateway, Customer y webhook](https://app.clickup.com/t/17tjnm39v0t) | 1, 2 |
| 4 | [ST-017 — Catálogo de precios configurable](https://app.clickup.com/t/17tjnm39v0u) | 2 |
| 5 | [ST-017 — Pago de Vitalicio por sucursal](https://app.clickup.com/t/17tjnm39v0v) | 3, 4 |
| 6 | [ST-017 — Kluby Pro: suscripción por centro con un ítem por sucursal](https://app.clickup.com/t/17tjnm39v0w) | 3, 4 |
| 7 | [ST-017 — Prueba gratuita de 1 mes con tarjeta](https://app.clickup.com/t/17tjnm39v0x) | 6 |
| 8 | [ST-017 — Políticas de cobro: gracia, sucursal sin plan, cancelación y reembolsos](https://app.clickup.com/t/17tjnm39v0y) | 6 |
| 9 | [ST-019 — Límite de dispositivos por sucursal (backend)](https://app.clickup.com/t/17tjnm39v0z) | 2 |
| 10 | [ST-018 — Componente Upgrade Kluby Fit Plan](https://app.clickup.com/t/17tjnm39v10) | 5 |
| 11 | [ST-018 — Prueba, Kluby Pro y prorrateo en el componente de pago](https://app.clickup.com/t/17tjnm39v11) | 7, 10 |
| 12 | [ST-019 — Vista de dispositivos y mensajes de límite](https://app.clickup.com/t/17tjnm39v12) | 9 |
| 13 | [Pagos — Ajustar «sin compromiso de pago» y alinear el nombre del plan](https://app.clickup.com/t/17tjnm39v13) | — |
| 14 | [ST-017 — Centro que no paga: soft delete a los 30 días (segunda tanda)](https://app.clickup.com/t/17tjnm39v14) | 2, 8 |

El ticket 14 se apoya en dos tickets que ya existían:
[17tjnm36rkw](https://app.clickup.com/t/17tjnm36rkw) (rechazar tokens de un centro desactivado) y
[17tjnm36rkx](https://app.clickup.com/t/17tjnm36rkx) (investigación de jobs programados).

## Preguntas abiertas

Sin definir y sin bloquear la primera entrega: P-24 (mantenimiento de Vitalicio), P-27
(versión fija de Vitalicio), P-28 (si una sucursal nueva puede operar antes de contratar)
y P-29 (cuándo se considera que un centro no paga). Quedan para una fase 2 los puntos
marcados así en P-22, P-25 y P-26. Resueltas: P-18 a P-23, P-25 y P-26. Ver
[preguntas y respuestas](../preguntas-y-respuestas.md).
