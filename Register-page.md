# Register page

**Responsable:** Juan Isidro Menéndez 
**Historias de usuario (Jira):** [GC-XX, GC-XX]

## Descripción

En esta vista el usuario puede crear una cuenta tipo cliente (customer).

**Acceso:** Público.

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
| `RegisterController` | @RestController | POST/api/register. Emite según respuesta un 201, 400 o 409). |
| `RegisterService` | @Service | Orquesta el registro: comprueba duplicados, cifra conBCrypt, asigna rol y guarda. |
| `RegisterMapper` | Mapper | Convierte DTO en entidad y viceversa.|
| `RegisterDTORequest` | DTO (entrada) | Datos del formulario con sus validaciones.
| `RegisterDTOResponse` | DTO (salida) | Confirmación del registro. |
| `PasswordMatches` | Anotación personalizada | Validación a nivel de clase: la contraseña y la confirmación deben coincidir. |
| `SecurityUser` | xxx | Traduce UserEntity a Spring Security. |
| `JpaUserDetailsService` | @Service | Carga el usuario por email para el login con Basic. |
| `UserEntity` | @Entity | Tabla de usuarios: nombre, email único, contraseña y rol. |
| `UserRepository` | Interfaz| Incluye findByEmail, existsByEmail y findByName. |
| `application.properties` | Configuración | Endpoint base, clave JWT e inicialización de data.sql.|
| `application-mysql.properties` | Configuración de perfil | ddl-auto=update para conservar los datos entre arranques. |
| `data.sql` | Script SQL | Siembra los roles. |
| `RoleEntity` | @Entity | Tabla de roles. |
| `RoleName` | Enum | CUSTOMER, KITCHEN, DELIVERY, ADMIN. |
| `RoleRepository` | Interfaz| Incluye findByName(RoleName). |
| `RoleService` | @Service | Asigna CUSTOMER por defecto y busca rol por nombre. |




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