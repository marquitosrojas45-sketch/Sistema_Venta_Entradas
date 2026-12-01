[Anterior](../03-red-resiliencia-y-datos/06-comunicacion-red-docker.md) | [Índice del README](../INDICE.md) | [Siguiente](../03-red-resiliencia-y-datos/08-persistencia-volumenes-docker.md)

---

# 7. Estrategia de Disponibilidad, Resiliencia y Fallos Parciales

### 7.1. Healthchecks y Orden de Arranque:
Cada servicio expone su endpoint `/health` y define un healthcheck en Docker Compose. Las dependencias usan `depends_on` con `condition: service_healthy` para asegurar que ningún microservicio atienda tráfico hasta que sus bases de datos y Redis estén listos.

### 7.2. Timeout y Códigos HTTP Semánticos:
* **Timeout Explícito (3000ms):** `checkout-service` corta la espera ante `inventory-service` a los 3 segundos mediante `AbortController`.
* **Semántica de Respuestas:**
  * **`200 OK` / `201 Created`:** Compra o registro exitoso.
  * **`400 Bad Request`:** Stock agotado (`Stock insuficiente`) o datos inválidos.
  * **`401 Unauthorized`:** Token JWT ausente, vencido o con firma alterada.
  * **`403 Forbidden`:** Rol insuficiente (`USER` intentando modificar stock o ver perfil ajeno).
  * **`404 Not Found`:** Producto o usuario no encontrado.
  * **`409 Conflict`:** Recurso bloqueado en Redis por compra concurrente simultánea.
  * **`503 Service Unavailable`:** Timeout o caída del contenedor de `inventory-service`.

### 7.3. Manejo de Fallos Parciales:
Si ocurre un corte de red luego de que Inventario descontó stock pero antes de que la respuesta llegue a Checkout:
* El cliente recibe `503 Service Unavailable` por timeout controlado en vez de un cuelgue indefinido.
* **Evolución productiva recomendada:** Implementación de **Claves de Idempotencia (`Idempotency-Key`)** para reintentos transparentes y **Patrón Saga** para transacciones compensatorias.

---

[Anterior](../03-red-resiliencia-y-datos/06-comunicacion-red-docker.md) | [Índice del README](../INDICE.md) | [Siguiente](../03-red-resiliencia-y-datos/08-persistencia-volumenes-docker.md)
