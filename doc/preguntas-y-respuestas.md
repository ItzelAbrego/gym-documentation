# Preguntas y respuestas — Conversión a SaaS multi-tenant

Documento vivo de dudas sobre la conversión de FitRoom a SaaS. Fuente de verdad
inicial: `gym-documentation/Implementación de SaaS-20260918193711.md` (doc base).
Las decisiones ya cerradas viven en los [ADRs](./adr/); este documento recoge lo que
**aún está abierto o es contradictorio** y, conforme se responde, la respuesta queda
registrada aquí y se propaga a ADRs/stories.

Estado al 2026-09-21 (tercera revisión: ronda de preguntas con el solicitante).

---

## Contradicciones detectadas

### C-01 — ¿Un turno pendiente de aprobación bloquea la operación?

**Doc base**: solo pide aprobación del administrador ante cierres/aperturas con
desfase; no dice nada sobre bloquear.

**Conflicto en la documentación actual**:

- [ADR-0006](./adr/ADR-0006-aprobacion-de-turnos-fuera-de-instalaciones.md) regla 4:
  *"Mientras un turno esté `PENDING_APPROVAL` **no se registran transacciones nuevas**
  contra él."*
- [ST-012](./stories/ST-012-aprobacion-de-turnos.md), criterio: *"Los turnos
  pendientes **NO bloquean**: check-ins, ventas y débitos siguen operando."*
- [Diagrama 4](./diagramas.md) coincide con ST-012 (no bloquea).

**Impacto**: cambia el diseño de `WorkShiftService` y la experiencia del staff
(bloquear caja de un gym por un desfase legítimo es un daño operativo real).

**Recomendación**: **NO bloquea**. Es la lectura más fiel al doc base (que concibe
la aprobación como control posterior, no como candado), ya lo asumen ST-012 y el
diagrama, y bloquear la caja por un turno atípico legítimo degrada la operación del
cliente. Al cerrarla así, corregir la regla 4 de ADR-0006.

**Respuesta**: ☑ **Decidido: NO bloquea.** Un turno
`PENDING_APPROVAL` no detiene la operación: check-ins, ventas y débitos siguen
registrándose; la aprobación es control posterior, no candado. **Acción**: corregir
la **regla 4 de ADR-0006** para alinearla con ST-012 y el Diagrama 4.

---

## Autenticación y usuarios

### P-02 — ¿Qué notificaciones recibe el `CENTER_ADMIN` y por qué canal?

**Doc base**: el administrador de centro *"necesita proporcionar su correo
electrónico para notificaciones importantes."*

**Parcialmente resuelto**: el correo queda cubierto por P-01 (`username` ES el
correo; ver tabla de resueltas).

**Sigue abierto**: qué eventos notifican (¿solicitudes de aprobación de turnos?,
¿aviso de desactivación del centro?, ¿temas de facturación del SaaS?) y por qué
canal en esta fase (¿correo?, ¿solo aviso en pantalla como ya decide ST-012 para
turnos?). Sugerencia: en esta fase, solo avisos en pantalla; correo diferido con la
fase de planes (ADR-0009).

**Respuesta**: ☑ **Esta fase: solo avisos en pantalla** (sin correo). Los eventos
en pantalla incluyen las solicitudes de aprobación de turnos (ST-012) y el estado
del centro. El **correo** para notificaciones importantes (aprobaciones,
desactivación de centro, facturación) se **difiere** a la fase de planes (ADR-0009),
donde ya existe el canal de facturación (G2).

---

### P-05 — "El `CENTER_ADMIN` no puede ser afectado por otros usuarios"

**Doc base**: el administrador de centro *"no puede ser afectado por otros
usuarios."*

**Hueco**: la frase no está operativizada en ninguna story. Casos concretos sin
respuesta:

1. ¿Un `ADMIN` del mismo centro puede editar/desactivar a un `CENTER_ADMIN`?
2. ¿Un `CENTER_ADMIN` puede editar/desactivar a **otro** `CENTER_ADMIN` del
   mismo centro? (el doc base permite varios por centro)
3. ¿Quién puede quitar el rol `CENTER_ADMIN`? (otorgarlo ya está decidido: solo
   el superadmin — ADR-0003 — pero ¿revocarlo?)

**Opciones**:

- **Opción A — Solo el superadmin**: ni un `ADMIN` ni otro `CENTER_ADMIN` del
  centro pueden editar/desactivar/degradar a un `CENTER_ADMIN`; todo cambio sobre
  ese rol pasa por superadministración (con `audit_log`).
- **Opción B — `CENTER_ADMIN` entre sí**: un `CENTER_ADMIN` puede gestionar a
  otros `CENTER_ADMIN` de su mismo centro (edición y desactivación, no otorgar el
  rol a nuevos). Más autonomía del centro, menos dependencia del superadmin.

