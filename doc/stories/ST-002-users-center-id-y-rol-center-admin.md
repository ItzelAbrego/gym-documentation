---
id: ST-002
tipo: story
titulo: users.center_id nullable y rol CENTER_ADMIN
grupo: Principal
estado: implementada
depende_de:
  - ST-001
adrs:
  - ADR-0003
---

# ST-002 — `users.center_id` nullable y rol `CENTER_ADMIN`

**Grupo**: Principal · **Depende de**: ST-001 · **ADRs**: [ADR-0003](../adr/ADR-0003-roles-y-superadministracion.md)

## Historia de usuario

**Como** operador del sistema **quiero** que cada usuario pertenezca a 0 o 1 centros
y existan los roles de superadministrador y administrador de centro **para** separar
la administración del sistema de la operación de cada centro.

## Criterios de aceptación

- [ ] Migración Flyway: `users.center_id INT NULL` + FK a `centers` + índice.
- [ ] Migración Flyway: `users.branch_id INT NULL` + FK a `branches` + índice
      (decisión P-13; detalle en ST-015). Obligatorio para `STAFF`/`REGISTRATION`/
      quiosco; **opcional para `ADMIN`** (si lleva sucursal queda acotado a ella,
      si es NULL abarca el centro); NULL para `CENTER_ADMIN`/`SUPERADMIN`.
- [ ] `UserRole` agrega `SUPERADMIN` y `CENTER_ADMIN` **y renombra `USER` →
      `STAFF`** (`entity/UserRole.java`), con migración de datos
      (`UPDATE users SET user_role = 'STAFF' WHERE user_role = 'USER'`) — decisión P-06.
- [ ] **Migración de roles**: los `ADMIN` existentes se **promueven a
      `CENTER_ADMIN`** (`V202403121704__replace_admin_to_center_admin.sql`) —
      correcto e intencional (decisión N-01/P-12): el `ADMIN` del sistema
      mono-gimnasio era el administrador del gym, que en SaaS es el administrador de
      su centro. `ADMIN` permanece en el enum como rol operativo para usuarios
      creados tras la migración. Sin centros productivos aún, no afecta datos reales.
- [ ] `User.getAuthorities()` actualizado: `SUPERADMIN` → todo;
      `CENTER_ADMIN` → `ADMIN`+`STAFF`+`REGISTRATION` (jerarquía de ADR-0003).
- [ ] Entidad `User` con relación a `Center` (nullable).
- [ ] `username` validado como formato de correo electrónico en backend al crear
      usuarios por UI/API (decisión P-01). Exentos: usuarios internos del sistema
      (`CHECKIN_GYM`, quioscos `CHECKIN_<centro>`, admin inicial).
- [ ] `AuthService.signUp` valida: solo superadmin crea superadmins; un
      `CENTER_ADMIN` crea usuarios solo de su centro.
- [ ] **Protección de `CENTER_ADMIN`** (decisión P-05): ni un `ADMIN` ni otro
      `CENTER_ADMIN` del mismo centro pueden editar/desactivar/degradar a un
      `CENTER_ADMIN`; otorgar o quitar ese rol **solo lo hace el superadmin** y
      queda en `audit_log` (`USER_ROLE_CHANGED`). Los superadmins no se editan ni
      desactivan entre sí.
- [ ] El usuario `CHECKIN_GYM` y el admin inicial creado al arrancar quedan ligados
      al centro de la instalación (inicialización actualizada).
- [ ] `DefaultAdminInitializer` crea el primer `SUPERADMIN` al arrancar con
      credenciales por variables de entorno (decisión P-03; mismo mecanismo del
      admin actual con `DEFAULT_ADMIN_PASSWORD_HASH`).
- [ ] Ningún endpoint existente rompe: los usuarios sin centro son superadmin, los
      demás llevan su centro.

## Notas técnicas

- `User.getAuthorities()` hoy hereda authorities: `ADMIN` incluye `USER` y
  `REGISTRATION` (`User.java:53-65`) — extender la misma mecánica (con `STAFF`).
- El endpoint `/api/v1/auth/signup` (POST) es quien crea usuarios
  (`AuthController.java:43-47`); agregar la regla de centro/rol ahí y en
  `AuthService`.

## Estado de implementación (2026-12-01)

**Estado: implementada, con tres diferencias respecto a los criterios.**

- Migraciones: `V202403121700__add_center_id_to_users_table.sql` (`users.center_id` BIGINT NULL + FK), `V202403121676__rename_user_role_to_staff.sql` (`USER` → `STAFF`), `V202403121704__replace_admin_to_center_admin.sql` (los `ADMIN` existentes pasan a `CENTER_ADMIN`; el criterio de arriba cita `V202403121694`, el número real es 1704), `V202403121705` (`users.branch_id`), `V202403121708__add_user_names.sql`.
- `entity/UserRole`: `SUPERADMIN`, `CENTER_ADMIN`, `ADMIN`, `STAFF`, `REGISTRATION`. Jerarquía de authorities en `User.authoritiesFor`: `CENTER_ADMIN` incluye `ADMIN`, `STAFF` y `REGISTRATION`; `ADMIN` incluye `STAFF` y `REGISTRATION`; `SUPERADMIN` solo se tiene a sí mismo.
- `config/DefaultAdminInitializer` crea el primer `SUPERADMIN` al arrancar. `service/AuthService.signUp` exige que solo un superadmin cree `SUPERADMIN` y `CENTER_ADMIN`, y valida centro y sucursal por rol. El `username` se valida como correo (`model/SignUpDto`).
- Diferencia 1: `signUp` exige sucursal también al `ADMIN` (junto con `STAFF` y `REGISTRATION`). El criterio sobre `branch_id` opcional para `ADMIN` (decisión P-13) **no se cumple en el código**.
- Diferencia 2: no existe la acción `USER_ROLE_CHANGED`. `AuditAction` tiene `USER_CREATED`, `USER_ENABLED` y `USER_DISABLED`. Por confirmar si hay un endpoint de cambio de rol; no se encontró.
- Diferencia 3: `V202403121707__remove_global_checkin_gym_seed.sql` elimina el usuario global `CHECKIN_GYM` mientras sea el seed sin tocar. Los quioscos se crean por sucursal con `POST /api/v1/auth/signup` (rol `REGISTRATION`).
- PRs gym#387 y #437, #442, #446, #452 (aislamiento del rol superadmin).

Verificado contra `origin/Center-feature-branch` (`690aad89`, rama que despliega klubyfit). Las rutas son de `gym-api/src/main/java/com/fitroom/gym/`; las migraciones, de `gym-api/src/main/resources/db/migration/`.
