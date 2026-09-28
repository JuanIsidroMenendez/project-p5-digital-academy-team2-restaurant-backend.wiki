NOTA: Wiki incompleta pendiente de completar.

# Login (Iniciar sesión).

**Responsable:** Juan Isidro Menéndez.
**Historias de usuario (Jira):** [HU-04] Inicio de sesión.

## Descripción

En esta vista el usuario puede iniciar sesión mediante el ingreso de sus credenciales (correo electrónico y contraseña).
El usuario puede seleccionar la pestaña de "Crear cuenta"

**Acceso:** [Público / Solo usuarios registrados / Solo rol Admin, Cocina, Motorista...]

## Capturas

| Escritorio | Móvil |
|---|---|
| [captura] | [captura] |


## Frontend

**Ruta:** `/[ruta]`

| Archivo | Función |
|---|---|
| `CartaView.vue` | Vista principal, carga los productos y los muestra por categorías |

## Backend

### Entidades

| Archivo | Tipo | Función |
|---|---|---|
| `AuthController` | @RestController | POST/api/auth/token (emite token) y GET/api/auth/me (devuelve el email). |
| `TokenService` | @Service | Genera y renueva JWT firmados con HS512, con 15 minutos de validez. |
| `TokenRefreshFilter` | Filtro | Devuelve un token renovado en X-Refreshed-Token en cada petición JWT. |
| `TokenAuthDTOResponse` | DTO | Respuesta del login. |
| `SecurityConfiguration` | @Configuration | Cadena de filtros, rutas públicas y protegidas, beans, JWT, CORS y PasswordEncoder. |



### Endpoints

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/api/products` | Público | Devuelve todos los productos |

**Respuestas y validaciones:** [Códigos que devuelve (200, 201, 400, 401...) y qué datos son obligatorios.]
## Cómo probarlo

[Pasos para comprobar que funciona: qué hay que arrancar, con qué usuario entrar, qué hacer en la pantalla o en Postman.]

## Decisiones y pendientes

- [Decisiones tomadas y por qué, por ejemplo: "Las ofertas son solo para usuarios registrados".]
- [Limitaciones conocidas o cosas que quedaron sin hacer.]