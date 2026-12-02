---
id: ST-014
tipo: story
titulo: Script de migración de datos a multi-tenant
grupo: Migración
estado: reemplazada
depende_de:
  - ST-001
  - ST-002
  - ST-003
  - ST-004
  - ST-005
  - ST-013
adrs:
  - ADR-0007
---

# ST-014 — Script de migración de datos a multi-tenant

**Grupo**: Migración · **Depende de**: ST-001, ST-002, ST-003, ST-004, ST-005, ST-013 · **ADRs**: [ADR-0007](../adr/ADR-0007-migracion-de-datos.md)

## Historia de usuario

**Como** operador **quiero** un script one-shot que convierta la base actual del
gym en la base multi-tenant (un centro con todos los datos) **para** poner en
producción la versión SaaS sin perder datos.

## Criterios de aceptación

- [ ] Script Python one-shot que corre sobre un **backup restaurado** de la base
      actual (nunca sobre la base productiva original).
- [ ] Pasos: (1) verificar esquema con `center_id`/`branch_id` aplicado
      (migraciones de ST-001…ST-005, ST-015, ST-016); (2) crear el centro
      (nombre desde `gym_profile` original, `center_uuid` v4) y su **sucursal
      "Principal"** (`branch_uuid` v4, ADR-0010); (3) ligar `gym_profile` →
      `branch_id` de la sucursal principal (nombre, teléfono y dirección de la
      ubicación física original); `gym_config` → `center_id` del centro; (4)
      asignar `center_id` a todas las tablas del mapeo ADR-0001 y `branch_id` =
      sucursal Principal a las tablas de dinero/operación (ADR-0010 regla 3) y a
      usuarios operativos (`STAFF`/`REGISTRATION`, incl. `CHECKIN_GYM`); mover
      saldos de `articles.stock` a `branch_stock` de la Principal; (5) insertar
      socios semilla ("Público en General" `'1111111111'`, "Visita" `'WALK_IN'`)
      ligados al centro y re-point sus referencias; (6) ligar usuarios
      no-superadmin al centro y crear el `CENTER_ADMIN` si no existe.
- [ ] Imprime conteos por tabla antes y después para verificación manual.
- [ ] Si falla: NO hay reanudación ni checkpoints — se restaura el backup y se
      reintenta desde cero (decisión registrada).
- [ ] Sin pruebas automatizadas: la verificación es manual con los conteos y un
      smoke de la app (login, check-in, apertura de turno).
- [ ] Al terminar, la base migrada levanta la app con un centro funcional
      (estado, configuraciones `gym_config` del centro y perfil `gym_profile`
      de la sucursal principal).

## Notas técnicas

- Las llaves UNIQUE de `members` se vuelven compuestas `(center_id, cell_phone)` /
  `(center_id, email)`: con un solo centro la migración no choca con datos
  históricos.
- El script es un utilitario fuera del classpath de Flyway (Flyway solo corre las
  migraciones de esquema; el poblado es del script, como decidió el plan).
- Orden de entidades según ADR-0001: `centers` → `branches` (sucursal principal)
  → `users` → `gym_config` (→ `center_id`) / `gym_profile` (→ `branch_id` de
  la sucursal principal) → `members`/`member_status`/`member_fingerprint_templates`
  → `rates` y artículos → turnos → débitos → suscripciones/cortesías →
  check-in/out → ventas/compras → historiales y tablas de relación.
- El `SUPERADMIN` inicial **no** lo crea este script: lo crea
  `DefaultAdminInitializer` con credenciales por env al arrancar la app migrada
  (decisión P-03, ST-002). El script sí liga `CHECKIN_GYM` y el admin existente al
  centro migrado.

## Estado de implementación (2026-12-01)

**Estado: reemplazada.** Ya no se hace como script one-shot sobre la instalación existente.

- [ADR-0013](../adr/ADR-0013-instancia-saas-nueva-en-lugar-de-conversion-en-sitio.md) (instancia SaaS nueva) y [ADR-0015](../adr/ADR-0015-migrador-desde-dump-congelado-restaurable-y-verificado.md) (migrador desde dump congelado) sustituyen a ADR-0007.
- Implementada como `gym-migrator/` (Python). PRs gym#531 (prototipo), #547 y #549 (validación e2e por API y reporte HTML), #575 (importar un gimnasio nuevo sobre el dump vivo, con hallazgos en el reporte). Fit Room ya está migrado a klubyfit con esta herramienta; Fussion se importó en prueba.
- Los criterios de abajo describen el diseño original y quedan como histórico.

Verificado contra `origin/Center-feature-branch` (`690aad89`, rama que despliega klubyfit). Las rutas son de `gym-api/src/main/java/com/fitroom/gym/`; las migraciones, de `gym-api/src/main/resources/db/migration/`.
