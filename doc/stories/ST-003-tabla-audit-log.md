---
id: ST-003
tipo: story
titulo: Tabla audit_log y servicio de auditoría
grupo: Principal
estado: implementada
depende_de:
  - ST-001
adrs:
  - ADR-0003
---

# ST-003 — Tabla `audit_log` y servicio de auditoría

**Grupo**: Principal · **Depende de**: ST-001 · **ADRs**: [ADR-0003](../adr/ADR-0003-roles-y-superadministracion.md)

## Historia de usuario

**Como** superadministrador **quiero** un registro de auditoría de acciones
sensibles (impersonación, gestión de centros y usuarios) **para** poder auditar quién
hizo qué, cuándo y en qué centro.

## Criterios de aceptación

- [ ] Migración Flyway crea `audit_log`: `id`, `actor_username`, `center_id`
      (nullable, **`BIGINT`** para coincidir con `centers.id` — decisión N-02;
      tipo confirmado en el código y reconciliado en ADR-0002),
      `action` (enum: `IMPERSONATION_START`, `IMPERSONATION_END`,
      `CENTER_CREATED`, `CENTER_DISABLED`, `USER_CREATED`, `USER_ROLE_CHANGED`,
      etc.), `target` (texto/JSON), `created_at`.
- [ ] Entidad `AuditLog` + `AuditLogRepository` + `AuditService.record(...)`.
- [ ] El servicio escribe con el usuario del `SecurityContextHolder` (mismo patrón
      que `WorkShiftService`).
- [ ] Impersonación registra entrada y salida (se conecta en ST-009).
- [ ] La vista de superadmin puede listar el log (endpoint paginado con filtros por
      centro, actor y acción).

## Notas técnicas

- No auditar todo el CRUD operativo: solo acciones de administración del sistema y
  sesiones impersonadas. El log operativo por centro ya existe de facto en las
  tablas `*_history`.
- Retención (decisión M-02): **sin purga en esta fase**; `audit_log` crece
  indefinidamente. Queda agendada una política de retención (p. ej. 24 meses) para
  una fase posterior.

## Estado de implementación (2026-12-01)

**Estado: implementada.**

- Migración `V202403121701__create_audit_log_table.sql`: `audit_log` con `actor_username`, `center_id` BIGINT NULL, `action` VARCHAR(50), `target` TEXT, `created_at`.
- Clases: `entity/AuditLog`, `entity/AuditAction`, `repository/AuditLogRepository`, `service/AuditLogService.record(...)`, eventos en `audit/` (`CenterAuditEvent`, `UserAuditEvent`, `ImpersonationAuditEvent`) y `controller/AuditLogController` (`GET /api/audit-log`, solo `SUPERADMIN`, con filtros).
- Acciones existentes: `IMPERSONATION_START`, `IMPERSONATION_END`, `CENTER_CREATED`, `CENTER_DISABLED`, `CENTER_ENABLED`, `USER_CREATED`, `USER_ENABLED`, `USER_DISABLED`. **No existe `USER_ROLE_CHANGED`** (ver ST-002).
- La vista web para listar el log no existe (ver ST-007).
- PR gym#388.

Verificado contra `origin/Center-feature-branch` (`690aad89`, rama que despliega klubyfit). Las rutas son de `gym-api/src/main/java/com/fitroom/gym/`; las migraciones, de `gym-api/src/main/resources/db/migration/`.
