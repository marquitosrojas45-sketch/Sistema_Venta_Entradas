# Mapa Completo de Archivos de Código y Configuración del Sistema

Esta guía describe **qué contiene cada archivo técnico del proyecto** (`index.js`, `logger.js`, `.env`, `docker-compose.yml`, `Dockerfile`, `package.json` y `tests/`) y en qué **líneas exactas** vive cada parámetro para ubicar y modificar cualquier parte del sistema sin dudar durante el examen oral.

---

## 1. Buscador Rápido: "¿Qué me pidieron cambiar? → Dónde ir"

| Si el profesor pide ver o modificar... | Archivo exacto | Línea(s) |
| :--- | :--- | :---: |
| **Timeout de compra (`3000 ms` / `AbortController`)** | `checkout-service/index.js` | `L117–118` |
| **Propagación del token JWT de Checkout a Inventario** | `checkout-service/index.js` | `L121–129` |
| **Roles que pueden comprar (`USER`, `ADMIN`)** | `checkout-service/index.js` | `L113` |
| **URL interna de Inventario que usa Checkout** | `docker-compose.yml` | `L91` |
| **TTL del Lock de Redis (`5000 ms`)** | `inventory-service/index.js` | `L343` |
| **Adquisición atómica del Lock (`SET NX PX`)** | `inventory-service/index.js` | `L349` |
| **Descuento atómico en MongoDB (`stock > 0`, `$inc: -1`)** | `inventory-service/index.js` | `L362–369` |
| **Script Lua de liberación segura del Lock** | `inventory-service/index.js` | `L417–427` |
| **Permiso de carga de stock (solo `ADMIN`)** | `inventory-service/index.js` | `L284` |
| **Tiempo de expiración del JWT (`JWT_EXPIRES_IN=1h`)** | `.env` *(y `docker-compose.yml`)* | `.env L20` / `compose L48` |
| **Clave secreta del JWT (`JWT_SECRET`)** | `.env` *(y `docker-compose.yml`)* | `.env L19` / `compose L47,70,92` |
| **Rondas de `bcrypt` (`BCRYPT_ROUNDS=10`)** | `.env` *(y `user-service/index.js`)* | `.env L21` / `user L13,178` |
| **Ocultamiento de `passwordHash` en JSON** | `user-service/index.js` | `L34–39` |
| **Regla Anti-IDOR (perfil propio vs ajeno)** | `user-service/index.js` | `L271–277` |
| **Nivel y formato de logs (Winston)** | `*-service/logger.js` | `L4–14` |
| **Healthchecks, puertos, volúmenes y red `backend-net`** | `docker-compose.yml` | `L1–110` |
| **Prueba concurrente real (`Promise.all`) y 22 tests** | `tests/test-reproducible.js` | `L68–287` |

---

## 2. Archivos de Infraestructura y Configuración en la Raíz

### A. `.env` y `.env.example` (21 líneas)
Contienen todas las variables de entorno del sistema para no hardcodear claves ni direcciones en el código:
* `USER_SERVICE_PORT=3000`, `INVENTORY_SERVICE_PORT=3001`, `CHECKOUT_SERVICE_PORT=3002`.
* `USERS_MONGODB_URI`, `INVENTORY_MONGODB_URI`, `REDIS_URL`, `INVENTORY_SERVICE_URL`.
* `JWT_SECRET=clave_secreta_tp7_champagnat_2026` (clave compartida por los 3 servicios para firmar y verificar `HS256`).
* `JWT_EXPIRES_IN=1h` (tiempo de vida del token emitido en `/auth/login`).
* `BCRYPT_ROUNDS=10` (costo computacional del hash de contraseñas).
> **Importante:** `.env` está en `.gitignore` (no se sube a GitHub) y tiene **prioridad** sobre los valores por defecto (`:-`) de `docker-compose.yml`.

### B. `docker-compose.yml` (110 líneas)
Orquesta los **6 contenedores**, sus dependencias saludables, volúmenes persistentes y la red privada `backend-net`:
* **`L2–13` (`users-db`):** MongoDB 7 con volumen `users_mongo_data` y healthcheck `mongosh ping` (sin exponer puerto al host).
* **`L15–26` (`inventory-db`):** MongoDB 7 con volumen `inventory_mongo_data` y healthcheck `mongosh ping` (sin exponer puerto al host).
* **`L28–37` (`redis` / `inventory-redis`):** Redis 7 Alpine con healthcheck `redis-cli ping` (sin exponer puerto al host).
* **`L39–59` (`user-service`):** Publica `3000:3000`, espera `users-db` `healthy`, recibe `JWT_SECRET`, `JWT_EXPIRES_IN`, `BCRYPT_ROUNDS`.
* **`L61–82` (`inventory-service`):** Publica `3001:3001`, espera `inventory-db` y `redis` `healthy`, recibe `MONGODB_URI`, `REDIS_URL`, `JWT_SECRET`.
* **`L84–103` (`checkout-service`):** Publica `3002:3002`, espera `inventory-service` `healthy`, recibe `INVENTORY_SERVICE_URL` y `JWT_SECRET`.
* **`L104–110`:** Declaración de volúmenes (`users_mongo_data`, `inventory_mongo_data`) y red `backend-net` (`driver: bridge`).

