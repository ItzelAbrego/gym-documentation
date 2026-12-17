# Diagramas — Conversión de FitRoom a SaaS multi-tenant

Referencias: [ADRs](./adr/) · [Stories](./stories/)

## 1. Componentes (vista general)

```mermaid
flowchart TB
    subgraph WEB["gym-web (Angular 16 + Material)"]
        direction TB
        subgraph WSA["Módulo superadmin (solo SUPERADMIN)"]
            VISTA_C["Vista Centros<br/>(CRUD + Entrar al centro)"]
            VISTA_U["Vista Usuarios<br/>(todos los centros)"]
            VISTA_A["Auditoría<br/>(audit_log)"]
        end
        subgraph WC["Módulo centro (ADMIN / CENTER_ADMIN / STAFF / REGISTRATION)"]
            VSOC["Socios · Tarifas · Cortesías"]
            VTUR["Turnos · Check-In · Ventas · Inventario · Reportes"]
            VCFG["Configuración<br/>(gym_profile por sucursal · gym_config por centro)"]
        end
        BANNER["Banner modo superadmin<br/>(visible solo impersonado)"]
        AUTHS["auth.service.ts<br/>(token + userRole en localStorage)"]
        GUARD["AuthGuard + rutas por rol"]
    end

    subgraph API["gym-api (Spring Boot 3.2.5)"]
        direction TB
        AC["AuthController<br/>/api/v1/auth/signin · signup"]
        TP["TokenProvider<br/>(claims: username, user_role,<br/>center_uuid, impersonated_by)"]
        FILTER["Filtro JWT / SecurityFilterChain<br/>(extrae centro del token,<br/>valida centro activo)"]
        SAPI["API superadmin<br/>/api/center · impersonate · exit-impersonation"]
        SVC["Servicios de operación con scoping<br/>(Member, WorkShift, CheckIn, GymConfig,<br/>rates, sales, inventory, reports)"]
        AUD["AuditService"]
        JOB["Scheduler jobs<br/>(procesan todos los centros activos)"]
    end

    subgraph DB["MySQL 8.0 (esquema compartido)"]
        direction TB
        CENTERS[("centers<br/>(id + center_uuid)")]
        BRANCHES[("branches<br/>(id + branch_uuid, 1:N con centro)")]
        USERS[("users<br/>(center_id + branch_id, nullable)")]
        OPER[("Tablas operativas<br/>(center_id; branch_id en dinero/caja):<br/>members, work_shifts, subscriptions, sales…")]
        CFG[("gym_profile (branch_id) · gym_config (center_id)")]
        AUDIT[("audit_log")]
        CAT[("Catálogos globales:<br/>states, cities, colonias")]
        SEED[("Socios semilla por centro:<br/>Público en General · Visita")]
    end

    WSA --> GUARD
    WC --> GUARD
    GUARD --> AUTHS
    AUTHS -- "Bearer JWT" --> FILTER
    FILTER --> AC
    FILTER --> SAPI
    FILTER --> SVC
    SVC --> JOB
    SAPI --> AUD
    SVC --> AUD
    AUD --> AUDIT
    FILTER --> TP
    AC --> TP
    SAPI --> CENTERS
    CENTERS -- "1 : N" --> BRANCHES
    SAPI --> USERS
    SVC --> USERS
    SVC --> OPER
    SVC --> CFG
    SVC --> SEED
    SVC --> CAT
    AUD --> AUDIT
    BANNER -. "solo si hay claim impersonated_by" .-> WSA
```

## 2. Flujo: login y claim de centro en el JWT

```mermaid
sequenceDiagram
    participant UI as gym-web (fit-login)
    participant AC as AuthController
    participant TP as TokenProvider
    participant F as Filtro JWT
    participant S as Servicios (scoping)

    UI->>AC: POST /api/v1/auth/signin (username, password)
    AC->>TP: genera token
    TP-->>AC: JWT con claims { username, user_role, center_uuid? }
    AC-->>UI: { accessToken, username, userRole, centerUuid, centerName }
    UI->>UI: localStorage (token, userRole) · timer logout 4h

    Note over UI,S: Cada request posterior
    UI->>F: Authorization: Bearer JWT (sin enviar el centro)
    F->>F: valida firma, user_role, centro activo
    F->>S: request con contexto { centerId, role }
    S->>S: WHERE center_id = :centerId
    S-->>UI: datos solo del centro
```

