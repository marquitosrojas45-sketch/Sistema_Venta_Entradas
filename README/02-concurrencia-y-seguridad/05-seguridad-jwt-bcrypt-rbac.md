[Anterior](../02-concurrencia-y-seguridad/04-lock-distribuido-redis.md) | [Índice del README](../INDICE.md) | [Siguiente](../03-red-resiliencia-y-datos/06-comunicacion-red-docker.md)

---

# 5. Seguridad Distribuida: JWT, Bcrypt y Matriz RBAC

### 5.1. Criptografía y Autenticación Stateless
* **Hashing con Bcrypt:** Al registrarse (`POST /auth/register`), la contraseña se hashea con 10 rondas de sal aleatoria. La base de datos nunca almacena contraseñas en texto plano.
* **Tokens JWT (HS256):** Al hacer login (`POST /auth/login`), `user-service` emite un token firmado con `JWT_SECRET`. Los microservicios `checkout-service` e `inventory-service` validan localmente la firma del token sin consultar a la base de usuarios en cada petición (*autenticación stateless*).
* **Propagación del Contexto:** `checkout-service` extrae el token JWT del cliente y lo reenvía en el encabezado `Authorization: Bearer <token>` hacia `inventory-service`.

### 5.2. Matriz de Control de Acceso por Roles (RBAC)

| Servicio | Endpoint | Método | Acceso | Público | USER | ADMIN | Justificación Funcional |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **User Service** | `/health` | `GET` | Público | Sí | Sí | Sí | Healthcheck para monitoreo y Docker Compose. |
| **User Service** | `/auth/register` | `POST` | Público | Sí | Sí | Sí | Registro de nuevos usuarios con hash `bcrypt`. |
| **User Service** | `/auth/login` | `POST` | Público | Sí | Sí | Sí | Login y emisión de token JWT firmado. |
| **User Service** | `/api/usuarios` | `GET` | Restringido | No | No | Sí | Listado global de cuentas, exclusivo administradores. |
| **User Service** | `/api/usuarios/:id` | `GET` | Propietario / ADMIN | No | Sí (Propio) | Sí | **Propiedad del recurso (Anti-IDOR):** un `USER` solo ve su propio perfil. |
| **User Service** | `/api/usuarios/:id` | `DELETE` | Restringido | No | No | Sí | Baja de cuentas de usuario, exclusivo administradores. |
| **Inventory Service** | `/health` | `GET` | Público | Sí | Sí | Sí | Healthcheck y estado de conexión a Mongo y Redis. |
| **Inventory Service** | `/api/inventario` | `GET` | Público | Sí | Sí | Sí | Consulta pública del catálogo y stock disponible. |
| **Inventory Service** | `/api/inventario/stock` | `POST` | Restringido | No | No | Sí | Carga y reposición de existencias exclusiva de `ADMIN`. |
| **Inventory Service** | `/api/inventario/reducir` | `PUT` | Autenticado | No | Sí | Sí | Descuento concurrente de stock con lock en Redis. |
| **Checkout Service** | `/health` | `GET` | Público | Sí | Sí | Sí | Healthcheck de disponibilidad del servicio. |
| **Checkout Service** | `/api/comprar` | `POST` | Autenticado | No | Sí | Sí | Orquestación de compra con propagación de JWT. |

---

[Anterior](../02-concurrencia-y-seguridad/04-lock-distribuido-redis.md) | [Índice del README](../INDICE.md) | [Siguiente](../03-red-resiliencia-y-datos/06-comunicacion-red-docker.md)
