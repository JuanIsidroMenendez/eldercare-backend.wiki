# Login page

> Wiki del backend **ElderCare** — Autenticación y login.
> Alcance: todo lo relacionado con `POST /login`, la cadena de seguridad de Spring Security y el uso del JWT en el resto de la API.
> Basado en el código real de `src/main/java/juanim/dev/eldercare` (no se ha modificado ningún fichero de código para escribir esta página).

---

## 1. Resumen

ElderCare usa autenticación **sin estado (*stateless*)** basada en **JWT (JSON Web Token)** firmado con **HS512**:

1. El cliente envía sus credenciales al endpoint de **login** mediante *HTTP Basic*.
2. Spring Security valida el usuario contra la base de datos (`JpaUserDetailsService` + cifrado **BCrypt**).
3. El servidor responde con un **token JWT firmado**, con una caducidad de **15 minutos**.
4. El cliente incluye ese token en cada petición protegida: `Authorization: Bearer <token>`.
5. Un filtro de refresco (`TokenRefreshFilter`) añade en cada respuesta autenticada una cabecera `X-Refresh-Token` con un token nuevo, para prolongar la sesión **sin volver a hacer login**.

No hay registro de usuarios (alcance MVP): existe **un único usuario administrador** siembrado por `data.sql`.

---

## 2. Componentes involucrados

| Fichero | Paquete | Responsabilidad |
|---|---|---|
| `AuthController.java` | `auth` | Endpoint `POST /api/v1/login`; devuelve el token |
| `TokenService.java` | `auth` | Genera (`generateToken`) y renueva (`renewToken`) los JWT con `JwtEncoder` (Nimbus) |
| `TokenRefreshFilter.java` | `auth` | Filtro que añade `X-Refresh-Token` a las respuestas autenticadas |
| `TokenAuthDTOResponse.java` | `auth.dtos` | `record` de respuesta: `{ "token": "..." }` |
| `SecurityConfiguration.java` | `config` | `SecurityFilterChain`, CORS, CSRF, `JwtEncoder`/`JwtDecoder`, `PasswordEncoder` |
| `JpaUserDetailsService.java` | `security` | Carga el usuario desde la BD por email (`UserDetailsService`) |
| `User.java` / `UserRepository.java` / `Role.java` | `user` | Entidad `users` (email, password BCrypt, rol) y su repositorio |
| `data.sql` | `resources` | Siembra idempotente del admin (`INSERT IGNORE`) |

**Configuración relacionada**

| Propiedad | Valor | Descripción |
|---|---|---|
| `api-endpoint` | `api/v1` | Prefijo base de todos los endpoints |
| `jwt.key` | `${JWT_KEY:eldercare-secret-key-...-64-characters}` | Secreto de firma HS512 (mínimo 64 caracteres). Se puede sobreescribir con la variable de entorno `JWT_KEY` |
| `spring.profiles.active` | `mysql` | Perfil por defecto (H2 se usa en tests) |

---

## 3. Flujo de login, paso a paso

```mermaid
sequenceDiagram
    actor A as Administrador
    participant C as Cliente (frontend Vue / curl)
    participant F as Spring Security<br/>(SecurityFilterChain)
    participant AC as AuthController<br/>POST /api/v1/login
    participant UDS as JpaUserDetailsService
    participant BD as MySQL (tabla users)
    participant TS as TokenService

    A->>C: introduce email y contraseña
    C->>F: POST /api/v1/login<br/>Authorization: Basic base64(email:contraseña)
    F->>UDS: loadUserByUsername(email)
    UDS->>BD: SELECT * FROM users WHERE email = ?
    BD-->>UDS: usuario (hash BCrypt + rol)
    UDS-->>F: UserDetails (username, password hash, ROLE_ADMIN)
    F->>F: BCryptPasswordEncoder.matches(contraseña, hash)
    alt Credenciales correctas
        F->>AC: Authentication autenticado
        AC->>TS: generateToken(authentication)
        TS-->>AC: JWT firmado (HS512, 15 min)
        AC-->>C: 200 OK { "token": "<JWT>" }
        C->>C: guarda el token y lo usa como Bearer
    else Credenciales incorrectas / usuario inexistente
        F-->>C: 401 Unauthorized
    end
```

---

## 4. Endpoint de login

### `POST /api/v1/login`

- **Autenticación de la petición:** *HTTP Basic* (usuario y contraseña en la cabecera `Authorization`).
- **Cuerpo:** ninguno.
- **Respuesta correcta:** `200 OK`

```json
{ "token": "eyJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJlbGRlcmNhcmUiLCJpYXQiOi..." }
```

- **Respuesta incorrecta:** `401 Unauthorized` (contraseña incorrecta o email inexistente).

**Prueba manual con `curl`:**

```bash
# 1. Login
curl -X POST http://localhost:8080/api/v1/login -u admin@eldercare.com:admin1234

# 2. Petición autenticada
curl http://localhost:8080/api/v1/residents \
  -H "Authorization: Bearer <JWT>"
```