**Recomendación**: **Opción A**. Es la lectura literal del doc base ("no puede ser
afectado por otros usuarios"), concentra el poder sobre el rol crítico en quien ya
tiene auditoría obligatoria, y evita que un `CENTER_ADMIN` malintencionado (o su
cuenta comprometida) desactive a los demás administradores del centro. Costo:
cada baja/cambio de `CENTER_ADMIN` requiere al superadmin — fricción aceptable por
ser un evento raro.

**Impacto al decidir**: ST-002, ST-008 y el endpoint `/api/v1/auth/signup` +
edición de usuarios. Si gana B, decidir además si el auditoría del cambio es
suficiente vía tablas operativas o requiere `audit_log`.

**Respuesta**: ☑ **Decidido: Opción A — solo el superadmin** puede
editar/desactivar/degradar a un `CENTER_ADMIN`. Ni un `ADMIN` ni otro
`CENTER_ADMIN` del mismo centro pueden afectar a un `CENTER_ADMIN`. Todo cambio
sobre ese rol pasa por superadministración y se registra en `audit_log`
(`USER_ROLE_CHANGED`). **Acción**: aplicar la regla en `AuthService.signUp` +
edición de usuarios (ST-002, ST-008).

---

### P-12 — ¿Cuál es la diferencia entre `ADMIN` y `CENTER_ADMIN`? ¿La migración debe promover todos los `ADMIN` a `CENTER_ADMIN`?

**Contexto**: la rama `Center-feature-branch` incluye la migración
`V202403121694__replace_admin_to_center_admin.sql`, que ejecuta
`UPDATE users SET user_role = 'CENTER_ADMIN' WHERE user_role = 'ADMIN'`, es decir
**promueve en masa a todos los `ADMIN` existentes a `CENTER_ADMIN`**. Surge la
duda de si eso es correcto y qué distingue realmente a ambos roles.

**Diferencia documentada** (ya está en [ADR-0003](./adr/ADR-0003-roles-y-superadministracion.md)):

| | `CENTER_ADMIN` | `ADMIN` |
| --- | --- | --- |
| Qué es | Administrador **principal** del centro (el admin del gimnasio en el modelo mono-gym; conceptualmente el "Billing" del plan de origen) | Administrador **operativo** del centro, por debajo de CENTER_ADMIN (para usuarios creados tras la migración) |
| Gestión de usuarios | Crea usuarios y **cambia roles** dentro de su centro | Crea usuarios operativos; no gestiona el rol crítico `CENTER_ADMIN` |
| Jerarquía (`getAuthorities()`) | `CENTER_ADMIN` → `ADMIN` + `STAFF` + `REGISTRATION` (por encima de ADMIN) | `ADMIN` → `STAFF` + `REGISTRATION` |
| `branch_id` | NULL (ámbito de todo el centro) | NULL (ámbito de todo el centro) |
| Otorgamiento del rol | **Solo un superadmin** lo concede (ver P-05) | Lo puede crear un `CENTER_ADMIN` del centro |
| Cantidad por centro | Varios | Varios |

En resumen: `CENTER_ADMIN` es el **responsable/dueño** del centro (el antiguo
*Billing*: recibe notificaciones importantes y responde por el centro); `ADMIN`
es un **administrador operativo** por debajo de él. Ambos abarcan todo el centro,
pero `CENTER_ADMIN` está jerárquicamente arriba y su rol solo lo concede el
superadmin.

**Respuesta**: la migración `V694` (promover `ADMIN` → `CENTER_ADMIN`) **es
correcta**. El problema real era que **ADR-0003 no describía explícitamente el
comportamiento de la migración de datos**, lo que hacía *parecer* que contradecía al
ADR. Aclarado el caso:

1. En el sistema mono-gimnasio, el rol `ADMIN` era el **administrador del gimnasio**.
   En el modelo SaaS, ese administrador pasa a ser el administrador de **su centro**,
   es decir `CENTER_ADMIN`. Promoverlos es lo correcto e intencional.
2. El rol `ADMIN` **permanece en el enum** como rol operativo de centro, para usuarios
   creados *después* de la migración (por debajo de `CENTER_ADMIN`).
3. Actualmente **no hay centros productivos**, así que la migración no afecta datos
   reales; la designación fina de administradores por centro se hace al dar de alta
   cada centro. Cualquier ajuste puntual de roles lo puede hacer un superadmin desde
   la UI cuando existan datos.
4. **Acción**: NO se revierte la migración. Se **aclara ADR-0003** para que documente
   explícitamente esta regla de migración (hecho). Se descartó la migración de
   reversión que se había propuesto.

**Estado**: ☑ Respondida — migración `V694` validada como correcta; ADR-0003
aclarado. Sin acciones de reversión pendientes.

---

## Sucursales — alcance de roles

### P-13 — ¿Un `ADMIN` puede ver todas las sucursales o debe acotarse a una?

**Contexto**: [ADR-0010](./adr/ADR-0010-sucursales-contabilidad-aislada.md) §5 y §8
ponen a `ADMIN` y `CENTER_ADMIN` en el mismo nivel de alcance: ambos operan
**todo el centro** (`branch_id` NULL). Solo `STAFF` y `REGISTRATION` (incl.
quioscos) quedan atados a una sucursal. Esto deja un hueco para el caso de negocio
"gerente de una sola sucursal" (un administrador de sede que NO debe ver las demás
sucursales): hoy ese rol no existe.

**Opciones**:

- **Opción 1 — Dejarlo como está**: `ADMIN` = todo el centro. Válido para centros
  de una sola sucursal o donde el admin gestiona todas las sedes.
- **Opción 2 — Acotar `ADMIN` por sucursal (elegida)**: permitir que un `ADMIN`
  lleve `branch_id`; si lo tiene, su alcance se limita a esa sucursal; si es NULL,
  mantiene el ámbito de todo el centro (retrocompatible). Reutiliza
  `users.branch_id` (ya existe, ADR-0010 §5), el claim `branch_uuid` del JWT
  (ST-010/ST-016) y el scoping por sucursal que ya se construye para
  `STAFF`/`REGISTRATION` (ST-016); no agrega tablas ni roles nuevos.
- **Opción 3 — Rol nuevo `BRANCH_ADMIN`**: deja `ADMIN` como centro-completo y crea
  un rol intermedio ligado a sucursal. Más limpio conceptualmente, pero agrega un
  rol al modelo y más trabajo.

**Respuesta**: ☑ **Opción 2** — `ADMIN` puede quedar acotado a una sucursal vía
`branch_id`. Regla de alcance:

- `ADMIN` con `branch_id` != NULL → ve/opera **solo** esa sucursal (igual que
  `STAFF`/`REGISTRATION` en el scoping, pero con permisos de administrador).
- `ADMIN` con `branch_id` NULL → ve/opera **todo el centro** (comportamiento
  actual, retrocompatible).
- `CENTER_ADMIN` siempre abarca el centro completo (sin cambio).

**Impacto**:

- **ADR-0010 §5 y §8**: documentar que `ADMIN` puede llevar `branch_id` y que su
  alcance depende de si está o no asignado a una sucursal.
- **ST-015**: `AuthService.signUp` debe permitir (opcionalmente) asignar sucursal a
  un `ADMIN`; la vista de Usuarios del centro ofrece el selector de sucursal también
  para `ADMIN` (hoy pensado solo para `STAFF`/`REGISTRATION`).
- **ST-016**: el scoping por sucursal debe contemplar desde el diseño que un `ADMIN`
  puede estar acotado a una sucursal (no asumir que `ADMIN` siempre es
  centro-completo). Mismo nivel de mitigación de "query sin filtro de sucursal =
  mezcla" que ya aplica a `STAFF`.
- **Momento**: decidir e incorporar **antes** de implementar ST-016 para no
  parchear el scoping después.

**Estado**: ☑ Respondida (Opción 2). Pendiente propagar a ADR-0010, ST-015 y ST-016.

---

## Planes del SaaS — nombre

### P-08 — Colisión del nombre "Planes"

**Contexto**: en las vistas actuales del gym existe "Planes" (planes/membresías
que se venden a socios → `membership_config`, `rates`). El doc base usa "planes"
para el plan comercial del SaaS por centro. Son conceptos distintos con el mismo
nombre.

**Pregunta**: ¿se renombra alguno cuando entre la fase de planes
([ADR-0009](./adr/ADR-0009-planes-diferidos.md))? Candidatos: "Plan SaaS" / "Plan
de centro" para lo nuevo; "Membresías" para lo vendido a socios.

**Respuesta**: ☑ **Diferido a la fase de planes (G2), con nomenclatura ya
acordada**: lo nuevo del SaaS se llamará **"Plan de centro"** y lo que se vende a
socios pasará a **"Membresías"**. El renombrado efectivo (UI + código) se ejecuta
junto con la fase de planes (ADR-0009); por ahora solo queda registrada la
decisión de nombres.

---

## Ciclo de vida del centro

### P-09 — Borrado físico asíncrono de centros

**Doc base**: *"Se debe considerar el borrado por pasos (borrado lógico y
borrado 'físico' asíncrono)."*

