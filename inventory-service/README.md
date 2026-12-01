# Inventory Service (`inventory-service` — Puerto `3001`)

Microservicio propietario único del catálogo de entradas y del stock: persiste las existencias en MongoDB y **encapsula el bloqueo distribuido en Redis** (`SET NX PX 5000` + liberación atómica con Script Lua) para evitar sobreventas concurrentes.

> **Documentación completa de responsabilidades y flujos:** [`../documentacion/02-microservicios/responsabilidades-inventario.md`](../documentacion/02-microservicios/responsabilidades-inventario.md)

## Almacenamiento y Stack
* **Bases propias:** MongoDB `inventory-db:27017` (`tp6_inventario`) y Redis `inventory-redis:6379` (locks `lock:producto:...`).
* **Librerías:** Express, Mongoose, `redis`, `jsonwebtoken`, `crypto.randomUUID`, Winston, Swagger UI (`/api-docs`).
* **Dependencias de otros microservicios:** Ninguna (verifica el JWT propagado de forma autónoma).

## Endpoints
* `GET /health` — Estado del servicio y conexión a MongoDB y Redis (Público).
* `GET /api/inventario` — Consulta del catálogo y stock disponible (Público).
* `POST /api/inventario/stock` — Carga o modificación manual de stock (Solo `ADMIN`).
* `PUT /api/inventario/reducir` — Descuento concurrente protegido por lock en Redis (`USER` o `ADMIN`).
