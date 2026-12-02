---
id: ST-015
tipo: story
titulo: Tabla branches y administración de sucursales del centro
grupo: Principal
estado: implementada
depende_de:
  - ST-001
  - ST-002
adrs:
  - ADR-0010
---

# ST-015 — Tabla `branches` y administración de sucursales del centro

**Grupo**: Principal · **Depende de**: ST-001, ST-002 · **ADRs**: [ADR-0010](../adr/ADR-0010-sucursales-contabilidad-aislada.md)

## Historia de usuario

**Como** centro con varias ubicaciones **quiero** registrar y administrar mis
sucursales **para** que cada una opere con su propio personal y caja.

## Criterios de aceptación

- [ ] Migración Flyway crea `branches`: `id` INT UNSIGNED auto-increment PK,
      `branch_uuid` BINARY(16) UNIQUE (identificador externo), `center_id`
      NOT NULL + FK + índice, `name`, `active`, timestamps (DDL en
      `schema-propuesta.sql`).
- [ ] Entidad `Branch` + `BranchRepository`; generación de `branch_uuid` v4.
- [ ] **Solo desactivación lógica**: `active = false`; no existe borrado físico
      (protege la contabilidad histórica — ADR-0010 regla 2).
- [ ] `users.branch_id INT NULL` + FK + índice (migración): obligatorio para
      `STAFF`/`REGISTRATION`/quiosco; **opcional para `ADMIN`** (decisión P-13: con
      sucursal queda acotado a ella, sin sucursal abarca el centro); NULL para
      `CENTER_ADMIN`/`SUPERADMIN`. Validación en `AuthService.signUp` (reglas por
      rol).
- [ ] Endpoints bajo `/api/branch` (dentro del centro del token):
      `GET` lista, `POST` crear, `PUT /{branchUuid}` editar nombre,
      `PATCH /{branchUuid}` activar/desactivar (no hay `DELETE`). Accesibles
      para `CENTER_ADMIN`; superadmin solo impersonando (`GET /search` también
      admite `SUPERADMIN`).
      > **Reconciliado con el código (2026-12-01)**: este criterio decía
      > `/api/v1/branches` con `DELETE`. El código usa `/api/branch`
      > (`BranchController`) y la desactivación es un `PATCH`.
- [ ] Vista de Sucursales en el módulo centro (visible para `CENTER_ADMIN`):
      tabla con nombre, UUID, usuarios asignados, activa; alta/edición y
      desactivación con confirmación. La edición incluye el **perfil de la
      sucursal** (`gym_profile`: nombre, teléfono, dirección, redes), que vive a
      nivel sucursal y NO se fusiona con `branches` (decisión P-10/N-04). Sección
      del menú de Configuración o página propia (decidir con el mockup).
- [ ] El alta de centro (ST-006) crea la **sucursal principal** y su usuario
      quiosco `CHECKIN_<slug>` ligado a ella (rol `REGISTRATION`).
- [ ] La migración one-shot (ST-014) crea la sucursal principal del centro
      histórico y liga a ella los usuarios operativos existentes.

## Notas técnicas

- Los usernames de quiosco deben seguir siendo únicos globalmente: derivar el
  slug del nombre del centro + sufijo de sucursal si hay varias
  (`CHECKIN_<centro>`, `CHECKIN_<centro>_<sucursal>`).
- No exponer `branches.id` en contratos: solo `branch_uuid` (igual que centros).
- La asignación de un usuario a sucursal se edita desde la vista de Usuarios
  del centro (selector de sucursal), disponible también para `ADMIN` (decisión
  P-13): un `ADMIN` puede quedar acotado a una sucursal o sin sucursal (ámbito
  centro); `CENTER_ADMIN` siempre sin sucursal.

## Estado de implementación (2026-12-01)

**Estado: implementada, con rutas distintas a las de los criterios.**

- Migración `V202403121705__create_branches_and_add_branch_id.sql`: `branches` con `id` BIGINT, `branch_uuid` BINARY(16) UNIQUE, `center_id` NOT NULL, `name`, `active`, timestamps y `UNIQUE (id, center_id)` para las FK compuestas.
- Clases: `entity/Branch`, `repository/BranchRepository`, `service/BranchService`, `controller/BranchController`, `service/BranchResolverService`.
- Rutas reales (`/api/branch`, no `/api/v1/branches`): `POST /api/branch` crear (`CENTER_ADMIN`), `GET /api/branch` listar (`CENTER_ADMIN`), `GET /api/branch/search` (`SUPERADMIN`, `CENTER_ADMIN`), `PUT /api/branch/{branchUuid}` editar y `PATCH /api/branch/{branchUuid}` activar/desactivar. **No hay `DELETE`**: la desactivación es un `PATCH` con `active`, y el servicio no deja desactivar la última sucursal activa del centro.
- Vista web: `gym-web/src/app/material-component/branch/` (ruta `branch`, solo `CENTER_ADMIN`). El logo por sucursal está en `controller/BranchLogoController`.
- Diferencia: `CenterService.create` no crea la sucursal principal ni el quiosco; el `CENTER_ADMIN` crea las sucursales después (ver ST-006).
- Por confirmar: que `gym_profile` se edite desde la vista de sucursales. `GymProfileController` sigue en `/api/branch/{branchUuid}/gym-profile` y la columna `gym_profile.branch_id` existe (V705).
- PRs gym#517, #519, #524, #529, #534.

Verificado contra `origin/Center-feature-branch` (`690aad89`, rama que despliega klubyfit). Las rutas son de `gym-api/src/main/java/com/fitroom/gym/`; las migraciones, de `gym-api/src/main/resources/db/migration/`.
