# Residents (gestión de residentes)

> Wiki del backend **ElderCare** — módulo de residentes: `ResidentEntity`, sus *value objects*, DTOs, mapper, servicio y controlador.
> Ficheros de referencia: `src/main/java/juanim/dev/eldercare/resident/**`.

---

## 1. Resumen

El módulo **Resident** es el eje vertebrador del CRM: mantiene la ficha de cada persona que reside en el geriátrico (datos personales, grado de dependencia, domicilio anterior, familiar y profesional de referencia) y su **habitación asignada**. Expone un CRUD completo protegido por JWT.

| Endpoint | Método | Descripción |
|---|---|---|
| `/api/v1/residents` | GET | Lista todos los residentes |
| `/api/v1/residents/{id}` | GET | Obtiene un residente |
| `/api/v1/residents` | POST | Crea un residente (`201`) |
| `/api/v1/residents/{id}` | PUT | Actualiza un residente |
| `/api/v1/residents/{id}` | DELETE | Elimina un residente (`204`) |

---

## 2. Componentes del módulo

| Fichero | Rol |
|---|---|
| `ResidentEntity.java` | Entidad JPA (`@Table(name = "residents")`) |
| `valueObject/Address.java` | VO `@Embeddable`: calle, ciudad, código postal |
| `valueObject/ReferenceRelative.java` | VO `@Embeddable`: nombre, parentesco, teléfono del familiar |
| `valueObject/DependencyGrade.java` | Enum del grado de dependencia (con descripción legible) |
| `dtos/ResidentDTORequest.java` | `record` de entrada, con validaciones Jakarta |
| `dtos/ResidentDTOResponse.java` | `record` de salida (plano, con campos calculados) |
| `ResidentMapper.java` | `Entity ⇄ DTO` (request / response) |
| `implementations/ResidentService.java` | Interfaz del servicio |
| `ResidentServiceImpl.java` | Implementación: CRUD + `getOrThrow` (404) |
| `ResidentController.java` | Endpoints REST |
| `ResidentRepository.java` | `JpaRepository<ResidentEntity, Long>` |

---

## 3. Modelo de dominio

### 3.1 `ResidentEntity`

```java
@Entity @Table(name = "residents")
public class ResidentEntity {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String photo;                                  // URL (pendiente de subir a BD)

    @Column(nullable = false) private String firstName;
    @Column(nullable = false) private String lastName;
    @Column(nullable = false) private Integer age;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false) private DependencyGrade dependencyGrade;

    @Embedded private Address address;                     // VO embebido
    @Embedded private ReferenceRelative referenceRelative; // VO embebido

    private String professional;                           // texto (futuro: entidad)

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "room_id")
    private RoomEntity room;                               // nullable = sin habitación
}
```

| Campo | Tipo | Restricción | Observaciones |
|---|---|---|---|
| `id` | `Long` | PK, autoincremental | `IDENTITY` |
| `photo` | `String` | — | URL de la foto; pendiente de persistir el archivo |
| `firstName` / `lastName` | `String` | `NOT NULL` | Obligatorios |
| `age` | `Integer` | `NOT NULL` | Validado además como `@Positive` en el DTO |
| `dependencyGrade` | enum | `NOT NULL` | Guardado como **texto** (`EnumType.STRING`) |
| `address` | `@Embedded` | — | Columnas `street`, `city`, `postalCode` **dentro de `residents`** |
| `referenceRelative` | `@Embedded` | — | Columnas `name`, `relationship`, `phone` dentro de `residents` |
| `professional` | `String` | — | Nombre del profesional de referencia (por ahora, solo texto) |
| `room` | `@ManyToOne` LAZY | FK `room_id`, **nullable** | Cargar la habitación es opcional |

### 3.2 `DependencyGrade` (enum)

| Valor | Descripción (`getDescription()`) |
|---|---|
| `SIN_GRADO` | Sin grado de dependencia |
| `GRADO_I` | Dependencia leve |
| `GRADO_II` | Dependencia moderada |
| `GRADO_III` | Dependencia severa |

El enum lleva un texto asociado que el `Mapper` copia al campo `dependencyGradeDescription` de la respuesta, para que el cliente no tenga que traducir los códigos.

### 3.3 Value Objects embebidos

`Address` y `ReferenceRelative` son clases `@Embeddable` de Lombok (`@Builder`, getters/setters). **No son tablas**: JPA "aplana" sus columnas dentro de `residents`. Ventajas: el dominio modela conceptos ricos (una dirección compuesta) mientras la BD sigue siendo una tabla única y plana.

### 3.4 Relación con `Room`

```mermaid
erDiagram
    ROOMS ||--o{ RESIDENTS : "aloja (FK room_id, nullable)"

    RESIDENTS {
        bigint id PK
        varchar photo
        varchar firstName
        varchar lastName
        int age
        varchar dependencyGrade "SIN_GRADO, GRADO_I, GRADO_II, GRADO_III"
        varchar street "Address (embebido)"
        varchar city "Address (embebido)"
        varchar postalCode "Address (embebido)"
        varchar name "ReferenceRelative (embebido)"
        varchar relationship "parentesco"
        varchar phone "teléfono del familiar"
        varchar professional "texto, no entidad"
        bigint room_id FK "NULL = sin habitación"
    }
```

- La relación es **`@ManyToOne(LAZY)`**: un residente pertenece como mucho a una habitación; una habitación aloja a muchos.
- **La asignación no se hace en este módulo**, sino en el de habitaciones (`POST /rooms/{roomId}/residents/{residentId}`); aquí `room_id` solo se lee (o se pone a `null` al retirarlo).

---

## 4. DTOs y validación

### `ResidentDTORequest` (entrada)

