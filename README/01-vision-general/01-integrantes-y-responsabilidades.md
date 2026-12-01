[Índice del README](../INDICE.md) | [Siguiente](../01-vision-general/02-arquitectura-y-stack.md)

---

# 1. Integrantes del Grupo y Responsabilidades
* **Marcos:** Microservicio de Identidad (`user-service`), persistencia de usuarios en MongoDB (`users-db`), hashing seguro de contraseñas con `bcryptjs`, autenticación *stateless*, emisión de tokens JWT (`HS256`) y configuración de Docker Compose.
* **Nahuel:** Microservicio de Catálogo y Stock (`inventory-service`), **encapsulación de concurrencia y lock de stock en Redis** (`inventory-redis`), liberación atómica con Scripts Lua, persistencia en MongoDB (`inventory-db`) y control de acceso por roles (RBAC).
* **Lisandro:** Microservicio de Transacciones (`checkout-service`), orquestación del proceso de compra, propagación de credenciales JWT hacia Inventario, timeouts (`AbortController`), resiliencia ante fallos parciales y suite de pruebas reproducibles automatizadas.

---

[Índice del README](../INDICE.md) | [Siguiente](../01-vision-general/02-arquitectura-y-stack.md)