**Estado actual**: lógico cubierto (`active = false`, ST-006; tokens rechazados,
ST-013). El físico quedó *"asíncrono/manual fuera de esta fase"* sin definir
nada.

**Preguntas por cerrar** (aunque se difiera la implementación):

1. ¿Quién dispara el borrado físico y con qué antelación tras la desactivación?
2. ¿Se entrega/exporta la información al cliente antes de borrar (respaldos,
   reportes)?
3. ¿Se borran también los `users` del centro o se conservan deshabilitados?

**Respuesta**: ☑ **Esta fase: solo borrado lógico** (`active = false`). El borrado
físico se **difiere** (G2/G5) como job manual/asíncrono, con política ya acordada
para cuando se implemente:

1. Lo **dispara el superadmin** manualmente, tras un período de gracia desde la
   desactivación (valor por definir al implementar, p. ej. 30–90 días).
2. **Sí**: se exporta/entrega la información del cliente (respaldo + reportes)
   **antes** de borrar.
3. Los `users` del centro **se conservan deshabilitados**, no se borran, para no
   romper las FK de `audit_log` ni la trazabilidad histórica (G5).

---

### P-10 — `gym_profile`: ¿fusionar con `branches` o extensión?

**Doc base** ("Nota sobre gym_profile"): *"candidata a fundirse con la tabla
centers… o a quedar como su extensión ligada por `center_id`. Se decide al
implementar."*
[ADR-0002](./adr/ADR-0002-identificacion-de-centros.md) eligió extensión ligada
al centro, pero tras la revisión del PR cambió a **extensión ligada a `branch_id`**
(ADR-0010): cada sucursal física tiene su propio nombre, teléfono y dirección.
La pregunta pasa a: ¿fusionar `gym_profile` con `branches` o mantenerla como
extensión?

**Estado**: sigue abierto deliberadamente. Decidir antes de implementar ST-006
para no duplicar formularios (nombre de la sucursal vs `gym_profile.name`).

**Respuesta**: ☑ **Decidido: NO fusionar.** `gym_profile` queda como **extensión
ligada a `branch_id`** (cada sucursal física tiene su propio nombre, teléfono,
dirección y redes; ADR-0010 §10). No se fusiona con `branches`.

**N-04 — Edición de centro (ST-006 `PUT /centers`) y `gym_profile`**: como el
perfil vive a nivel sucursal, el `PUT /centers/{center_uuid}` edita **solo el
nombre/datos del centro**; el perfil de cada sucursal (incl. la principal) se edita
desde la vista de **Sucursales** (ST-015). Mientras ST-015 no exista, se permite
como **deuda temporal documentada** que el PUT de centro toque el `gym_profile` de
la sucursal principal, a retirar cuando llegue ST-015.

---

## Menores (registrar, no bloquean)

| # | Pregunta | Decisión / Estado |
| --- | --- | --- |
| M-01 | Nombre del "modo cliente". | ☑ **"Modo centro"**. |
| M-02 | Retención/limpieza de `audit_log`. | ☑ **Sin purga en esta fase** (crece indefinidamente); agendar política de retención (p. ej. 24 meses) a futuro. |
| M-03 | UX si un centro se desactiva con sesión impersonada activa. | ☑ El token **muere en el siguiente request** (el filtro valida centro activo); UX: **redirigir a login** con mensaje "centro desactivado". Confirmar el copy exacto. |
| M-04 | Zona horaria de `OPERATING_HOURS`. | ☑ **Cada centro configura la suya** (no hora del servidor); necesario para cadenas multi-ciudad. |
| M-05 | Almacenamiento de `OPERATING_HOURS` (ST-012). | ☑ **Estructura propia por centro** (tabla de horario por centro o columna `value`/JSON); `gym_config(name,type,is_enabled)` no basta. Definir el formato exacto al implementar ST-012. |

---

## Hallazgos nuevos (revisión de código + huecos entre historias, ST-001…ST-016)

Detectados al cotejar las stories contra la rama `Center-feature-branch`
(2026-10-21). N-01 y N-04 ya quedaron registrados arriba (en P-12 y P-10
respectivamente).

### N-02 — Consistencia de tipo de `audit_log.center_id` con `centers.id` (FK)

**Hallazgo inicial**: se asumió que `centers.id` era `INT UNSIGNED` (según ADR-0002)
y que `audit_log.center_id BIGINT` no coincidía.

**Hallazgo tras verificar el código real** (rama `Center-feature-branch`, 2026-10-21):
el esquema implementado usa **`centers.id BIGINT`** (migración `V689` + entidad JPA
`Center.id = Long`), y `audit_log.center_id` también es `BIGINT`. Es decir, **ya son
consistentes**; no había mismatch real. El tipo consistente de este codebase es
`BIGINT`, no `INT UNSIGNED`.

