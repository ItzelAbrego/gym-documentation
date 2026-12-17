# Documentación de arquitectura — FitRoom SaaS

Este folder contiene la arquitectura decisional (ADRs) y las stories para convertir
FitRoom de un sistema monocentro a un **SaaS multi-tenant** (múltiples centros de gym
operando sobre el mismo backend y base de datos).

Plan de origen: `gym-documentation/Implementación de SaaS-20260918193711.md`.
Esquema de referencia: `gym-documentation/schema.sql` (esquema consolidado actual).

## Para el cliente

- [Propuesta ejecutiva](propuesta-cliente.md) — qué se propone, qué cambia y qué no,
  decisiones tomadas, preguntas que necesitan su respuesta y plan por fases.
  **Este es el documento de lectura principal para el visto bueno.**
- [Esquema propuesto](schema-propuesta.sql) — base de datos resultante consolidada y
  anotada (`[NUEVO]`/`[CAMBIO]`/`[PROVISIONAL]`). Anexo técnico de la propuesta.

## Diagramas

[Diagramas de componentes y flujos](diagramas.md) — arquitectura general, login/JWT
con claim de centro, impersonación, aprobación de turnos, migración one-shot y cobro
de planes Kluby Fit.

## Preguntas abiertas

[Preguntas y respuestas](preguntas-y-respuestas.md) — dudas vivas sobre el plan:
contradicciones detectadas entre doc base/ADRs/stories y huecos por cerrar antes
de implementar.

## Glosario

[Glosario](glossary.md) — vocabulario acordado del proyecto. Registra el significado
que el equipo acordó en conversación, no el del diccionario, y nombra el término
confundible más cercano de cada entrada.

## Índice de ADRs

| ADR | Título | Estado |
| --- | --- | --- |
| [ADR-0001](adr/ADR-0001-arquitectura-multi-tenant.md) | Multi-tenancy con esquema compartido y columna discriminatoria `center_id` | Aceptada |
| [ADR-0002](adr/ADR-0002-identificacion-de-centros.md) | Identidad de centros: id numérico + UUID externo | Aceptada |
| [ADR-0003](adr/ADR-0003-roles-y-superadministracion.md) | Roles, superadministración e impersonación con auditoría | Aceptada |
| [ADR-0004](adr/ADR-0004-jwt-claim-de-centro.md) | JWT con claim de centro; el cliente no envía el centro | Aceptada |
| [ADR-0005](adr/ADR-0005-unicidad-de-socios-por-centro.md) | Unicidad de teléfonos y correos de socios por centro | Aceptada — **reconciliada por V706**: la unicidad es por centro **+ sucursal** |
| [ADR-0006](adr/ADR-0006-aprobacion-de-turnos-fuera-de-instalaciones.md) | Aprobación de apertura/cierre de turnos con desfase | Aceptada |
| [ADR-0007](adr/ADR-0007-migracion-de-datos.md) | Migración de datos one-shot con script Python | **Histórica** — reemplazada por ADR-0013 y ADR-0015 |
| [ADR-0008](adr/ADR-0008-sucursales-diferidas.md) | Sucursales diferidas; configuraciones ligadas a Centro | Sustituida parcialmente por ADR-0010 |
| [ADR-0009](adr/ADR-0009-planes-diferidos.md) | Planes de funcionalidades por centro diferidos | Aceptada |
| [ADR-0010](adr/ADR-0010-sucursales-contabilidad-aislada.md) | Sucursales (1:N con centro) y contabilidad aislada por sucursal | Aceptada — **regla 4 revertida** (socios por sucursal) y **regla 7 en conflicto** (`branch_stock`, P-14) |
| [ADR-0011](adr/ADR-0011-integracion-wellhub.md) | Integración de FitRoom con Wellhub | Propuesta |
| [ADR-0012](adr/ADR-0012-almacenamiento-fotos-de-socios.md) | Almacenamiento de fotos de socios en S3 con URLs firmadas | Propuesta — enmendada por ADR-0014 |
| [ADR-0013](adr/ADR-0013-instancia-saas-nueva-en-lugar-de-conversion-en-sitio.md) | Instancia SaaS nueva en lugar de convertir las instalaciones existentes | Aceptada |
| [ADR-0014](adr/ADR-0014-marca-por-centro-y-bucket-unico.md) | La marca es atributo del centro; un solo bucket con prefijo por centro | Aceptada |
| [ADR-0015](adr/ADR-0015-migrador-desde-dump-congelado-restaurable-y-verificado.md) | Migrador en Python desde dump congelado, restaurable y verificado | Aceptada |
| [ADR-0016](adr/ADR-0016-cobro-de-planes-kluby-fit-por-sucursal.md) | Cobro de planes Kluby Fit por sucursal con Stripe | Aceptada (2026-12-17); retoma lo que ADR-0009 difirió |

