# Admin Layout (dashboard del admin)

> Wiki del frontend **ElderCare** — `AdminLayout.vue`, el *layout* base del panel de administración.
> Repositorio de referencia: `eldercare-frontend` (`src/layouts/AdminLayout.vue`, `src/router/index.js`, `src/utils/authStorage.js`).
> Esta página documenta la interfaz; para la autenticación del servidor ver [Login page](./Login%20page.md).

---

## 1. ¿Qué es el Admin Layout?

El **Admin Layout** es el *layout* (plantilla) de Vue 3 que envuelve **todas las rutas privadas** del dashboard del administrador. Aporta la "carcasa" común del panel:

- **Cabecera** con marca, usuario y cierre de sesión.
- **Menú de navegación** lateral (escritorio) / desplegable + barra inferior (móvil).
- **Área de contenido** donde se inyecta la vista hija solicitada mediante `<RouterView />`.

`LoginView` queda **fuera** de este layout (pantalla completa); todo lo demás se renderiza dentro de él.

```mermaid
flowchart TB
    subgraph RUTAS["Router (createWebHistory)"]
        ROOT["/ → redirect /residents"]
        LOGIN["/login → LoginView<br/>(fuera del layout)"]
        LAYOUT["/ → AdminLayout.vue<br/>(componente padre)"]
        CHILD["Vistas hijas con meta.requiresAuth:<br/>residents · residents/new · residents/:id<br/>residents/:id/edit · rooms"]
    end

    GUARD["router.beforeEach<br/>¿requiresAuth y sin token?<br/>→ redirige a login"]

    ROOT --> LAYOUT
    LAYOUT --> CHILD
    GUARD -.->|"protege"| CHILD
```

---

## 2. Ubicación en el proyecto

| Fichero | Rol |
|---|---|
| `src/layouts/AdminLayout.vue` | El layout (header + nav + `<main><RouterView/></main>`) |
| `src/router/index.js` | Declara el layout como **componente padre** de las rutas hijas y el guard `beforeEach` |
| `src/utils/authStorage.js` | Guardar/recuperar/borrar el token (`localStorage` o `sessionStorage`) |
| `src/utils/http.js` | `authHeaders()` — cabecera `Authorization: Bearer <token>` para los servicios |
| `src/App.vue` | Solo `<RouterView />`: deja que el router elija `LoginView` o `AdminLayout` |
| `src/views/**` | Las vistas que se pintan dentro del `<main>` del layout |

**Estructura de rutas (resumen):**

```js
{
  path: "/",
  component: () => import("../layouts/AdminLayout.vue"),   // ← el layout
  children: [
    { path: "residents",              name: "residents",        component: ResidentsView },
    { path: "residents/new",          name: "resident-new",     component: ResidentFormView },
    { path: "residents/:id",          name: "resident-detail",  component: ResidentDetailView },
    { path: "residents/:id/edit",     name: "resident-edit",    component: ResidentFormView },
    { path: "rooms",                  name: "rooms",            component: RoomsView },
  ]
}
```

Todas las hijas llevan `meta: { requiresAuth: true }`.

---

## 3. Anatomía del layout

```mermaid
flowchart TB
    PAGE["div.min-h-screen<br/>(fondo bg-bg, texto text-text)"]

    subgraph HEADER["header (bg-navy, h-16)"]
        H_LEFT["Izquierda:<br/>☰ hamburguesa (solo móvil)<br/>＋ enlace 'Eldercare' → residents"]
        H_RIGHT["Derecha:<br/>nombre + rol ('Carlos · Director')<br/>avatar circular ('C')<br/>⏻ botón de cerrar sesión"]
    end

    subgraph BODY["div.flex.max-w-6xl"]
        subgraph SIDEBAR["aside.w-56 (solo ≥ md)"]
            NAV["nav vertical:<br/>👥 Residentes<br/>🏠 Habitaciones"]
        end
        MAIN["<main class='flex-1 px-4 py-6'>"]
    end

    subgraph MOBILE["Móvil (< md)"]
        DRAWER["Drawer desplegable (fixed, w-55)＋ overlay oscuro"]
        BOTTOM["Bottom bar fija con los mismos ítems"]
    end

    PAGE --> HEADER
    PAGE --> BODY
    PAGE -.-> MOBILE
    BODY --> SIDEBAR
    BODY --> MAIN
    MAIN --> RV["<RouterView /><br/>vista hija actual"]
```

**Zonas y clases principales (Tailwind v4):**

| Zona | Comportamiento | Clases clave |
|---|---|---|
| Cabecera | Fija en la parte superior del layout, siempre visible | `bg-navy text-white`, alto `h-16`, contenedor `max-w-6xl` |
| Sidebar | Oculta en móvil; fija a la izquierda en escritorio | `hidden md:block w-56 border-r border-border bg-surface` |
| Drawer móvil | Se abre con la hamburguesa; se cierra al pulsar el overlay o un enlace | `fixed left-0 top-16 bottom-0 w-55 shadow-xl` + overlay `bg-black/40` |
| Bottom bar | Navegación rápida con pulgar en móvil | `fixed bottom-0 md:hidden border-t bg-surface` |
| Contenido | Área flexible donde se pinta la vista hija | `<main class="flex-1 px-4 py-6 pb-24 md:pb-6">` (deja sitio a la bottom bar) |

---

## 4. Menú de navegación

El menú se declara como un array de configuración, de modo que añadir una sección es añadir una entrada (los tres menús —lateral, drawer y bottom bar— iteran el **mismo** array):