**Respuesta**: ☑ **No hay cambio de tipo que hacer.** La divergencia real es entre
**ADR-0002** (que define `centers.id` como `INT UNSIGNED`) y el **código** (que usó
`BIGINT`). Cambiar `audit_log.center_id` a `INT UNSIGNED` **rompería** la FK. Acción:
(1) la rama de reconciliación incluye una migración idempotente que re-afirma
`BIGINT` y deja la FK en estado conocido; (2) **actualizar ADR-0002** para reflejar
que el tipo real de `centers.id` es `BIGINT` (y verificar que `users.center_id` y las
FK de ST-004 sean `BIGINT` consistentes). Una eventual migración a `INT UNSIGNED`
sería un cambio coordinado de todas las tablas, fuera del alcance de N-02.

### N-03 — Numeración/orden de migraciones Flyway

**Hallazgo**: las migraciones multi-tenant usan prefijos `V2024031216xx` conviviendo
con otras más recientes. El riesgo real no es el prefijo sino que un backfill corra
antes de que exista la columna.

**Respuesta**: ☑ **Mantener orden monotónico y verificar en entorno limpio** que
`flyway migrate` corre en orden y que ninguna migración de `center_id` asume datos
que aún no existen. No renombrar migraciones ya aplicadas en algún entorno.

### N-05 — Falta ticket "Vista de auditoría" en ST-007

**Hallazgo**: ST-007 pide como criterio una "Sección de auditoría: tabla paginada de
`audit_log` con filtros", pero entre sus subtickets (portal, crear, catálogo, editar,
desactivar) no existe uno para la vista de auditoría.

**Respuesta**: ☑ **Crear un ticket propio** "ST-007 — Vista auditoría (audit_log)"
con tabla paginada y filtros (centro, actor, acción). Depende de ST-003.

### N-06 — "Entrar al centro" (impersonación) en ST-007 vs ST-009

**Hallazgo**: ST-007 lista "Acción Entrar al centro" como criterio, pero la
impersonación es ST-009 (ticket aparte).

**Respuesta**: ☑ **Fuera de alcance de ST-007**: en ST-007 solo queda el botón
(placeholder/deshabilitado); la lógica de impersonación (token, banner, auditoría)
se implementa en **ST-009**. Evita doble implementación.

### N-07 — Conteos de socios/usuarios en `GET /centers`

**Hallazgo**: ST-006 pide conteos de socios y usuarios por centro, sin definir si se
calculan en vivo o cacheados.

**Respuesta**: ☑ **Cálculo en vivo** (subquery/count agregado) por ahora; con pocas
decenas de centros es trivial. Nota: si crece a cientos, mover a columnas
materializadas o vista. Decisión reversible.

### N-08 — `articles.stock` tras `branch_stock` (ST-016)

**Hallazgo**: ST-016 deja abierto si `articles.stock` se elimina o queda como cache.

**Respuesta**: ☑ **Eliminar `articles.stock` del dominio**: `branch_stock` será la
única fuente de verdad del inventario (preferencia de la propia ST-016 y ADR-0010).
Se ejecuta al implementar ST-016.

### N-09 — Secreto JWT hardcodeado en `TokenProvider` (ST-010)

**Hallazgo**: ST-010 menciona un fallback de secreto hardcodeado y lo marca como
"mejora no bloqueante".

**Respuesta**: ☑ **Cerrarlo ahora, no diferir** (seguridad, G-seguridad): mover el
secreto a variable de entorno/configuración. **Acción**: pasarlo a criterio de
aceptación de **ST-010** (dejar de ser opcional).

### N-10 — Sucursal para `ADMIN`/`CENTER_ADMIN` sin `branch_uuid` en el token

**Hallazgo**: ST-010/ST-016 dicen que `ADMIN`/`CENTER_ADMIN` sin sucursal eligen
sucursal en la vista; falta el comportamiento cuando no la seleccionan.

**Respuesta**: ☑ **El front obliga a seleccionar sucursal** cuando el registro la
requiere (apertura de turno, check-in, venta); **el backend valida** que la sucursal
pertenezca al centro del token. Si no se selecciona, la operación se **rechaza** (no
se asume una sucursal por defecto, para no contaminar la contabilidad — G4/G5).
**Nota**: con P-13 (Opción 2), un `ADMIN` con `branch_id` asignado opera
directamente su sucursal sin necesidad de seleccionarla.

---

### N-11 — El socio pasó a ser de la sucursal, no del centro (V706)

**Hallazgo (2026-11-11)**: `V202403121706` (ST-016) reemplazó las unique keys de
socio por `(center_id, branch_id, cell_phone)` y `(center_id, branch_id, email)`.
Su comentario lo dice: *"A member's phone and email are now unique within the same
branch of the same center."* Eso contradice la regla 4 de **ADR-0010** ("socios
son del centro") y la decisión 1 de **ADR-0005** ("unique keys compuestas por
centro"), y es exactamente la alternativa que ADR-0010 había **rechazado**
("socios por sucursal: duplica fichas de la misma persona").

**Respuesta**: ☑ **El código manda; las ADRs se corrigen.** Confirmado por el
developer: "la migración V706 está bien, lo que está en el branch está bien".
Consecuencia de producto asumida a propósito: cuando un centro abra una segunda
sucursal, la misma persona tendrá que registrarse otra vez ahí.

**Acciones**: notas de reconciliación en ADR-0005 y ADR-0010 (hechas).
**Pendiente de código**: `findByCenterIdAndCellPhone` devolvería varias filas en
un centro con dos sucursales; tiene que pasar a teléfono + centro + sucursal, y el
check-in resolverlo con el `branch_uuid` del token.

**Hueco abierto mientras `branch_id` sea nullable**: en MySQL un índice UNIQUE
cuyo tuple contiene NULL admite filas duplicadas sin límite. Una fila de socio sin
sucursal no queda sólo sin ámbito: **no tiene protección contra duplicados en
absoluto**. El backfill de ST-014 es lo que cierra ese hueco.

---

### P-14 — `branch_stock` o `branch_id` en `articles`: hay que elegir

**Hallazgo**: `branch_stock` **no existe en ninguna migración**. La regla 7 de
ADR-0010 y la nota N-08 la decidieron como única fuente de verdad del stock;
`V202403121705` resolvió el problema de otra forma, poniéndole `branch_id` a
`articles` y a `inventory`.

