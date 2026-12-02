---
id: ST-006
tipo: story
titulo: API de superadministración de centros
grupo: Superadmin
estado: implementada
depende_de:
  - ST-001
  - ST-002
  - ST-003
  - ST-005
adrs:
  - ADR-0002
  - ADR-0003
---

# ST-006 — API de superadministración de centros

**Grupo**: Superadmin · **Depende de**: ST-001, ST-002, ST-003, ST-005 · **ADRs**: [ADR-0002](../adr/ADR-0002-identificacion-de-centros.md), [ADR-0003](../adr/ADR-0003-roles-y-superadministracion.md)

## Historia de usuario

**Como** superadministrador **quiero** crear, listar, editar y desactivar centros
desde la API **para** dar de alta nuevos clientes FitRoom sin tocar la base de datos.

## Criterios de aceptación

- [ ] Endpoints bajo `/api/center` (antes `/api/v1/centers`) accesibles solo con rol `SUPERADMIN`
      (rechaza cualquier token con `center_uuid`, es decir, usuarios de centro).
- [ ] `POST /centers`: crea centro (nombre, datos de perfil) + obligatoriamente,
      en la misma transacción: la **sucursal principal** del centro (ADR-0010,
      ST-015); el usuario `CENTER_ADMIN` inicial (username = correo validado,
      nombre, password — decisión P-01); el **usuario quiosco** de la sucursal
      principal (rol `REGISTRATION`, username único global derivado del nombre
      del centro, p. ej. `CHECKIN_<slug>`, exento de formato correo — decisión
      P-04). Genera `center_uuid` v4 (+ `branch_uuid` de la sucursal); inserta
      socios semilla ("Público en General", "Visita"), `gym_config` inicial del
      centro y `gym_profile` inicial de la sucursal principal (con el nombre del
      centro como nombre base de la sucursal); registra `CENTER_CREATED` en
      `audit_log`. **Sin asignación de plan** (planes diferidos — ADR-0009).
- [ ] `GET /centers`: lista paginada con búsqueda por nombre, filtro por `active`;
      incluye conteos útiles (socios, usuarios) **calculados en vivo**
      (subquery/count por request — decisión N-07; si escala a cientos de centros,
      migrar a columnas materializadas o vista).
- [ ] `PUT /centers/{center_uuid}`: **solo** nombre y datos del centro
      (decisión P-10/N-04). El perfil de cada sucursal (`gym_profile`, ligado a
      `branch_id`) se edita desde la vista de Sucursales (ST-015); `gym_profile`
      NO se fusiona con `branches`. Deuda temporal permitida: mientras ST-015 no
      exista, el `PUT` de centro puede tocar el `gym_profile` de la sucursal
      principal, a retirar cuando llegue ST-015.
- [ ] `DELETE /centers/{center_uuid}`: desactivación lógica (`active = false`);
      el borrado físico es asíncrono/manual fuera de esta fase.
- [ ] Al desactivar: los tokens de usuarios del centro dejan de funcionar en el
      siguiente request (el filtro valida que el centro siga activo).

## Notas técnicas

- La creación de centro reutiliza la lógica de `AuthService.signUp`
  (`AuthController.java:43-47`) para el usuario admin, pero como `CENTER_ADMIN`
  ligado al nuevo centro.
- Los socios semilla (`schema.sql:541-547`) se convierten en plantillas del
  servicio de creación.
- El JWT del superadmin no lleva `center_uuid` (ST-010); este endpoint no
  requiere impersonación.

## Estado de implementación (2026-12-01)

**Estado: implementada, con un alcance menor que el descrito.**

- `controller/CenterController` en `/api/center` (no `/api/v1/centers`), todo con `hasAuthority(SUPERADMIN)`: `POST` crear, `GET` listar, `GET /search`, `PUT /{centerUuid}` editar, `PATCH /{centerUuid}` activar/desactivar y `POST /{centerUuid}/impersonate`. La desactivación es un `PATCH` con `active`, no un `DELETE`.
- `CenterService.create` crea el centro y su primer `CENTER_ADMIN`, y registra `CENTER_CREATED`. **No crea la sucursal principal, el usuario quiosco, los socios semilla, `gym_config` ni `gym_profile`**: eso lo hace `BranchService.createBranch` cuando el `CENTER_ADMIN` da de alta cada sucursal (`createInitialGymConfig`, `createInternalMembers`). El usuario quiosco se crea aparte con `POST /api/v1/auth/signup`.
- El listado incluye conteo de socios (`memberRepository.countByCenter_Id`) y usuarios.
- El criterio "al desactivar, los tokens del centro dejan de funcionar en el siguiente request" **no se pudo confirmar**: `SecurityFilter` no revisa `centers.active` y no se encontró otra comprobación. Por confirmar.
- PRs gym#399, #402, #404, #407, #421, #433.

Verificado contra `origin/Center-feature-branch` (`690aad89`, rama que despliega klubyfit). Las rutas son de `gym-api/src/main/java/com/fitroom/gym/`; las migraciones, de `gym-api/src/main/resources/db/migration/`.
