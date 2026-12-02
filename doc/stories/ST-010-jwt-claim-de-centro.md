---
id: ST-010
tipo: story
titulo: JWT con claim de centro
grupo: Adaptación
estado: implementada
depende_de:
  - ST-001
  - ST-002
adrs:
  - ADR-0004
---

# ST-010 — JWT con claim de centro

**Grupo**: Adaptación · **Depende de**: ST-001, ST-002 · **ADRs**: [ADR-0004](../adr/ADR-0004-jwt-claim-de-centro.md)

## Historia de usuario

**Como** backend **quiero** recibir el centro del usuario en el JWT (no en la
petición) **para** que el scoping multi-tenant tenga una única fuente de verdad no
manipulable por el frontend.

## Criterios de aceptación

- [ ] `TokenProvider` agrega claims `center_uuid`, `branch_uuid` (solo si el
      usuario está asignado a una sucursal — ADR-0010; incluye `ADMIN` con
      sucursal, decisión P-13; NULL para `CENTER_ADMIN`/`SUPERADMIN` y para
      `ADMIN` sin sucursal) y `user_role` al token al hacer signin; los toma de
      `User` (hoy solo firma `username` como subject y `CLAIM_NAME "username"`).
      > **Reconciliado con el código (2026-12-01)**: `TokenProvider` firma
      > `center_uuid` y `user_role`, pero **no** `branch_uuid`. La sucursal viaja
      > en la URL (ver ST-016).
- [ ] Token de superadmin: sin `center_uuid` (o `center_uuid: null`) y rol
      `SUPERADMIN`.
- [ ] El filtro de autenticación (el que hoy valida el JWT en cada request)
      extrae `center_uuid` + `branch_uuid` + `user_role` y los expone al resto
      de la app (context o detalles de autenticación) para que los servicios
      hagan scoping por centro y sucursal (ST-016).
- [ ] El frontend NO envía el UUID en headers/cuerpos: los servicios existentes
      (`auth.service.ts`, header Bearer manual) no cambian su contrato.
- [ ] El signin (`/api/v1/auth/signin`, `AuthController.java:64-87`) sigue
      devolviendo `accessToken`, `username`, `userRole` (agregar `centerUuid` y
      `centerName` para la UI si conviene).
- [ ] La expiración sigue en 4h (`plusHours(4)` en `TokenProvider`).
- [ ] **Secreto JWT desde configuración** (decisión N-09, seguridad — ya NO
      opcional): eliminar el fallback de secreto hardcodeado de `TokenProvider`;
      el secreto se lee de variable de entorno/configuración y la app falla al
      arrancar si no está definido.

## Notas técnicas

- La extracción del claim vive en el filtro/security config (clase a localizar en
  `gym-api` — aún no revisada; es el componente que valida el Bearer antes de
  llegar al controller).
- `TokenProvider` tiene un fallback de secreto hardcodeado: moverlo a
  configuración **es criterio de aceptación de esta story** (decisión N-09), ya
  no una mejora diferible.

## Estado de implementación (2026-12-01)

**Estado: implementada, sin el claim `branch_uuid`.**

- `service/TokenProvider` agrega los claims `username`, `user_role`, `center_uuid` (nulo para superadmin) e `impersonated_by` en impersonación. El secreto sale de `${JWT_SECRET}` (`application.yml`, sin fallback) y la expiración de `JWT_EXPIRATION_MINUTES` (por defecto 240).
- `config/SecurityFilter` extrae el centro y lo expone en `TokenClaims` / `ImpersonationDetails`.
- **El token no lleva `branch_uuid`**, a diferencia de lo que pedía este criterio. La sucursal se resuelve por la URL (ver ST-016). El signin (`/api/v1/auth/signin`) devuelve `accessToken`, `username`, `userRole`, `firstName`, `lastName`, `centerUuid`, `centerName` y, si el usuario tiene sucursal, `branchUuid` y `branchName` en el cuerpo de la respuesta.
- PR gym#459.

Verificado contra `origin/Center-feature-branch` (`690aad89`, rama que despliega klubyfit). Las rutas son de `gym-api/src/main/java/com/fitroom/gym/`; las migraciones, de `gym-api/src/main/resources/db/migration/`.