## Índice de stories

Las stories están en `stories/`, ordenadas por grupo y con dependencias explícitas.
El orden de implementación sugerido es el de la sección "Orden sugerido" del final.
La columna **Estado** usa `pendiente` (sin código), `parcial`, `implementada` y `reemplazada`; la evidencia de cada una está al final de su story, en "Estado de implementación".

| Story | Título | Grupo | Estado | Depende de |
| --- | --- | --- | --- | --- |
| [ST-001](stories/ST-001-tabla-centers.md) | Tabla `centers` con id + UUID y su modelo | Principal | implementada | — |
| [ST-002](stories/ST-002-users-center-id-y-rol-center-admin.md) | `users.center_id` nullable y rol `CENTER_ADMIN` | Principal | implementada | ST-001 |
| [ST-003](stories/ST-003-tabla-audit-log.md) | Tabla `audit_log` y servicio de auditoría | Principal | implementada | ST-001 |
| [ST-004](stories/ST-004-scoping-de-tablas.md) | Agregar `center_id` al resto de las tablas | Principal | implementada | ST-001 |
| [ST-005](stories/ST-005-unicidad-de-socios-por-centro.md) | Unicidad de teléfono/correo de socios por centro | Principal | implementada | ST-004 |
| [ST-006](stories/ST-006-api-superadmin-centros.md) | API de superadmin: gestión de centros | Superadmin | implementada | ST-001, ST-002, ST-003 |
| [ST-007](stories/ST-007-vista-superadmin-centros.md) | Vista superadmin: Centros | Superadmin | parcial | ST-006, ST-011 |
| [ST-008](stories/ST-008-vista-superadmin-usuarios.md) | Vista superadmin: Usuarios | Superadmin | implementada | ST-006, ST-011 |
| [ST-009](stories/ST-009-impersonacion-de-centro.md) | Impersonación de centro con auditoría | Superadmin | implementada | ST-003, ST-006, ST-010 |
| [ST-010](stories/ST-010-jwt-claim-de-centro.md) | Claim `center_uuid` en el JWT y extracción en el filtro | Adaptación | implementada | ST-001, ST-002 |
| [ST-011](stories/ST-011-frontend-login-y-guards.md) | Adaptación de login y guards del frontend | Adaptación | implementada | ST-010 |
| [ST-012](stories/ST-012-aprobacion-de-turnos.md) | Aprobación de apertura/cierre de turnos con desfase | Adaptación | pendiente | ST-002, ST-013 |
| [ST-013](stories/ST-013-scoping-de-endpoints.md) | Validación del claim de centro en endpoints existentes | Adaptación | implementada | ST-010, ST-004 |
| [ST-014](stories/ST-014-script-migracion.md) | Script de migración de datos (one-shot) | Migración | reemplazada | ST-001…ST-005 |
| [ST-015](stories/ST-015-tabla-branches-y-admin.md) | Tabla `branches` + administración de sucursales del centro | Principal | implementada | ST-001, ST-002 |
| [ST-016](stories/ST-016-scoping-por-sucursal.md) | `branch_id` + contexto de sucursal; stock por sucursal | Principal | parcial | ST-004, ST-010, ST-015 |
| [ST-017](stories/ST-017-backend-cobro-de-planes-por-sucursal.md) | Backend de cobro de planes Kluby Fit por sucursal | Planes | pendiente | ST-015, ST-016 |
| [ST-018](stories/ST-018-frontend-upgrade-kluby-fit-plan.md) | Componente Upgrade Kluby Fit Plan | Planes | pendiente | ST-017 |
| [ST-019](stories/ST-019-limite-de-dispositivos-por-sucursal.md) | Límite de dispositivos por sucursal según el plan | Planes | pendiente | ST-017 |

