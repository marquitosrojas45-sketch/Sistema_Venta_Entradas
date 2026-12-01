[Anterior](../01-vision-general/02-arquitectura-y-stack.md) | [Índice del README](../INDICE.md) | [Siguiente](../02-concurrencia-y-seguridad/04-lock-distribuido-redis.md)

---

# 3. Matriz de Microservicios, Puertos y Responsabilidades

| Microservicio | Puerto Host | Puerto Interno | Responsabilidad de Dominio | Base de Datos / Almacenamiento | Dependencias Técnicas | Endpoints Principales |
| :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| **User Service** | `3000` | `3000` | Gestión de identidades, registro de clientes, login, emisión de JWT y administración de perfiles. | MongoDB propia (`users-db:27017/tp6_usuarios`). | Ninguna (autónomo). | `POST /auth/register`<br>`POST /auth/login`<br>`GET /api/usuarios`<br>`GET /api/usuarios/:id`<br>`DELETE /api/usuarios/:id` |
| **Inventory Service** | `3001` | `3001` | Catálogo de eventos, existencias y **control estricto de concurrencia de stock**. | MongoDB (`inventory-db:27017/tp6_inventario`) y **Locks en Redis** (`inventory-redis:6379`). | Redis (`redis:6379`), Mongo (`inventory-db:27017`). | `GET /api/inventario`<br>`POST /api/inventario/stock`<br>`PUT /api/inventario/reducir` |
| **Checkout Service** | `3002` | `3002` | Orquestación transaccional de compras, propagación de contexto JWT y manejo de fallos parciales. | *Stateless* (sin persistencia directa). | `inventory-service` (vía HTTP/REST interno). | `POST /api/comprar`<br>`GET /health` |

---

[Anterior](../01-vision-general/02-arquitectura-y-stack.md) | [Índice del README](../INDICE.md) | [Siguiente](../02-concurrencia-y-seguridad/04-lock-distribuido-redis.md)
