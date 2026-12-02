---
id: ST-004
tipo: story
titulo: Agregar center_id al resto de las tablas
grupo: Principal
estado: implementada
depende_de:
  - ST-001
adrs:
  - ADR-0001
---

# ST-004 — Agregar `center_id` al resto de las tablas

**Grupo**: Principal · **Depende de**: ST-001 · **ADRs**: [ADR-0001](../adr/ADR-0001-arquitectura-multi-tenant.md)

## Historia de usuario

**Como** sistema multi-tenant **quiero** que toda fila de datos operativos pertenezca
a un centro **para** aislar la información de cada cliente.

## Criterios de aceptación

- [ ] Migración Flyway agrega `center_id INT NOT NULL` + FK + índice a las tablas del
      mapeo de ADR-0001 (excepto `users`, ya cubierto en ST-002, y los catálogos
      compartidos `states`, `cities`, `colonias`).
- [ ] `check_in`: se elimina el UNIQUE de `register_timestamp`
      (`CheckIn.java:38`, `schema.sql:207`) — colisionaría entre centros.
- [ ] `WorkShiftRepository.findOpenWorkShift()` pasa a `findOpenWorkShiftByCenterId(centerId)`
      (hoy asume un único turno abierto global — `WorkShiftRepository.java:66-67`).
- [ ] Entidades JPA actualizadas con relación `@ManyToOne` a `Center` (o campo
      `centerId` + columna).
- [ ] Los métodos de repositorio que hoy son globales aceptan el centro como filtro
      (la reescritura de llamadas es ST-013).
- [ ] Los jobs programados de `scheduler` (expiración de tarifas, suscripciones,
      cortesías) procesan filas de todos los centros sin romperse.

## Notas técnicas

- Estrategia para tablas de detalle/historial: heredar del padre
  (`check_out` → `check_in`, `subscription_history` → `subscriptions`) cuando el
  join ya es obligatorio; columna propia cuando se consulta directo. Decidir por
  tabla en la migración, documentado en la propia migración Flyway.
- `member_fingerprint_templates` y `member_status`: columna propia por conveniencia
  (se consultan en el check-in sin pasar por `members` a veces).
- Poblado de `center_id` en datos históricos lo hace el script de migración (ST-014);
  para desarrollo, la migración Flyway no necesita backfill (bases nuevas).

## Estado de implementación (2026-12-01)

**Estado: implementada, con `center_id` todavía nullable.**

- Migración `V202403121702__add_center_id_to_other_tables.sql`: `center_id` + FK en `members`, `member_fingerprint_templates`, `member_status`, `membership_config`, `rates`, `rate_allowed_methods`, `work_shifts`, `debit_transactions`, `member_membership`, `subscriptions`, `courtesies`, `check_in`, `invalid_check_ins`, `articles`, `inventory`, `sale`, `purchase` y `gym_config`. La columna es `BIGINT` **nullable**, no `NOT NULL` como dice el criterio: la migración lo deja así hasta el backfill de ST-014. Por confirmar si el migrador o una migración posterior la vuelve `NOT NULL` (no se encontró ninguna).
- El UNIQUE global de `check_in.register_timestamp` ya no existe: `V202403121692__allow_simultaneous_check_ins.sql` lo reemplazó por `(member_id, register_timestamp)`.
- `WorkShiftRepository.findOpenWorkShift()` ya no existe. Hoy hay `findOpenWorkShiftByResponsibleUser(username)` y consultas con `center.id` + `branch.id`.
- Los jobs de `scheduler/` (`RateScheduledService`, `SubscriptionScheduledService`, `CourtesyScheduledService`) siguen procesando filas de todos los centros con consultas globales (`findAllEnabledRates()`), sin iterar por centro.
- PRs gym#390, #393.

Verificado contra `origin/Center-feature-branch` (`690aad89`, rama que despliega klubyfit). Las rutas son de `gym-api/src/main/java/com/fitroom/gym/`; las migraciones, de `gym-api/src/main/resources/db/migration/`.
