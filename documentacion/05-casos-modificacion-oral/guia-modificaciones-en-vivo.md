# Guía Práctica Fase 2 del Examen Oral: Modificaciones en Vivo, Reacción y Solución

En la segunda parte del examen oral, los profesores suelen pedir **cambiar un parámetro o regla en vivo**, probar qué ocurre en el sistema y volver a dejarlo funcionando. Esta guía cubre los **14 casos más probables** (con prioridad en tu microservicio **`checkout-service`**, e incluyendo también `inventory-service`, `user-service` y Docker).

---

## REGLA DE ORO ANTES DE TOCAR NADA (¡Muy Importante!)

Los contenedores Docker ejecutan la imagen compilada, no el archivo suelto de Windows. Si editás código y no reconstruís el contenedor, **el cambio no se aplica**.

1. **Si modificaste un archivo `.js` (`index.js`):**
   ```powershell
   docker compose up -d --build checkout-service
   # (cambiar el nombre por inventory-service o user-service según cuál editaste)
   ```
2. **Si modificaste `.env` o `docker-compose.yml`:**  
   *(Ojo: `JWT_SECRET`, `JWT_EXPIRES_IN` y `BCRYPT_ROUNDS` se leen primero desde el archivo **`.env`** de la raíz).*
   ```powershell
   docker compose up -d
   ```
3. **Cómo ver los logs en vivo mientras probás:**
   ```powershell
   docker compose logs -f checkout-service inventory-service user-service
   ```
4. **Cómo restaurar todo rápido al terminar la prueba:**  
   Deshacer el cambio (`Ctrl + Z`), guardar (`Ctrl + S`) y volver a correr `docker compose up -d --build` y `npm test` para confirmar `22 / 22 PRUEBAS SUPERADAS`.

---

# PARTE 1: Modificaciones en `checkout-service` (Tu Servicio — Prioridad #1)

Archivo: [`../../checkout-service/index.js`](../../checkout-service/index.js) | Puerto: `3002`

---

### Caso 1: Bajar el Timeout para forzar corte rápido (*Fail-Fast*)
* **Qué te piden:** *"Cambiá el timeout de Checkout para ver qué pasa si Inventario no llega a responder a tiempo."*
* **Dónde modificar:** `checkout-service/index.js` — **Línea 118**:
  ```javascript
  // Original:
  const timeoutId = setTimeout(() => controller.abort(), 3000);
  // Modificado (1 milisegundo):
  const timeoutId = setTimeout(() => controller.abort(), 1);
  ```
* **Comando para aplicar:** `docker compose up -d --build checkout-service`
* **Cómo reacciona el sistema:** Al ejecutar `POST /api/comprar`, la petición se aborta en `1 ms` antes de que Inventario responda. Entra al `catch` por `error.name === 'AbortError'`, registra el error en Winston y devuelve **`503 Service Unavailable`** (`"Tiempo de espera agotado al comunicarse con Inventory Service"`).
* **Cómo solucionarlo:** Volver el valor a **`3000`** (`3 segundos`), explicando que debe ser menor al TTL de `5000 ms` del lock en Redis (`3s < 5s`) y suficiente para una operación normal en red interna.

---

### Caso 2: Cambiar la URL de Inventario a `localhost` o a un puerto inválido
* **Qué te piden:** *"¿Qué pasa si en vez de `http://inventory-service:3001` ponés `http://localhost:3001` o cambiás el puerto?"*
* **Dónde modificar:** `docker-compose.yml` — **Línea 91**:
  ```yaml
  # Original:
  - INVENTORY_SERVICE_URL=http://inventory-service:3001
  # Modificado:
  - INVENTORY_SERVICE_URL=http://localhost:3001
  ```
