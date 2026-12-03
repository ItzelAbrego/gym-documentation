---
id: ST-019
tipo: story
titulo: Límite de dispositivos por sucursal según el plan
grupo: Planes
estado: pendiente
depende_de:
  - ST-017
adrs:
  - ADR-0016
---

# ST-019 — Límite de dispositivos por sucursal según el plan

**Grupo**: Planes · **Depende de**: ST-017 · **ADRs**: [ADR-0016](../adr/ADR-0016-cobro-de-planes-kluby-fit-por-sucursal.md)

## Historia de usuario

**Como** dueño de Kluby Fit **quiero** que cada sucursal solo pueda abrirse desde el
número de dispositivos que incluye su plan **para** que el límite que vendemos
(Prueba 1, Kluby Pro 4, Vitalicio 1) se cumpla.

**Como** `CENTER_ADMIN` **quiero** ver los dispositivos de mis sucursales y liberar los
que ya no uso **para** cambiar de computadora sin perder acceso.

## Contexto

Negocio confirmó en la revisión del PR #10 que los límites de dispositivos **se hacen
cumplir**. Un dispositivo es la **computadora o tableta** desde la que se abre el
sistema. **No** es el lector de huella Digital Persona. Hoy el sistema no tiene un
modelo de dispositivos. Esta story es **propuesta**: los puntos marcados dependen de
las preguntas de [P-26](../preguntas-y-respuestas.md).

## Criterios de aceptación

- [ ] Migración Flyway crea `branch_devices` (DDL en `schema-propuesta.sql`):
      `device_key` generado por el navegador, `center_id`, `branch_id` con FK
      compuesta, `last_seen_at` y `revoked_at`. Único por `(branch_id, device_key)`.
- [ ] El frontend genera un identificador de dispositivo la primera vez, lo guarda en
      el navegador y lo envía en el inicio de sesión (cabecera `X-Device-Id`).
- [ ] En el inicio de sesión de un usuario ligado a una sucursal (`STAFF`,
      `REGISTRATION`, `ADMIN` con sucursal), el backend:
  - si el dispositivo ya está registrado y no revocado, actualiza `last_seen_at`;
  - si no está registrado y hay cupo, lo registra;
  - si no hay cupo, rechaza con `403` y un código estable (`DEVICE_LIMIT_REACHED`).
- [ ] El límite sale de configuración, no de código: Prueba 1, Kluby Pro 4 y
      Vitalicio 1 por sucursal. Se toma del plan vigente de la sucursal
      (`branch_plans`).
- [ ] Un dispositivo revocado deja de contar contra el límite y su siguiente inicio de
      sesión se evalúa como uno nuevo.
- [ ] Endpoints bajo `/api/branch/{branchUuid}/device`, solo `CENTER_ADMIN`
      (`SUPERADMIN` impersonando): `GET` lista y `PATCH /{deviceKey}` para revocar.
      No hay `DELETE`, igual que con las sucursales.
- [ ] Vista en el módulo del centro, junto a las sucursales: dispositivos de cada
      sucursal con etiqueta, último uso y botón para revocar, más el contador
      "n de m dispositivos".
- [ ] El mensaje de límite alcanzado es claro y dirige al `CENTER_ADMIN`, que puede
      liberar un dispositivo o pasar a Kluby Pro.
- [ ] Cada registro y cada revocación escriben en `audit_log`.
- [ ] Las sucursales exentas (`billing_exempt`) no tienen límite.
- [ ] El lector de huella no cuenta como dispositivo.
- [ ] Tests: registro dentro del límite, rechazo al excederlo, revocación que libera
      cupo, dispositivo de otra sucursal, y que un `CENTER_ADMIN` de otro centro no
      pueda ver ni revocar.

## Notas técnicas

- **Es un control comercial, no de seguridad.** Un usuario que borre los datos del
  navegador obtiene otro identificador y consume un cupo; el `CENTER_ADMIN` lo libera
  desde la lista. Anticipar este caso evita tratarlo como un fallo.
- La validación se hace en el inicio de sesión y al renovar el token; no en cada
  request. El token (ADR-0004) no lleva claim de dispositivo.
- **Por decidir en P-26**: si el límite es por sucursal o por usuario (se asume por
  sucursal); si el `CENTER_ADMIN` cuenta (se propone que no); si el quiosco de
  asistencia cuenta; si al exceder se bloquea o solo se avisa; quién libera un
  dispositivo.
- Con una sucursal en solo lectura por falta de plan (P-18), el límite de
  dispositivos deja de aplicarse: no hay nada que proteger.
