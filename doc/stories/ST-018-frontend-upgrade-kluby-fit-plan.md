---
id: ST-018
tipo: story
titulo: Componente Upgrade Kluby Fit Plan en el frontend
grupo: Planes
estado: pendiente
depende_de:
  - ST-017
adrs:
  - ADR-0016
---

# ST-018 — Componente Upgrade Kluby Fit Plan en el frontend

**Grupo**: Planes · **Depende de**: ST-017 · **ADRs**: [ADR-0016](../adr/ADR-0016-cobro-de-planes-kluby-fit-por-sucursal.md)

## Historia de usuario

**Como** `CENTER_ADMIN` **quiero** elegir un plan, marcar las sucursales a las que
aplica y pagar desde un solo componente **para** contratar sin salir de la vista de
planes.

## Criterios de aceptación

- [ ] En la vista de planes, elegir **Kluby Pro** o **Vitalicio** abre el componente
      *Upgrade Kluby Fit Plan*.
- [ ] **Bloque 1, selección de sucursales**: lista con checkbox por sucursal, precio
      por sucursal según el plan elegido y contador "n sucursales seleccionadas".
      Las sucursales con plan activo aparecen deshabilitadas como "ya activas".
      Las sucursales exentas (`billing_exempt`) no aparecen como seleccionables.
- [ ] **Bloque 2, detalles del pago**: número de tarjeta (formato y Luhn),
      vencimiento MM/YY (no vencida), CVV (3–4 dígitos) y nombre del titular. Los
      datos se capturan con Stripe Elements; el frontend envía al backend solo el
      `PaymentMethod` id, nunca los datos de la tarjeta.
- [ ] Indicador de procesamiento mientras se hace el cargo; el botón no permite un
      segundo clic.
- [ ] **Bloque 3, resumen**: plan, número de sucursales, precio × n = subtotal,
      total. El precio ya incluye IVA (confirmado en P-20); se muestra el desglose de IVA
      como dato informativo.
- [ ] **Confirmar pago** está deshabilitado hasta que la tarjeta sea válida y haya al
      menos 1 sucursal seleccionada.
- [ ] El total mostrado es informativo; el backend recalcula (ST-017).
- [ ] El `POST` envía una `Idempotency-Key` generada al abrir el componente.
- [ ] Estados de salida: éxito (las sucursales pasan a "activas"), rechazo de la
      tarjeta con el motivo, y error de red sin duplicar el cobro.
- [ ] Solo visible para `CENTER_ADMIN`.
- [ ] Si el banco pide 3D Secure, el componente abre el desafío y espera el resultado.
- [ ] El plan **Prueba** (Free en el ticket) **pide tarjeta desde el inicio**: muestra
      el registro de tarjeta sin resumen de cobro y avisa que al terminar el mes se
      cobra Kluby Pro ($500 MXN por sucursal). La tarjeta se confirma con el
      `client_secret` del `pending_setup_intent` que devuelve el backend
      (`confirmCardSetup`).
- [ ] La Prueba solo aparece si el centro no la ha usado y no paga ninguna sucursal.
- [ ] Contratar otra sucursal durante la Prueba muestra, antes de confirmar, un aviso
      de que la Prueba se cerrará y se cobrarán ambas sucursales en ese momento (P-22).
- [ ] Al agregar una sucursal a mitad de mes, el resumen muestra el monto
      proporcional que se cobra ahora y la fecha común de cobro del centro (P-21).
- [ ] Los precios que muestra el componente salen del backend (catálogo de precios),
      no están escritos en el frontend.
- [ ] El personal de una sucursal sin plan vigente ve, al intentar entrar, un mensaje
      de que la sucursal no tiene plan y debe contactar al administrador del centro.
      El `CENTER_ADMIN` ve un aviso y entra directamente al componente de pago.

## Notas técnicas

- Ubicar el componente junto a la vista de sucursales
  (`gym-web/src/app/material-component/branch/`) o en una carpeta propia de planes;
  decidir con el mockup.
- La lista de sucursales sale de `GET /api/branch` (ST-015).
- Textos de error de Stripe: mostrar un mensaje genérico en español y no el mensaje
  crudo del proveedor.
- La llave pública (`pk_`) de Stripe va en la configuración del entorno; la secreta
  nunca llega al frontend.
