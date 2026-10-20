# Rooms (habitaciones)

> Wiki del backend **ElderCare** — módulo de habitaciones: `RoomEntity`, el enum `RoomType`, la regla de negocio de aforo y la asignación/retirada de residentes.
> Ficheros de referencia: `src/main/java/juanim/dev/eldercare/room/**`.

---

## 1. Resumen

Las **habitaciones** modelan la infraestructura del centro. Junto al CRUD básico, este módulo contiene la **únicas regla de negocio explícita del backend**: no se puede asignar un residente a una habitación que ya está completa (`409 Conflict`).

| Endpoint | Método | Descripción |
|---|---|---|
| `/api/v1/rooms` | GET | Lista todas las habitaciones |
| `/api/v1/rooms/{id}` | GET | Obtiene una habitación |
| `/api/v1/rooms` | POST | Crea una habitación (`201`) |
| `/api/v1/rooms/{id}` | PUT | Actualiza una habitación |
| `/api/v1/rooms/{id}` | DELETE | Elimina una habitación (`204`) |
| `/api/v1/rooms/{roomId}/residents/{residentId}` | POST | Asigna un residente a la habitación (`409` si está completa) |
| `/api/v1/rooms/{roomId}/residents/{residentId}` | DELETE | Retira un residente de la habitación |

---

## 2. Componentes del módulo

| Fichero | Rol |
|---|---|
| `RoomEntity.java` | Entidad JPA (`@Table(name = "rooms")`) |
| `RoomType.java` | Enum con la **capacidad** asociada a cada tipo |
| `dtos/RoomDTORequest.java` | `record` de entrada (`number` + `type`) |
| `dtos/RoomDTOResponse.java` | `record` de salida con `capacity`, `occupancy` y `full` |
| `RoomMapper.java` | `Entity ⇄ DTO` y **cálculo** de capacidad/ocupación/estado |
| `implementations/RoomService.java` | Interfaz (CRUD + `assignResident` / `removeResident`) |
| `RoomServiceImpl.java` | Implementación y **control de aforo** |
| `RoomController.java` | Endpoints REST |
| `RoomRepository.java` | `JpaRepository` + `existsByNumber` |
| `exceptions/RoomFullException.java` | Excepción de negocio (`RuntimeException`) |

---

## 3. Modelo de dominio

### 3.1 `RoomEntity`

```java
@Entity @Table(name = "rooms")
public class RoomEntity {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String number;          // ej. "101A", "201B"

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private RoomType type;          // INDIVIDUAL | DOUBLE

    @OneToMany(mappedBy = "room")
    private List<ResidentEntity> residents = new ArrayList<>();
}
```

| Campo | Tipo | Restricción | Observaciones |
|---|---|---|---|
| `id` | `Long` | PK, `IDENTITY` | |
| `number` | `String` | `NOT NULL`, **único** | Identificador legible de la habitación |
| `type` | enum | `NOT NULL` | Texto en BD (`INDIVIDUAL`, `DOUBLE`) |
| `residents` | `List<ResidentEntity>` | `@OneToMany(mappedBy = "room")` | Lado inverso de la relación; la FK vive en `residents.room_id` |

### 3.2 `RoomType`: la capacidad vive en el enum

```java
public enum RoomType {
    INDIVIDUAL(1),
    DOUBLE(2);

    private final int capacity;
    public int getCapacity() { return capacity; }
}
```

La **capacidad no se guarda en la tabla**: se deriva del tipo. Así es imposible tener una habitación cuya capacidad no concuerde con su tipo.

### 3.3 Relación con `Residents`

```mermaid
erDiagram
    ROOMS ||--o{ RESIDENTS : "aloja (FK room_id, nullable)"

    ROOMS {
        bigint id PK
        varchar number UK "NOT NULL, único"
        varchar type "INDIVIDUAL (cap 1) / DOUBLE (cap 2)"
    }

    RESIDENTS {
        bigint id PK
        varchar firstName
        varchar lastName
        bigint room_id FK "NULL = sin habitación"
    }
```

---

## 4. Capacidad, ocupación y estado: todo calculado

**Nada de esto se persiste.** El `RoomMapper` lo computa en cada respuesta a partir del tipo y de la lista de residentes:

```java
int capacity  = e.getType() != null ? e.getType().getCapacity() : 0;
int occupancy = e.getResidents() != null ? e.getResidents().size() : 0;
return new RoomDTOResponse(e.getId(), e.getNumber(), e.getType(), capacity, occupancy,
        occupancy >= capacity);   // full
```

| Dato | Origen |
|---|---|
| `capacity` | `RoomType.getCapacity()` (1 o 2) |
| `occupancy` | `residents.size()` (cuántos apuntan a esta habitación) |
| `full` | `occupancy >= capacity` |

Ventaja: **evita estados inconsistentes** (no hay que mantener un contador sincronizado con las altas y bajas). Respuesta ejemplo:

```json
{ "id": 4, "number": "201B", "type": "DOUBLE", "capacity": 2, "occupancy": 1, "full": false }
```

