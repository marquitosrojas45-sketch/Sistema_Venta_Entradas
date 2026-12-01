# Documentación Completa: Inventory Service (`inventory-service`)

* **Puerto:** `3001`
* **Integrante Responsable:** Nahuel
* **Código principal:** [`../../inventory-service/index.js`](../../inventory-service/index.js)

---

## 1. ¿De qué se encarga en una frase?
Es el **Único Propietario del Catálogo y del Stock**: almacena las entradas en MongoDB y **encapsula el bloqueo distribuido en Redis** para garantizar que dos compras simultáneas jamás provoquen sobreventa (*stock negativo*).

---

## 2. Responsabilidades Principales

* **Propiedad exclusiva del stock (*Data Ownership*):** Es el único servicio que puede leer o modificar la colección `inventarios` en `inventory-db` y gestionar los candados de concurrencia en `inventory-redis`.
* **Inicialización automática:** Al arrancar, verifica si existe el producto base `"Entrada Conferencia"` y, si no está, lo crea con stock inicial para que el entorno sea inmediatamente operable.
* **Control de concurrencia con Lock en Redis:** Antes de descontar stock, adquiere un cerrojo exclusivo en Redis (`SET lock:producto:<nombre> <ownerId> NX PX 5000`). Si otro comprador lo tiene tomado, responde al instante **`409 Conflict`** (*Fail-Fast*).
* **Descuento atómico sin negativos:** Modifica MongoDB mediante `findOneAndUpdate` exigiendo la condición `{ stock: { $gt: 0 } }` con `$inc: { stock: -1 }`.
* **Liberación segura con Script Lua:** En el bloque `finally`, ejecuta un script Lua atómico en Redis que comprueba el `ownerId` (UUID) antes de borrar el candado, evitando borrar por error el lock de otra compra.
* **Validación autónoma de JWT y Roles:** Verifica localmente la firma `HS256` del token propagado; exige rol `ADMIN` para cargar stock manual y `USER` o `ADMIN` para reducir stock por compra.

### ¿Qué queda FUERA de su alcance?
* No registra usuarios, no valida contraseñas ni emite tokens JWT.
* No interactúa directamente con el flujo comercial de compra del cliente final (eso lo orquesta `checkout-service`).

---

## 3. Bases de Datos y Tecnologías que Utiliza

* **Persistencia documental propia:** Contenedor MongoDB exclusivo `inventory-db:27017` (base `tp6_inventario`, colección `inventarios`).
* **Coordinador de exclusión mutua:** Contenedor Redis `inventory-redis:6379` (guarda claves volátiles `lock:producto:...`).
* **Dependencias de otros microservicios:** **Ninguna** (no llama por red ni a Usuarios ni a Checkout; acoplamiento eferente $C_e = 0$).

| Librería / Herramienta | Función exacta en `inventory-service` |
| :--- | :--- |
| **Express (`4.18`)** | Servidor HTTP, rutas de catálogo/stock y middlewares JWT/RBAC. |
| **Redis (`4.6`)** | Candado atómico `SET NX PX 5000` y evaluación atómica de Script Lua (`eval`). |
| **Mongoose (`8.x`)** | Persistencia de productos y descuento atómico condicionado (`stock > 0`). |
| **crypto (`randomUUID`)** | Genera el identificador único `ownerId` de cada intento de bloqueo. |
| **jsonwebtoken (`9.0`)** | Verifica la firma y el rol del token propagado desde Checkout o enviado por un Admin. |
| **Winston + Swagger UI** | Auditoría de bloqueos/descuentos y documentación en `http://localhost:3001/api-docs`. |

---

## 4. Flujo Interno de Reducción Concurrente (`PUT /api/inventario/reducir`)

1. **Seguridad:** Valida firma del JWT recibido en `Authorization: Bearer <token>` y comprueba que el rol sea `USER` o `ADMIN`.
2. **Intento de Lock en Redis:** Ejecuta `redisClient.set(lockKey, ownerId, { NX: true, PX: 5000 })`.
   * Si devuelve `null` (ya hay otra compra tocando ese producto): corta y devuelve **`409 Conflict`**.
3. **Actualización en MongoDB:** Ejecuta `Inventario.findOneAndUpdate({ producto, stock: { $gt: 0 } }, { $inc: { stock: -1 } }, { new: true })`.
   * Si actualizó el documento: responde **`200 OK`** con el `stockRestante`.
   * Si no actualizó: verifica si el producto no existe (**`404 Not Found`**) o si el stock ya estaba en `0` (**`400 Bad Request`** `"Stock insuficiente"`).
4. **Liberación garantizada (`finally`):** Ejecuta el Script Lua en Redis para borrar `lockKey` únicamente si su valor sigue siendo igual a `ownerId`.

---

## 5. Endpoints y Permisos (RBAC)

| Método y Ruta | Quién puede acceder | Respuestas HTTP Principales |
| :--- | :--- | :--- |
| `GET /health` | Público | `200 OK` (informa además estado de conexión a MongoDB y Redis). |
| `GET /api/inventario` | Público | `200 OK` (lista productos y stock disponible). |
| `POST /api/inventario/stock` | Solo `ADMIN` | `200 OK` (crea o actualiza stock), `401` sin token, `403` si es `USER`. |
| `PUT /api/inventario/reducir` | `USER` o `ADMIN` | `200 OK` (-1 unidad), `400` sin stock, `404` no existe, `409` bloqueado en Redis. |

---

## 6. Variables de Entorno y Tiempos Clave

* `PORT=3001`: Puerto del servidor HTTP.
* `MONGODB_URI=mongodb://inventory-db:27017/tp6_inventario`: Conexión a su MongoDB exclusiva.
* `REDIS_URL=redis://redis:6379`: Conexión al gestor de locks en memoria.
* `JWT_SECRET`: Clave secreta compartida para verificar tokens JWT.
* **TTL del Lock en código (`index.js` línea 343):** **`5000 ms` (5 segundos)** — evita *deadlocks* si el contenedor muere a mitad de una operación.