No es un retraso, son dos diseños distintos:

| | ADR-0010 regla 7 | V202403121705 |
| --- | --- | --- |
| Catálogo de artículos | del **centro**, precio único | de la **sucursal** |
| Saldo de stock | tabla aparte `branch_stock` | implícito en `inventory` por sucursal |
| Abrir una sucursal | no duplica el catálogo | duplica el catálogo |

La segunda contradice "precio único" de la propia regla 7.

**Estado**: ☐ **abierta**. Bloquea el chequeo de stock del migrador (C06 de
ADR-0015): no se sabe contra qué comparar.

---

### P-15 — Qué hacer con las filas que la instancia nueva trae sembradas

**Hallazgo**: una instancia SaaS recién creada **no está vacía**. Correr la cadena
de Flyway deja `CHECKIN_GYM` (de `V202403121631__insert_checkin_gym.sql`) y los
socios internos, todos con `center_id = NULL`. Verificado corriendo las
migraciones en un destino limpio.

Dos consecuencias: como P-01 dejó `username` único global y toda instalación trae
`CHECKIN_GYM`, **la colisión ocurre con el primer gimnasio migrado**; y esas filas
no tienen protección contra duplicados, porque un UNIQUE con NULL en el tuple
admite duplicados.

**Parcialmente resuelto**: la colisión del quiosco la cierra el migrador aplicando
el patrón de P-04 (`CHECKIN_<slug>`), sin inventar política. Las colisiones de
correos de login se rechazan y la corrida aborta antes de escribir.

**Estado**: ☐ **abierta** para las filas sembradas en sí. Tres candidatas:
adoptarlas en el primer centro migrado, borrarlas de la instancia nueva antes de
migrar, o que las migraciones dejen de sembrarlas cuando el modelo de tenant ya
existe. Mientras no se decida, el chequeo `C12-orphan-seed-rows` las reporta en
cada corrida como advertencia, para que no se olviden.

---

### P-16 — Runbook de la corrida real

**Estado**: ☐ **abierta por decisión explícita** — "se agregarán más detalles
previo a la migración real".

**Qué falta**: el procedimiento paso a paso de la noche del corte. Quién avisa al
cliente, en qué momento exacto la instancia vieja pasa a solo-lectura, qué se hace
si un chequeo bloqueante falla a las 3 de la mañana, y cómo se confirma que el gym
puede abrir. **Ya decidido**: lo corre DevOps, de noche, sin presencia del
gimnasio, y la firma del negocio llega después contra la instancia congelada.

---

### P-17 — Qué reportes de negocio se comparan entre el sistema viejo y el nuevo

**Estado**: ☐ **abierta** — "documéntalo como algo que revisaré con el equipo, no
es bloqueante ahora".

**Por qué importa**: sería el único chequeo que valida **semántica** y no
estructura. Los nueve implementados verifican que los datos *llegaron*; este
verificaría que el sistema nuevo *los interpreta igual*. Sin él, un reporte puede
cuadrar en filas y descuadrar en significado.

**Cómo se cierra**: no con prototipo. Es conocimiento del negocio — qué revisa la
dirección del gimnasio cada día y notaría mal al día siguiente.

---

> **Cómo leer P-18 a P-26.** Son las preguntas del cobro de planes Kluby Fit
> ([ADR-0016](./adr/ADR-0016-cobro-de-planes-kluby-fit-por-sucursal.md)). Cada una
> trae la **propuesta del equipo técnico** y, aparte, las **preguntas para negocio**:
> quien defina el modelo comercial debe responderlas antes de implementar. Ninguna
> propuesta es una decisión cerrada.

### P-18 — ¿Qué incluye cada plan y qué pasa con una sucursal sin plan?

**Estado**: ☑ **resuelta** en la revisión del PR #10 — ADR-0016.

**Qué incluye cada plan** (sección "Planes y precios" de klubyfit.com, que es la
fuente de verdad comercial; `gym-landing/src/components/Plans.astro` la replica):

| | Prueba | Kluby Pro | Vitalicio |
| --- | --- | --- | --- |
| Precio | Gratis, 1 mes | $500 MXN al mes por sucursal | $8,300 MXN, pago único por sucursal |
| Sucursales | 1 | 1 por cada $500; el centro puede tener varias, cada una con su plan | 1 |
| Dispositivos | 1 | Hasta 4 por sucursal | 1 |
| Asistencia | Por número de socio | Número de socio y huella dactilar | Número de socio y huella dactilar |
| Actualizaciones y soporte | No aplica | Actualizaciones, mantenimiento, soporte y respaldo automático | Versión fija, sin actualizaciones ni soporte |
| Mantenimiento | No aplica | Incluido | Opcional, +$1,500 MXN al año |
| Al terminar | Pasa a Kluby Pro ($500 por sucursal) | Renueva cada mes | No vence |

La huella dactilar es compatible con lectores Digital Persona; el lector **no está
incluido** y se compra aparte.

**Respuestas**:

1. **Sucursal sin plan: solo lectura.** Negocio indicó que lo ideal es solo lectura y
   que, si resulta muy costoso, sería más sencillo **desactivar los usuarios** de esa
   sucursal. Se adopta solo lectura, con la desactivación de usuarios como
   alternativa para la primera entrega (ADR-0016, decisión 18).
2. **Los límites de dispositivos se hacen cumplir.** Un dispositivo es la
   computadora o tableta desde donde se abre el sistema; **no** es el lector Digital
   Persona. Con Vitalicio solo se accede desde un dispositivo. Hace falta una
   funcionalidad nueva que cuente los dispositivos (ST-019, P-26).
3. **Varias sucursales con Vitalicio: sí.** Cada Vitalicio es 1 sucursal con 1
   dispositivo; dos Vitalicios son dos sucursales, cada una con su propio
   dispositivo.
4. Kluby Pro cubre una sucursal por suscripción; "centralización de múltiples
   sucursales" significa que el centro las administra juntas, cada una con su cobro.

---

### P-20 — Precios, moneda e impuestos

**Estado**: ◐ **parcial** — ADR-0016. Resuelto casi todo; queda una pregunta.