### C. `.gitignore` y `package.json` (raíz)
* **`.gitignore` (30 líneas):** Impide versionar `node_modules/`, `.env`, certificados (`*.pfx`, `*.key`), logs (`logs/`, `*.log`) y archivos temporales del IDE.
* **`package.json` (19 líneas):** Define `"test": "node tests/test-reproducible.js"` para correr la suite E2E con `npm test`.
* **Aclaración sobre `index.js` y `logger.js` en la raíz:** Corresponden al monolito histórico del TP3. **El sistema distribuido actual NO los usa**; cada microservicio corre su propio `index.js` y `logger.js` dentro de su carpeta.

---

## 3. Archivos de `checkout-service/` (Puerto `3002` — Tu Microservicio)

### `checkout-service/index.js` (194 líneas)
* **`L1–12`:** Importación de dependencias (`express`, `jsonwebtoken`, `swagger-ui-express`, `./logger`) y lectura de `PORT`, `JWT_SECRET` e `INVENTORY_SERVICE_URL`.
* **`L17–34` (`autenticarJWT`):** Valida `Authorization: Bearer <token>` con `HS256` (`L26`), guarda `req.user` y preserva `req.rawToken` (`L28`) para propagarlo a Inventario.
* **`L36–47` (`autorizarRoles`):** Middleware RBAC que verifica `req.user.role` y devuelve `403 Forbidden` si el rol no está permitido.
* **`L52–102`:** Especificación Swagger OpenAPI 3.0 publicada en `/api-docs` y `/swagger.json`.
* **`L107–109` (`GET /health`):** Healthcheck público (`200 OK`).
* **`L113–190` (`POST /api/comprar`):**
  * `L113`: Middlewares `autenticarJWT` y `autorizarRoles('USER', 'ADMIN')`.
  * `L114`: Producto recibido en `req.body?.producto` (por defecto `"Entrada Conferencia"`).
  * `L117–118`: **`AbortController`** con timeout de **`3000 ms`**.
  * `L121–130`: `fetch` interno `PUT` hacia `${INVENTORY_SERVICE_URL}/api/inventario/reducir` propagando `Authorization: Bearer ${req.rawToken}`.
  * `L134–180`: Traducción semántica de respuestas (`200`, `409`, `400`, `404`, `401`/`403`, `503`).
  * `L182–189`: Captura de `AbortError` (timeout) o caída de red devolviendo **`503 Service Unavailable`**.
* **`L192–194`:** Arranque del servidor HTTP con `app.listen(PORT)`.

### `checkout-service/logger.js` (16 líneas), `Dockerfile` (7 líneas) y `package.json`
* **`logger.js`:** Configura `winston` con nivel `'info'`, timestamp `YYYY-MM-DD HH:mm:ss`, formato JSON y transporte coloreado a consola (capturado por `docker compose logs`).
* **`Dockerfile`:** Imagen ligera `node:20-alpine`, `WORKDIR /app`, instala dependencias de producción (`npm install --omit=dev`), copia el código, expone `3002` y arranca con `npm start`.
* **`package.json`:** Declara `express`, `jsonwebtoken`, `swagger-ui-express`, `winston` y `dotenv` (sin `mongoose` ni `redis`, demostrando que es *Stateless*).

---

## 4. Archivos de `inventory-service/` (Puerto `3001`)

### `inventory-service/index.js` (436 líneas)
* **`L1–15`:** Dependencias (`express`, `mongoose`, `redis`, `crypto`, `jsonwebtoken`, `swagger-ui-express`) y variables (`PORT`, `JWT_SECRET`, `MONGODB_URI`, `REDIS_URL`).
* **`L20–30`:** Conexión a MongoDB (`inventory-db:27017/tp6_inventario`).
* **`L35–49`:** Creación y conexión del cliente Redis (`inventory-redis:6379`) para los locks de stock.
* **`L54–90`:** Esquema Mongoose `Inventario` (`producto` único, `stock` mínimo `0`) y función `inicializarInventario()` que asegura el producto inicial `"Entrada Conferencia"`.
* **`L94–141`:** Middlewares `autenticarJWT` (`HS256`) y `autorizarRoles`.
* **`L146–250`:** Documentación Swagger OpenAPI 3.0 en `/api-docs`.
* **`L257–265` (`GET /health`):** Healthcheck que además reporta el estado de conexión a MongoDB y Redis.
* **`L267–278` (`GET /api/inventario`):** Consulta pública del catálogo completo.
* **`L281–327` (`POST /api/inventario/stock`):** Carga/modificación de stock restringida a **`ADMIN`** (`L284`), usando `findOneAndUpdate` con `upsert: true`.
* **`L331–430` (`PUT /api/inventario/reducir`):**
  * `L334`: Autoriza `USER` y `ADMIN`.
  * `L341–343`: Define `lockKey`, `ownerId = crypto.randomUUID()` y **`TTL = 5000`** ms.
  * `L349–359`: Adquiere el lock atómico `redisClient.set(lockKey, ownerId, { NX: true, PX: TTL })`; si falla devuelve **`409 Conflict`**.
  * `L362–369`: Descuento atómico en MongoDB con condición `{ producto, stock: { $gt: 0 } }` y `{ $inc: { stock: -1 } }`.
  * `L388–406`: Diferencia entre producto inexistente (`404`) y stock en cero (`400`).
  * `L416–428`: Bloque `finally` que ejecuta el **Script Lua atómico** (`redisClient.eval`) comparando `ownerId` antes de ejecutar `del`.

