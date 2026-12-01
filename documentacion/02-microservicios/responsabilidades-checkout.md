# Documentación Completa: Checkout Service (`checkout-service`)

* **Puerto:** `3002`
* **Integrante Responsable:** Lisandro (además responsable de la suite automatizada `tests/test-reproducible.js`)
* **Código principal:** [`../../checkout-service/index.js`](../../checkout-service/index.js)

---

## 1. ¿De qué se encarga en una frase?
Es el **Orquestador Transaccional de Compras (*Facade Stateless*)**: recibe la orden de compra del cliente, valida su identidad y rol mediante JWT, y coordina síncronamente con `inventory-service` propagando el token y aplicando un timeout estricto de 3 segundos.

---

## 2. Responsabilidades Principales

* **Arquitectura 100% *Stateless* (Sin Estado):** No tiene base de datos propia ni conexión a Redis, ni guarda sesiones en memoria RAM. Esto le permite escalar horizontalmente a decenas de réplicas detrás de un balanceador de carga de forma inmediata.
* **Validación de entrada (JWT + RBAC):** Comprueba la firma `HS256` y vigencia del token del cliente (`401` si falta o venció) y autoriza únicamente a los roles `USER` o `ADMIN` (`403` en caso contrario).
* **Propagación de credenciales (*Zero-Trust*):** Conserva el token original (`req.rawToken`) y lo reenvía en el encabezado `Authorization: Bearer <token>` hacia `inventory-service` en `PUT /api/inventario/reducir`.
* **Resiliencia con Timeout (*Fail-Fast*):** Controla la llamada HTTP interna con `AbortController` fijado en **`3000 ms`**. Si `inventory-service` está caído o demora más de 3 segundos, cancela la espera y responde **`503 Service Unavailable`** sin bloquear hilos ni conexiones.
* **Traducción semántica de estados HTTP:** Interpreta cada respuesta de Inventario (`200`, `400`, `401`, `403`, `404`, `409`) y devuelve al comprador un mensaje claro y acorde al problema.

### ¿Qué queda FUERA de su alcance?
* **No toca bases de datos ni Redis:** No lee ni modifica colecciones de MongoDB y no adquiere locks (toda la exclusión mutua está encapsulada en `inventory-service`).
* **No gestiona cuentas ni contraseñas:** No hashea claves ni emite tokens (responsabilidad exclusiva de `user-service`).

---

## 3. Almacenamiento y Tecnologías que Utiliza

* **Bases de datos / Redis:** **Ninguna** (*Stateless*).
* **Dependencias de otros microservicios:** Consume únicamente a **`inventory-service`** vía HTTP REST interno (`http://inventory-service:3001`).

| Librería / Herramienta | Función exacta en `checkout-service` |
| :--- | :--- |
| **Express (`4.18`)** | Servidor web HTTP y cadena de middlewares (`autenticarJWT`, `autorizarRoles`). |
| **jsonwebtoken (`9.0`)** | Verifica firma `HS256`, expiración y extrae `sub` (ID comprador) y `role`. |
| **Fetch nativo + `AbortController`** | Petición HTTP interna `PUT` hacia Inventario con corte automático a los `3000 ms`. |
| **Winston (`3.10`)** | Logs estructurados de compras exitosas, rechazos por concurrencia y timeouts. |
| **Swagger UI (`5.0`)** | Documentación interactiva con botón `Authorize` en `http://localhost:3002/api-docs`. |
| **Dotenv (`16.0`)** | Carga de configuración externa (`PORT`, `JWT_SECRET`, `INVENTORY_SERVICE_URL`). |

---

## 4. Flujo Interno de una Compra Paso a Paso (`POST /api/comprar`)

1. **Autenticación (`autenticarJWT`):** Verifica el header `Authorization: Bearer <token>`. Si falta, está mal formado o expiró, frena y devuelve **`401 Unauthorized`**.
2. **Autorización (`autorizarRoles`):** Verifica que `req.user.role` sea `USER` o `ADMIN` (si no, **`403 Forbidden`**).
3. **Armado de Timeout y Propagación:** Activa `AbortController` en `3000 ms` y envía `PUT ${INVENTORY_SERVICE_URL}/api/inventario/reducir` reenviando `Authorization: Bearer ${req.rawToken}` y `{ producto }`.
4. **Mapeo de Respuesta de Inventario:**
   * **`200 OK`** → Devuelve confirmación de compra exitosa con `compradorId`, `rol`, `producto` y `stockRestante`.
   * **`409 Conflict`** → Informa que el producto está bloqueado en Redis por otra compra simultánea.
   * **`400 Bad Request`** → Informa `"Stock insuficiente"`.
   * **`404 Not Found`** → Informa `"Producto no encontrado"`.
   * **`AbortError` / Red caída** → Captura la excepción en el `catch` y responde **`503 Service Unavailable`**.

---

## 5. Endpoints y Permisos (RBAC)

| Método y Ruta | Quién puede acceder | Respuestas HTTP Principales |
| :--- | :--- | :--- |
| `GET /health` | Público | `200 OK` (`{ service: "checkout-service", status: "ok" }`). |
| `POST /api/comprar` | `USER` o `ADMIN` | `200` compra exitosa, `400` sin stock, `401` token inválido, `403` sin rol, `404` no existe, `409` lock activo en Inventario, `503` timeout o caída de Inventario. |

---

## 6. Variables de Entorno y Sincronización de Tiempos

* `PORT=3002`: Puerto del servidor HTTP.
* `INVENTORY_SERVICE_URL=http://inventory-service:3001`: Dirección interna de Inventario en la red Docker `backend-net`.
* `JWT_SECRET`: Clave secreta compartida para verificar tokens JWT.
* **Timeout de `AbortController` (`index.js` línea 118):** **`3000 ms` (3 segundos)** — calibrado deliberadamente **menor al TTL de 5 segundos** del lock en Redis (`3s < 5s`), garantizando que Checkout corte la espera antes de que expire un candado en Inventario.