> `AuthController` es mínimo: recibe el `Authentication` que Spring Security ya ha validado y delega en `TokenService.generateToken(...)`.

---

## 5. Validación de credenciales

`JpaUserDetailsService` implementa `UserDetailsService`:

```java
User user = userRepository.findByEmail(email)
        .orElseThrow(() -> new UsernameNotFoundException("Usuario no encontrado: " + email));

return org.springframework.security.core.userdetails.User
        .withUsername(user.getEmail())
        .password(user.getPassword())   // ya es el hash BCrypt
        .roles(user.getRole().name());  // añade el prefijo ROLE_ → ROLE_ADMIN
```

- La **contraseña nunca viaja ni se guarda en claro**: en la tabla `users` está como hash BCrypt (`$2b$10$...`).
- La comparación la hace internamente `DaoAuthenticationProvider` con el `BCryptPasswordEncoder` declarado en `SecurityConfiguration`.
- `.roles("ADMIN")` genera la autoridad **`ROLE_ADMIN`**, que se copia en el campo `scope` del JWT.
- El enum `Role` contiene `ADMIN` y `PROFESIONAL`; en la práctica solo se usa `ADMIN` (único rol del MVP).

**Usuario sembrado por `data.sql`** (idempotente, `INSERT IGNORE`):

| Campo | Valor |
|---|---|
| `email` | `admin@eldercare.com` |
| `password` | `admin1234` (guardada como hash BCrypt) |
| `role` | `ADMIN` |

---

## 6. Estructura del token (JWT)

Generado por `TokenService` con el `JwtEncoder` (Nimbus) configurado en `SecurityConfiguration`:

```java
JwtClaimsSet claims = JwtClaimsSet.builder()
        .issuer("eldercare")                       // emisor
        .issuedAt(now)                             // iat
        .expiresAt(now.plus(15, ChronoUnit.MINUTES)) // exp → 15 minutos
        .subject(subject)                          // sub = email del usuario
        .claim("scope", scope)                     // authorities: "ROLE_ADMIN"
        .build();

JwsHeader header = JwsHeader.with(MacAlgorithm.HS512).build();  // algoritmo de firma
```

| Parte | Contenido |
|---|---|
| **Header** | `{ "alg": "HS512" }` |
| **Payload** | `iss: eldercare`, `sub: admin@eldercare.com`, `scope: ROLE_ADMIN`, `iat`, `exp` (+15 min) |
| **Firma** | HMAC-SHA512 con la clave secreta `jwt.key` (64+ caracteres) |

**Comprobación del token en cada petición** (`SecurityConfiguration`):

```java
JwtDecoder jwtDecoder() {
    SecretKeySpec secretKey = new SecretKeySpec(key.getBytes(), "HmacSHA512");
    NimbusJwtDecoder decoder = NimbusJwtDecoder.withSecretKey(secretKey)
            .macAlgorithm(MacAlgorithm.HS512)
            .build();
    decoder.setJwtValidator(new JwtTimestampValidator(Duration.ZERO)); // caducidad estricta (sin tolerancia)
    return decoder;
}
```

Si la firma no coincide, el token está manipulado o ha caducado → **`401 Unauthorized`**.

---

## 7. Peticiones autenticadas

- Cualquier endpoint distinto de `/login`, `/error` y `/h2-console/**` exige estar autenticado: `anyRequest().authenticated()`.
- La cabecera debe ser: `Authorization: Bearer <JWT>`.
- **No hay sesión HTTP**: `SessionCreationPolicy.STATELESS`, CSRF deshabilitado (API sin cookies). Cada petición se valida por sí sola.

---

## 8. Renovación del token (`X-Refresh-Token`)

`TokenRefreshFilter` se registra **después** de `BearerTokenAuthenticationFilter`:

```java
.addFilterAfter(new TokenRefreshFilter(tokenService), BearerTokenAuthenticationFilter.class);
```

```java
if (authentication != null && authentication.getPrincipal() instanceof Jwt jwt) {
    response.setHeader("X-Refresh-Token", tokenService.renewToken(jwt));
}
```

- En **cada respuesta** a una petición autenticada con JWT, añade en la cabecera `X-Refresh-Token` un token **nuevo** (mismo `sub` y `scope`, nuevas `iat` y `exp`).
- El frontend sustituye el token guardado por el nuevo y sigue navegando **sin re-login**, mientras siga recibiendo respuestas.
- La cabecera está **expuesta vía CORS** (`cors.setExposedHeaders(List.of("X-Refresh-Token"))`), para que el navegador pueda leerla desde `http://localhost:5173`.

```mermaid
flowchart LR
    T1["JWT actual<br/>(a punto de caducar)"] --> P["Petición con<br/>Authorization: Bearer"]
    P --> V{"¿Token válido?"}
    V -- sí --> R["200/2xx + cabecera<br/>X-Refresh-Token (nuevo JWT)"]
    V -- no --> E[("401 Unauthorized<br/>→ re-login")]
    R --> T2["Nuevo JWT guardado<br/>por el cliente"] --> P
```