Campos planos (los VOs se "descomponen": `street/city/postalCode`, `familyName/relationship/phone`) con anotaciones Jakarta:

| Campo | Validación |
|---|---|
| `firstName`, `lastName` | `@NotBlank` |
| `age` | `@NotNull @Positive` |
| `dependencyGrade` | `@NotNull` (el enum llega como texto: `"GRADO_II"`) |
| `photo`, dirección, familiar, `professional` | opcionales |

### `ResidentDTOResponse` (salida)

Además de los datos planos, añade tres campos **calculados** por el mapper:

- `dependencyGradeDescription`: texto legible del grado.
- `roomNumber`: número de la habitación asignada, o `null` si no tiene.

```json
{
  "id": 3,
  "photo": "https://.../ana.jpg",
  "firstName": "Ana",
  "lastName": "García López",
  "age": 84,
  "dependencyGrade": "GRADO_II",
  "dependencyGradeDescription": "Dependencia moderada",
  "street": "Calle Mayor 12",
  "city": "Gijón",
  "postalCode": "33201",
  "familyName": "Luis García",
  "relationship": "hijo",
  "phone": "600111222",
  "professional": "Dra. Martínez",
  "roomNumber": "201B"
}
```

---

## 5. Mapper

`ResidentMapper` (`@Component`) es la pieza que aísla el modelo de persistencia de la API pública:

```mermaid
flowchart LR
    REQ["ResidentDTORequest<br/>(JSON plano)"] -->|"toEntity()"| ENT["ResidentEntity<br/>con Address y ReferenceRelative<br/>construidos con @Builder"]
    ENT -->|"save()"| BD[("residents")]
    BD --> ENT2["ResidentEntity (cargada)"]
    ENT2 -->|"toResponse()"| RES["ResidentDTOResponse<br/>+ dependencyGradeDescription<br/>+ roomNumber"]
    REQ2["ResidentDTORequest"] -->|"updateEntity(entity, req)<br/>(muta la entidad existente)"| ENT2
```

- `toEntity(request)`: construye la entidad anidando los VOs con `Builder`.
- `updateEntity(entity, request)`: **muta** la entidad ya cargada (se usa en el `PUT`, sobre la entidad gestionada por la transacción).
- `toResponse(entity)`: protege los nulos (si `address` o el grado vienen vacíos, devuelve campos en blanco/`null`) y traduce la relación con `Room` a `roomNumber`.

---

## 6. Servicio

`ResidentServiceImpl` (`@Service` + `@RequiredArgsConstructor`):

| Método | Transacción | Lógica |
|---|---|---|
| `create` | `@Transactional` | `save(mapper.toEntity(request))` → respuesta |
| `findAll` | `readOnly = true` | `findAll()` + map a DTO |
| `findById` | `readOnly = true` | `getOrThrow(id)` |
| `update` | `@Transactional` | `getOrThrow` → `mapper.updateEntity` → `save` |
| `delete` | `@Transactional` | `getOrThrow` → `delete` |

```java
private ResidentEntity getOrThrow(Long id) {
    return repository.findById(id)
            .orElseThrow(() -> new ResponseStatusException(
                    HttpStatus.NOT_FOUND, "Residente no encontrado: " + id));
}
```

`getOrThrow` centraliza el **404**: cualquier id inexistente en `GET/PUT/DELETE` lanza `ResponseStatusException(NOT_FOUND)`.

### Secuencia de creación

```mermaid
sequenceDiagram
    actor A as Administrador
    participant C as ResidentController
    participant S as ResidentServiceImpl
    participant M as ResidentMapper
    participant R as ResidentRepository
    participant BD as MySQL

    A->>C: POST /api/v1/residents (JSON + Bearer)
    C->>C: @Valid valida el DTO (@NotBlank, @Positive...)
    alt Datos inválidos
        C-->>A: 400 Bad Request (GlobalExceptionHandler)
    else Datos correctos
        C->>S: create(request)
        S->>M: toEntity(request)
        M-->>S: ResidentEntity (con VOs anidados)
        S->>R: save(entity)
        R->>BD: INSERT INTO residents ...
        BD-->>R: entidad con id
        R-->>S: entidad persistida
        S->>M: toResponse(entity)
        M-->>S: ResidentDTOResponse
        S-->>C: DTO
        C-->>A: 201 Created + JSON
    end
```

---

## 7. Respuestas y errores

| Caso | Código | Cuerpo |
|---|---|---|
| Alta correcta | `201 Created` | JSON del residente |
| Consulta / edición | `200 OK` | JSON del residente (o lista) |
| Baja | `204 No Content` | vacío |
| Campos inválidos | `400 Bad Request` | `message: "Datos no válidos"` + mapa `fields` |
| Id inexistente | `404 Not Found` | `"Residente no encontrado: {id}"` |

Ejemplo de `400` (salida del `GlobalExceptionHandler`):

```json
{
  "timestamp": "2026-10-20T10:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Datos no válidos",
  "fields": { "firstName": "no debe estar en blanco", "age": "debe ser positivo" }
}
```

---

## 8. Notas de diseño y decisiones

- **Fetch LAZY de la habitación**: al listar residentes no se carga la `RoomEntity` completa; solo se necesita `room.getNumber()` para la respuesta.
- **`professional` es texto**, no entidad: decisión consciente del MVP (el diseño queda listo para promoverlo a entidad).
- **`photo` es una URL**: la subida de imágenes queda pendiente (comentario en la entidad).
- **La relación con informes**: cada `Report` apunta a un residente (`resident_id NOT NULL`); **eliminar un residente con informes puede fallar por clave foránea**, ya que no hay cascada configurada.
- El repositorio no define consultas propias: usa las genéricas de `JpaRepository` (`findAll`, `findById`, `save`, `delete`).

---
