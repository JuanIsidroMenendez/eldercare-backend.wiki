# ElderCare — Diagramas de arquitectura y modelo

Documentación visual del backend **ElderCare** (API REST Spring Boot + MySQL + JWT).

**Índice**

1. [Diagrama de arquitectura del sistema](#1-diagrama-de-arquitectura-del-sistema)
2. [Diagrama entidad-relación de Chen](#2-diagrama-entidad-relación-de-chen)
3. [Diagrama de patas de gallo (Crow's Foot)](#3-diagrama-de-patas-de-gallo-crows-foot)
4. [Diagrama de interacción usuario–interfaz](#4-diagrama-de-interacción-usuariointerfaz)
5. [Diagrama de flujo de trabajo](#5-diagrama-de-flujo-de-trabajo)
6. [Diagrama de flujo de información (DFD)](#6-diagrama-de-flujo-de-información-dfd)

---

## 1. Diagrama de arquitectura del sistema

Arquitectura por capas *package-by-entity*: `Controller → Service (interfaz + impl) → Repository (JPA)`, con DTOs y Mappers en los bordes.

```mermaid
flowchart TB
    subgraph EXT["Entorno externo"]
        ADMIN(("Administrador<br/>(dirección del centro)"))
        FRONT["Frontend Vue 3<br/>http://localhost:5173<br/>(repositorio aparte)"]
    end

    subgraph DOCKER["Docker / Docker Compose"]
        DB[("MySQL 8 — contenedor<br/>base de datos db_p5")]
    end

    subgraph APP["Backend Spring Boot — http://localhost:8080/api/v1"]
        subgraph SEC["Cadena de seguridad (SecurityFilterChain — stateless)"]
            CORS["CORS (origen :5173)"]
            BASIC["HTTP Basic (login)"]
            JWTRS["OAuth2 Resource Server<br/>JWT HS512 (Nimbus)"]
            REFRESH["TokenRefreshFilter<br/>cabecera X-Refresh-Token"]
            BC["BCryptPasswordEncoder"]
        end

        subgraph CTRL["Capa Controller (REST)"]
            AUTH_C["AuthController<br/>POST /login"]
            RES_C["ResidentController<br/>/residents CRUD"]
            ROOM_C["RoomController<br/>/rooms CRUD + asignación"]
            REP_C["ReportController<br/>/reports + /residents/{id}/reports"]
        end

        subgraph SVC["Capa Service (lógica de negocio)"]
            RES_S["ResidentService"]
            ROOM_S["RoomService<br/>control de aforo (409)"]
            REP_S["ReportService<br/>autor = usuario autenticado"]
        end

        MAP["Mappers + DTOs (records)<br/>Entity ⇄ Request/Response"]

        subgraph REPO["Capa Repository (Spring Data JPA)"]
            UR["UserRepository"]
            RESR["ResidentRepository"]
            ROOMR["RoomRepository"]
            REPR["ReportRepository"]
        end

        JPA["Hibernate / JPA<br/>ddl-auto=update"]
        SEED["data.sql (siembra idempotente)<br/>admin + habitaciones"]
        GEX["GlobalExceptionHandler<br/>400 · 404 · 409"]
    end

    ADMIN -->|"usa"| FRONT
    FRONT -->|"HTTP + JSON<br/>Authorization: Bearer"| APP
    CORS --> BASIC --> JWTRS --> REFRESH
    JWTRS --> BC
    AUTH_C --> SEC
    RES_C --> RES_S
    ROOM_C --> ROOM_S
    REP_C --> REP_S
    RES_S --> MAP
    ROOM_S --> MAP
    REP_S --> MAP
    MAP --> REPO
    REPO --> JPA
    JPA --> DB
    SEED --> DB
    CTRL -.->|"errores"| GEX
```

**Leyenda de la petición típica:** Cliente → CORS → autenticación (Basic o Bearer JWT) → `TokenRefreshFilter` → Controller → Service → Mapper/DTO → Repository → JPA → MySQL.

---

## 2. Diagrama de Chen

Notación de Chen: **rectángulo** = entidad, **rombo** = relación, **óvalo** = atributo, `*PK` = clave primaria, `+FK` = clave foránea. La cardinalidad se coloca sobre la línea junto a cada entidad.

```mermaid
flowchart LR
    %% ---------- Entidades ----------
    USER["USUARIO"]
    ROOM["HABITACIÓN"]
    RES["RESIDENTE"]
    REP["INFORME"]

    %% ---------- Relaciones (rombos) ----------
    ADM{"ADMINISTRA"}
    ALO{"ALOJA"}
    TIENE{"TIENE"}
    API["API completa<br/>(residentes · habitaciones · informes)"]

    USER ---|"1"| ADM
    ADM -.->|"N (relación lógica,<br/>sin FK)"| API

    ROOM ---|"1"| ALO
    ALO ---|"N"| RES
    RES ---|"1"| TIENE
    TIENE ---|"N"| REP

    %% ---------- Atributos USUARIO ----------
    U1(("id *PK"))
    U2(("email"))
    U3(("password<br/>(BCrypt)"))
    U4(("role = ADMIN"))
    U1 --- USER
    U2 --- USER
    U3 --- USER
    U4 --- USER

    %% ---------- Atributos HABITACIÓN ----------
    H1(("id *PK"))
    H2(("number Único"))
    H3(("type<br/>INDIVIDUAL | DOUBLE"))
    H1 --- ROOM
    H2 --- ROOM
    H3 --- ROOM

    %% ---------- Atributos RESIDENTE ----------
    R1(("id *PK"))
    R2(("photo · firstName<br/>lastName · age"))
    R3(("dependencyGrade<br/>SIN_GRADO|I|II|III"))
    R4(("Address<br/>street · city · postalCode"))
    R5(("ReferenceRelative<br/>name · relationship · phone"))
    R6(("professional"))
    R7(("room_id +FK"))
    R1 --- RES
    R2 --- RES
    R3 --- RES
    R4 --- RES
    R5 --- RES
    R6 --- RES
    R7 --- RES

    %% ---------- Atributos INFORME ----------
    I1(("id *PK"))
    I2(("content"))
    I3(("author<br/>(email del usuario)"))
    I4(("createdAt"))
    I5(("resident_id +FK"))
    I1 --- REP
    I2 --- REP
    I3 --- REP
    I4 --- REP
    I5 --- REP
```

**Cardinalidades (Chen):**

| Relación | Cardinalidad | Participación |
|---|---|---|
| USUARIO — ADMINISTRA — API | 1 : N | lógica (no hay FK en BD) |
| HABITACIÓN — ALOJA — RESIDENTE | 1 : N | total por lado residente (`room_id` nullable → parcial por lado habitación) |
| RESIDENTE — TIENE — INFORME | 1 : N | total por lado informe (`resident_id NOT NULL`) |

---

## 3. Diagrama de patas de gallo (Crow's Foot)

Modelo físico/relacional. Símbolos: `||` exactamente uno, `o{` cero o muchos, `o|` cero o uno.

```mermaid
erDiagram
    USERS ||--o{ REPORTS : "redacta (lógico — author, sin FK)"

    ROOMS ||--o{ RESIDENTS : "aloja (FK room_id, nullable)"
    RESIDENTS ||--o{ REPORTS : "genera (FK resident_id, NOT NULL)"

    USERS {
        bigint id PK
        varchar email UK
        varchar password "hash BCrypt"
        varchar role "enum Role = ADMIN"
    }

    ROOMS {
        bigint id PK
        varchar number UK "número de habitación"
        varchar type "enum RoomType: INDIVIDUAL (cap 1) / DOUBLE (cap 2)"
    }

    RESIDENTS {
        bigint id PK
        varchar photo "URL"
        varchar firstName "NOT NULL"
        varchar lastName "NOT NULL"
        int age "NOT NULL"
        varchar dependencyGrade "enum: SIN_GRADO, GRADO_I, GRADO_II, GRADO_III"
        varchar street "Value Object Address"
        varchar city "Value Object Address"
        varchar postalCode "Value Object Address"
        varchar relName "Value Object ReferenceRelative"
        varchar relationship "parentesco"
        varchar phone "teléfono familiar"
        varchar professional "profesional de referencia (texto)"
        bigint room_id FK "NULL = sin habitación asignada"
    }

    REPORTS {
        bigint id PK
        text content "NOT NULL (Lob)"
        varchar author "email del usuario autenticado"
        datetime createdAt "NOT NULL, no actualizable"
        bigint resident_id FK "NOT NULL"
    }
```

**Notas del modelo físico:**

- `Address` y `ReferenceRelative` son `@Embeddable`, sus columnas viven **dentro de la tabla `residents`** (no hay tablas independientes).
- **Capacidad y ocupación NO se persisten**: la capacidad deriva de `rooms.type` y la ocupación se cuenta con `COUNT(residents.room_id)`.
- `USERS → REPORTS` es una relación **lógica** (`reports.author` guarda el email como texto, sin clave foránea).
- `users`, `rooms`, `residents` y `reports` se crean con `ddl-auto=update`; `data.sql` siembra el admin y las habitaciones con `INSERT IGNORE` (idempotente).

---

## 4. Diagrama de interacción usuario–interfaz

Secuencia completa: login, uso autenticado, regla de negocio de aforo y renovación de token.

```mermaid
sequenceDiagram
    actor A as Administrador
    participant UI as Interfaz Vue 3 (:5173)
    participant API as API Spring Boot (:8080)
    participant SEC as Cadena de seguridad<br/>(Basic / JWT / TokenRefreshFilter)
    participant BD as MySQL (Docker)

    rect rgb(230, 240, 255)
    Note over A,BD: 1. Autenticación
    A->>UI: Introduce email y contraseña
    UI->>API: POST /api/v1/login (HTTP Basic)
    API->>SEC: Autenticación + BCrypt
    SEC->>BD: SELECT * FROM users WHERE email = ?
    BD-->>SEC: usuario + hash BCrypt
    SEC-->>UI: 200 OK { "token": "<JWT HS512>" }
    UI->>UI: Guarda el token y lo añade a Authorization: Bearer
    end

    rect rgb(230, 255, 230)
    Note over A,BD: 2. Consulta de residentes
    A->>UI: Abre la lista de residentes
    UI->>API: GET /api/v1/residents (Bearer)
    API->>SEC: Valida firma y caducidad del JWT
    SEC->>API: Autenticado (rol ADMIN)
    API->>BD: SELECT * FROM residents
    BD-->>API: filas
    API-->>UI: 200 [ { ... } ]
    UI-->>A: Muestra el listado
    end

    rect rgb(255, 240, 230)
    Note over A,BD: 3. Asignar residente a habitación (regla de negocio)
    A->>UI: Selecciona habitación y residente
    UI->>API: POST /api/v1/rooms/{roomId}/residents/{residentId}
    API->>BD: carga habitación y residente
    alt Ocupación < capacidad
        API->>BD: UPDATE residents SET room_id = ?
        API-->>UI: 200 OK (habitación actualizada)
        UI-->>A: Confirmación de asignación
    else Habitación completa (ocupación >= capacidad)
        API-->>UI: 409 Conflict "habitación completa"
        UI-->>A: Mensaje de error en la interfaz
    end
    end

    rect rgb(245, 230, 255)
    Note over A,BD: 4. Creación de informe
    A->>UI: Escribe el informe de un residente
    UI->>API: POST /api/v1/reports { residentId, content }
    API->>BD: INSERT INTO reports (author = email del JWT, createdAt)
    API-->>UI: 201 Created (informe)
    end

    rect rgb(255, 255, 220)
    Note over API,UI: 5. Renovación de token (sin re-login)
    API-->>UI: respuesta con cabecera X-Refresh-Token
    UI->>UI: Sustituye el token guardado
    Note over A,UI: El administrador sigue navegando sin volver a iniciar sesión
    end
```

---

## 5. Diagrama de flujo de trabajo

Flujo de actividad del sistema, desde el arranque hasta cada operación del CRM.

```mermaid
flowchart TD
    START([Arranque: ./mvnw spring-boot:run]) --> DOCKER{"Docker Desktop<br/>en marcha?"}
    DOCKER -- no --> FAILDB[("No hay MySQL:<br/>la app falla al conectar")] --> START
    DOCKER -- sí --> COMPOSE["Docker Compose levanta<br/>el contenedor MySQL"]
    COMPOSE --> SEED["data.sql (idempotente):<br/>admin@eldercare.com + habitaciones"]
    SEED --> READY["API disponible en<br/>http://localhost:8080/api/v1"]

    READY --> LOGIN["POST /login (HTTP Basic)"]
    LOGIN --> CRED{"¿Credenciales<br/>válidas?"}
    CRED -- no --> E401[("401 Unauthorized")] --> LOGIN
    CRED -- sí --> JWT["JWT HS512 (15 min)"]

    JWT --> OP{"¿Operación?"}

    OP -- "Gestionar residentes" --> RES_OP["CRUD /residents<br/>alta · listado · edición · baja"]
    RES_OP --> VAL{"¿Datos válidos?"}
    VAL -- no --> E400[("400 validación")] --> RES_OP
    VAL -- sí --> OK1[("2xx + JSON")] --> OP

    OP -- "Gestionar habitaciones" --> ROOM_OP["CRUD /rooms<br/>alta · consulta · edición · baja"]
    ROOM_OP --> OK2[("2xx + JSON")] --> OP

    OP -- "Asignar residente" --> ASIG["POST /rooms/{roomId}/residents/{residentId}"]
    ASIG --> EXIST{"¿Habitación y<br/>residente existen?"}
    EXIST -- no --> E404[("404 Not Found")] --> ASIG
    EXIST -- sí --> CAP{"ocupación < capacidad<br/>(tipo de habitación)?"}
    CAP -- no --> E409[("409 RoomFullException<br/>'habitación completa'")] --> OP
    CAP -- sí --> ASSIGN["resident.room_id = roomId"] --> OK3[("200 habitación")] --> OP

    OP -- "Retirar residente" --> REMOVE["DELETE /rooms/{roomId}/residents/{residentId}"]
    REMOVE --> ASSIGN2["resident.room_id = null"] --> OK4[("200 habitación")] --> OP

    OP -- "Crear informe" --> REP_OP["POST /reports { residentId, content }"]
    REP_OP --> EXIST2{"¿Residente<br/>existe?"}
    EXIST2 -- no --> E404B[("404 Not Found")] --> REP_OP
    EXIST2 -- sí --> SAVE["author = usuario autenticado<br/>createdAt = ahora"]
    SAVE --> OK5[("201 Created")] --> OP

    OP -- "Consultar informes" --> HIST["GET /residents/{id}/reports<br/>ordenado por fecha desc"]
    HIST --> OK6[("2xx listado")] --> OP

    OP -- "Cerrar sesión" --> LOGOUT["El frontend descarta el JWT"]
    LOGOUT --> END([Sesión terminada])

    OP -.->|"respuesta autenticada"| REF["TokenRefreshFilter añade<br/>X-Refresh-Token"]
    REF -.-> JWT
```

---

## 6. Diagrama de flujo de información (DFD)

Diagrama de flujo de datos de nivel 1: entidades externas, procesos, almacenes de datos y flujos.

```mermaid
flowchart LR
    ADMIN(("Administrador<br/>(entidad externa)"))

    subgraph FRONT["Interfaz Vue 3 (frontera del sistema)"]
        UI["Front-end<br/>presentación"]
    end

    subgraph SYS["Sistema ElderCare (API Spring Boot)"]
        P1{"P1<br/>Autenticar<br/>y emitir JWT"}
        P2{"P2<br/>Gestionar<br/>residentes"}
        P3{"P3<br/>Gestionar habitaciones<br/>y asignación (aforo)"}
        P4{"P4<br/>Elaborar y consultar<br/>informes"}
    end

    D1[("D1<br/>users")]
    D2[("D2<br/>residents")]
    D3[("D3<br/>rooms")]
    D4[("D4<br/>reports")]

    ADMIN -->|"credenciales (email, contraseña)"| UI
    ADMIN -->|"altas, ediciones, bajas,<br/>asignaciones, textos de informes"| UI
    UI -->|"1. petición de login"| P1
    UI -->|"2. datos de residente<br/>(JSON)"| P2
    UI -->|"3. datos de habitación ·<br/>comando de asignación"| P3
    UI -->|"4. contenido del informe"| P4

    P1 -->|"consulta credenciales"| D1
    D1 -->|"email + hash BCrypt + rol"| P1
    P1 -->|"token JWT firmado"| UI
    UI -->|"Authorization: Bearer"| P2
    UI -->|"Authorization: Bearer"| P3
    UI -->|"Authorization: Bearer"| P4

    P2 -->|"lee/escribe ficha<br/>y dirección/familiar"| D2
    P2 -->|"referencia de habitación<br/>(room_id)"| D2
    P3 -->|"lee tipo y nº de habitación"| D3
    P3 -->|"cuenta ocupación"| D2
    P3 -->|"graba room_id si hay<br/>aforo libre · 409 si no"| D2
    P3 -->|"operación completada"| D2
    P4 -->|"valida residente"| D2
    P4 -->|"graba content, author,<br/>createdAt"| D4
    D4 -->|"historial ordenado por fecha"| P4
    P4 -->|"listado de informes"| UI
    P2 -->|"listado / ficha"| UI
    P3 -->|"estado de habitación<br/>(capacidad, ocupación, full)"| UI
    UI -->|"JSON de respuesta"| ADMIN
```

**Almacenes de datos:**

| ID | Tabla | Contenido principal |
|---|---|---|
| D1 | `users` | email, hash BCrypt, rol `ADMIN` |
| D2 | `residents` | datos personales, `Address`, `ReferenceRelative`, `room_id` |
| D3 | `rooms` | número único, tipo (capacidad derivada) |
| D4 | `reports` | contenido, autor, fecha, `resident_id` |

---

*Documento generado con fines docentes/diseño. Fuente: código fuente del backend ElderCare (`src/main/java/juanim/dev/eldercare`) y `readme.md` del repositorio.*