* **Comando para aplicar:** `docker compose up -d checkout-service`
* **Cómo reacciona el sistema:** Al intentar comprar, falla con error de conexión rechazada (`fetch failed / ECONNREFUSED`) y devuelve **`503 Service Unavailable`**, porque dentro del contenedor de Checkout `localhost` apunta a sí mismo y no al contenedor de Inventario.
* **Cómo solucionarlo:** Restaurar `http://inventory-service:3001` para usar el servidor DNS interno de la red Docker `backend-net`.

---

### Caso 3: Dejar de propagar el Token JWT hacia `inventory-service`
* **Qué te piden:** *"¿Qué pasa si Checkout valida el token del cliente, pero no se lo reenvía a Inventario?"*
* **Dónde modificar:** `checkout-service/index.js` — **Línea 125**:
  ```javascript
  headers: {
      'Content-Type': 'application/json',
      // 'Authorization': `Bearer ${req.rawToken}`  <-- comentada
  },
  ```
* **Comando para aplicar:** `docker compose up -d --build checkout-service`
* **Cómo reacciona el sistema:** Checkout acepta al usuario, pero al llamar a `PUT /api/inventario/reducir` sin encabezado, `inventory-service` aplica *Zero-Trust* y rechaza la llamada interna con **`401 Unauthorized`**. Checkout traduce y devuelve ese **`401`** al cliente.
* **Cómo solucionarlo:** Descomentar el encabezado `'Authorization': Bearer ${req.rawToken}` y reconstruir.

---

### Caso 4: Restringir qué rol puede comprar (ej. que `ADMIN` no compre o solo `ADMIN` compre)
* **Qué te piden:** *"Modificá Checkout para que solo el rol `USER` pueda comprar entradas."*
* **Dónde modificar:** `checkout-service/index.js` — **Línea 113**:
  ```javascript
  // Original:
  app.post('/api/comprar', autenticarJWT, autorizarRoles('USER', 'ADMIN'), async (req, res) => {
  // Modificado (solo USER):
  app.post('/api/comprar', autenticarJWT, autorizarRoles('USER'), async (req, res) => {
  ```
* **Comando para aplicar:** `docker compose up -d --build checkout-service`
* **Cómo reacciona el sistema:** Si iniciás sesión con un token `ADMIN` e intentás comprar, el middleware `autorizarRoles` lo frena antes de llamar a Inventario y responde **`403 Forbidden`** (`"No tiene permisos para realizar compras"`).
* **Cómo solucionarlo:** Restaurar `autorizarRoles('USER', 'ADMIN')`.

---

### Caso 5: Exigir que el nombre del producto sea obligatorio en el JSON
* **Qué te piden:** *"Hoy si mandás el body vacío compra `'Entrada Conferencia'` por defecto. Hacé que sea obligatorio enviar `producto`."*
* **Dónde modificar:** `checkout-service/index.js` — **Línea 114**:
  ```javascript
  // Reemplazar línea 114 por:
  const producto = req.body?.producto?.trim();
  if (!producto) {
      return res.status(400).json({ error: "Debe indicar el nombre del producto" });
  }
  ```
* **Comando para aplicar:** `docker compose up -d --build checkout-service`
* **Cómo reacciona el sistema:** Enviar `{}` en `POST /api/comprar` devuelve de inmediato **`400 Bad Request`** sin tocar Inventario.
* **Cómo solucionarlo:** Si corrés `npm test` (que sí envía producto) seguirá pasando; o restaurar `const producto = req.body?.producto || "Entrada Conferencia";`.

---

### Caso 6: Desincronizar `JWT_SECRET` en Checkout
* **Qué te piden:** *"¿Qué ocurre si Checkout tiene configurada otra clave secreta distinta a la de User Service?"*
* **Dónde modificar:** `docker-compose.yml` — **Línea 92**:
  ```yaml
  - JWT_SECRET=clave_incorrecta_123
  ```
* **Comando para aplicar:** `docker compose up -d checkout-service`
* **Cómo reacciona el sistema:** El usuario hace login perfecto en `:3000`, pero al usar ese token en `:3002`, `jwt.verify()` falla por firma criptográfica inválida (`invalid signature`) y responde **`401 Unauthorized`**.
* **Cómo solucionarlo:** Restaurar `- JWT_SECRET=${JWT_SECRET:-clave_secreta_tp7_champagnat_2026}`.