```js
const navItems = [
  { name: "residents", label: "Residentes", icon: "M12 4a4 4 0 100 8..." },
  { name: "rooms",     label: "Habitaciones", icon: "M3 7l9-4 9 4v10l-9 4..." },
  // { name: "professionals", label: "Profesionales", ... }   ← comentado (futuro)
];
```

- Cada ítem es un `<RouterLink :to="{ name: item.name }">` con icono SVG *inline* (trazado en el atributo `d`) y etiqueta.
- La ruta activa se resalta con `active-class="bg-navy/10 text-navy"` (versión escritorio) o `active-class="text-navy"` (móvil).
- El ítem **"Profesionales"** está comentado en el código: coincide con la decisión del backend de mantener el profesional de referencia como campo de texto.

---

## 5. Comportamiento responsive

| Breakpoint | Navegación |
|---|---|
| **≥ 768px (md)** | Sidebar vertical fijo a la izquierda; sin hamburguesa ni bottom bar |
| **< 768px** | hamburguesa ☰ en la cabecera → abre un *drawer* con overlay; además una **bottom bar** fija con los mismos ítems para usarla con el pulgar |

Estado del *drawer*: `const mobileNavOpen = ref(false)` — se alterna con la hamburguesa y se cierra automáticamente al pulsar el overlay o cualquier enlace del menú.

---

## 6. Sesión dentro del layout

El layout no valida el token por sí mismo: lo hacen el **guard del router** y los **servicios HTTP**. Su papel es el de punto de salida de la sesión (botón ⏻):

```mermaid
sequenceDiagram
    actor A as Administrador
    participant L as AdminLayout
    participant S as authStorage
    participant R as Vue Router
    participant API as API (backend)

    Note over A,API: Mientras la sesión está activa
    A->>L: navega por las vistas hijas
    L->>API: (vistas) fetch con authHeaders()<br/>Authorization: Bearer <token>
    API-->>L: datos JSON

    Note over A,R: Cierre de sesión
    A->>L: pulsa el botón ⏻ (logout)
    L->>S: clearToken() — borra<br/>localStorage y sessionStorage
    L->>R: router.push({ name: "login" })
    R-->>A: LoginView (fuera del layout)
```

- `isAuthenticated()` = existe un token en `localStorage` o `sessionStorage`; el guard `beforeEach` redirige al login si no existe.
- Si la petición devolviera `401` (token caducado), la vista muestra el error; el usuario puede volver a entrar desde el login. **El layout aún no consume la cabecera `X-Refresh-Token`** que ofrece el backend.

---

## 7. Vistas que se renderizan dentro del layout

| Ruta | Vista | Qué muestra |
|---|---|---|
| `/residents` | `ResidentsView` | Listado de residentes con buscador por nombre y filtros por grado de dependencia |
| `/residents/new` | `ResidentFormView` | Formulario de alta con validación |
| `/residents/:id` | `ResidentDetailView` | Ficha completa (datos, habitación, domicilio, familiar) y acciones de asignar/retirar habitación |
| `/residents/:id/edit` | `ResidentFormView` | Mismo formulario, en modo edición |
| `/rooms` | `RoomsView` | Habitaciones con tipo, ocupación y estado (disponible / completa) |

Componentes compartidos por estas vistas: `ResidentCard`, `RoomCard`, `GradeBadge`, `InfoField` y los "base" (`BaseInput`, `BaseSelect`, `BaseTextArea`).

```mermaid
flowchart LR
    LOGIN["LoginView<br/>(sin layout)"] -->|"login OK → /residents"| RES["ResidentsView<br/>listado + buscador"]
    RES -->|"click en residente"| DET["ResidentDetailView<br/>ficha"]
    RES -->|"'Nuevo residente'"| NEW["ResidentFormView<br/>alta"]
    DET -->|"Editar"| EDIT["ResidentFormView<br/>edición"]
    DET -->|"Asignar habitación<br/>(409 si está llena)"| DET
    RES -->|"menú: Habitaciones"| ROOMS["RoomsView<br/>habitaciones y ocupación"]
    ROOMS --> RES
    DET --> RES
```

---

## 8. Identidad visual (design tokens)

El layout define la estética "institucional" del panel con los tokens de Tailwind v4:

| Token | Uso |
|---|---|
| `bg-navy` / `text-white` | Cabecera y acentos de navegación |
| `bg-surface` | Tarjetas, sidebar, bottom bar |
| `bg-bg` | Fondo general de la página |
| `bg-accent` | Avatar del usuario |
| `border-border` | Separadores (sidebar, bottom bar) |
| `text-text` / `text-text-muted` | Texto principal y secundario del menú |

---

## 9. Decisiones de diseño y limitaciones

- **Usuario "hardcodeado"**: el nombre y rol del encabezado (`Carlos · Director`) están escritos en el componente; no se leen del JWT ni de la API. Como mejora, se pueden extraer del claim `sub` del token.
- **Un solo menú planificable**: el ítem "Profesionales" está comentado, esperando a que el backend convierta el profesional en entidad.
- **Sin gestión de usuarios**: no hay sección de usuarios porque el backend es MVP con rol único `ADMIN`.
- **Refresco de token pendiente**: el backend emite `X-Refresh-Token`, pero el layout/utilidades del frontend aún no lo usan; con token caducado toca re-login.
- **Sin *breadcrumbs* ni título de página**: la navegación se comunica solo con el resaltado del menú activo.