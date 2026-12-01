# Documentación Completa: User Service (`user-service`)

* **Puerto:** `3000`
* **Integrante Responsable:** Marcos
* **Código principal:** [`../../user-service/index.js`](../../user-service/index.js)

---

## 1. ¿De qué se encarga en una frase?
Es la **Autoridad de Identidad y Seguridad** del sistema: registra usuarios hasheando sus contraseñas con `bcrypt`, valida credenciales en el login, emite tokens **JWT (`HS256`)** y administra perfiles aplicando permisos por rol (`RBAC`) y propiedad del recurso (`Anti-IDOR`).

---

## 2. Responsabilidades Principales

* **Registro seguro de usuarios:** Valida que el DNI y el email sean únicos, aplica hash unidireccional con sal aleatoria (`bcryptjs`, 10 rondas) y persiste la cuenta en su propia base MongoDB (`users-db`).
* **Ocultamiento de credenciales:** Nunca guarda contraseñas en texto plano ni devuelve `passwordHash` en ninguna respuesta JSON (`usuarioSchema.set('toJSON')`).
* **Autenticación y emisión de JWT:** Compara la clave ingresada con `bcrypt.compare()`, verifica que la cuenta esté activa (`activo: true`) y firma un token JWT con el ID (`sub`), rol (`role: USER | ADMIN`) y vencimiento (`1h`).
* **Protección de perfiles (Anti-IDOR):** Asegura que un cliente común (`USER`) solo pueda consultar **su propio perfil** (`req.user.sub === req.params.id`), bloqueando con `403` cualquier intento de espiar otro ID.
* **Administración de cuentas:** Permite exclusivamente al rol `ADMIN` listar todos los usuarios o dar de baja cuentas.

### ¿Qué queda FUERA de su alcance?
* No conoce el catálogo de eventos ni maneja cantidades de stock.
* No participa ni es consultado por red durante las compras (gracias a que el JWT se valida localmente en los demás servicios).

---

## 3. Base de Datos y Tecnologías que Utiliza

* **Persistencia propia (*Database-per-Service*):** Contenedor MongoDB exclusivo `users-db:27017` (base `tp6_usuarios`, colección `usuarios`).
* **Dependencias de otros microservicios:** **Ninguna** (es 100% autónomo; acoplamiento eferente $C_e = 0$).

| Librería / Herramienta | Función exacta en `user-service` |
| :--- | :--- |
| **Express (`4.18`)** | Servidor HTTP, rutas REST y middlewares de seguridad. |
| **Mongoose (`8.x`)** | Esquema de `Usuario` con índices únicos en `dni` y `mail`. |
| **bcryptjs (`2.4`)** | Hashing lento con sal (`bcrypt.hash` en registro y `bcrypt.compare` en login). |
| **jsonwebtoken (`9.0`)** | Firma de tokens `HS256` en `/auth/login` y verificación en rutas `/api/usuarios`. |
| **Winston + Swagger UI** | Logs estructurados con fecha/nivel y portal interactivo en `http://localhost:3000/api-docs`. |

---

## 4. Flujo Interno Paso a Paso

### A. Flujo de Registro (`POST /auth/register`)
1. Verifica que lleguen todos los campos obligatorios y que la contraseña tenga al menos 6 caracteres (si no, `400 Bad Request`).
2. Ejecuta `bcrypt.hash(password, BCRYPT_ROUNDS)` (10 rondas de sal).
3. Guarda el documento en MongoDB. Si el `dni` o `mail` ya existen (código `11000` de Mongo), devuelve `409 Conflict`.
4. Responde `201 Created` con el usuario creado (sin `passwordHash`).

### B. Flujo de Login y Emisión de JWT (`POST /auth/login`)
1. Busca al usuario por `mail`. Si no existe, responde `401 Unauthorized`.
2. Compara la clave con `bcrypt.compare(password, usuario.passwordHash)`. Si no coincide, responde `401 Unauthorized`.
3. Comprueba `usuario.activo`. Si está deshabilitado, responde `403 Forbidden`.
4. Firma el payload `{ sub: usuario._id, role: usuario.role, iss: 'user-service' }` con `JWT_SECRET` y `expiresIn: '1h'`, devolviendo `200 OK` con el `accessToken`.

---

## 5. Endpoints y Permisos (RBAC)

| Método y Ruta | Quién puede acceder | Respuestas HTTP Principales |
| :--- | :--- | :--- |
| `GET /health` | Público | `200 OK` (estado del servicio). |
| `POST /auth/register` | Público | `201 Created`, `400` datos inválidos, `409` DNI/mail duplicado. |
| `POST /auth/login` | Público | `200 OK` (devuelve JWT), `401` credenciales inválidas, `403` cuenta inactiva. |
| `GET /api/usuarios` | Solo `ADMIN` | `200 OK` (lista completa), `401` sin token, `403` si es `USER`. |
| `GET /api/usuarios/:id` | Propio `USER` o `ADMIN` | `200 OK`, `403` si un `USER` pide otro ID ajeno (Anti-IDOR), `404` no existe. |
| `DELETE /api/usuarios/:id` | Solo `ADMIN` | `204 No Content` (eliminado), `403` si es `USER`, `404` no existe. |

---

## 6. Variables de Entorno y Tiempos Clave

* `PORT=3000`: Puerto del servidor HTTP.
* `MONGODB_URI=mongodb://users-db:27017/tp6_usuarios`: Conexión a su base MongoDB aislada.
* `JWT_SECRET`: Clave secreta simétrica compartida con Checkout e Inventario.
* `JWT_EXPIRES_IN=1h`: Tiempo de vida (TTL) del token JWT emitido.
* `BCRYPT_ROUNDS=10`: Rondas de costo criptográfico para hashear contraseñas (~80–120 ms).