---

# PARTE 2: Modificaciones en `inventory-service` (Stock y Locks en Redis)

Archivo: [`../../inventory-service/index.js`](../../inventory-service/index.js) | Puerto: `3001`

---

### Caso 7: Simular lentitud en Inventario para ver Timeout (`503`) y Bloqueo (`409`) en cámara lenta
* **Qué te piden:** *"Simulá que la base de inventario tarda 4 segundos en responder y mostrame qué pasa si compran dos personas a la vez."*
* **Dónde modificar:** `inventory-service/index.js` — agregar justo debajo de la **Línea 359** (después de adquirir el lock en Redis):
  ```javascript
  await new Promise(resolve => setTimeout(resolve, 4000));
  ```
* **Comando para aplicar:** `docker compose up -d --build inventory-service`
* **Cómo reacciona el sistema:**
  1. El Comprador 1 dispara `POST /api/comprar` y retiene el lock de Redis durante 4 segundos.
  2. Si el Comprador 2 hace clic 1 segundo después, recibe al instante **`409 Conflict`** (*recurso bloqueado en Redis*).
  3. Al cumplirse los `3000 ms`, Checkout le corta la espera al Comprador 1 devolviendo **`503 Service Unavailable`** (*Fallo Parcial en vivo*).
* **Cómo solucionarlo:** Borrar la línea del `setTimeout` y reconstruir `inventory-service`.

---

### Caso 8: Cambiar el TTL del Lock en Redis (`const TTL = 5000`)
* **Qué te piden:** *"¿Dónde se configura el TTL del lock en Redis y qué pasa si lo ponés en `10 ms` o en `60000 ms`?"*
* **Dónde modificar:** `inventory-service/index.js` — **Línea 343**:
  ```javascript
  const TTL = 5000; // Cambiar a 10 o a 60000
  ```
* **Cómo reacciona el sistema:**
  * Si es **muy corto (`10 ms`)**: el candado en Redis vence antes de que MongoDB termine de descontar, permitiendo que otra compra entre antes de tiempo (aunque el Script Lua evita borrar el candado nuevo y `{ stock: { $gt: 0 } }` impide stock negativo).
  * Si es **muy largo (`60000 ms`)**: si el contenedor crashea con el lock tomado, nadie podrá comprar ese producto durante 1 minuto entero.
* **Cómo solucionarlo:** Mantener **`5000` ms (5 segundos)**, apenas por encima del timeout de 3 segundos de Checkout.

---

### Caso 9: Quitar el Lock de Redis y el filtro `$gt: 0` (Mostrar sobreventa)
* **Qué te piden:** *"¿Qué pasaría si sacamos la protección de concurrencia?"*
* **Dónde está en código:** `inventory-service/index.js` — **Línea 349** (`redisClient.set(..., { NX: true, PX: TTL })`) y **Línea 365** (`stock: { $gt: 0 }`).
* **Cómo reacciona el sistema:** Si se omiten ambas barreras, al correr `npm test` con `Promise.all` las dos peticiones simultáneas descuentan a la vez dejando `stock: -1` (sobreventa) y haciendo fallar la suite automatizada.

---

### Caso 10: Permitir que un `USER` común modifique stock (o demostrar el bloqueo `403`)
* **Dónde modificar:** `inventory-service/index.js` — **Línea 284** (`POST /api/inventario/stock`):
  ```javascript
  // Original: solo ADMIN
  autorizarRoles('ADMIN'),
  ```
* **Cómo reacciona el sistema:** Si agregás `'USER'` (`autorizarRoles('ADMIN', 'USER')`), cualquier cliente pasa a devolver `200 OK` al cambiar stock. Al dejar solo `'ADMIN'`, un cliente normal recibe **`403 Forbidden`**.

---

