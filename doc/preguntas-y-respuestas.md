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

> **Cómo leer P-18 a P-29.** Son las preguntas del cobro de planes Kluby Fit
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

1. **Sucursal sin plan: el personal se queda sin acceso.** En la primera ronda se
   eligió solo lectura, con la desactivación de usuarios como alternativa. En la
   segunda ronda (P-21) se decidió que, tras la gracia, la sucursal no tiene acceso:
   sus usuarios no pueden iniciar sesión, el `CENTER_ADMIN` conserva el suyo para
   pagar y los datos no se tocan (ADR-0016, decisión 18).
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

**Estado**: ☑ **resuelta** — ADR-0016.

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
- **Si un aumento aplica a quienes ya contrataron también es configurable** (segunda
  ronda). Cada cambio de precio indica si respeta el precio contratado o si se aplica
  desde la siguiente renovación (`plan_prices.applies_to_existing`).

---

### P-21 — Cobro fallido, cancelación, reembolsos y prorrateo de Kluby Pro

**Estado**: ☑ **resuelta** (segunda ronda de la revisión del PR #10) — ADR-0016,
decisiones 23 a 26.

| Tema | Opciones evaluadas | Decisión |
| --- | --- | --- |
| Cobro mensual fallido | F1 gracia corta, F2 gracia larga, F3 sin bloqueo | **F1, 7 días de gracia** con operación normal. Después, el personal de la sucursal se queda sin acceso y el `CENTER_ADMIN` conserva el suyo para pagar |
| Cancelación | C1 al final del periodo, C2 inmediata con reembolso | **C1**, al final del periodo pagado |
| Reembolsos | R1 solo por error, R2 ventana de N días | **R1 en Kluby Pro.** Vitalicio sin política por ahora. Ambos manuales, desde el panel de Stripe |
| Prorrateo | P1 ciclo común, P2 ciclo por sucursal, P3 mes completo y alinear | **P1**, una sola fecha de cobro por centro. La parte proporcional se cobra al momento |

**Notas**:

- *Costo de reembolsar*: según la guía de costos del equipo (por confirmar con Stripe),
  Stripe no cobra por reembolsar pero tampoco devuelve la comisión original. Un
  reembolso total de Vitalicio costaría los $350.09 de comisión con IVA.
- *Reembolsos manuales*: el backend escucha `charge.refunded` para registrar el
  reembolso y ajustar el plan, porque un reembolso hecho desde el panel de Stripe no
  pasa por nuestro sistema.
- *Prorrateo y la parte fija de MXN 3*: con una sola suscripción, la parte fija se
  paga una vez por factura mensual. El cobro proporcional al agregar una sucursal es
  un cobro aparte y paga sus propios MXN 3 (MXN 3.48 con IVA). Se acepta para que la
  sucursal no opere antes de pagar.

**Sin definir, sin bloquear**: la política de reembolsos de Vitalicio.

---

### P-22 — Alta de sucursales nuevas y gimnasios legacy

**Estado**: ☑ **resuelta** (segunda ronda de la revisión del PR #10) — ADR-0016,
decisiones 11 y 14.

**Sucursales exentas**:

- Las sucursales que **ya existen** de Fit Room y Fussion no se cobran nunca. La
  exención es **permanente**.
- Las sucursales **nuevas** de esos centros **sí se cobran**.
- La exención queda por sucursal (`branches.billing_exempt`); la migración marca solo
  las sucursales actuales de esos dos centros. Solo un `SUPERADMIN` la cambia, con
  registro en `audit_log`.

**Sucursal nueva**: nace sin plan vigente. El `CENTER_ADMIN` la contrata desde
*Upgrade Kluby Fit Plan*.

**Prueba**:

- **Se da una sola vez por centro y cubre una sucursal.** Itzel lo escribió como "una
  prueba gratis por sucursal", en el sentido de que la Prueba cubre una sucursal, como
  dice el sitio ("1 sucursal y 1 dispositivo").
- **Solo se ofrece mientras el centro no paga ninguna sucursal.** Si el centro ya
  paga una, las sucursales nuevas se contratan pagando desde el primer día. En Stripe,
  la prueba aplica a toda la suscripción y no a cada línea, así que con una sola
  suscripción por centro una sucursal nueva no puede tener sus propios 30 días si el
  centro ya paga otras.
- **Contratar otra sucursal durante la Prueba la cierra** (regla T2, `trial_end: now`)
  y se cobran ambas en ese momento. Solo hay una Prueba a la vez.

Las reglas evaluadas para contratar otra sucursal durante la Prueba fueron:

| Regla | Qué ocurre | Resultado |
| --- | --- | --- |
| **T1. Bloquear** | No se deja contratar otra sucursal mientras dure la Prueba. | Descartada |
| **T2. Terminar la Prueba al contratar** | Se cierra la Prueba y se cobran ambas sucursales en ese momento. | **Elegida** |
| **T3. Suscripción aparte** | La sucursal nueva va en otra suscripción, con su propio ciclo. | Descartada: deja dos fechas de cobro |

**Fase 2** (no crítico hoy):

- La Prueba para una sucursal nueva de un centro que ya paga.
- La validación contra abuso (crear sucursales para obtener más pruebas). El riesgo es
  bajo: hoy casi todos los centros tienen una sola sucursal, y cada sucursal nueva
  empieza vacía, así que el gimnasio perdería socios, historial y ventas y tendría que
  registrar todo de nuevo.

---

### P-24 — Mantenimiento anual del plan Vitalicio

**Estado**: ◐ **parcial, sin bloquear la primera entrega** — ADR-0016, decisión 13.

El sitio ofrece mantenimiento opcional de $1,500 MXN al año para Vitalicio.

**Respuestas de negocio** (segunda ronda):

- El mantenimiento incluye **soporte y actualizaciones**.
- **Se cobra por un año, sin acumular**: al pagar, cubre el año siguiente. No se
  cobran años atrasados.
- Itzel indicó que se cobra **por centro**.

**Por definir** (no es importante por ahora): el alcance exacto (un pago por centro
que cubre todas sus sucursales con Vitalicio, o uno por sucursal) y si se renueva solo
o se paga a mano cada año. La frase "en el momento que pagas tendrás soporte por el
próximo año" sugiere un pago manual de un año, que además se hace como cobro único y no
paga el 0.7% de Billing. Las columnas `maintenance_*` del DDL siguen como provisionales.

**Pruebas**: ver P-22.

---

### P-25 — La Prueba: tarjeta, avisos y centros que no pagan

**Estado**: ☑ **resuelta** — ADR-0016, decisiones 11, 27 y 28.

- **La Prueba pide tarjeta desde el inicio** (opción A). Stripe cobra Kluby Pro al
  terminar el mes. Las opciones sin tarjeta (B1 y B2) quedaron descartadas; su análisis
  está en ADR-0016 como historia de la decisión.
- **Avisos**: negocio aceptó avisos a 7, 3 y 1 día, y pidió integrar el envío de
  correos y estimar su costo. Stripe solo envía el aviso de 7 días antes del fin de la
  prueba (se activa en su configuración), además de los de pago fallido y las facturas,
  sin costo extra. En la primera entrega se usan los de Stripe. Los avisos a 3 y 1 día
  quedan para cuando se integre el envío de correos propios; el evento
  `customer.subscription.trial_will_end`, que Stripe emite 3 días antes, sirve como
  disparador.
- **Texto del sitio**: se ajusta "sin compromiso de pago" en klubyfit.com y en
  `Plans.astro`, porque la Prueba pide tarjeta.
- **Centro que no paga**: a los 30 días se le aplica **soft delete** a nivel centro
  (`centers.deleted_at`). No se borra nada físicamente, en línea con ADR-0010, y los
  registros de cobro de Kluby se conservan. Si en el futuro se purgan los datos
  personales de los socios, se decide aparte.

**Pendiente, sin bloquear**: integrar el envío de correos propios y estimar su costo.

---

### P-26 — Cómo se cuentan los dispositivos de una sucursal

**Estado**: ☑ **resuelta** — ADR-0016 decisión 19, ST-019.

Los límites de dispositivos (Prueba 1, Kluby Pro 4, Vitalicio 1) se hacen cumplir. Un
dispositivo es una computadora o tableta desde la que se abre el sistema; en la
práctica, cada navegador.

**Decidido**:

- **El límite es por sucursal**, no por usuario.
- **Cuentan el `CENTER_ADMIN` y el quiosco de asistencia.** El `CENTER_ADMIN` no tiene
  sucursal, así que ocupa un cupo en cada sucursal que abre; se valida cuando elige la
  sucursal, una vez por sesión.
- **El mismo navegador cuenta una sola vez** aunque entren varios usuarios. Con
  Vitalicio (1 dispositivo), la computadora de recepción sirve para el admin, el
  personal y el quiosco si usan el mismo navegador.
- **La validación se hace solo en el login.** Sin token no hay acceso, así que al
  exceder el límite se rechaza el inicio de sesión. Como el token dura hasta 4 horas y
  no se renueva, un dispositivo revocado puede seguir operando hasta que vence su
  sesión.
- **Solo el `CENTER_ADMIN` libera dispositivos.** Si lo hiciera el propio usuario,
  podría alternar entre computadora y celular liberando y registrando cada vez.
- **Se avisa al usuario que cada navegador cuenta por separado** (dos navegadores o
  una ventana de incógnito consumen cupos distintos), en el login y al llegar al
  límite.

**Fase 2** (no crítico hoy): validar el dispositivo en todos los endpoints, con caché,
y un proceso de liberación más sencillo.

---

### P-27 — Cómo se mantiene la versión fija de Vitalicio

**Estado**: ☐ **abierta, para revisar después** — ADR-0016.

Vitalicio es una "versión fija, sin actualizaciones ni soporte". Hoy todos los centros
corren el mismo código, así que una sucursal con Vitalicio recibiría las mismas
actualizaciones que una con Kluby Pro. Negocio propone evaluar si se deja una rama
aparte, cómo se manejan las versiones o si se ocultan las funciones nuevas más
llamativas. No bloquea la primera entrega del cobro.

---

### P-28 — ¿Puede operar una sucursal nueva antes de contratar un plan?

**Estado**: ☐ **abierta, con propuesta** — ADR-0016, [ticket 8](https://app.clickup.com/t/17tjnm39v0y).

Una sucursal nueva **nace sin plan vigente**, y una sucursal sin plan deja a su personal
**sin acceso** (decisión 18). Eso incluye a la primera sucursal de un centro recién
creado: su personal no podría iniciar sesión hasta que el `CENTER_ADMIN` inicie la
Prueba o contrate un plan.

| Opción | Qué ocurre |
| --- | --- |
| **S1. Sin acceso hasta contratar** | Tal como está decidido. El `CENTER_ADMIN` entra y el onboarding lo lleva a iniciar la Prueba (gratis) o a contratar. |
| **S2. Periodo de cortesía** | La sucursal nueva opera N días sin plan, y después pasa a `CANCELED`. |
| **S3. Prueba automática en la primera sucursal** | La primera sucursal de un centro nuevo inicia la Prueba sola. Contradice que la Prueba pide tarjeta desde el inicio. |

*Propuesta*: **S1**, con el onboarding del `CENTER_ADMIN` (ticket
[17tjnm32gtw](https://app.clickup.com/t/17tjnm32gtw)) guiándolo directo a la Prueba. Es lo que ya está
decidido y no abre una excepción.

**Pregunta para negocio**: ¿es aceptable que el personal de una sucursal nueva no pueda
entrar hasta que el `CENTER_ADMIN` inicie la Prueba o contrate?

---

### P-29 — ¿Cuándo se considera que un centro no paga?

**Estado**: ☐ **abierta, con propuesta** — ADR-0016 decisión 28, [ticket 14](https://app.clickup.com/t/17tjnm39v14).

A los 30 días de no pagar, el centro recibe soft delete (`centers.deleted_at`). Falta
definir desde cuándo se cuentan esos 30 días.

*Propuesta*: un centro recibe soft delete cuando **todas sus sucursales** llevan
**30 días seguidos** sin plan vigente (`CANCELED`), contados desde el último momento en
que tuvo alguno. Los centros exentos nunca. Un centro que **nunca** contrató ni inició la
Prueba cuenta los 30 días desde su creación. Si solo una sucursal deja de pagar y el
centro sigue activo, la sucursal queda sin acceso pero **no** se elimina el centro.

**Preguntas para negocio**:

1. ¿Es correcta la regla de "todas las sucursales sin plan 30 días seguidos"?
2. ¿Un centro que nunca contrató se elimina también a los 30 días de su creación?
3. ¿Se avisa al `CENTER_ADMIN` antes de eliminar? Propuesta: sí, con aviso en el sistema.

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
| P-20 | ¿Precios con IVA, configurables, y qué pasa con un aumento? | Incluyen IVA. Configurables, con precio especial por centro. Si un aumento aplica a quienes ya contrataron también es configurable. | ADR-0016, ST-017 |
| P-21 | Cobro fallido, cancelación, reembolsos y prorrateo | F1 con 7 días de gracia y luego sin acceso; cancelación al final del periodo; reembolsos de Kluby Pro solo por error y manuales; una fecha de cobro por centro con prorrateo cobrado al momento. | ADR-0016, ST-017 |
| P-22 | Sucursales nuevas, exentas y Prueba | Exentas solo las sucursales actuales de Fit Room y Fussion, permanente. Prueba una vez por centro y para una sucursal, solo si el centro no paga otra; contratar otra la cierra (T2). | ADR-0016, ST-017, ST-018 |
| P-25 | Prueba, avisos y centros que no pagan | Tarjeta desde el inicio; avisos de Stripe en la primera entrega; se ajusta el texto del sitio; soft delete del centro a los 30 días. | ADR-0016, ST-017, ST-018 |
| P-26 | Cómo se cuentan los dispositivos | Por sucursal; cuentan el `CENTER_ADMIN` y el quiosco; validación en el login; solo el `CENTER_ADMIN` libera. | ADR-0016, ST-019 |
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
