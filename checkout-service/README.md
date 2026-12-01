# Checkout Service (`checkout-service` — Puerto `3002`)

Microservicio **100% *Stateless*** (sin base de datos ni Redis propios) que orquesta el proceso de compra: autentica y autoriza al comprador mediante JWT y delega la reducción de stock a `inventory-service` propagando el token y aplicando un timeout de `3000 ms` (`AbortController`).

> **Documentación completa de responsabilidades y flujos:** [`../documentacion/02-microservicios/responsabilidades-checkout.md`](../documentacion/02-microservicios/responsabilidades-checkout.md)

## Almacenamiento y Stack
* **Persistencia propia:** Ninguna (*Stateless*, escalable horizontalmente a múltiples réplicas).
* **Librerías:** Express, `jsonwebtoken`, `fetch` nativo + `AbortController`, Winston, Swagger UI (`/api-docs`).
* **Dependencias de otros microservicios:** Consume `inventory-service` (`http://inventory-service:3001`).

## Endpoints
* `GET /health` — Estado de disponibilidad del servicio (Público).
* `POST /api/comprar` — Ejecuta una compra propagando el JWT hacia Inventario y traduciendo respuestas `200`, `400`, `401`, `403`, `404`, `409` y `503` (`USER` o `ADMIN`).