# PARTE 3: Modificaciones en `user-service` (JWT, Bcrypt y Anti-IDOR)

Archivo: [`../../user-service/index.js`](../../user-service/index.js) | Archivo raíz: `.env` | Puerto: `3000`

---

### Caso 11: Bajar el vencimiento del Token JWT a `10 segundos` (¡Muy frecuente en examen!)
* **Qué te piden:** *"Hacé que el token JWT dure solo 10 segundos y mostrame cómo vence."*
* **Dónde modificar:** Abrir el archivo **`.env`** en la raíz del proyecto — **Línea 20**:
  ```env
  # Original:
  JWT_EXPIRES_IN=1h
  # Modificado:
  JWT_EXPIRES_IN=10s
  ```
  *(Importante: editarlo en `.env`, porque Docker Compose prioriza `.env` por encima del valor por defecto de `docker-compose.yml`).*
* **Comando para aplicar:** `docker compose up -d user-service`
* **Cómo reacciona el sistema:**
  1. Hacés `POST /auth/login` en `:3000` y copiás el nuevo `accessToken`.
  2. Comprás antes de los 10 segundos en `:3002` → **`200 OK`**.
  3. Esperás 10 segundos y volvés a enviar exactamente el mismo token → **`401 Unauthorized`** (`"Token invalido o expirado"`).
* **Cómo solucionarlo:** Volver a poner `JWT_EXPIRES_IN=1h` en `.env` y ejecutar `docker compose up -d user-service`.

---

### Caso 12: Subir las rondas de `bcrypt` (`BCRYPT_ROUNDS`) para ver el impacto en latencia
* **Qué te piden:** *"Subí el factor de costo de `bcrypt` de `10` a `14` y mostrame cómo cambia el tiempo de registro."*
* **Dónde modificar:** Archivo **`.env`** en la raíz — **Línea 21**:
  ```env
  BCRYPT_ROUNDS=14
  ```
* **Comando para aplicar:** `docker compose up -d user-service`
* **Cómo reacciona el sistema:** Al registrar o loguear un usuario, el tiempo de respuesta sube de `~90 ms` a `~1200–1500 ms`, demostrando en vivo cómo `bcrypt` encarece computacionalmente cada intento para frenar ataques de fuerza bruta.
* **Cómo solucionarlo:** Restaurar `BCRYPT_ROUNDS=10` en `.env` y ejecutar `docker compose up -d user-service`.

---

### Caso 13: Agregar un nuevo Rol al sistema (ej. `VENDEDOR` o `VIP`)
* **Qué te piden:** *"¿Qué tendrías que tocar para agregar un nuevo rol llamado `VENDEDOR` que también pueda cargar stock?"*
* **Los 2 lugares exactos a modificar:**
  1. `user-service/index.js` — **Línea 29** (esquema Mongoose):
     ```javascript
     role: { type: String, enum: ['USER', 'ADMIN', 'VENDEDOR'], default: 'USER' },
     ```
  2. `inventory-service/index.js` — **Línea 284** (endpoint de carga de stock):
     ```javascript
     autorizarRoles('ADMIN', 'VENDEDOR'),
     ```
* **Comando para aplicar:** `docker compose up -d --build user-service inventory-service`

---

### Caso 14: Regla Anti-IDOR en consulta de perfil (`GET /api/usuarios/:id`)
* **Qué te piden:** *"¿Dónde está en el código la validación que impide que un usuario vea el perfil de otro?"*
* **Ubicación exacta:** `user-service/index.js` — **Líneas 272 a 277**:
  ```javascript
  if (req.user.role !== 'ADMIN' && req.user.sub !== req.params.id) {
      return res.status(403).json({ error: 'No tiene permisos para acceder al perfil de otro usuario' });
  }
  ```
* **Cómo reacciona si se comenta ese `if`:** Cualquier `USER` autenticado podría pasar el `:id` de otro cliente en la URL y robar sus datos personales (vulnerabilidad *IDOR*).