### `inventory-service/logger.js`, `Dockerfile` y `package.json`
* **`logger.js` (20 líneas):** Logger `winston` con nivel `'info'` y consola coloreada.
* **`Dockerfile` (7 líneas):** Basado en `node:20-alpine`, expone `3001`, ejecuta `npm start`.
* **`package.json`:** Incluye `mongoose` y `redis` además de Express, JWT, Winston y Swagger.

---

## 5. Archivos de `user-service/` (Puerto `3000`)

### `user-service/index.js` (307 líneas)
* **`L1–15`:** Dependencias (`express`, `mongoose`, `bcryptjs`, `jsonwebtoken`, `swagger-ui-express`, `./logger`) y configuración (`PORT`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `BCRYPT_ROUNDS`).
* **`L17–19`:** Conexión a MongoDB (`users-db:27017/tp6_usuarios`).
* **`L22–41`:** Esquema `Usuario` (`nombre`, `apellido`, `dni` único, `telefono`, `mail` único, `passwordHash`, `role` enum `['USER', 'ADMIN']`, `activo`) y transformador `toJSON` (`L34–39`) que **elimina siempre `passwordHash`**.
* **`L44–76`:** Middlewares `autenticarJWT` y `autorizarRoles`.
* **`L78–160`:** Documentación Swagger OpenAPI 3.0 en `/api-docs`.
* **`L163–165` (`GET /health`):** Healthcheck público.
* **`L168–204` (`POST /auth/register`):** Valida campos y longitud mínima de contraseña (6 caracteres), hashea con `bcrypt.hash(password, BCRYPT_ROUNDS)` (`L178`), guarda en MongoDB y maneja error `11000` devolviendo `409 Conflict`.
* **`L207–259` (`POST /auth/login`):** Busca usuario por `mail`, valida clave con `bcrypt.compare()` (`L220`), verifica `activo` (`L226`) y firma el JWT (`L237–240`) con `sub`, `role`, `iss: 'user-service'` y `expiresIn: JWT_EXPIRES_IN`.
* **`L261–269` (`GET /api/usuarios`):** Listado global exclusivo `ADMIN`.
* **`L271–289` (`GET /api/usuarios/:id`):** Consulta de perfil con **regla Anti-IDOR** en `L272` (`req.user.role !== 'ADMIN' && req.user.sub !== req.params.id` → `403`).
* **`L291–303` (`DELETE /api/usuarios/:id`):** Eliminación de usuario exclusiva `ADMIN`.

### `user-service/logger.js`, `Dockerfile` y `package.json`
* **`logger.js` (15 líneas):** Logger `winston` con nivel `'info'` y salida en consola.
* **`Dockerfile` (7 líneas):** Basado en `node:20-alpine`, expone `3000`, ejecuta `npm start`.
* **`package.json`:** Incluye `bcryptjs` y `mongoose` además de Express, JWT, Winston y Swagger.

---

## 6. Archivos de Pruebas (`tests/`)

* **`tests/test-reproducible.js` (287 líneas):** Suite automatizada E2E lanzada con `npm test` (22 aserciones):
  * `L76–98`: **Fase 1** — Healthchecks de los 3 servicios, MongoDB y Redis.
  * `L100–137`: **Fase 2** — Registro y login JWT de `ADMIN` y `USER`.
  * `L139–162`: **Fase 3** — Carga de stock en `1` unidad como `ADMIN` y verificación pública.
  * `L164–211`: **Fase 4** — **Prueba de concurrencia real** lanzando 2 `POST /api/comprar` simultáneos con `Promise.all` (verifica exactamente 1 éxito `200`, 1 rechazo `409`/`400` y stock final `0`).
  * `L213–223`: **Fase 5** — Compra con stock agotado (`400 Bad Request`).
  * `L225–270`: **Fase 6** — Validaciones RBAC (`403`), falta/alteración de token (`401`) y regla Anti-IDOR (`200` propio / `403` ajeno).
* **`tests/pruebas-api.http` (151 líneas):** Colección manual paso a paso para ejecutar con la extensión *REST Client* de VS Code.
