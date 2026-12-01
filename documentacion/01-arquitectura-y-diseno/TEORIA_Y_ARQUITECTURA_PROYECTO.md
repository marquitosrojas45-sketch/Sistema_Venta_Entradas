# ESPECIFICACIÓN TÉCNICA, ARQUITECTURA Y DEFENSA DEL PROYECTO
**Universidad Champagnat — Programación Distribuida / Base de Datos 2**  
*Sistema Distribuido de E-Commerce con Microservicios, Bloqueos en Redis y Autenticación JWT*

---

## ÍNDICE GENERAL

1. [Arquitectura Global del Sistema](#1-arquitectura-global-del-sistema)
2. [Especificación Técnica por Microservicio](#2-especificación-técnica-por-microservicio)
   - [2.1. User Service (Identidad y Seguridad)](#21-user-service-identidad-y-seguridad)
   - [2.2. Inventory Service (Persistencia y Concurrencia)](#22-inventory-service-persistencia-y-concurrencia)
   - [2.3. Checkout Service (Orquestador Transaccional)](#23-checkout-service-orquestador-transaccional)
   - [2.4. Suite de Pruebas Automatizadas (Tests E2E Concurrencia)](#24-suite-de-pruebas-automatizadas-tests-e2e-concurrencia)
3. [Tiempos Añadidos, Timeouts y TTLs del Sistema](#3-tiempos-añadidos-timeouts-y-ttls-del-sistema)
4. [Pregunta de Examen: Escalabilidad y Miles de Solicitudes Simultáneas](#4-pregunta-de-examen-escalabilidad-y-miles-de-solicitudes-simultáneas)
5. [Pregunta de Examen: Métricas de Rendimiento en Sistemas Distribuidos](#5-pregunta-de-examen-métricas-de-rendimiento-en-sistemas-distribuidos)
6. [Resumen Rápido de Preguntas de Examen de Alta Probabilidad](#6-resumen-rápido-de-preguntas-de-examen-de-alta-probabilidad)

---

# 1. ARQUITECTURA GLOBAL DEL SISTEMA

El sistema implementa una **Arquitectura de Microservicios orientada a eventos síncronos** desacoplada mediante Docker Compose y redes virtuales aisladas.

```
       [ CLIENTE / TEST SUITE ]
           |             |
           | POST /login | POST /api/comprar (Bearer JWT)
           v             v
  +------------------+  +----------------------+
  |   user-service   |  |   checkout-service   | (Stateless: escala a N réplicas)
  |   (Puerto 3000)  |  |   (Puerto 3002)      |
  +------------------+  +----------------------+
           |                        |
           v                        | PUT /api/inventario/reducir
     +-----------+                  | (Propaga Bearer JWT + Timeout 3s)
     | users-db  |                  v
     | (MongoDB) |      +----------------------+
     +-----------+      |  inventory-service   |
                        |  (Puerto 3001)       |
                        +----------------------+
                                |          |
          Lock Temporal         |          | Persistencia
          SET NX PX 5000        v          v
                        +-----------+  +----------------+
                        |   redis   |  |  inventory-db  |
                        | (Key-Val) |  |   (MongoDB)    |
                        +-----------+  +----------------+
```

### Principios Arquitectónicos Aplicados:
1. **Base de Datos por Servicio (*Database-per-Service*):** `user-service` e `inventory-service` tienen sus propias bases de datos MongoDB completamente independientes (`users-db` e `inventory-db`). Ningún servicio tiene acceso directo a la base de datos de otro.
2. **Encapsulación de Estado y Concurrencia:** `inventory-service` es el **único dueño del stock** y de la infraestructura de concurrencia (Redis). Checkout jamás interactúa con Redis directamente.
3. **Stateless Frontend / Facade:** `checkout-service` no tiene base de datos ni memoria de estado. Es 100% sin estado, permitiendo escalado horizontal instantáneo.
4. **Seguridad Zero-Trust y Propagación de Token:** Cada llamada interna HTTP entre microservicios propaga el encabezado `Authorization: Bearer <token>` original.
5. **Aislamiento de Red:** Todos los servicios conviven en una red interna de Docker (`backend-net`), exponiendo hacia el exterior únicamente los puertos necesarios.

---

# 2. ESPECIFICACIÓN TÉCNICA POR MICROSERVICIO

---

## 2.1. User Service (Identidad y Seguridad)
* **Puerto:** `3000`
* **Base de Datos:** MongoDB dedicada (`users-db:27017/tp6_usuarios`)
* **Responsabilidad:** Registro, autenticación, autorización y emisión de credenciales criptográficas.

### Componentes Técnicos Clave:
1. **Hashing Criptográfico de Contraseñas:**
   * Utiliza `bcryptjs` con `BCRYPT_ROUNDS=10` (*Salt* aleatorio de 10 rondas de hashing unidireccional con costo computacional resistente a ataques de fuerza bruta y tablas Rainbow).
   * La contraseña en texto plano jamás se guarda en la base de datos y se elimina automáticamente de cualquier respuesta JSON (`usuarioSchema.set('toJSON')`).
2. **Emisión de Tokens JWT (*JSON Web Tokens*):**
   * Emite tokens firmados con algoritmo simétrico **`HS256`** (*HMAC-SHA256*) y clave secreta `JWT_SECRET`.
   * **Claims incluidos en el Payload:**
     * `sub`: ID del usuario en MongoDB (`_id.toString()`).
     * `role`: Rol del usuario (`USER` o `ADMIN`).
     * `iss`: Emisor del token (`"user-service"`).
     * `iat`: Timestamp Unix de emisión.
     * `exp`: Timestamp Unix de caducidad (TTL de 1 hora).
3. **Control de Acceso Basado en Roles (RBAC):**
   * `POST /auth/register`: Registro público.
   * `POST /auth/login`: Autenticación pública y emisión de token.
   * `GET /api/usuarios`: Consulta administrativa (restringida a rol `ADMIN`).
   * `GET /api/usuarios/:id`: Consulta restringida (solo el propio usuario dueño del recurso o un `ADMIN`).
   * `DELETE /api/usuarios/:id`: Borrado exclusivo de administradores (`ADMIN`).

---

## 2.2. Inventory Service (Persistencia y Concurrencia)
* **Puerto:** `3001`
* **Bases de Datos:** MongoDB dedicada (`inventory-db:27017/tp6_inventario`) y Redis dedicado (`inventory-redis:6379`).
* **Responsabilidad:** Catálogo de productos, persistencia de stock y exclusión mutua distribuida.

### Mecanismo de Bloqueo Distribuido (Redis Lock):
Para evitar condiciones de carrera (*Race Conditions*) y sobreventas (*Overselling*) cuando múltiples usuarios compran simultáneamente el último producto:

```javascript
const lockKey = `lock:producto:${nombreProd.replace(/\s+/g, '_')}`;
const ownerId = crypto.randomUUID();
const TTL = 5000; // 5 segundos

// 1. ADQUISICIÓN ATÓMICA EN REDIS (SET NX PX)
lockAdquirido = await redisClient.set(lockKey, ownerId, { NX: true, PX: TTL });

if (!lockAdquirido) {
    return res.status(409).json({ error: "El recurso está bloqueado por otra transacción" });
}

try {
    // 2. MODIFICACIÓN ATÓMICA EN MONGODB BAJO PROTECCIÓN DEL LOCK
    const item = await Inventario.findOneAndUpdate(
        { producto: nombreProd, stock: { $gt: 0 } },
        { $inc: { stock: -1 } },
        { new: true }
    );
    // ...
} finally {
    // 3. LIBERACIÓN ATÓMICA CON SCRIPT LUA
    if (lockAdquirido) {
        const scriptLua = `
            if redis.call("get", KEYS[1]) == ARGV[1] then
                return redis.call("del", KEYS[1])
            else
                return 0
            end
        `;
        await redisClient.eval(scriptLua, { keys: [lockKey], arguments: [ownerId] });
    }
}
```

### ¿Por qué un Script Lua en la liberación?
Si la operación en base de datos sufriera una demora excepcional y el TTL de 5 segundos expirara, otra petición podría tomar el lock. Si liberáramos el lock con un simple `DEL`, el proceso atrasado borraría el lock de la nueva compra. El **Script Lua se ejecuta de forma 100% atómica en Redis**: verifica que el contenido del lock sea exactamente el `ownerId` (UUID) de quien lo adquirió antes de borrarlo.

---

## 2.3. Checkout Service (Orquestador Transaccional)
* **Puerto:** `3002`
* **Bases de Datos:** **Ninguna (Arquitectura 100% Stateless)**.
* **Responsabilidad:** Facade transaccional, autenticación de entrada, autorización de roles y orquestación con Inventario.

### Características Clave:
1. **Validación Criptográfica Local:** Valida la firma del JWT recibido con `JWT_SECRET` sin hacer consultas a bases de datos ni a otros servicios.
2. **Propagación del Token (*Zero-Trust*):** Reenvía el token crudo en el header `Authorization` al invocar a `inventory-service` (`PUT /api/inventario/reducir`).
3. **Resiliencia con AbortController (*Fail-Fast*):** Configura un timeout de **3 segundos** (`3000 ms`). Si `inventory-service` está caído, sobrecargado o tarda más de 3s, la petición se cancela de inmediato y responde `503 Service Unavailable`, evitando dejar sockets abiertos o hilos retenidos.
4. **Mapeo Semántico de Respuestas HTTP:**
   * `200 OK`: Compra exitosa.
   * `400 Bad Request`: Stock agotado / insuficiente.
   * `401 Unauthorized`: Token ausente, corrupto o expirado.
   * `403 Forbidden`: Rol sin permisos de compra.
   * `404 Not Found`: Producto inexistente.
   * `409 Conflict`: Colisión de concurrencia detectada en Redis.
   * `503 Service Unavailable`: Timeout de 3s o caída de inventario.

---

## 2.4. Suite de Pruebas Automatizadas (Tests E2E Concurrencia)
* **Archivo:** `tests/test-reproducible.js` (ejecutable con `npm test`).
* **Total de Pruebas:** **22/22 pruebas automatizadas** que validan:
  1. *Healthchecks* de los 3 microservicios.
  2. Registro y rechazo de usuarios duplicados (`409 Conflict`).
  3. Autenticación exitosa y rechazo con credenciales erróneas (`401 Unauthorized`).
  4. Control de roles (ADMIN vs USER) y endpoints protegidos.
  5. Flujo de compra completo con propagación de token.
  6. **Prueba Crítica de Concurrencia Real:** Mediante `Promise.all`, dispara múltiples solicitudes de compra simultáneas hacia `checkout-service` sobre la última unidad de stock disponible, comprobando en tiempo real que una solicitud tiene éxito (`200 OK`) y las restantes son rechazadas (`409 Conflict` o `400 Bad Request`), sin permitir jamás sobreventa ni inconsistencia en MongoDB.

---

# 3. TIEMPOS AÑADIDOS, TIMEOUTS Y TTLS DEL SISTEMA

Esta es una de las preguntas técnicas más valoradas en la defensa:

| Mecanismo / Parámetro | Valor Exacto | Archivo / Ubicación | Propósito y Justificación Técnica |
| :--- | :--- | :--- | :--- |
| **TTL del Token JWT** | **`1h`** (1 hora) | `user-service/index.js` y `docker-compose.yml` (`JWT_EXPIRES_IN`) | Ventana de caducidad temporal de la credencial criptográfica. Minimiza la superficie de ataque si un token es interceptado. |
| **TTL del Lock Distribuido** | **`5.000 ms`** (5 segundos) | `inventory-service/index.js` (`PX: TTL`) | **Prevención de Deadlocks:** Si el contenedor o el hilo muere abruptamente tras adquirir el lock, Redis borra la clave a los 5s liberando el recurso. |
| **Timeout de AbortController** | **`3.000 ms`** (3 segundos) | `checkout-service/index.js` (`setTimeout(abort, 3000)`) | **Patrón Fail-Fast:** Tiempo máximo que espera Checkout a Inventario. Si se supera, aborta y devuelve `503` sin bloquear recursos. |
| **Docker Compose Healthchecks** | `interval: 10s`, `timeout: 5s`, `retries: 3 o 5` | `docker-compose.yml` | Orquestación de arranque: los microservicios esperan a que las bases de datos y Redis respondan pings exitosos antes de iniciar. |
| **Bcrypt Cost Factor** | `10 rondas` | `user-service/index.js` (`BCRYPT_ROUNDS`) | Retardo deliberado (~80-120 ms por hash) para hacer inviables los ataques de fuerza bruta en contraseñas. |

### La relación de diseño entre 3 segundos y 5 segundos:
$$\text{Timeout de Checkout (3s)} < \text{TTL del Lock en Redis (5s)}$$
* Están calibrados deliberadamente: Checkout aborta la petición a los 3 segundos, **antes** de que el lock en Redis pueda expirar solo por tiempo (5s). Esto garantiza que la transacción externa termine y el cliente reciba respuesta antes de que el estado en Redis se invalide.

---

# 4. PREGUNTA DE EXAMEN: ESCALABILIDAD Y MILES DE SOLICITUDES SIMULTÁNEAS

### La Pregunta del Tribunal:
> *"En caso de tener que responder a miles de solicitudes al mismo tiempo, ¿cómo mejoraría el sistema para que pueda cumplir con todas?"*

### Tu Respuesta en el Parcial y su Evaluación:
> **Lo que respondiste:** *"Agregaría un escalado horizontal, para agregar múltiples nodos con un balanceador de carga y para mantener disponibilidad tener múltiples copias del mismo."*

### Evaluación de tu respuesta:
* **Dictamen:** **¡Muy buena y conceptualmente correcta!** Apuntaste directo a la base de la arquitectura distribuida moderna: el desacoplamiento del cuello de botella físico de un único nodo mediante **escalado horizontal** y **balanceadores de carga**.

---

### La Respuesta de Nivel Excelente para el Final (Los 5 Pilares de Alta Concurrencia):

Para responder con nota máxima ante el tribunal, complementa tu idea organizándola en estos **5 pilares arquitectónicos**:

#### 1. Escalado Horizontal con Balanceador de Carga (Tu punto fuerte)
* Colocar un **Balanceador de Carga** (como **NGINX**, **HAProxy** o un **AWS Application Load Balancer**) al frente.
* Escalar horizontalmente los microservicios sin estado (*Stateless*), especialmente **`checkout-service`**, levantando $N$ réplicas o pods en Kubernetes con auto-escalado (*HPA - Horizontal Pod Autoscaler*) según el porcentaje de CPU o tráfico.

#### 2. Cambio de Comunicación Síncrona a Asíncrona (Message Brokers)
* **El problema de miles de solicitudes HTTP directas:** Si 10.000 clientes hacen `POST /api/comprar` al mismo tiempo, las conexiones HTTP síncronas saturan los sockets y la base de datos.
* **La solución:** Introducir una cola de mensajería intermedia (**RabbitMQ** o **Apache Kafka**).
  * El cliente envía la solicitud, Checkout la publica en la cola en milisegundos y responde `202 Accepted` (*"Su pedido está en procesamiento"*).
  * Un grupo de *Workers* de Inventario consume los pedidos al ritmo que la base de datos puede procesar (**amortiguación de picos / *Backpressure***).

#### 3. Capa de Caché Distribuida para Lecturas (Redis Read-Through)
* Para consultas masivas de stock o catálogo de productos, las solicitudes no deben golpear MongoDB.
* Se implementa **Redis como Caché en Memoria RAM**: el 95% de las lecturas se responden en $< 2\text{ ms}$ directamente desde Redis. Solo cuando ocurre una compra confirmada se invalida o actualiza la clave en caché.

#### 4. Escalado y Replicación de la Base de Datos (MongoDB)
* **Replication Set (Lecturas distribuidas):** Configurar nodos Secundarios (*Followers*) para derivar las consultas de lectura (`readPreference: secondaryPreferred`), liberando al nodo Primario para que solo atienda escrituras.
* **Sharding (Particionamiento Horizontal):** Dividir la colección de productos o ventas entre múltiples fragmentos (*shards*) según una clave de partición (ej. ID de producto o región geográfica).

#### 5. Protección de Entrada: Rate Limiting y Throttling
* Implementar límites de tasa en el Gateway (ej. máximo 50 peticiones por minuto por IP o por usuario) mediante el algoritmo *Token Bucket* en Redis, previniendo ataques de denegación de servicio (DDoS) o bots que acaparen el stock.

---

# 5. PREGUNTA DE EXAMEN: MÉTRICAS DE RENDIMIENTO EN SISTEMAS DISTRIBUIDOS

### ¿Qué son y cómo se definen las 5 Métricas Clave?

| Métrica | Definición Conceptual | Unidad de Medida | ¿Cómo se interpreta en el sistema? |
| :--- | :--- | :--- | :--- |
| **Latencia (*Latency*)** | Tiempo que transcurre desde que el cliente emite una solicitud hasta que recibe la respuesta completa. | Milisegundos ($\text{ms}$) | Se analiza no solo por promedio sino por percentiles: **p50**, **p95** y **p99** (el 99% de las compras tardaron menos de $X\text{ ms}$). |
| **Throughput (Caudal)** | Cantidad de peticiones o transacciones que el sistema procesa exitosamente por unidad de tiempo. | $\text{RPS}$ (*Requests Per Second*) o $\text{TPS}$ (*Transactions Per Second*) | Indica la capacidad de absorción del sistema bajo estrés continuo. |
| **Ancho de Banda (*Bandwidth*)** | Volumen de datos que se transfiere a través de los enlaces de red por unidad de tiempo. | $\text{MB/s}$ o $\text{Gbps}$ | Relevante al comparar REST/JSON vs gRPC/Protobuf (gRPC consume hasta un 90% menos de ancho de banda). |
| **Tasa de Errores (*Error Rate*)** | Proporción de solicitudes fallidas ($4xx$ o $5xx$) respecto al total de solicitudes procesadas. | Porcentaje ($\%$) | Un pico de errores `503` indica agotamiento de timeouts o servicios caídos; un pico de `409` indica alta colisión de concurrencia. |
| **Saturación / Utilización** | Nivel de uso de los recursos de hardware y software del sistema. | Porcentaje de CPU, RAM, I/O de disco y conexiones activas | Si la utilización supera el $75-80\%$, la latencia se dispara de forma no lineal. |

### Herramientas para medir estas métricas:
* **Generación de Carga y Estrés:** `k6`, `Artillery`, `Apache JMeter` (lanzan miles de usuarios concurrentes simulados para obtener curvas de Latencia vs Throughput).
* **Monitoreo y Observabilidad:** `Prometheus` (recolección de métricas temporales) + `Grafana` (paneles visuales interactivos).

---

# 6. RESUMEN RÁPIDO DE PREGUNTAS DE EXAMEN DE ALTA PROBABILIDAD

#### P1: ¿Por qué `checkout-service` no tiene base de datos?
> **Respuesta:** Porque es un microservicio *Stateless* (sin estado). Su función es orquestar la transacción, validar la identidad del usuario y comunicarse con el dueño del dato (`inventory-service`). Al no tener base de datos ni memoria compartida, puede escalarse horizontalmente en decenas de réplicas sin costo de sincronización.

#### P2: ¿Por qué no usar un Mutex local de JavaScript / Node.js para el stock?
> **Respuesta:** Porque un Mutex en Node.js solo bloquea memoria RAM dentro de un único proceso y un único hilo. En un sistema distribuido con múltiples réplicas en contenedores Docker o Kubernetes, la memoria RAM está aislada; los contenedores venderían el mismo producto al mismo tiempo. Se necesita un gestor de exclusión mutua centralizado en memoria compartida externa como **Redis (Redlock)**.

#### P3: ¿Por qué se utiliza un Script Lua para liberar el lock de Redis?
> **Respuesta:** Para asegurar **atomicidad**. Si una transacción demora más de los 5 segundos de TTL del lock, Redis lo borra automáticamente y otro proceso puede adquirirlo. El Script Lua garantiza que un proceso solo pueda borrar el lock si su valor coincide exactamente con su propio `ownerId` (UUID), impidiendo borrar accidentalmente el bloqueo de otra compra.

#### P4: ¿Qué sucede si el servicio de inventario tarda 4 segundos en responder?
> **Respuesta:** El `AbortController` de `checkout-service` interrumpe la conexión al cumplirse los **3 segundos** (*Fail-Fast*) y responde al cliente con un código **`503 Service Unavailable`**, liberando de inmediato los recursos y sockets de Checkout.