El superadmin entra al login igual, pero su token **no lleva** `center_uuid`; solo
puede llamar a la API de superadmin (ST-006) o impersonar (ST-009).

## 3. Flujo: impersonación de centro

```mermaid
sequenceDiagram
    participant SA as Superadmin (gym-web)
    participant API as gym-api
    participant AUD as AuditService → audit_log
    participant C as Operación del centro

    SA->>API: POST /api/center/{uuid}/impersonate
    API->>API: centro activo? actor = SUPERADMIN?
    API->>AUD: IMPERSONATION_START (actor, centro)
    API-->>SA: JWT nuevo { center_uuid, user_role: CENTER_ADMIN, impersonated_by: sa }
    SA->>SA: guarda token · muestra banner "Modo superadmin — [Centro]"
    SA->>C: opera como CENTER_ADMIN (check-in, socios, turnos…)
    SA->>API: POST /api/v1/auth/exit-impersonation
    API->>AUD: IMPERSONATION_END
    API-->>SA: JWT del superadmin (sin centro)
    SA->>SA: banner desaparece · vuelve al módulo superadmin
```

Bloqueos mientras impersonado: crear/editar `CENTER_ADMIN`/`SUPERADMIN`, ver
auditoría, impersonar de nuevo.

## 4. Flujo: apertura/cierre de turno fuera de horario

```mermaid
flowchart TB
    A["Responsable abre/cierra turno<br/>(WorkShiftService)"] --> B{"¿Dentro de<br/>OPERATING_HOURS + desfase?"}
    B -- "Sí" --> OK["Turno abierto/cerrado normal<br/>(reviewer ADMIN si aplica)"]
    B -- "No (fuera de horario o desfase > threshold)" --> P["Estado OPEN_PENDING_APPROVAL /<br/>CLOSED_PENDING_APPROVAL"]
    P --> C["Cola de solicitudes<br/>(CENTER_ADMIN y ADMIN del centro)"]
    C --> D{"¿Aprobado?"}
    D -- "Aprobar" --> E["Turno definitivo +<br/>opening/closing_reviewer_admin_user = aprobador"]
    D -- "Rechazar" --> R["Queda registrado<br/>(reporte)"]
    P -.->|"No bloquea operación:<br/>check-in, ventas y débitos siguen"| OK
```

## 5. Flujo: migración one-shot a multi-tenant

```mermaid
flowchart TB
    B["1. Backup completo de la base<br/>y restaurar copia de trabajo"] --> M["2. Migraciones Flyway<br/>(ST-001…ST-005: centers, users.center_id,<br/>audit_log, center_id en tablas, uniques compuestas)"]
    M --> S["3. Script Python one-shot:<br/>- crea centro (nombre desde gym_profile original, uuid v4)<br/>- crea sucursal principal + liga gym_profile (branch_id)<br/>- asigna center_id en orden de flujo de entidades<br/>- socios semilla + CENTER_ADMIN"]
    S --> V["4. Conteos por tabla antes/después"]
    V --> K{"¿Conteos y smoke OK?"}
    K -- "Sí" --> DONE["Base multi-tenant lista<br/>(un centro con todos los datos)"]
    K -- "No" --> FB["Restaurar backup y reintentar<br/>(sin checkpoints ni reanudación)"]
```

Orden de asignación (ADR-0007): `centers` → `branches` (sucursal principal) →
`users` → `gym_config` (→ `center_id`) / `gym_profile` (→ `branch_id` de la
sucursal principal) → `members` (+ `member_status`, fingerprints) →
`rates`/artículos → turnos → débitos → suscripciones/cortesías → check-in/out →
ventas/compras → historiales y tablas de relación.

## 6. Flujo: cobro de un plan Kluby Fit por sucursal (ADR-0016)

