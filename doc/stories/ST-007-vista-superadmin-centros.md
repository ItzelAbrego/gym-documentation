---
id: ST-007
tipo: story
titulo: Vista superadmin de centros
grupo: Superadmin
estado: parcial
depende_de:
  - ST-006
  - ST-011
adrs:
  - ADR-0003
---

# ST-007 — Vista superadmin: Centros

**Grupo**: Superadmin · **Depende de**: ST-006, ST-011 · **ADRs**: [ADR-0003](../adr/ADR-0003-roles-y-superadministracion.md)

## Historia de usuario

**Como** superadministrador **quiero** una vista de Centros con tabla CRUD
**para** administrar los clientes del sistema desde el navegador.

## Criterios de aceptación

- [ ] Nueva ruta/route accesible solo con `userRole === 'SUPERADMIN'` (guard
      actualizado en ST-011).
- [ ] Tabla de centros (Angular Material, mismo patrón que las vistas existentes
      de `gym-web`): nombre, UUID (corto/copiado), activo, socios, usuarios,
      fecha de alta.
- [ ] Alta de centro: formulario con datos del centro + datos del `CENTER_ADMIN`
      inicial (username, nombre, password) — llama a `POST /api/center`.
- [ ] Edición de centro (nombre/perfil) y desactivación con confirmación
      (Material dialog, mismo patrón que desactivar usuario).
- [ ] Acción "Entrar al centro": en esta story queda como **botón
      placeholder/deshabilitado**; la lógica de impersonación (emisión de token,
      banner, auditoría) se implementa en **ST-009** (decisión N-06). No
      duplicar aquí.
- [ ] Sección de auditoría: se extrae a una **vista propia** "ST-007 — Vista
      auditoría (`audit_log`)" (decisión N-05): tabla paginada de `audit_log` con
      filtros (centro, actor, acción). Depende de ST-003.

## Notas técnicas

- Agregar el page al listado `MENUITEMS` de `shared/menu-items/menu-items.ts` y
  mapearlo en `app.routing.ts`; hoy el menú solo contempla roles ADMIN/USER/
  REGISTRATION.
- Reutilizar el componente de tabla paginada existente de la app (p. ej. el de
  la vista `user`) para consistencia visual.

## Estado de implementación (2026-12-01)

**Estado: parcial.** Falta la vista de auditoría.

- Implementado: módulo `gym-web/src/app/superadmin/centers/` (`centers.component.ts`, `create-center-modal`), `services/centers.service.ts`, ruta `centers` solo para `SUPERADMIN` (`auth/route-access.ts`, `guards/superadmin.guard.ts`). El alta pide los datos del centro y de su `CENTER_ADMIN`.
- La acción "Entrar al centro" ya no es un placeholder: la implementó ST-009.
- **Falta** la vista web de `audit_log`. El endpoint `GET /api/audit-log` existe (ver ST-003), pero no hay componente ni servicio de `gym-web` que lo consuma.
- PR gym#417.

Verificado contra `origin/Center-feature-branch` (`690aad89`, rama que despliega klubyfit). Las rutas son de `gym-api/src/main/java/com/fitroom/gym/`; las migraciones, de `gym-api/src/main/resources/db/migration/`.