---

## 5. Regla de negocio: control de aforo

```mermaid
flowchart TD
    REQ["POST /rooms/{roomId}/residents/{residentId}"] --> R["RoomServiceImpl.assignResident()"]
    R --> RQ{"¿Existe la<br/>habitación?"}
    RQ -- no --> E404A[("404<br/>'Habitación no encontrada'")]
    RQ -- sí --> RS{"¿Existe el<br/>residente?"}
    RS -- no --> E404B[("404<br/>'Residente no encontrado'")]
    RS -- sí --> CAP{"occupants >= capacity<br/>(room.type.capacity)?"}
    CAP -- sí --> FULL["throw RoomFullException<br/>'habitación completa'"] --> E409[("409 Conflict")]
    CAP -- no --> SET["resident.room = room<br/>residentRepository.save()<br/>room.residents.add(resident)"] --> OK[("200 OK<br/>habitación actualizada")]
```

- La comprobación es `room.getResidents().size() >= room.getType().getCapacity()`.
- Se lanza `RoomFullException` (excepción de negocio propia, `RuntimeException`), que el `GlobalExceptionHandler` traduce a **409**:

```json
{
  "timestamp": "2026-10-20T10:00:00Z",
  "status": 409,
  "error": "Conflict",
  "message": "habitación completa"
}
```

### Secuencia completa de asignación

```mermaid
sequenceDiagram
    actor A as Administrador
    participant C as RoomController
    participant S as RoomServiceImpl
    participant RR as ResidentRepository
    participant RRP as RoomRepository
    participant BD as MySQL

    A->>C: POST /rooms/4/residents/3 (Bearer)
    C->>S: assignResident(4, 3)
    S->>RRP: findById(4) → habitación
    S->>RR: findById(3) → residente
    alt Habitación llena (ocupación ≥ capacidad)
        S-->>C: throw RoomFullException
        C-->>A: 409 Conflict "habitación completa"
    else Hay hueco
        S->>S: resident.room = room
        S->>RR: save(resident)
        RR->>BD: UPDATE residents SET room_id = 4 WHERE id = 3
        S->>S: room.residents.add(resident)
        S-->>C: RoomDTOResponse (occupancy +1)
        C-->>A: 200 OK (habitación actualizada)
    end
```

### Retirada de un residente

`DELETE /rooms/{roomId}/residents/{residentId}` → `removeResident()`:

1. Carga habitación y residente (404 si alguno no existe).
2. **Solo actúa si el residente está realmente en esa habitación** (`resident.getRoom().getId().equals(roomId)`); en caso contrario la operación es un no-op.
3. Pone `resident.room = null`, guarda y lo quita de la lista de la habitación.
4. Devuelve la habitación actualizada (`200 OK`).

---

## 6. Endpoints en detalle

### `POST /rooms` (crear)

```json
{ "number": "104A", "type": "INDIVIDUAL" }
```

Validación (`RoomDTORequest`): `number` `@NotBlank`, `type` `@NotNull`. Respuesta `201` con `capacity` calculada y `occupancy: 0`.

### `PUT /rooms/{id}` (editar)

Mismo cuerpo; muta la entidad existente (`RoomMapper.updateEntity`). ⚠️ Bajar el tipo de una habitación ocupada **no reubica** a nadie: `occupancy` puede superar `capacity` y `full` quedará en `true`.

### `DELETE /rooms/{id}`

`204 No Content`. ⚠️ No hay cascada configurada: eliminar una habitación con residentes asignados puede fallar por la clave foránea `residents.room_id`.

### Asignar / retirar

Ver la sección 5. Ambos devuelven la **habitación** completa (no el residente).

---

## 7. Repositorio y siembra

```java
public interface RoomRepository extends JpaRepository<RoomEntity, Long> {
    boolean existsByNumber(String number);   // números duplicados
}
```

- `existsByNumber` está disponible para evitar números repetidos (la restricción `unique` de la BD es la garantía final).
- En producción, las habitaciones se **siembran con `data.sql`** (`INSERT IGNORE`, idempotente): 3 individuales (`101A`, `102A`, `103A`) y 5 dobles (`201B`…`302A`), porque son infraestructura fija que rara vez cambia.

---

## 8. Decisiones de diseño y limitaciones

- **Capacidad/ocupación no persistidas** (computadas): consistencia garantizada sin triggers ni contadores.
- **Una única regla de negocio explícita** (aforo), centralizada en `RoomServiceImpl`.
- **Sin reserva ni historial**: no se guarda cuándo entró o salió un residente de una habitación.
- **Sin bloqueo pesimista**: dos peticiones simultáneas de asignación contra la misma habitación casi llena podrían superar la capacidad transitoriamente; para el MVP no se considera necesario (`SELECT ... FOR UPDATE` o un constraint sería la evolución).
- **Cascadas inexistentes**: borrar habitaciones o residentes con referencias cruzadas depende de las claves foráneas de la BD.
- El frontend muestra el estado `full` en `RoomsView` y avisa al asignar desde `ResidentDetailView`.

---