Referencias: [ADR-0016](./adr/ADR-0016-cobro-de-planes-kluby-fit-por-sucursal.md) ·
[ST-017](./stories/ST-017-backend-cobro-de-planes-por-sucursal.md) ·
[ST-018](./stories/ST-018-frontend-upgrade-kluby-fit-plan.md). Diseño propuesto: los
nombres de estado dependen de las preguntas abiertas P-18 y P-20 a P-25.

### 6.1 Pago de Kluby Pro o Vitalicio para una o varias sucursales

```mermaid
sequenceDiagram
    autonumber
    actor A as CENTER_ADMIN
    participant W as gym-web<br/>(Upgrade Kluby Fit Plan)
    participant S as Stripe
    participant API as gym-api
    participant DB as Base de datos

    A->>W: Elige plan y marca sucursales
    W->>API: GET /api/branch (sucursales del centro)
    API-->>W: Sucursales, con las exentas y las que ya tienen plan marcadas
    A->>W: Captura tarjeta (Stripe Elements)
    W->>S: Datos de tarjeta (nunca pasan por gym-api)
    S-->>W: PaymentMethod id (+ desafío 3D Secure si el banco lo pide)
    A->>W: Confirmar pago
    W->>API: POST pago (plan, branch_uuid[], PaymentMethod id, Idempotency-Key)
    API->>DB: Valida: sucursales del centro del token, no exentas, activas, sin plan vigente
    alt Alguna sucursal no es válida
        API-->>W: 409 con la sucursal que falla
    else Todas válidas
        API->>API: Recalcula el total (no confía en el del cliente)
        API->>DB: Inserta billing_payments (PENDING) + items por sucursal
        API->>S: Crea el cobro (PaymentIntent o suscripción) con la misma Idempotency-Key
        API-->>W: Pago en PENDING (o requires_action)
    end
    S->>API: Webhook firmado (Stripe-Signature)
    API->>DB: Registra event.id (si ya existía, se ignora)
    alt Cobro exitoso
        API->>DB: Pago SUCCEEDED y branch_plans vigente por cada sucursal
        API->>DB: audit_log
    else Cobro fallido
        API->>DB: Pago FAILED con motivo, no se activa ninguna sucursal
    end
    W->>API: Consulta el estado del pago
    API-->>W: SUCCEEDED o FAILED
    W-->>A: Sucursales activas, o motivo del rechazo
```

### 6.2 Ciclo de vida del plan de una sucursal

```mermaid
stateDiagram-v2
    [*] --> TRIAL: Inicia la Prueba de 1 mes con tarjeta
    [*] --> ACTIVE: Contratación directa de Kluby Pro o Vitalicio
    TRIAL --> ACTIVE: Stripe cobra Kluby Pro al terminar el mes
    TRIAL --> PAST_DUE: Falla el primer cobro
    ACTIVE --> PAST_DUE: Falla un cobro mensual
    PAST_DUE --> ACTIVE: Cobro recuperado
    PAST_DUE --> CANCELED: Pasan 7 días sin recuperar el cobro
    ACTIVE --> CANCELED: El admin cancela Kluby Pro
    CANCELED --> [*]
```

`CANCELED` deja la sucursal **sin plan vigente**: su personal se queda sin acceso y el
`CENTER_ADMIN` puede contratar de nuevo, lo que crea un `branch_plans` nuevo.

### 6.3 La Prueba (decidida: con tarjeta desde el inicio)

```mermaid
flowchart TB
    START["El admin inicia la Prueba de una sucursal"] --> A1["Suscripción Kluby Pro con 30 días de prueba<br/>y pending_setup_intent (sin cargo)"]
    A1 --> A4["Frontend confirma la tarjeta con Stripe Elements"]
    A4 --> A0["Sucursal en TRIAL, con aviso antes del primer cobro"]
    A0 --> A2["Termina el mes: Stripe cobra $500 MXN"]
    A2 --> A3{"¿Cobro exitoso?"}
    A3 -- "Sí" --> ACT["Sucursal en Kluby Pro (ACTIVE)"]
    A3 -- "No" --> PD["PAST_DUE: 7 días de gracia, luego CANCELED sin acceso (P-21)"]
```

Las alternativas sin tarjeta (B1 y B2) se descartaron; quedan en ADR-0016 como
opciones consideradas.
