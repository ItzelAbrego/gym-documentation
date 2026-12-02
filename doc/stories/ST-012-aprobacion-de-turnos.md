---
id: ST-012
tipo: story
titulo: Aprobación de turnos fuera de horario de instalaciones
grupo: Adaptación
estado: pendiente
depende_de:
  - ST-002
  - ST-013
adrs:
  - ADR-0006
---

# ST-012 — Aprobación de turnos fuera de horario de instalaciones

**Grupo**: Adaptación · **Depende de**: ST-002, ST-013 · **ADRs**: [ADR-0006](../adr/ADR-0006-aprobacion-de-turnos-fuera-de-instalaciones.md)

## Historia de usuario

**Como** administrador de centro **quiero** recibir solicitudes de aprobación
cuando un responsable abre o cierra turno fuera del horario del gym **para**
controlar las excepciones sin bloquear la operación.

## Criterios de aceptación

- [ ] Nueva configuración `OPERATING_HOURS` **por centro**: día(s) y horario de
      atención + desfase tolerado en minutos (threshold). La hora se evalúa con la
      **zona horaria configurada por cada centro**, no la del servidor (decisión
      M-04). Como `gym_config(name, type, is_enabled)` no basta para guardar
      horario + desfase, usar una **estructura propia por centro** (tabla de
      horario por centro, o columna `value`/JSON — decisión M-05; formato exacto
      a definir al implementar).
- [ ] Al cerrar turno fuera de horario + desfase (`WorkShiftService`
      `closeWorkShift`, hoy exige revisor con `UserRole.ADMIN` en
      `WorkShiftService.java:89-91`): el turno queda en estado
      `CLOSED_PENDING_APPROVAL` y se genera solicitud pendiente.
- [ ] Análogo al abrir fuera de horario: `OPEN_PENDING_APPROVAL`.
- [ ] Los turnos pendientes NO bloquean: check-ins, ventas y débitos siguen
      operando (decisión C-01: sin regla dura de 8h, todo pasa por aprobación).
      ⚠️ Corregir la **regla 4 de ADR-0006** (que dice "no se registran
      transacciones nuevas"), que contradice este criterio.
- [ ] Cola de aprobaciones visible para `CENTER_ADMIN` y `ADMIN`: aprobar o
      rechazar; al aprobar el turno pasa a cerrado/abierto definitivo y se
      asigna `closing_reviewer_admin_user`/`opening_reviewer_admin_user`
      (`schema.sql:128-137`) al aprobador.
- [ ] Si no se aprueba a tiempo, la operación continúa; el pendiente queda como
      registro para reporte (se decide notificación fuera de esta fase).

## Notas técnicas

- Reutiliza el patrón existente de aprobación por revisor
  (`opening_reviewer_admin_user`/`closing_reviewer_admin_user` en `WorkShift`) y
  el precedente de `debit_transactions.admin_user_cancellation_approval`
  (`schema.sql:150-164`).
- `getWorkShiftsByFilters` (`WorkShiftService`) distingue por rol; agregar el
  estado pendiente a los filtros y la cola.
- El centro del turno viene del token (ST-010/ST-013); la comparación con
  `OPERATING_HOURS` es por centro.

## Estado de implementación (2026-12-01)

**Estado: pendiente.** No hay código de esta story.

- No existe `OPERATING_HOURS` ni estados `OPEN_PENDING_APPROVAL` / `CLOSED_PENDING_APPROVAL` en `gym-api/src/main` (búsqueda sin resultados).
- Lo que sí existe es otra cosa: `controller/ApproverController` (`/api/branch/{branchUuid}/approvers`) lista los aprobadores de la sucursal y `WorkShiftService` sigue exigiendo un revisor con rol `ADMIN` al cerrar el turno. No hay cola de aprobaciones ni horario por centro.

Verificado contra `origin/Center-feature-branch` (`690aad89`, rama que despliega klubyfit). Las rutas son de `gym-api/src/main/java/com/fitroom/gym/`; las migraciones, de `gym-api/src/main/resources/db/migration/`.
