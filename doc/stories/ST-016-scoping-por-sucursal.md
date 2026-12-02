---
id: ST-016
tipo: story
titulo: branch_id, contexto de sucursal y stock por sucursal
grupo: Principal
estado: parcial
depende_de:
  - ST-004
  - ST-010
  - ST-015
adrs:
  - ADR-0010
  - ADR-0004
---

# ST-016 — `branch_id`, contexto de sucursal y stock por sucursal

**Grupo**: Principal · **Depende de**: ST-004, ST-010, ST-015 · **ADRs**: [ADR-0010](../adr/ADR-0010-sucursales-contabilidad-aislada.md), [ADR-0004](../adr/ADR-0004-jwt-claim-de-centro.md)

## Historia de usuario

**Como** centro con sucursales **quiero** que cada peso cobrado y cada artículo
vendido quede registrado en la sucursal donde ocurrió **para** mantener la
contabilidad de cada sucursal exacta y separada, sin mezclas.

## Criterios de aceptación

- [ ] Migración Flyway: `branch_id INT UNSIGNED NOT NULL` + FK + índice en las
      tablas de ADR-0010 regla 3: `work_shifts`, `work_shifts_notes`,
      `debit_transactions`, `cancellations`, `sale`, `sales_details`,
      `purchase`, `inventory`, `check_in`, `check_out`, `invalid_check_ins`.
- [ ] Migración Flyway crea `branch_stock` (`id`, `branch_id`, `article_id`,
      `quantity`, UNIQUE `(branch_id, article_id)`) y traslada los saldos de
      `articles.stock` a la sucursal principal (en la migración de datos, ST-014).
- [ ] ~~Claims JWT: staff con sucursal lleva `branch_uuid` (además de
      `center_uuid`); el filtro lo expone como contexto igual que el centro
      (extensión de lo hecho en ST-010).~~
      > **Reconciliado con el código (2026-12-01)**: el JWT **no** lleva
      > `branch_uuid`. La sucursal de la operación viaja en la URL
      > `/api/branch/{branchUuid}/...` y `BranchResolverService` valida que
      > pertenezca al centro del usuario. El `branchUuid` asignado al usuario
      > se devuelve en el cuerpo del signin.
- [ ] Resolución del contexto de operación: staff/REGISTRATION siempre operan
      **su** sucursal (del token); `ADMIN` **acotado a sucursal** (con `branch_id`,
      decisión P-13) también opera solo la suya; `ADMIN`/`CENTER_ADMIN` **sin
      sucursal** eligen sucursal en la vista donde el registro la requiere
      (apertura de turno, check-in, venta). El backend valida que la sucursal
      pertenezca al centro y **rechaza** la operación si no se seleccionó ninguna
      (decisión N-10: no hay sucursal por defecto, para no contaminar la
      contabilidad).
- [ ] **Un solo turno abierto por sucursal**:
      `WorkShiftRepository.findOpenWorkShift` pasa a filtrar por
      `center_id + branch_id` (sustituye la variante por centro de ST-004).
- [ ] Ventas y salidas/entradas de inventario descuentan/suman en `branch_stock`
      de la sucursal de la operación; **`articles.stock` se elimina del dominio**
      (decisión N-08: `branch_stock` es la única fuente de verdad del inventario,
      no se conserva como cache).
- [ ] Check-in y ventas a socios: el socio sigue siendo del centro (cualquier
      sucursal lo atiende); el registro lleva la sucursal donde ocurrió.
- [ ] Reportes: corte de caja, ventas e inventario filtran por sucursal;
      `CENTER_ADMIN`/`ADMIN` pueden ver consolidado por centro y detalle por
      sucursal.
- [ ] Aprobación de turnos (ST-012) evalúa el horario/desfase de la sucursal
      del turno.
- [ ] Regresión con un solo centro/una sola sucursal: todo flujo actual opera
      igual apuntando a la sucursal principal.

## Notas técnicas

- Invariante contable: toda `debit_transaction` nace dentro de un
  `work_shift` con `branch_id` → la sucursal del dinero es inmutable. Las
  tablas de detalle (`sales_articles`, `purchase_details`,
  `checkin_subscription`, `checkin_courtesy`) heredan la sucursal del padre;
  no llevan columna propia.
- Mismo nivel de mitigación que el scoping de centro (ST-013): una query de
  caja/ventas/inventario sin filtro de sucursal es una mezcla contable —
  revisión + prueba de aislamiento por sucursal en los endpoints de dinero.
- Catálogos (`rates`, `membership_config`, `articles`) quedan a nivel centro;
  override de precios por sucursal = fase posterior (ADR-0010 regla 10).

## Estado de implementación (2026-12-01)

**Estado: parcial.** `branch_id` y el scoping por sucursal existen; faltan `branch_stock` y el claim de sucursal en el JWT.

- Hecho: `V202403121705` agrega `branch_id` con FK compuesta `(branch_id, center_id)` a `users`, `work_shifts`, `debit_transactions`, `check_in`, `invalid_check_ins`, `sale`, `purchase`, `inventory`, `gym_profile`, `members`, `subscriptions`, `courtesies`, `rates`, `articles` y `gym_config`, entre otras. La columna es `BIGINT` nullable, no `INT UNSIGNED NOT NULL`. `V202403121706` pasa la unicidad de socios a centro + sucursal.
- Hecho: la sucursal de la operación sale de la URL `/api/branch/{branchUuid}/...` y `BranchResolverService.resolveCallerBranch` comprueba que pertenezca al centro del usuario (404 si no). Los repositorios filtran por centro y sucursal.
- **No existe el claim `branch_uuid` en el JWT.** `TokenProvider` solo firma `username`, `user_role`, `center_uuid` e `impersonated_by`. El `branchUuid` del usuario solo viaja en la respuesta del signin y el frontend lo manda en la URL. El criterio de "claims JWT con `branch_uuid`" se reemplazó por "sucursal en la URL".
- **No existe `branch_stock`.** No hay tabla ni entidad. V705 puso `branch_id` en `articles` y `inventory` (conflicto abierto P-14, ver ADR-0010 regla 7). `articles.stock` sigue en el dominio.
- **Falta validar que el usuario pertenezca a la sucursal de la URL.** `BranchResolverService` solo comprueba el centro, y en los servicios revisados no se encontró otra comparación entre `user.branch` y la sucursal de la URL (la única es `ApproverService.validateApprover`). Un `ADMIN` o `STAFF` acotado a una sucursal podría pedir otra sucursal de su mismo centro. Corresponde al ticket ClickUp 17tjnm35an4 (prioridad alta). Por confirmar si algún PR abierto de gym lo corrige.
- "Un solo turno abierto por sucursal": el código usa `findOpenWorkShiftByResponsibleUser(username)` (un turno abierto por usuario), no por sucursal. Por confirmar si hay otra regla que lo impida.
- PRs gym#517, #519.

Verificado contra `origin/Center-feature-branch` (`690aad89`, rama que despliega klubyfit). Las rutas son de `gym-api/src/main/java/com/fitroom/gym/`; las migraciones, de `gym-api/src/main/resources/db/migration/`.