## Orden sugerido de implementación

1. **Fundaciones**: ST-001 → ST-002 → ST-003 → ST-004 → ST-005 → ST-015 → ST-016 → ST-010 → ST-013
2. **Superadmin**: ST-006 → ST-011 → ST-007 → ST-008 → ST-009
3. **Adaptación funcional**: ST-012
4. **Migración** (fase posterior, con datos reales): ST-014
5. **Planes y cobro** (ADR-0016 aceptada; ver los [tickets](#cobro-de-planes-kluby-fit-tickets)): ST-017 → ST-018 → ST-019

## Cobro de planes Kluby Fit: tickets

Epic en ClickUp: [Pasarela de pago — Upgrade Kluby Fit Plan](https://app.clickup.com/t/17tjnm330eu) (`17tjnm330eu`). Decisión en
[ADR-0016](adr/ADR-0016-cobro-de-planes-kluby-fit-por-sucursal.md); historias
[ST-017](stories/ST-017-backend-cobro-de-planes-por-sucursal.md),
[ST-018](stories/ST-018-frontend-upgrade-kluby-fit-plan.md) y
[ST-019](stories/ST-019-limite-de-dispositivos-por-sucursal.md). La columna "Depende de"
usa el número de ticket de la tabla; en ClickUp las dependencias están registradas.

| Fase | Ticket | Depende de |
| --- | --- | --- |
| Cimientos (arrancan ya) | [Pagos — Cuenta de Stripe y configuración del entorno](https://app.clickup.com/t/17tjnm39v0q) | — |
| Cimientos (arrancan ya) | [ST-017 — Modelo de datos de planes y cobros](https://app.clickup.com/t/17tjnm39v0r) | — |
| Cimientos (arrancan ya) | [Pagos — Ajustar «sin compromiso de pago» y alinear el nombre del plan](https://app.clickup.com/t/17tjnm39v13) | — |
| Integración y precios | [ST-017 — Integración con Stripe: PaymentGateway, Customer y webhook](https://app.clickup.com/t/17tjnm39v0t) | 1, 2 |
| Integración y precios | [ST-017 — Catálogo de precios configurable](https://app.clickup.com/t/17tjnm39v0u) | 2 |
| Cobros | [ST-017 — Pago de Vitalicio por sucursal](https://app.clickup.com/t/17tjnm39v0v) | 3, 4 |
| Cobros | [ST-017 — Kluby Pro: suscripción por centro con un ítem por sucursal](https://app.clickup.com/t/17tjnm39v0w) | 3, 4 |
| Cobros | [ST-017 — Prueba gratuita de 1 mes con tarjeta](https://app.clickup.com/t/17tjnm39v0x) | 6 |
| Cobros | [ST-017 — Políticas de cobro: gracia, sucursal sin plan, cancelación y reembolsos](https://app.clickup.com/t/17tjnm39v0y) | 6 |
| Pantallas de pago | [ST-018 — Componente Upgrade Kluby Fit Plan](https://app.clickup.com/t/17tjnm39v10) | 5 |
| Pantallas de pago | [ST-018 — Prueba, Kluby Pro y prorrateo en el componente de pago](https://app.clickup.com/t/17tjnm39v11) | 7, 10 |
| Dispositivos (en paralelo, independiente del cobro) | [ST-019 — Límite de dispositivos por sucursal (backend)](https://app.clickup.com/t/17tjnm39v0z) | 2 |
| Dispositivos (en paralelo, independiente del cobro) | [ST-019 — Vista de dispositivos y mensajes de límite](https://app.clickup.com/t/17tjnm39v12) | 9 |
| Segunda tanda (no bloquea la primera entrega) | [ST-017 — Centro que no paga: soft delete a los 30 días (segunda tanda)](https://app.clickup.com/t/17tjnm39v14) | 2, 8 |

## Estado del código (2026-12-01)

Verificado contra `origin/Center-feature-branch` del repo `gym` (commit `690aad89`, PR #575). Esta rama no se ha mergeado a `main` de `gym`; el entorno klubyfit (`app.klubyfit.com`, `api.klubyfit.com`) se despliega desde ella (PR gym#562). Reemplaza la revisión del 2026-09-21, que describía el código monocentro con roles `ADMIN`/`USER` y sin scoping.

- **Stack**: Spring Boot 3.2.5 y Java 17 (`gym-api`), Angular 18.2.14 (`gym-web`), landing en Astro (`gym-landing`), migrador en Python (`gym-migrator`).
- **Roles** (`entity/UserRole`): `SUPERADMIN`, `CENTER_ADMIN`, `ADMIN`, `STAFF`, `REGISTRATION`. El primer `SUPERADMIN` lo crea `DefaultAdminInitializer`.
- **JWT** (`service/TokenProvider`): claims `username`, `user_role`, `center_uuid` e `impersonated_by`. No hay claim de sucursal. El secreto sale de `JWT_SECRET`.
- **Centros y sucursales**: tablas `centers` (`V202403121699`) y `branches` (`V202403121705`); `/api/center` (solo `SUPERADMIN`) y `/api/branch` (`CENTER_ADMIN`). `center_id` y `branch_id` están en las tablas operativas como columnas nullable, con FK compuesta `(branch_id, center_id)`.
- **Scoping**: los controllers operativos cuelgan de `/api/branch/{branchUuid}/...`; `BranchResolverService` valida la sucursal contra el centro del usuario. Los socios son únicos por centro + sucursal (`V202403121706`).
- **Auditoría**: tabla `audit_log` (`V202403121701`) y `GET /api/audit-log` (solo `SUPERADMIN`). Acciones: impersonación, alta y cambio de estado de centros, alta y cambio de estado de usuarios.
- **Impersonación**: `POST /api/center/{uuid}/impersonate` y `POST /api/v1/auth/exit-impersonation`, con banner en el frontend.
- **Migración**: `gym-migrator` implementa ADR-0013 y ADR-0015 (PRs gym#531, #547, #549, #575). Fit Room está migrado a klubyfit; Fussion se importó en prueba.

### Pendientes conocidos

- **ST-012**: aprobación de turnos fuera de horario. No hay `OPERATING_HOURS` ni estados `*_PENDING_APPROVAL`.
- **Vista de auditoría** (ST-007): existe el endpoint, falta la vista web.
- **`branch_stock`** (ST-016, ADR-0010 regla 7, P-14): no existe; `articles` e `inventory` llevan `branch_id` y `articles.stock` sigue en el dominio.
- **Acceso por sucursal** (ticket ClickUp 17tjnm35an4): no se encontró validación de que un usuario acotado a una sucursal use solo la suya; el backend solo valida que la sucursal sea del centro.
- **Eliminación de `gym_profile`** (ticket 17tjnm33xk8): la tabla, `GymProfileController` y el componente web siguen en el código.
- **`centers.brand`** (ADR-0014): no existe la columna. `BrandingService` toma la marca de la propiedad `gym.brand` de la instancia, no del centro.
- **`center_id` y `branch_id` nullable**: `V202403121702` y `V202403121705` los dejan nullables hasta el backfill; no se encontró una migración que los vuelva `NOT NULL`.
- **Centro activo en cada request** (ST-006, ST-013): no se encontró la comprobación en `SecurityFilter`. Por confirmar.
- **`USER_ROLE_CHANGED`** (ST-002, ST-003): la acción no existe en `AuditAction`.