> **Renovar no es infinito:** si el usuario deja de usar la API durante más de 15 minutos, el token caduca y toca hacer login de nuevo (no existe *refresh token* persistido en el servidor).

---

## 9. Configuración de seguridad (CORS, CSRF, sesiones)

```mermaid
flowchart TB
    REQ["Petición entrante"] --> CORS{"CORS<br/>¿origen permitido?"}
    CORS -- "no (≠ :5173)" --> BLOCK[("403 / bloqueada")]
    CORS -- sí --> AUTH{"¿Requiere<br/>autenticación?"}
    AUTH -- "/error · /h2-console/**" --> OK["Pasa sin token"]
    AUTH -- "cualquier otra ruta" --> TOK{"Cabecera<br/>Authorization: Bearer válida?"}
    TOK -- "no / caducada" --> E401[("401 Unauthorized")]
    TOK -- sí --> JWT_OK["Jwt autenticado<br/>(estado sin sesión)"]
    JWT_OK --> REF["TokenRefreshFilter<br/>añade X-Refresh-Token"] --> CTRL["Controller → Service → BD"]
    OK --> CTRL
```

| Ajuste | Valor | Motivo |
|---|---|---|
| Origen permitido | `http://localhost:5173` (Vue/Vite) | Desarrollo del frontend en otro puerto |
| Métodos permitidos | `GET, POST, PUT, DELETE` | CRUD completo de la API |
| Cabeceras permitidas | `Authorization`, `Content-Type` | Token JWT y JSON |
| `allowCredentials` | `true` | Compatibilidad con el cliente |
| CSRF | **deshabilitado** | API stateless sin cookies |
| Sesiones | `STATELESS` | La identidad vive solo en el JWT |
| `frameOptions` | `sameOrigin` | Permite el consola H2 en desarrollo |

---

## 10. Códigos de estado relacionados con la autenticación

| Código | Cuándo ocurre |
|---|---|
| `200 OK` | Login correcto → se devuelve `{ "token": "..." }` |
| `401 Unauthorized` | Login incorrecto (email o contraseña), token ausente, **firma inválida** o **token caducado** |
| `403 Forbidden` | Petición desde un origen no permitido o sin permisos suficientes |
| `404 Not Found` | Ruta inexistente (o recursos no encontrados en el resto de la API) |

---

## 11. Pruebas automatizadas de la autenticación

| Test | Qué verifica |
|---|---|
| `auth/AuthControllerTest` | El endpoint `POST /login` devuelve el token |
| `auth/TokenServiceTest` | Claims del JWT (`iss`, `sub`, `exp`), algoritmo y firma |
| `auth/TokenRefreshFilterTest` | La cabecera `X-Refresh-Token` se añade solo cuando el principal es un `Jwt` |
| `security/JpaUserDetailsServiceTest` | Carga de usuario por email, autoridad `ROLE_ADMIN` y error si no existe |

Ejecutarlos: `./mvnw clean test` (el test de contexto requiere Docker para levantar MySQL con Testcontainers).

---

## 12. Decisiones de diseño y limitaciones

- **Un único rol efectivo (`ADMIN`)**: no hay registro ni gestión de usuarios; el enum ya prevé `PROFESIONAL` para el futuro.
- **Caducidad corta (15 min) + renovación por cabecera**, en lugar de *refresh tokens* persistidos: más simple para el MVP y sin estado en el servidor.
- **Validador de caducidad estricto** (`JwtTimestampValidator(Duration.ZERO)`): sin margen de reloj, un token expirado se rechaza de inmediato.
- **Clave secreta por variable de entorno** (`JWT_KEY`), con un valor por defecto de desarrollo en `application.properties`. En producción **debe** sobreescribirse.
- **Sin logout server-side**: al ser stateless, "cerrar sesión" consiste en que el cliente descarte el JWT.
- **Sin endpoint de registro**: el usuario inicial se siembra con `data.sql` (`INSERT IGNORE`, se puede regenerar en cada arranque sin duplicar).

---

## 13. Errores frecuentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| `401` al hacer login | Contraseña o email incorrectos | Usar `admin@eldercare.com` / `admin1234` (o revisar `data.sql`) |
| `401` en cualquier endpoint | Token ausente, mal formado o caducado (15 min) | Volver a hacer login o usar `X-Refresh-Token` |
| `403` desde el navegador | Origen distinto de `http://localhost:5173` | Levantar el frontend en el puerto 5173 o ampliar CORS |
| No veo `X-Refresh-Token` | La respuesta no estaba autenticada con JWT (p. ej. login con Basic) | Incluir `Authorization: Bearer <token>` en la petición |
| Error de firma | `JWT_KEY` distinta entre quien firma y quien valida | Usar la misma variable de entorno (mínimo 64 caracteres para HS512) |