**Resuelto** (revisión del PR #10):

- La moneda es MXN. Precios: $500 al mes por sucursal (Kluby Pro) y $8,300 por
  sucursal (Vitalicio).
- **Los precios incluyen IVA** (16%). El monto cobrado es el publicado y el IVA es un
  desglose informativo: Kluby Pro $500.00 = $431.03 + $68.97; Vitalicio $8,300.00 =
  $7,155.17 + $1,144.83; mantenimiento $1,500.00 = $1,293.10 + $206.90.
- **Los precios deben ser configurables.** Hoy son fijos y lineales (sin descuento por
  volumen), pero el sistema debe permitir definirlos y dar un precio distinto a un
  centro si llega el caso. Se modela con el catálogo `plan_prices` (ADR-0016,
  decisión 20).
- Los precios pueden variar en el futuro.

**Qué falta**: cuando suba un precio, ¿el aumento aplica a quienes ya contrataron, o
se les respeta el precio contratado? El diseño soporta las dos políticas (el precio
contratado queda en `billing_payment_items.unit_amount`), pero hay que elegir una.

**Pregunta para negocio**: ¿un aumento de precio aplica a las suscripciones de Kluby
Pro ya activas?

---

### P-21 — Cobro fallido, cancelación, reembolsos y prorrateo de Kluby Pro

**Estado**: ☐ **abierta, con opciones y propuesta** — ADR-0016.

Stripe gestiona los reintentos (Smart Retries, configurables) y los correos de pago
fallido; lo que hay que decidir es la **política**.

**1. Cobro mensual fallido**

| Opción | Qué ocurre |
| --- | --- |
| **F1. Gracia corta, luego solo lectura** | La sucursal sigue operando mientras Stripe reintenta, hasta N días. Si se agotan los reintentos, la sucursal queda sin plan (`CANCELED`) y pasa a **solo lectura** (P-18); el `CENTER_ADMIN` conserva acceso para pagar. |
| **F2. Gracia larga** | Igual que F1, con una gracia más larga antes de pasar a solo lectura. |
| **F3. Sin bloqueo** | Solo avisos; se retiran las actualizaciones y el soporte. La sucursal sigue operando. |

*Propuesta*: **F1 con 7 días de gracia** (valor a confirmar), avisos por correo al
`CENTER_ADMIN` desde el primer fallo y un aviso dentro del sistema. Es la opción más
simple de operar, y el estado final (solo lectura) ya lo definió negocio en P-18.

**2. Cancelación de Kluby Pro**

| Opción | Qué ocurre |
| --- | --- |
| **C1. Al final del periodo pagado** | La sucursal conserva el plan hasta el fin del mes ya pagado. Sin reembolso. |
| **C2. Inmediata con reembolso prorrateado** | Se corta el acceso y se devuelve la parte no usada. |

*Propuesta*: **C1**. Evita reembolsos parciales y es el comportamiento estándar de
una suscripción mensual.

**3. Reembolsos**

| Opción | Qué ocurre |
| --- | --- |
| **R1. Solo por error** | Se reembolsa un cobro duplicado o erróneo. Nada más. |
| **R2. Ventana de arrepentimiento** | Reembolso completo del primer cobro dentro de N días. |

*Costo de reembolsar*: según la guía de costos del equipo (por confirmar con Stripe),
Stripe no cobra por reembolsar pero tampoco devuelve la comisión original; un
reembolso total de Vitalicio costaría los $350.09 de comisión con IVA.

*Propuesta*: **R1 para Kluby Pro**; **R2 para Vitalicio** por ser un pago grande y
único (N a definir). Cada reembolso lo hace un `SUPERADMIN` y queda en `audit_log`.

**4. Prorrateo al agregar una sucursal a mitad de mes**

| Opción | Qué ocurre |
| --- | --- |
| **P1. Prorratear al ciclo común** | Se cobra la fracción del mes que falta y todas las sucursales renuevan el mismo día. Una sola suscripción por centro. |
| **P2. Ciclo propio por sucursal** | Cada sucursal renueva a un mes de su alta. Exige una suscripción de Stripe por sucursal. |
| **P3. Mes completo y alinear** | La sucursal nueva paga un mes completo y su siguiente cobro se alinea al ciclo común. |

*Propuesta*: **P1**: una sola factura mensual por centro. P2 cumple mejor la idea de
"cada sucursal con su propia fecha de inicio", pero cambia la decisión 5 del ADR
(una suscripción por centro) y multiplica los cobros.

**Preguntas para negocio**:

1. ¿Cuántos días de gracia tras un cobro fallido, y qué ve el personal de la sucursal?
2. ¿La cancelación es al final del periodo (C1) o inmediata?
3. ¿Qué política de reembolsos aplica a Kluby Pro y a Vitalicio, y en cuántos días?
4. ¿Prefieren una sola fecha de cobro por centro (P1 o P3) o una por sucursal (P2)?

---

### P-22 — Alta de sucursales nuevas y gimnasios legacy

**Estado**: ☐ **abierta, con propuesta** — ADR-0016.

**Propuesta**:

- **La sucursal nueva nace sin plan vigente.** No se le asigna Prueba de forma
  automática. El `CENTER_ADMIN` elige Kluby Pro o Vitalicio desde *Upgrade Kluby Fit
  Plan*. Mientras no haya plan, queda en solo lectura (P-18).
- **La Prueba se ofrece una sola vez por centro**, para su primera sucursal (la
  principal que crea el alta del centro). Si se diera una Prueba por sucursal, un
  centro podría encadenar pruebas creando sucursales nuevas. Ver también P-24.
- **No se agregan sucursales mientras la Prueba está activa.** Una suscripción de
  Stripe tiene un solo `trial_end`: si la sucursal B se agregara como ítem de la
  suscripción en prueba de la sucursal A, heredaría los días gratis que le quedan a
  A. Se evaluaron tres reglas:

  | Regla | Qué ocurre | Observaciones |
  | --- | --- | --- |
  | **T1. Bloquear** | Mientras haya una Prueba activa, el componente no deja contratar Kluby Pro para otra sucursal; el backend responde `409`. | La más simple. Coincide con la Prueba de "1 sucursal". El centro espera a que termine la Prueba o la termina antes. |
  | **T2. Terminar la Prueba al contratar** | Contratar otra sucursal cierra la Prueba (`trial_end: now`) y se cobran ambas sucursales en ese momento. | El admin pierde los días gratis restantes; hay que avisarle antes de confirmar. |
  | **T3. Suscripción aparte** | La sucursal nueva va en otra suscripción, con su propio ciclo. | Rompe la regla de una suscripción por centro (decisión 5) y deja dos fechas de cobro. |

  *Propuesta*: **T1**, con la opción en el componente de **terminar la Prueba ahora**
  (que equivale a T2 si el admin la elige de forma explícita). Contratar Vitalicio
  para otra sucursal sí se permite durante la Prueba, porque es un `PaymentIntent`
  aparte y no toca la suscripción.
- **Sucursales exentas**: solo las de Fit Room y Fussion, marcadas con
  `billing_exempt` en la migración. La marca es **permanente** y solo la cambia un
  `SUPERADMIN`, con registro en `audit_log`.
- **Una sucursal nueva de un centro exento no es exenta** por defecto: la exención es
  por sucursal, no por centro. Si el negocio quiere que los centros históricos sigan
  sin pagar sus sucursales nuevas, un `SUPERADMIN` la marca a mano.

**Preguntas para negocio**:

1. ¿Confirman que solo Fit Room y Fussion son exentos?
2. ¿La exención es permanente o tiene fecha de fin?
3. ¿Las sucursales que esos gimnasios abran en el futuro pagan o también son exentas?
4. ¿La Prueba es una por centro o una por sucursal?
5. Mientras una sucursal está en Prueba, ¿el centro puede contratar Kluby Pro para
   otra? Propuesta: no (T1), salvo que el admin elija terminar la Prueba antes.

---

### P-24 — Mantenimiento anual del plan Vitalicio y límite de pruebas

**Estado**: ☐ **abierta, con propuesta** — ADR-0016.

El sitio ofrece mantenimiento opcional de $1,500 MXN al año para Vitalicio. El ticket
no lo cubre.

**Propuesta**:

- **Se puede contratar al comprar Vitalicio o en cualquier momento después**, por
  sucursal, desde el mismo componente de pago.
- **Se cobra como suscripción anual de Stripe**, con renovación automática, sobre la
  tarjeta guardada. Se registra en `branch_plans.maintenance_ends_at`.
- **Si no se paga, no se bloquea nada.** La sucursal sigue operando con la versión
  fija que ya tenía; solo deja de recibir actualizaciones y soporte. Es lo que
  promete el plan ("versión fija").
- **Pruebas**: una por centro (ver P-22).

**Preguntas para negocio**:

1. ¿Quién decide qué es "mantenimiento" (¿incluye soporte, actualizaciones o ambos)?
2. ¿Quien deja vencer el mantenimiento puede reactivarlo después? ¿Se cobran los años
   atrasados?
3. ¿El mantenimiento se cobra por sucursal o por centro?

---

### P-25 — La Prueba: tarjeta, gracia y avisos

**Estado**: ◐ **parcial** — ADR-0016.

**Resuelto** (revisión del PR #10): **la Prueba pide tarjeta desde el inicio** (opción
A). Stripe cobra Kluby Pro al terminar el mes. Las opciones sin tarjeta (B1 y B2)
quedaron descartadas; su análisis está en ADR-0016 como historia de la decisión.

**Qué falta**:

1. ¿Cuántos días antes del primer cobro se avisa al `CENTER_ADMIN`? Propuesta: avisos
   a los 7, 3 y 1 día.
2. El sitio dice "sin compromiso de pago". Con tarjeta obligatoria, ¿se ajusta ese
   texto en klubyfit.com y en `Plans.astro`?
3. ¿Cuánto tiempo se conservan los datos de un centro que no pagó (sucursales en solo
   lectura o canceladas) antes de poder borrarlos? Hay una pregunta anterior abierta
   sobre el borrado tras desactivar un centro.

---

### P-26 — Cómo se cuentan los dispositivos de una sucursal

**Estado**: ◐ **parcial** — ADR-0016, ST-019.

Negocio confirmó que los límites de dispositivos (Prueba 1, Kluby Pro 4, Vitalicio 1)
se hacen cumplir. Un dispositivo es una computadora o tableta desde la que se abre el
sistema.

**Propuesta** (detalle en ST-019): cada navegador se registra como dispositivo la
primera vez que un usuario de la sucursal inicia sesión; el `CENTER_ADMIN` ve la lista
y puede revocar dispositivos; al llegar al límite, el siguiente inicio de sesión
desde un dispositivo nuevo se rechaza con un mensaje claro.

**Decidido** (2026-12-03):

- **La validación se hace solo en el login.** Sin token no hay acceso, así que al
  exceder el límite **se rechaza el inicio de sesión**. Validar en todos los
  endpoints queda para una etapa futura; no es crítico hoy. Como el token dura hasta
  4 horas y no se renueva, un dispositivo revocado puede seguir operando hasta que
  vence su sesión.
- **Solo el `CENTER_ADMIN` libera dispositivos.** Si lo hiciera el propio usuario,
  podría alternar entre computadora y celular liberando y registrando cada vez.
- **Se avisa al usuario que cada navegador cuenta por separado** (dos navegadores o
  una ventana de incógnito consumen cupos distintos), en el login y al llegar al
  límite.
- Un proceso de liberación más sencillo queda para una **segunda etapa**.

**Preguntas para negocio** (siguen abiertas):

1. ¿El límite se cuenta por sucursal (un Kluby Pro de una sucursal = 4 dispositivos) o
   por usuario? Se asume por sucursal.
2. ¿El `CENTER_ADMIN` cuenta como dispositivo cuando entra a administrar una
   sucursal? Se propone que no.
3. ¿El quiosco de asistencia (tablet de recepción) cuenta como dispositivo?

---

## Respuestas resueltas (histórico de esta lista)

| # | Pregunta | Respuesta | Dónde quedó |
| --- | --- | --- | --- |
| C-02 | ¿Filtro por defecto en vista de usuarios superadmin? | Sin filtro por defecto (respuesta posterior del doc base prevalece sobre "mostrar superadministradores por default") | ST-008 |
| P-01 | ¿`users.username` es el correo? | **Sí**: `username` ES el correo electrónico. Se valida formato email al crear usuarios por UI/API; los usuarios internos del sistema (`CHECKIN_*`, admin inicial) son excepción documentada sin validación de formato. Correo único global se mantiene. | ADR-0003, ST-002, ST-006, ST-008 |
| P-03 | ¿Cómo nace el primer `SUPERADMIN`? | `DefaultAdminInitializer` (mismo mecanismo del admin actual, hoy con `DEFAULT_ADMIN_PASSWORD_HASH`) crea el `SUPERADMIN` al arrancar con credenciales por variables de entorno. El script de migración NO lo crea. | ST-002, ST-014 |
| P-04 | ¿Usuario quiosco por centro nuevo? | **Sí, uno por centro**: el alta de centro crea un usuario de recepción (rol `REGISTRATION`) con username derivado del nombre del centro, único global (p. ej. `CHECKIN_<slug>`); es usuario interno (exento de formato correo). Replica el patrón de `CHECKIN_GYM`. | ST-006 |
| P-06 | ¿Renombrar rol `USER` → `STAFF`? | **Sí, renombrar** (el doc base lo pide: "Staff (cambiar en código)"). Cambio en enum backend + migración de datos (`UPDATE users`) + ajustes de frontend. | ADR-0003, ST-002, ST-008, ST-011 |
| P-07 | ¿Planes del SaaS en esta fase? | **Diferido formalmente**: sin tablas `plans`/`center_plans`, sin asignación de plan al crear centro, sin enforcement. Los centros nacen con todas las funcionalidades. El requisito del doc base queda registrado para la fase posterior. | ADR-0009, ST-006 |
| P-19 | ¿Qué pasarela de pago se usa para cobrar los planes Kluby Fit? | **Stripe** (Payments + Billing, MXN). Se compararon Conekta, Mercado Pago y Openpay; el detalle y las razones de descarte están en el ADR. Decisión propuesta junto con ADR-0016. | ADR-0016 |
| P-18 | ¿Qué incluye cada plan y qué pasa con una sucursal sin plan? | Tabla de lo que incluye cada plan (Kluby Pro cubre 1 sucursal por $500). **Sucursal sin plan: solo lectura** (alternativa: desactivar usuarios). **Los límites de dispositivos se hacen cumplir**; dispositivo = computadora o tableta. Varios Vitalicio en un centro: sí, cada uno con su sucursal y su dispositivo. | ADR-0016, ST-017, ST-019 |
| P-23 | ¿Se necesita factura fiscal (CFDI) por los cobros del SaaS? | **No es un problema por ahora**: Stripe no emite CFDI y el equipo acepta no emitirlo en esta fase. Supuesto a confirmar con contabilidad si un cliente pide factura; en ese caso habría que agregar un proveedor de facturación y capturar RFC y régimen fiscal. | ADR-0016 |
| P-11 | ¿Cómo se detecta "conexión remota" en turnos? | **Fuera de alcance de esta fase**. La aprobación se dispara solo por horario/desfase (`OPERATING_HOURS`); se quitó el disparador por conexión remota de ADR-0006. | ADR-0006 |
| S-01 | ¿Se diseñan sucursales ahora? | **Sí**: se incorporaron al diseño (ya no son fase posterior) con requisito de **contabilidad aislada por sucursal**. Reconciliado con la regla del doc base ("financiero no ligado a sucursales"): el dinero lleva `branch_id` para reportes exactos, y las sucursales nunca se borran físicamente, así la historia sobrevive. | ADR-0010 |
| S-02 | ¿Socios: centro o sucursal? | **Nivel centro**: el socio se registra una vez y entra a cualquier sucursal de su centro; check-ins/ventas se marcan con la sucursal donde ocurrieron. | ADR-0010 |
| S-03 | ¿Staff y turnos: centro o sucursal? | **Staff por sucursal** (STAFF/REGISTRATION/quiosco requieren `branch_id`; ADMIN/CENTER_ADMIN abarcan el centro), **un turno de caja abierto por sucursal**, token con `center_uuid` + `branch_uuid`. | ADR-0010, ADR-0004 |
| S-04 | ¿Tarifas/planes/artículos compartidos? | **Catálogo a nivel centro** (precios únicos); **stock por sucursal** (nueva tabla `branch_stock`). Override de precios por sucursal = fase posterior. | ADR-0010 |
| S-05 | ¿Cómo sobrevive la contabilidad a la eliminación de una sucursal? | **Solo desactivación lógica**: no existe borrado físico de sucursales; toda FK financiera queda intacta. | ADR-0010 |
| M-01 | ¿Se convierten las instalaciones actuales o se levanta una instancia nueva? | **Instancia SaaS nueva** (base, backend, frontend y dominio nuevos), secuencial, un gimnasio a la vez. Las instalaciones actuales no se convierten: se congelan en solo-lectura 1-2 semanas y DevOps las apaga. Sin rollback. | ADR-0013 |
| M-02 | ¿Dónde vive la marca con dos gimnasios en un backend? | **Columna de `centers`**; el backend sigue siendo su dueño y la resuelve del centro del token. Un solo bucket de S3 con prefijo por centro; las fotos existentes conservan su prefijo histórico. | ADR-0014 |
| M-03 | ¿El migrador preserva los IDs? | **No, es imposible**: `members.id` y `users.id` son `INT AUTO_INCREMENT` con PK simple y las dos instalaciones traen `id = 1`. Se remapean y la correspondencia se archiva. Lo que se preserva son **las fechas**, que era el requisito real. | ADR-0015 |
| M-04 | ¿SQL directo o alta por API? | **SQL directo** sobre un dump congelado. El alta por API heredaría las validaciones de los servicios Java, pero no puede preservar las fechas originales. | ADR-0015 |
| M-05 | ¿Idempotente o restaurable? | **Restaurable**: una corrida fallida restaura el destino y re-corre desde el mismo dump. Con el snapshot disponible, la idempotencia no compra nada. | ADR-0015 |
| M-06 | ¿Qué es un dry-run? | **Corrida completa contra un destino desechable.** Una corrida que no escribe no puede comparar conteos, porque no hay destino que comparar. | ADR-0015 |
| M-07 | ¿Cómo se valida que la migración quedó bien? | Chequeos bloqueantes con severidad configurable, **más** migrar el mismo gimnasio dos veces y comparar las copias: eso prueba determinismo, aislamiento entre centros e independencia de IDs en una sola pasada. | ADR-0015 |
